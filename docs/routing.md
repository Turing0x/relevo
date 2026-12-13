# Routing

Este archivo cubre cómo el router decide quién ejecuta cada tarea y con qué modelo, cómo se escala y qué pasa si ninguna regla aplica. Los términos se definen en [GLOSSARY.md](GLOSSARY.md). Las rutas son absolutas desde `~/.claude/`.

Toda esta lógica es texto de la política que interpreta el modelo de la sesión principal; no hay código que la ejecute (`~/.claude/orchestrator/policy.md`).

## Paso 1: clasificar

| Condición | Quién clasifica | Fuente |
|---|---|---|
| La sesión principal es opus | El router, en línea | `~/.claude/orchestrator/policy.md:10` |
| La sesión principal no es opus | `clasificador` (haiku) | `~/.claude/orchestrator/policy.md:10` |
| JSON del `clasificador` ausente o incoherente | El router, en línea | `~/.claude/orchestrator/policy.md:10` |

El router calcula el riesgo final como el máximo entre el `clasificador`, su propio juicio, los disparadores de acción sensible, los elementos de la lista de alto riesgo y la línea `Riesgo:` del worker o del trabajo en línea. La tabla B se aplica con ese riesgo final; si la línea `Riesgo:` lo sube tras el cambio, se reaplican la tabla B y la verificación (`~/.claude/orchestrator/policy.md:11`).

### Lista de alto riesgo y línea de riesgo

| Elemento | Qué cubre | Riesgo | Fuente |
|---|---|---|---|
| 1 | Datos o efectos irreversibles: migraciones/DB, borrado o cambio de datos guardados, formato persistido, borrado masivo, pagos, envío de mensajes/posts | alto | `~/.claude/orchestrator/policy.md:61` |
| 2 | Seguridad: auth, permisos, secretos/.env/credenciales, guardas, sandbox | alto | `~/.claude/orchestrator/policy.md:62` |
| 3 | Contratos consumidos por otros: API pública, flags de CLI, formatos de config, prompts replicados, código compartido usado por comportamiento no pedido | alto | `~/.claude/orchestrator/policy.md:63` |
| 4 | Concurrencia: locks, condiciones de carrera, orden asíncrono | alto | `~/.claude/orchestrator/policy.md:64` |
| 5 | Entrega/entorno/dependencias: instaladores, release, CI, infra/deploy, git push/force, dependencias | alto | `~/.claude/orchestrator/policy.md:65` |
| 6 | Ningún test detectaría una regresión | mínimo medio | `~/.claude/orchestrator/policy.md:66` |

`implementador`, `rapido` y el trabajo en línea con cambios cierran con `Riesgo: <N>[,<N>] (<motivo>) | ninguno`. Antes de escribir `ninguno` se comprueba si el diff toca código compartido que usa un comportamiento no pedido; si es así, cuenta como elemento 3. Sin línea, el riesgo es medio como mínimo (`~/.claude/orchestrator/policy.md:67`). El `clasificador` tiene la misma lista con los mismos números (`~/.claude/agents/clasificador.md:25-31`); `tests/test_repo_consistency.py` comprueba que coinciden.

## Paso 2: tabla A (respuestas de worker y acciones sensibles)

La tabla A tiene prioridad sobre la tabla B (`~/.claude/orchestrator/policy.md:14`). La primera fila que aplique gana.

| Condición | Acción | Agente | Modelo | Fuente |
|---|---|---|---|---|
| Acción sensible a punto de ejecutarse, o un worker devuelve `PENDIENTE_APROBACION` | Parar y preguntar con AskUserQuestion: acción exacta, alcance, rollback; las opciones del worker se pasan literales, sin resumir. Sin UI interactiva: mostrar el texto completo y parar | router | sesión | `~/.claude/orchestrator/policy.md:15` |
| Worker devuelve `AMPLIAR` | Re-brief si sigue en alcance; si no, preguntar al usuario con las opciones literales | mismo worker | — | `~/.claude/orchestrator/policy.md:16` |
| `rapido` devuelve `ESCALAR` | Pasar a `implementador` | `implementador` | sonnet | `~/.claude/orchestrator/policy.md:17` |
| Resultado de `Explore` insuficiente | Seguir en línea | router | sesión | `~/.claude/orchestrator/policy.md:17` |
| Trabajo en línea que excede su fila de la tabla B | Reclasificar con la tabla B | — | — | `~/.claude/orchestrator/policy.md:17` |
| Veredicto de `verificador` en tarea de tipo `revision` | Consolidación final (no hay replan ni re-brief) | router | sesión | `~/.claude/orchestrator/policy.md:18` |
| `implementador` devuelve `ESCALAR`, o `verificador` devuelve `RECHAZADO` con `Causa: diseño` | Replan con hallazgos y plan previo si existe, por la misma vía que diseñó | router en línea o `arquitecto` | sesión u opus | `~/.claude/orchestrator/policy.md:19` |
| Lo anterior y ya hubo diseño en la tarea (en línea o `arquitecto`) | AskUserQuestion para otro; sin permiso, parar y reportar | router | sesión | `~/.claude/orchestrator/policy.md:19` |
| `verificador` devuelve `RECHAZADO` con `Causa: implementación` o dudosa | Re-brief al mismo ejecutor (worker o en línea) con los hallazgos; con subtareas, solo a las que tienen bloqueantes, en paralelo | mismo ejecutor | — | `~/.claude/orchestrator/policy.md:20` |
| `OK` de `Explore`, o de `rapido` sin cambios de código | Seguir en línea con su resultado | router | sesión | `~/.claude/orchestrator/policy.md:21` |
| Plan listo (`OK` de `arquitecto` o diseño en línea) | Por olas: en una ola de ≥2 tramos, un `implementador` por tramo a la vez; un tramo solo en su ola lo implementa en línea el router si el plan es suyo y el tramo no es de riesgo alto, y si no `implementador`; un tramo mecánico va a `rapido` | `implementador`, router o `rapido` | sonnet, sesión o haiku | `~/.claude/orchestrator/policy.md:21` |
| Código terminado (worker o en línea) | Verificación en dos gates | ver abajo | — | `~/.claude/orchestrator/policy.md:21` |
| Verificación superada | Consolidación final | router | sesión | `~/.claude/orchestrator/policy.md:21`, `:70` |

## Paso 3: tabla B (ruta inicial por tipo)

Hay una copia en `~/.claude/agents/clasificador.md:17-23`. Las dos se generan desde `orchestrator/routing.json` del repo, que guarda las filas y los umbrales (incluido el presupuesto de evidencia de `busqueda`): `scripts/render_routing.py` reescribe el texto entre `<!-- relevo:routing:begin -->` y `<!-- relevo:routing:end -->`, y con `--check` (en `make docs-check` y en CI) falla si alguna copia diverge (`~/.claude/orchestrator/policy.md:23`). Para cambiar un umbral, edita el JSON y vuelve a generar; no edites las copias a mano.

| Tipo | Condición | Agente | Modelo | Fuente |
|---|---|---|---|---|
| `revision` | siempre | `verificador` | opus | `~/.claude/orchestrator/policy.md:27` |
| `busqueda` | ≤2 archivos conocidos y cabe en 1 lote de ≤2 llamadas (~10k tokens) | router (en línea) | sesión | `~/.claude/orchestrator/policy.md:28` |
| `busqueda` | resto, o en línea ya van >3 búsquedas secuenciales | `Explore` | haiku | `~/.claude/orchestrator/policy.md:28` |
| `mecanica` (incluye ejecutar tests/build y acciones sensibles puras como deploy o push) | ≤1 archivo, ≤10 líneas y salida corta (tests/build: salida recortada solo si `trim-test-output` está activado) | router (en línea) | sesión | `~/.claude/orchestrator/policy.md:29` |
| `mecanica` | resto, y toda subtarea mecánica de una ola | `rapido` | haiku | `~/.claude/orchestrator/policy.md:29` |
| `arquitectura`, `bug_dificil` | sesión principal opus | router en línea (lectura amplia a `Explore`, tests y logs a `rapido`) → plan en `.claude/work/<tarea>/plan.md` → olas (§3). [ADR 0021](decisions/0021-diseno-en-linea.md) | sesión | `~/.claude/orchestrator/policy.md:30` |
| `arquitectura`, `bug_dificil` | sesión principal no opus | `arquitecto` → plan → `implementador` por tramo, por olas en paralelo (§3) | opus → sonnet | `~/.claude/orchestrator/policy.md:30` |
| `implementacion` (incluye escribir tests) | ≤2 archivos, complejidad ≤2, riesgo no alto | router (en línea) | sesión | `~/.claude/orchestrator/policy.md:31` |
| `implementacion` | complejidad ≥4 o >5 archivos | como `arquitectura` (en línea con sesión opus; si no, `arquitecto` → `implementador`) | sesión, u opus → sonnet | `~/.claude/orchestrator/policy.md:31` |
| `implementacion` | resto | `implementador` | sonnet | `~/.claude/orchestrator/policy.md:31` |

Lo sensible no es un tipo: el `clasificador` lo marca en `necesita_aprobacion` y la tabla A (fila 1) lo para (`~/.claude/agents/clasificador.md:16`).

## Paso 4: verificación (dos gates)

| Condición | Acción | Agente | Modelo | Fuente |
|---|---|---|---|---|
| Hay código terminado | Gate determinista: test/lint/build de `.claude/orchestrator.md` o del stack | router | sesión | `~/.claude/orchestrator/policy.md:47` |
| Gate determinista en rojo | Vuelve al mismo ejecutor; cuenta como ciclo; nunca `verificador` sobre rojo. Con workers en paralelo, el gate corre cuando termina toda la ola; su rojo es 1 ciclo y va en paralelo a cada dueño de archivos que fallan (sin dueño, a la subtarea que lo tocó) | mismo ejecutor | — | `~/.claude/orchestrator/policy.md:47` |
| Gate verde y riesgo final alto, diseño (`arquitecto` o en línea), replan o tarea `revision` | Nivel 2: revisión completa | `verificador` | opus | `~/.claude/orchestrator/policy.md:48` |
| Gate verde, riesgo final bajo (ningún 1-6), ≤200 líneas y ≤5 archivos de producción, sin docs que actúan como código ni ruta obligatoria | Nivel 0: sin `verificador`; el router lee el diff y lo consta en §7 | — | — | `~/.claude/orchestrator/policy.md:49`, `:70` |
| Gate verde, ≤200 líneas y ≤5 archivos de producción, con riesgo medio, docs que actúan como código o ruta obligatoria | Nivel 1: diff, criterios, llamadores directos. Experimento (ADR [0019](decisions/0019-coste-por-rol-y-contexto.md)): en modo `normal` se lanza con `model: "sonnet"`; si devuelve `Nivel: 2 (escalado)`, se descarta sin consumir ciclo y se relanza en opus nivel 2. `verificador_modelo: opus` en la config de proyecto lo desactiva | `verificador` | sonnet (experimento); opus si escala | `~/.claude/orchestrator/policy.md:50` |
| Gate verde, >200 líneas o >5 archivos de producción | Nivel 2 | `verificador` | opus | `~/.claude/orchestrator/policy.md:51` |
| Multitramo | Gate 1 por ola; `verificador` solo en tramos de riesgo alto (el último lo cubre la final); nivel 2 al final sobre el diff completo. Sin commit por tramo, `base_commit` es el de la tarea y el foco lo da `archivos`. Subtareas del router sin `arquitecto`: un solo §5.2 sobre el diff conjunto tras la última ola | `verificador` | opus | `~/.claude/orchestrator/policy.md:52` |
| 2º ciclo tras `RECHAZADO` con `Causa: implementación` o dudosa | `verificador` en `modo: recheck` con `recheck_findings`: revisa solo esos; un hallazgo nuevo es advertencia y no consume ciclo | `verificador` | opus | `~/.claude/orchestrator/policy.md:36` |
| 2º ciclo tras replan | Revisión completa | `verificador` | opus | `~/.claude/orchestrator/policy.md:36` |
| Antes de la consolidación final | Comprobación del router: re-ejecuta 1 comando reportado y abre 1 cita `archivo:línea` de `Explore`. Se omite el comando si el router ya lo ejecutó sobre el mismo estado. Comando distinto → gate determinista en rojo; cita distinta → `Explore` insuficiente | router | sesión | `~/.claude/orchestrator/policy.md:54` |
| La config de proyecto marca "verificador obligatorio en" esas rutas | Nivel 1 como mínimo si el diff toca esas rutas | `verificador` | opus | `~/.claude/orchestrator/project-template.md`, `~/.claude/orchestrator/policy.md:73` |

El `verificador` se lanza con contexto limpio aunque quien implementó fuera opus (`~/.claude/orchestrator/policy.md:48`). Recibe `base_commit`, `nivel` con `motivo` y el resultado del gate 1 (no repite la suite): solo es bloqueante un defecto causado por el cambio que no se reproduce en la base, y solo un bloqueante produce `RECHAZADO` (`~/.claude/orchestrator/policy.md:53`, `~/.claude/agents/verificador.md:13-15`). Ver [decisions/0009-riesgo-declarado-y-recheck.md](decisions/0009-riesgo-declarado-y-recheck.md). Ver [decisions/0004-verificacion-dos-gates.md](decisions/0004-verificacion-dos-gates.md).

## Escalado entre modelos

No hay escalado automático por fallo de modelo. El modelo cambia solo por estas reglas:

| De | A | Cuándo | Fuente |
|---|---|---|---|
| `rapido` (haiku) | `implementador` (sonnet) | `rapido` devuelve `ESCALAR` | `~/.claude/orchestrator/policy.md:17` |
| `implementador` (sonnet) | replan por la vía que diseñó: router en línea con sesión opus, `arquitecto` (opus) si no | `ESCALAR`, o `RECHAZADO` con `Causa: diseño` | `~/.claude/orchestrator/policy.md:19` |
| `Explore` (haiku) | router (sesión) | resultado insuficiente | `~/.claude/orchestrator/policy.md:17` |
| en línea (sesión) | worker según tabla B | el trabajo excede su fila (salvo un tramo en línea de A7, que se mide contra su plan) | `~/.claude/orchestrator/policy.md:17` |

Fable no está en la escalera; opus es el techo ([decisions/0002-modelo-por-rol.md](decisions/0002-modelo-por-rol.md)).

## Presupuesto

| Límite | Valor | Al agotarse | Fuente |
|---|---|---|---|
| Diseños por tarea (`arquitecto` o en línea, incluido replan; contador `arquitecto: N/1`) | 1 | AskUserQuestion; sin permiso, parar y reportar | `~/.claude/orchestrator/policy.md:19`, `:35` |
| Ciclos implementar→verificar | 2 (todo RECHAZADO cuenta; el replan no reinicia; el 2º tras `Causa: implementación` es recheck y un hallazgo nuevo no consume ciclo) | Parar y reportar; advertencias abiertas a la consolidación final | `~/.claude/orchestrator/policy.md:36` |
| Turnos por llamada a worker | `maxTurns` del agente | El worker se detiene y vuelve al router con una nota de límite de turnos, sin `ESTADO` (E2E, [audit-pending.md](audit-pending.md) #2) | `~/.claude/orchestrator/policy.md:37` |
| Logbook `.claude/work/<tarea>/estado.md` | Se crea si hay diseño (`arquitecto` o en línea), más de un tramo o subtarea o la tarea no se retoma solo con la petición y el diff; guarda `arquitecto: N/1`, `ciclos: N/2` y la ola, `depende de` y estado de cada tramo o subtarea | Tras compactar o reanudar, `orch-resume` lo imprime y sus contadores mandan sobre la memoria del chat; nunca bajan | `~/.claude/orchestrator/policy.md:38` |
| Descomposición y paralelismo | Antes de delegar, partir en subtareas con `depende de` y aplicar B a cada una (diseño solo si hay que decidirlo o una subtarea de >5 archivos o complejidad ≥4 no se puede partir sin diseño). Las pequeñas se agrupan; las de >~200 líneas o 5 archivos se parten. Olas de subtareas independientes y con archivos disjuntos (incluidos índices, registros, config, lockfiles, migraciones), hasta 4 workers lanzados en el mismo mensaje (las sobrantes, según se libera hueco); la ola siguiente sale cuando termina la actual y el gate 1 está verde | — | `~/.claude/orchestrator/policy.md:37` |

Una config de proyecto solo puede bajar estos valores (`~/.claude/orchestrator/policy.md:39`).

## Qué ocurre si ninguna regla aplica

La tabla B cubre los seis tipos de forma exhaustiva. Los casos sin regla explícita son:

| Caso | Comportamiento | Fuente |
|---|---|---|
| El worker devuelve un reporte sin ESTADO/VEREDICTO reconocible | No especificado; la telemetría lo registra como `SIN_ESTADO` | `~/.claude/hooks/orch-telemetry:61-65` |
| `arquitecto` no puede entregar plan | No especificado: su contrato no tiene `ESCALAR` | `~/.claude/agents/arquitecto.md:15` |
| Timeout, caída del worker o contexto excedido | No especificado | ver [failure-modes.md](failure-modes.md) |
