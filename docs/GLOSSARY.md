# Glosario

Este archivo define cada término de la documentación del orquestador. Cada término tiene un único significado y se usa siempre igual. Las rutas son absolutas desde `~/.claude/`.

| Término | Definición | Dónde aparece en el código |
|---|---|---|
| orquestador | Sistema formado por la política, seis workers, cinco hooks, permisos y tres comandos que reparte el trabajo de una sesión de Claude Code entre modelos. No es un programa: la política la interpreta el modelo de la sesión. | `~/.claude/orchestrator/policy.md`, `~/.claude/CLAUDE.md` (línea `@orchestrator/policy.md`) |
| política | Texto en lenguaje natural con las reglas del orquestador. Se carga en cada sesión vía `@orchestrator/policy.md`. | `~/.claude/orchestrator/policy.md` |
| router | La sesión principal de Claude Code cuando aplica la política: clasifica, elige ruta, lanza workers y consolida. | `~/.claude/orchestrator/policy.md:4` |
| worker | Subagente de Claude Code definido por el orquestador en `~/.claude/agents/`: `clasificador`, `Explore`, `rapido`, `implementador`, `arquitecto`, `verificador`. | `~/.claude/agents/*.md` |
| subagente | Mecanismo de Claude Code: instancia aislada con contexto propio lanzada con la herramienta `Agent`. Todo worker es un subagente; no todo subagente es un worker. | `~/.claude/settings.json:3` |
| en línea | Ejecución por el router mismo, sin lanzar worker. | `~/.claude/orchestrator/policy.md:7`, `:25-31` |
| aislamiento de contexto | Motivo para delegar: la lectura es ruidosa (búsqueda amplia, logs, salida de tests) y conviene que no llene el contexto del router. | `~/.claude/orchestrator/policy.md:7` |
| brief | Mensaje autocontenido que el router envía a un worker: objetivo, superficie permitida, criterios de aceptación, comando de verificación, límites y ruta del plan si existe; para `verificador`, además `base_commit`, `modo`, `nivel` con `motivo`, resultado del gate 1 y, en recheck, `recheck_findings`. | `~/.claude/orchestrator/policy.md:42`, `:53` |
| superficie permitida | Sección `## Superficie permitida` del brief: rutas o globs estrechos relativos a la raíz git, nunca `.` ni rutas absolutas. Si el router no puede derivarla, pregunta con candidatos. | `~/.claude/orchestrator/policy.md:42` |
| tipo | Categoría de la tarea: `busqueda`, `mecanica`, `implementacion`, `arquitectura`, `bug_dificil`, `revision`. | `~/.claude/agents/clasificador.md:12`, `:16` |
| riesgo | `bajo`, `medio` o `alto`. Alto si toca un elemento 1-5 de la lista de alto riesgo o rutas sensibles del proyecto; el elemento 6 lo deja en medio como mínimo. | `~/.claude/agents/clasificador.md:13`, `:25-33` |
| lista de alto riesgo | Seis elementos numerados (§6bis): 1 datos o efectos irreversibles, 2 seguridad, 3 contratos consumidos por otros, 4 concurrencia, 5 entrega/entorno/dependencias, 6 ningún test detectaría una regresión. Copia con los mismos números en `clasificador`. | `~/.claude/orchestrator/policy.md:60-67`, `~/.claude/agents/clasificador.md:25-31` |
| línea de riesgo | Línea obligatoria `Riesgo: <N>[,<N>] (<motivo>) \| ninguno` al final del reporte de `implementador`, `rapido` y del trabajo en línea con cambios. Entra en el riesgo final. | `~/.claude/orchestrator/policy.md:67`, `~/.claude/agents/implementador.md:20`, `~/.claude/agents/rapido.md:16` |
| riesgo final | Máximo entre el riesgo del `clasificador`, el juicio del router, los disparadores de acción sensible, los elementos de la lista de alto riesgo y la línea de riesgo del worker. Es el que usa la tabla B. | `~/.claude/orchestrator/policy.md:11` |
| complejidad | Entero de 1 a 5 estimado al clasificar. | `~/.claude/agents/clasificador.md:13` |
| ruta | Destino de una tarea: `en_linea`, `Explore`, `rapido`, `implementador`, `arquitecto` o `verificador`. | `~/.claude/agents/clasificador.md:14` |
| tabla A | Reglas del router para acciones sensibles y respuestas de worker. Tiene prioridad sobre la tabla B. | `~/.claude/orchestrator/policy.md:14-21` |
| tabla B | Ruta inicial por tipo. Se genera desde `orchestrator/routing.json` del repo; hay una copia en `clasificador`. | `~/.claude/orchestrator/policy.md:24-32`, `~/.claude/agents/clasificador.md:18-24` |
| fuente única de la tabla B | `orchestrator/routing.json` del repo: filas y umbrales de la tabla B. `scripts/render_routing.py` reescribe el texto entre `<!-- relevo:routing:begin -->` y `<!-- relevo:routing:end -->` en la política y en `clasificador`; con `--check` (en `make docs-check`) falla si no coinciden. | `orchestrator/routing.json`, `scripts/render_routing.py` |
| plan | Archivo `.claude/work/plan-<tarea>.md` escrito por `arquitecto` con diagnóstico o diseño dividido en tramos. | `~/.claude/agents/arquitecto.md:13` |
| tramo | Parte de un plan que se encarga a un `implementador`, con archivos, criterios, verificación y `depende de` propios. | `~/.claude/agents/arquitecto.md:11` |
| subtarea | Parte de una petición que el router delega a un worker propio, con objetivo, superficie, criterios y `depende de`. Un tramo es la subtarea de un plan de `arquitecto`. | `~/.claude/orchestrator/policy.md:37` |
| ola | Grupo de subtareas sin dependencias pendientes y con archivos disjuntos que se lanzan a la vez (máx 4 workers); se cierra cuando terminan todos y el gate 1 da verde, y entonces sale la siguiente. | `~/.claude/orchestrator/policy.md:37`, `:47` |
| formato máquina | Formato por defecto de todo lo escrito (§10): para otro modelo, una instrucción por línea, sin prosa. README, chat, §7, textos para terceros y lo que el usuario pide legible quedan en formato humano; un proyecto se excluye con `formato de salida: humano`. | `~/.claude/orchestrator/policy.md` §10 |
| replan | Nueva llamada a `arquitecto` con los hallazgos tras ESCALAR de `implementador` o RECHAZADO con `Causa: diseño`. | `~/.claude/orchestrator/policy.md:19` |
| ciclo | Una iteración implementar→verificar. Cuenta todo RECHAZADO y todo gate determinista en rojo. | `~/.claude/orchestrator/policy.md:36`, `:47` |
| recheck | Modo del `verificador` en el 2º ciclo tras RECHAZADO con `Causa: implementación` o dudosa: revisa solo los hallazgos previos (`recheck_findings`); un hallazgo nuevo es advertencia y no consume ciclo. | `~/.claude/orchestrator/policy.md:36`, `~/.claude/agents/verificador.md:15` |
| bloqueante | Hallazgo del `verificador` causado por el cambio y no reproducible en `base_commit`. Solo un bloqueante produce RECHAZADO; el resto es advertencia. | `~/.claude/agents/verificador.md:13` |
| logbook | Archivo `<raíz git>/.claude/work/<tarea>/estado.md` con el estado de una tarea: petición literal, ruta, `arquitecto: N/1`, `ciclos: N/2`, tramos o subtareas con ola, `depende de` y estado, último veredicto y siguiente paso. Se crea si la tarea usa `arquitecto`, tiene más de un tramo o subtarea o no se puede retomar solo con la petición y el diff; se cierra con `estado: cerrada` como última línea. Tras compactar o reanudar, sus contadores mandan. | `~/.claude/orchestrator/policy.md:38` |
| relevo de sesión | Archivo `HANDOFF.md` (en `.claude/work/` si hay repo git; si no, en la raíz del proyecto) que el router sobrescribe en sesiones largas, tras compactar o antes de cerrar con trabajo a medias: hecho, pendiente, archivos clave, decisiones, preguntas abiertas y estado del presupuesto. Una sesión nueva lo lee antes de actuar. Los workers lo ignoran. | `~/.claude/orchestrator/policy.md:76-77` |
| `orch-resume` | Hook de `SessionStart` (matchers `compact` y `resume`, timeout 5 s) que imprime el logbook abierto más reciente de la raíz git. Solo lectura; nunca bloquea; no reinyecta nada si `.claude/work/` no está en `.gitignore`, ni un `estado.md` versionado en git ni symlinks. | `~/.claude/hooks/orch-resume` |
| `guard-workers` | Hook de `PreToolUse` que mantiene en solo lectura a `verificador`, `Explore` y `clasificador` (por `agent_type`): les bloquea las herramientas de escritura y las escrituras por Bash que reconoce, salvo en un directorio temporal fuera del proyecto. Falla cerrado. | `~/.claude/hooks/guard-workers` |
| falla cerrado | Ante una entrada ilegible o un error interno, el hook bloquea (o, en `guard-secrets`, pide confirmación) en vez de dejar pasar la llamada. Aplica a los hooks de `PreToolUse` desde el ADR 0013. | `~/.claude/hooks/block-force-push`, `guard-secrets`, `guard-workers` |
| presupuesto | Límites por tarea: 1 llamada a `arquitecto`, 2 ciclos, `maxTurns` por llamada. | `~/.claude/orchestrator/policy.md:34-39` |
| gate determinista | Primer paso de verificación: test/lint/build del proyecto. | `~/.claude/orchestrator/policy.md:47` |
| verificación independiente | Segundo paso de verificación: `verificador` con contexto limpio, con el nivel que dicte el diff. | `~/.claude/orchestrator/policy.md:48-53` |
| nivel de verificación | 0 sin `verificador` (el router lee el diff), 1 revisión de foco, 2 revisión completa. Se decide con el diff real tras el gate 1 en verde. | `~/.claude/orchestrator/policy.md:48-51` |
| líneas de producción | Líneas del diff que cuentan para el nivel: excluyen tests y docs descriptivas; las docs que actúan como código (prompts, políticas, SKILL.md, planes aprobados) sí cuentan. | `~/.claude/orchestrator/policy.md:48`, `:50` |
| motivo | Slug de la condición que fijó el nivel (`tamano`, `riesgo-3`, `obligatorio`, `revision`…); en telemetría solo se guarda ese slug. | `~/.claude/orchestrator/policy.md:53` |
| comprobación del router | Antes de la consolidación final, el router re-ejecuta 1 comando reportado por un worker y abre 1 cita `archivo:línea` de `Explore`. | `~/.claude/orchestrator/policy.md:54` |
| acción sensible | Acción que exige aprobación humana: push/force/reset --hard/branch -D, deploy, migraciones/SQL destructivo, borrado recursivo, secretos, dependencias, IAM/infra/DNS, mensajes externos, pagos. | `~/.claude/orchestrator/policy.md:57` |
| refuerzo duro | Mecanismo que Claude Code aplica sin depender del modelo: `permissions.ask`/`deny` y hooks. | `~/.claude/orchestrator/policy.md:58`, `~/.claude/settings.json:7-90` |
| contrato de salida | Formato del reporte final de cada worker: ESTADO, VEREDICTO o JSON. | `~/.claude/orchestrator/policy.md:44` |
| ESTADO | Primera línea del reporte de `rapido`, `implementador` y `arquitecto`: `OK`, `ESCALAR`, `AMPLIAR` o `PENDIENTE_APROBACION`. | `~/.claude/agents/implementador.md:16` |
| OK | Valor de ESTADO: el worker terminó lo encargado. | `~/.claude/agents/implementador.md:16` |
| ESCALAR | Valor de ESTADO: la tarea excede al worker (necesita diseño). | `~/.claude/agents/implementador.md:13` |
| AMPLIAR | Valor de ESTADO: el worker necesita archivos fuera del brief. | `~/.claude/agents/implementador.md:10` |
| PENDIENTE_APROBACION | Valor de ESTADO: el worker detectó una acción sensible y no la ejecutó. | `~/.claude/orchestrator/policy.md:43` |
| VEREDICTO | Primera línea del reporte de `verificador`: `APROBADO` o `RECHAZADO`. | `~/.claude/agents/verificador.md:18` |
| Causa | Segunda línea del reporte de `verificador`: `diseño`, `implementación` o `—`. | `~/.claude/agents/verificador.md:19` |
| consolidación final | Respuesta del router al usuario al cerrar la tarea, máx. 4 líneas. | `~/.claude/orchestrator/policy.md:70` |
| config de proyecto | Archivo `.claude/orchestrator.md` de un repo. Solo puede endurecer la política. | `~/.claude/orchestrator/policy.md:73`, `~/.claude/orchestrator/project-template.md` |
| `.claude/work/` | Carpeta en la raíz git del proyecto donde los workers escriben planes y reportes largos. | `~/.claude/orchestrator/policy.md:44` |
| copia de seguridad del instalador | Directorio `<prefix>/.relevo-backups/<marca-de-tiempo>/` con lo que el instalador o el desinstalador iban a cambiar. Si su contenido coincide (checksum) con una copia anterior, se reutiliza esa; se conservan las 5 usadas más recientemente, más las fijadas (`.pinned`) y las que guardan un original de `--force`. | `scripts/relevo_install.py` (`make_backup`, `prune_backups`) |
| telemetría | Registro de métricas por worker en `~/.claude/orchestrator/log.jsonl`, escrito por el hook `orch-telemetry`. | `~/.claude/hooks/orch-telemetry` |
| doctor | Diagnóstico de solo lectura de la instalación: `~/.claude/orchestrator/doctor.py`, lanzado con `/orch-doctor`. Nueve comprobaciones; sale con 1 si alguna falla. Nunca aplica un remedio. | `~/.claude/orchestrator/doctor.py:598-608`, `~/.claude/commands/orch-doctor.md` |
| comprobación del doctor | Una prueba con id estable (`hooks:registered`, `manifest:drift`, `routing:sync`…), un estado `pass`, `warn` o `fail` y, si no pasa, un remedio que propone al humano. | `~/.claude/orchestrator/doctor.py:598-608` |
| E2E con modelo falso | Tests del repo que ejecutan Claude Code real contra un servidor local que imita la API de Messages (`ANTHROPIC_BASE_URL`), con respuestas guionizadas, para observar hooks y telemetría sin API key. Opcionales: `make e2e`. | `tests/e2e/` (repo) |
| `SIN_ESTADO` | Valor de `status` en telemetría cuando el reporte no contiene ESTADO, VEREDICTO ni JSON. | `~/.claude/hooks/orch-telemetry:61-65` |
| effort | Nivel de razonamiento del modelo por worker: `low`, `medium`, `high`, `xhigh`, `max`. Tope en relevo: `medium` (ADR 0012). | `~/.claude/agents/*.md:5` |
| `maxTurns` | Tope de turnos de un worker por llamada. | `~/.claude/agents/*.md:6` |
