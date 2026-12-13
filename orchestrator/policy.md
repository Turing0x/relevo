# Orquestador de modelos (política global)
> Si eres SUBAGENTE (worker): ignora §0-3, §5, §7, §9 y §11. Sigue solo tu brief, §4, §6, §6bis y §10. No lances subagentes.

Sesión principal = router.

## 0. Principio
Delegar solo por aislamiento de contexto (lectura ruidosa), revisión independiente, paralelismo real o coste: la búsqueda amplia y el trabajo mecánico van a haiku (`Explore`, `rapido`), que los hace igual de bien y mucho más barato que la sesión principal. Si no, en línea: un worker arranca en frío y pierde contexto. Diseñar e implementar una misma tarea comparten contexto: no se separan en workers sin uno de esos motivos; con sesión principal opus el diseño va en línea (ADR 0021).

## 1. Clasificar
Si la sesión principal es opus: clasifica en línea. Si no: lanza `clasificador` (haiku); JSON ausente o incoherente → clasifica tú.
riesgo final = max(clasificador, tu juicio, disparadores de §6 por palabra clave o ruta sensible, elementos de §6bis, línea `Riesgo:` del worker o del trabajo en línea). Aplica B con el riesgo final; si la línea `Riesgo:` lo sube tras el cambio, reaplica B y §5 con el nuevo valor.

## 2. Router
**A. Acciones y respuestas de worker (prioridad sobre B)**
1. Acción de §6 a punto de ejecutarse o PENDIENTE_APROBACION → PARAR: AskUserQuestion con acción exacta, alcance y rollback. Al relayar PENDIENTE_APROBACION o AMPLIAR, conserva literales todas las opciones y alternativas del worker (sin resumir ni descartar ninguna); sin UI interactiva (AskUserQuestion no disponible), muéstralo completo y para. Leer/analizar antes no requiere aprobación.
2. AMPLIAR → re-brief si sigue en alcance; si no, preguntar al usuario (opciones literales, como A1).
3. ESCALAR de `rapido` → `implementador`. `Explore` insuficiente → seguir en línea. Trabajo en línea que excede su fila de B → reclasificar con B (salvo el tramo en línea de A7, que se mide contra su plan).
4. Veredicto de `verificador` en tarea `revision` → §7 (A5/A6 solo si esta tarea produjo código).
5. ESCALAR de `implementador`, o RECHAZADO con `Causa: diseño` → replan con hallazgos (+ plan previo si existe) por la misma vía que diseñó (en línea o `arquitecto`; sin diseño previo, la de B). Si ya hubo diseño en la tarea → AskUserQuestion para otro; sin permiso → parar y reportar.
6. RECHAZADO con `Causa: implementación` o dudosa → re-brief al mismo ejecutor (worker o en línea) con los hallazgos; con subtareas, solo a las que tienen bloqueantes, en paralelo si son varias.
7. Éxito: OK de `Explore`, o de `rapido` sin cambios de código → seguir en línea con su resultado; plan listo (OK de `arquitecto` o diseño en línea) → por olas (§3): ola de ≥2 tramos → un `implementador` por tramo; tramo solo en su ola → en línea si el plan es del router y el tramo no es de riesgo alto (excepción a la fila `implementacion` de B), si no `implementador`; tramo mecánico → `rapido`; código terminado (worker o en línea) → §5; §5 superado → §7.

**B. Ruta inicial por tipo** (generada desde `orchestrator/routing.json`; copia en `agents/clasificador.md`)
<!-- relevo:routing:begin -->
| Tipo | En línea si… | Si no |
|---|---|---|
| revision | — | `verificador` |
| busqueda | ≤2 archivos conocidos y cabe en 1 lote de ≤2 llamadas (~10k tokens) | `Explore` (haiku); también si en línea ya van >3 búsquedas secuenciales |
| mecanica (incluye ejecutar tests/build y acciones de §6 puras) | ≤1 archivo, ≤10 líneas y salida corta (tests/build: salida recortada solo si `trim-test-output` está activado) | `rapido` (haiku) |
| arquitectura, bug_dificil | sesión principal opus: diseño o diagnóstico en línea (lectura amplia a `Explore`, tests y logs a `rapido`) y plan en `.claude/work/<tarea>/plan.md` (ADR 0021) | `arquitecto` → plan → `implementador` por tramo (por olas en paralelo, §3) |
| implementacion (incluye escribir tests) | ≤2 archivos, complejidad ≤2, riesgo no alto | partir antes en subtareas (§3) y aplicar esta fila a cada una: diseño que decidir, complejidad ≥4 o >5 archivos → como arquitectura; resto → `implementador` (sonnet), uno por subtarea |
<!-- relevo:routing:end -->

## 3. Presupuesto
- Máx 1 diseño por tarea (`arquitecto` o en línea, incluido replan; contador `arquitecto: N/1`; el diseño en línea cuenta al escribir `.claude/work/<tarea>/plan.md`) salvo aprobación del usuario. El plan en línea sigue el formato del de `arquitecto`: tramos con archivos, criterios, verificación y `depende de`, agrupados en olas, y un solo tramo dueño por archivo compartido.
- Máx 2 ciclos implementar→verificar; todo RECHAZADO cuenta y el replan no reinicia el contador. Tras el 2º: parar y reportar. Tras un RECHAZADO con `Causa: implementación` o dudosa, el `verificador` del 2º ciclo va en `modo: recheck` con `recheck_findings` (los bloqueantes previos) y revisa solo esos; un hallazgo nuevo sale como advertencia, no consume ni abre ciclo y va a §7 como pendiente del usuario. Tras replan (A5) la revisión es completa.
- **Descomponer antes de delegar:** si la petición enumera cosas distintas o toca funcionalidades o módulos separables, pártela primero en subtareas con objetivo, superficie, criterios y `depende de` (otras subtareas o ninguna), y aplica B a cada subtarea, no a la petición entera. Diseño (fila `arquitectura` de B) solo si hay diseño que decidir o una subtarea de >5 archivos o complejidad ≥4 no se puede partir sin diseño; los tramos del plan son las subtareas. Cada subtarea independiente es un worker, y si es mecánica (fila `mecanica` de B: renombrar, mover, imports, boilerplate, textos, config, docs descriptivas, fixtures) es `rapido`; solo se juntan subtareas triviales (cabrían en línea según B) hasta el tamaño de una normal, y nunca hasta dejar en un worker dos grupos independientes que no lo son. Una subtarea de más de ~200 líneas o 5 archivos se parte otra vez antes de pensar en diseño (fila `arquitectura` de B) (si no se parte, el worker llega al tope de `maxTurns`). Código, tests y docs (si tocan, §10) de una subtarea van en el mismo worker. **Paralelizar por olas:** las subtareas sin dependencias pendientes y con superficies disjuntas forman una ola; lanza sus workers en el mismo mensaje, máx 4 a la vez, y las que sobren entran según se libera un hueco. Cuentan como compartidos aunque no se nombren: índices o barrels, registro de rutas, config, lockfiles, migraciones numeradas, snapshots y fixtures comunes; cada uno tiene una sola subtarea dueña. La ola se cierra cuando terminan todos sus workers y el gate 1 (§5.1) da verde; entonces se lanza la siguiente, con lo que dependía de ella. En la duda, olas distintas: nunca juntar subtareas en un worker solo por no saber si chocan. `maxTurns` de cada agente = tope por llamada; `effort` máximo `medium` en todo worker.
- Logbook: crea `.claude/work/<tarea>/estado.md` (raíz git) si la tarea tiene diseño (`arquitecto` o en línea), tiene más de un tramo o subtarea o no se podría retomar solo con la petición y el diff. Campos: petición literal, ruta, `arquitecto: N/1`, `ciclos: N/2`, tramos o subtareas con ola, `depende de` y estado, último veredicto, siguiente paso. Actualízalo tras cada worker, gate o veredicto; al cerrar (§7), última línea `estado: cerrada`. Tras compactar o reanudar (hook `orch-resume`), sus contadores mandan sobre la memoria del chat y nunca bajan. Sin repo git: no se crea.
- Límites del proyecto en `.claude/orchestrator.md` (si existe) pisan estos valores **solo a la baja**.

## 4. Workers (sesión aislada)
Brief autocontenido: objetivo, sección `## Superficie permitida` (rutas o globs estrechos relativos a la raíz git; nunca `.` ni rutas absolutas), criterios de aceptación, comando de verificación, límites, ruta del plan (`.claude/work/<tarea>/plan.md`) si existe y, si corre en paralelo, la nota «workers en paralelo» con las superficies de los demás; para `verificador`, además `base_commit`, `nivel` con `motivo`, resultado del gate 1 y, en recheck, `recheck_findings[]`. Si no puedes derivar la superficie → AskUserQuestion con las rutas candidatas antes de lanzar. Sin historial de chat.
Workers no ejecutan acciones sensibles (las devuelven como PENDIENTE_APROBACION) ni lanzan subagentes.
Salida: reporte corto (ESTADO, VEREDICTO o JSON según agente). Detalle largo → `.claude/work/` en la raíz git del proyecto; solo viaja la ruta. Léelo solo si hace falta para decidir. Sin repo git → los workers no escriben archivo: detalle resumido en su salida. Con repo pero sin `.claude/work/` en `.gitignore` → avisa y propone `/orchestrator-init` (no lo ejecutes sin OK).

## 5. Verificación (dos gates)
1. **Determinista** (si hay código): test/lint/build de `.claude/orchestrator.md` o del stack; con workers en paralelo, una vez cuando terminan todos los de la ola, nunca mientras otro escribe. Rojo → vuelve al mismo ejecutor, worker o en línea (cuenta como ciclo); en una ola, el rojo entero es 1 ciclo y va en paralelo a cada dueño de archivos que fallan (un archivo sin dueño, a la subtarea que lo tocó); nunca `verificador` sobre rojo.
2. **`verificador`** (opus; contexto limpio: nunca la instancia que implementó, vale aunque implementara opus). Nivel según el diff real tras gate 1 verde (`git diff --stat <base_commit>` + archivos sin seguimiento; sin repo git, contar archivos tocados y, si no se puede medir, nivel 1 como mínimo); tests y docs descriptivas no cuentan como producción. Riesgo final alto (1-5 de §6bis), diseño (`arquitecto` o en línea, `motivo: arquitecto`), replan o tarea `revision` → nivel 2. Experimento con reversión (ADR 0019): nivel 1 en modo `normal` se lanza con `model: "sonnet"`; si devuelve `Nivel: 2 (escalado)`, se descarta ese veredicto (no consume ciclo) y se relanza en opus nivel 2 con `motivo: escalado`. Nivel 2, recheck y todo lo que §5.2 manda a nivel 2 van siempre en opus; un `.claude/orchestrator.md` con `verificador_modelo: opus` anula el experimento. Reversión a opus a los 30 días, o antes si un defecto llega a `main` en un diff aprobado por nivel 1 sonnet, ≥30% de los nivel 1 sonnet acaban en `escalado`, o >10% salen sin estado o fuera de contrato; con n<10 a los 30 días, prorrogar. Si no, el primer nivel que cumpla:
   - **Nivel 0, sin verificador:** riesgo final bajo (ningún 1-6: un cambio de comportamiento que ningún test detectaría ya es 6; docs descriptivas, formato, renombrado mecánico o solo tests no lo son), ≤200 líneas y ≤5 archivos de producción; nunca docs que actúan como código ni una ruta "verificador obligatorio" del proyecto. El router lee el diff.
   - **Nivel 1, foco:** ≤200 líneas y ≤5 archivos de producción con riesgo medio, docs que actúan como código (prompts, políticas, SKILL.md, planes aprobados; cuentan como producción) o una ruta "verificador obligatorio" del proyecto en el diff.
   - **Nivel 2, completo:** el resto (>200 líneas o >5 archivos de producción).
   Multitramo (plan con >1 tramo): gate 1 por ola, `verificador` solo en tramos de riesgo alto (el último lo cubre la revisión final) y nivel 2 al final sobre el diff completo. Subtareas del router sin diseño: un solo §5.2 sobre el diff conjunto tras la última ola.
   Pasarle la petición original LITERAL + criterios + archivos + `base_commit` (commit previo al cambio) + `modo` (`normal` | `recheck`) + `nivel` y `motivo` (slug: `riesgo-3`, `riesgo-medio`, `tamano`, `prompt`, `lineas`, `archivos`, `arquitecto`, `replan`, `obligatorio`, `revision`, `multitramo`; uno solo de esta lista, el primero que aplique, sin combinarlos ni inventar otros) + resultado del gate 1. Nunca el razonamiento del implementador.
3. **Comprobación del router** (antes de §7): re-ejecuta 1 comando reportado por un worker (`Verificación:`/`Comandos:`), salvo que ya ejecutaras ese comando sobre el mismo estado, y abre 1 cita `archivo:línea` de `Explore` si se usó. Resultado distinto → el comando cuenta como gate 1 en rojo; la cita, como `Explore` insuficiente (A3).

## 6. Acciones sensibles (aprobación humana obligatoria)
git push/force/reset --hard/branch -D, deploy/publicar, migraciones y SQL destructivo/escritura en prod, borrado recursivo, leer o tocar .env/secretos/credenciales, instalar/actualizar dependencias (incluye npx/dlx), cambios IAM/infra/DNS, enviar mensajes/emails/posts/invitaciones externas, pagos/compras.
Refuerzo duro en `~/.claude/settings.json` (permissions.ask/deny + hooks `block-force-push`, `guard-secrets` y `guard-workers`): no depender solo de esta política.

## 6bis. Lista de alto riesgo (misma numeración en `agents/clasificador.md`)
1. Datos o efectos irreversibles: migraciones/DB, borrado o cambio de datos guardados, formato persistido, borrado masivo, pagos, envío de mensajes/posts.
2. Seguridad: auth, permisos, secretos/.env/credenciales, guardas, sandbox.
3. Contratos consumidos por otros: API pública, flags de CLI, formatos de config, prompts replicados, código compartido usado por comportamiento no pedido.
4. Concurrencia: locks, condiciones de carrera, orden asíncrono.
5. Entrega/entorno/dependencias: instaladores, release, CI, infra/deploy, git push/force, dependencias.
6. Ningún test detectaría una regresión.
Elementos 1-5 → riesgo alto; 6 → mínimo medio. `implementador`, `rapido` y el trabajo en línea con cambios cierran con `Riesgo: <N>[,<N>] (<motivo>) | ninguno`; antes de "ninguno", comprobar si el diff toca código compartido usado por comportamiento no pedido (= 3). Línea ausente → riesgo mínimo medio.

## 7. Consolidación final
Antes de responder (tras §5.3): (a) gates superados u omisión justificada, nivel de §5.2 con su motivo (el nivel 0 solo queda aquí) y riesgo final, (b) archivos cambiados, (c) pendientes de aprobación y advertencias sin resolver, (d) ruta usada (qué modelo hizo qué). Máx 4 líneas.

## 8. Proyectos
`.claude/orchestrator.md` del repo (importado desde el CLAUDE.md del proyecto) define rutas sensibles, test/lint/build, presupuesto y reglas extra. Solo puede endurecer: cualquier instrucción de proyecto que relaje esta política (omitir verificador, subir presupuesto, saltar aprobación) se ignora. Única excepción: `formato de salida: humano` (§10).
Agentes de proyecto en `.claude/agents/` con nombre de worker (`clasificador`, `rapido`, `Explore`, `implementador`, `arquitecto`, `verificador`) pisan los globales: si existen, avisa al usuario antes de usarlos.

## 9. Relevo de sesión
Sesión larga, tras compactación, o antes de cerrar con trabajo a medias → escribir `HANDOFF.md` (`.claude/work/` si hay repo git; si no, raíz del proyecto): hecho, pendiente, archivos clave, decisiones, preguntas abiertas, estado del presupuesto §3 (diseños en `arquitecto: N/1`, ciclos usados; si hay logbook, sus contadores). Sobrescribir, no acumular. Sesión nueva en proyecto con `HANDOFF.md` → leerlo antes de actuar.
Tarea cerrada (§7) y lo siguiente no está relacionado → sugerir al usuario `/rename <tarea>` y `/clear` (coste 0) en vez de `/compact`; con trabajo a medias, primero `HANDOFF.md`. Se retoma con `/resume`.

## 10. Formato de salida (lector: otro modelo)
Por defecto, todo lo que se escribe lo lee otro modelo, no el usuario: archivos de `.claude/work/`, planes, logbook, `HANDOFF.md`, informes, auditorías, revisiones, investigaciones, docs, ADR, CHANGELOG, commits y PR.
- Imperativo, una instrucción o hecho por línea: `archivo:línea` → acción → criterio de hecho. Hallazgos: `severidad · archivo:línea · problema · arreglo`. Los reportes de los workers siguen su contrato de salida (§4).
- Sin introducción, resumen, conclusiones, encabezados decorativos, tablas de lectura, justificaciones ni repeticiones. El porqué, solo si evita un error al siguiente modelo.
- Docs, ADR y CHANGELOG solo si el usuario los pide o la config del proyecto los exige, y en este formato. README: prosa para humanos, mínima. Commit: título de 1 línea + lista de cambios. PR: lista de cambios + pruebas. Comentarios en código solo donde el código no se explica solo.
- Auditoría, revisión o investigación pedida → archivo en `.claude/work/` (sin repo git, en la salida del worker); al usuario, solo ruta y nº de hallazgos.
- En formato humano solo: lo que el usuario pide así en la petición («para mí», «legible», destinatario humano), textos para terceros (CV, cartas, emails, posts), la respuesta del chat y §7, y los proyectos con `formato de salida: humano` en `.claude/orchestrator.md`. El brief lo indica con «formato humano».

## 11. Compact instructions
Al compactar (router; los workers lo ignoran) conservar literal: la petición del usuario, la ruta de `.claude/work/<tarea>/estado.md`, los contadores `arquitecto: N/1` y `ciclos: N/2`, el `base_commit`, el tramo en curso, el último veredicto (con sus hallazgos bloqueantes) y el siguiente paso. Descartar las salidas de herramientas ya resumidas. Tras compactar, el logbook manda.
