# Arquitectura del orquestador

Este archivo cubre qué es el orquestador, sus componentes, el recorrido de una tarea, sus invariantes y dónde vive el estado. Los términos se definen en [GLOSSARY.md](GLOSSARY.md). Las rutas son absolutas desde `~/.claude/`.

## Propósito

El orquestador reparte el trabajo de una sesión de Claude Code entre tres familias de modelos (haiku, sonnet, opus) según el tipo de tarea. Aporta tres cosas que un único agente no da:

- **Aislamiento de contexto.** Las lecturas ruidosas (búsquedas amplias, logs, salida de tests) ocurren en un worker y al router solo vuelve un reporte corto (`~/.claude/orchestrator/policy.md:7`, `:44`).
- **Revisión independiente, solo a petición.** Un `verificador` con contexto limpio revisa el alcance que nombra el usuario sin ver el razonamiento de quien lo hizo; nunca se lanza sola ([ADR 0022](decisions/0022-revision-solo-a-peticion.md), `~/.claude/orchestrator/policy.md:48-53`).
- **Paralelismo real**: la petición se parte en subtareas y las independientes, con archivos disjuntos, van en olas de hasta 4 workers (`~/.claude/orchestrator/policy.md:30`, `:37`).
- **Coste.** La búsqueda amplia y el trabajo mecánico van a haiku (`Explore`, `rapido`), mucho más barato que la sesión principal (`~/.claude/orchestrator/policy.md:7`).

Su naturaleza: **no es un programa.** Es texto en lenguaje natural que el modelo de la sesión principal interpreta (`~/.claude/CLAUDE.md` (línea `@orchestrator/policy.md`) importa `~/.claude/orchestrator/policy.md`). Claude Code solo impone por sí mismo los permisos y los hooks (ver [Invariantes](#invariantes)).

## Cuándo NO usarlo (delegar)

La política ordena trabajar en línea, sin worker, cuando delegar no aporta ninguno de los motivos anteriores (`~/.claude/orchestrator/policy.md:7`):

- Búsquedas de ≤2 archivos conocidos en 1 lote de ≤2 llamadas.
- Tareas mecánicas de 1 archivo, ≤10 líneas y salida corta.
- Implementaciones de ≤2 archivos, complejidad ≤2 y riesgo no alto.

Detalle en [routing.md](routing.md). Motivo registrado: "un worker arranca en frío y pierde contexto" (`~/.claude/orchestrator/policy.md:7`); ver [decisions/0003-delegar-por-motivo.md](decisions/0003-delegar-por-motivo.md).

## Componentes

| Componente | Archivo | Impuesto por Claude Code |
|---|---|---|
| Política global | `~/.claude/orchestrator/policy.md` | No (lo interpreta el modelo) |
| Import de la política | `~/.claude/CLAUDE.md` (línea `@orchestrator/policy.md`) | Sí (carga en cada sesión) |
| Workers (6) | `~/.claude/agents/{clasificador,Explore,rapido,implementador,arquitecto,verificador}.md` | Sí: modelo, effort, maxTurns, tools. No: el prompt |
| Permisos | `~/.claude/settings.json` `permissions.ask`/`deny` | Sí |
| Hook `block-force-push` | `~/.claude/hooks/block-force-push` (PreToolUse Bash) | Sí: bloquea (exit 2) |
| Hook `guard-secrets` | `~/.claude/hooks/guard-secrets` (PreToolUse Bash, Grep, Read) | Sí: pide confirmación (`ask`) |
| Hook `guard-workers` | `~/.claude/hooks/guard-workers` (PreToolUse Write, Edit, MultiEdit, NotebookEdit, Bash; solo con `agent_type` `verificador`, `Explore` o `clasificador`) | Sí: bloquea (exit 2) escrituras fuera de un temporal ([ADR 0013](decisions/0013-hooks-cerrados-y-workers-de-solo-lectura.md)) |
| Hook `orch-telemetry` | `~/.claude/hooks/orch-telemetry` (SubagentStop, async) | Sí: escribe el log cuando el worker termina con un reporte (no en `maxTurns` ni en error de API; en `claude -p` depende de la versión de Claude Code; ver [failure-modes.md](failure-modes.md)) |
| Hook `orch-resume` | `~/.claude/hooks/orch-resume` (SessionStart `compact` y `resume`, timeout 5 s) | Sí: imprime el logbook activo y la salida llega al contexto del router (E2E `tests/e2e/`, Claude Code 2.1.312) |
| Hook `trim-test-output` | `~/.claude/hooks/trim-test-output` (PreToolUse Bash, timeout 5 s), **opcional**: no se registra por defecto | Parcial: cambia el comando (`updatedInput`) y nunca decide permisos; con él activo, el comando reescrito pide aprobación (E2E; ver [ADR 0020](decisions/0020-recorte-de-salida-de-tests.md)) |
| Logbook de tarea | `<raíz git>/.claude/work/<tarea>/estado.md` (`~/.claude/orchestrator/policy.md:38`) | No (lo escribe y lee el router) |
| Fuente de la tabla B | `orchestrator/routing.json` del repo → `scripts/render_routing.py` reescribe las dos copias; ambos se instalan en `~/.claude/orchestrator/` para `routing:sync` | No en ejecución; CI (`make docs-check`) y `/orch-doctor` |
| Log de telemetría | `~/.claude/orchestrator/log.jsonl` | — |
| Resumen de telemetría | `~/.claude/orchestrator/stats.py`, comando `/orch-stats` (`~/.claude/commands/orch-stats.md`) | — |
| Diagnóstico | `~/.claude/orchestrator/doctor.py`, comando `/orch-doctor` (`~/.claude/commands/orch-doctor.md`): diez comprobaciones de solo lectura con id, `pass`/`warn`/`fail` y remedio que nunca se aplica solo | No (a demanda) |
| Activación por proyecto | comando `/orchestrator-init` (`~/.claude/commands/orchestrator-init.md`), plantilla `~/.claude/orchestrator/project-template.md` | — |
| Config de proyecto | `<repo>/.claude/orchestrator.md` | No |
| Límite de anidamiento | `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1` (`~/.claude/settings.json:3`) | Sí |
| Modelo por defecto de subagentes sin `model:` | `CLAUDE_CODE_SUBAGENT_MODEL=sonnet` (`~/.claude/settings.json:4`) | Sí |

```mermaid
flowchart TD
    U[Usuario] --> R[Router: sesión principal]
    R -->|"sesión no opus"| C[clasificador · haiku]
    C -->|JSON tipo/riesgo/ruta| R
    R -->|"tabla B"| L{¿en línea?}
    L -->|sí| R
    L -->|búsqueda amplia| E[Explore · haiku]
    L -->|mecánica| RA[rapido · haiku]
    L -->|implementación| I[implementador · sonnet]
    L -->|"arquitectura / bug difícil, sesión no opus"| A[arquitecto · opus]
    A -->|plan en .claude/work/| I
    E & RA & I -->|reporte ESTADO| R
    R -->|código terminado| G1[gate determinista: test/lint/build]
    G1 -->|rojo| R
    G1 -->|verde| R
    R -->|usuario pide revisión independiente| V[verificador · opus]
    V -->|VEREDICTO + Causa| R
    R -->|consolidación final| U
    H1[[block-force-push]] -.bloquea.-> R & RA & I & A & V
    H2[[guard-secrets]] -.pide OK.-> R & E & RA & I & A & V
    H4[[guard-workers]] -.solo lectura.-> E & V & C
    H5[[trim-test-output opcional]] -.recorta salida de tests.-> R & RA & I & A & V
    H3[[orch-telemetry]] -.al terminar cada worker.-> LOG[(log.jsonl)]
```

## Recorrido de una tarea típica

Tarea ilustrativa: "añade validación de email al endpoint de registro" en un proyecto con config de proyecto. Estimación: 3 archivos, complejidad 3, riesgo medio.

| Paso | Quién | Modelo | Contexto que recibe | Qué devuelve | Fuente |
|---|---|---|---|---|---|
| 1 | Router | modelo de la sesión | Chat completo, `~/.claude/CLAUDE.md`, la política, CLAUDE.md del proyecto y `.claude/orchestrator.md` | — | `~/.claude/CLAUDE.md` (línea `@orchestrator/policy.md`) |
| 2 | Router clasifica en línea (sesión opus) o lanza `clasificador` | opus en línea / haiku | `clasificador`: solo la petición y hasta 3 archivos; sin CLAUDE.md (`omitClaudeMd: true`) | JSON con `tipo`, `riesgo`, `complejidad`, `ruta` | `~/.claude/orchestrator/policy.md:10-11`, `~/.claude/agents/clasificador.md:8-15` |
| 3 | Router aplica tabla B: `implementacion`, 3 archivos → `implementador` | — | — | — | `~/.claude/orchestrator/policy.md:31` |
| 4 | `implementador` | sonnet, effort medium | Brief (sin historial de chat), CLAUDE.md de usuario y proyecto | `ESTADO: OK`, archivos, verificación, pendientes, `Riesgo:` | `~/.claude/orchestrator/policy.md:42`, `~/.claude/agents/implementador.md` |
| 5 | Router: gate determinista con el comando de test/lint/build del proyecto | — | — | Verde o rojo | `~/.claude/orchestrator/policy.md:47` |
| 6 | Sin revisión: el usuario no la pidió. Si pide una revisión independiente de un alcance, `verificador` (opus, effort medium) recibe la petición original literal, el `alcance`, criterios, archivos, `base_commit`, `modo`, `nivel: 2` con `motivo: revision` y el resultado del gate 1; nunca el razonamiento del implementador | — | — | `VEREDICTO`, `Causa`, hallazgos, `Comandos`, `Nivel`, solo si se pidió | `~/.claude/orchestrator/policy.md:48-53` |
| 7 | Router: consolidación final | — | — | ≤4 líneas: gates, revisión hecha o «no pedida», archivos, pendientes, ruta usada | `~/.claude/orchestrator/policy.md:21`, `:70` |
| 8 | Hook `orch-telemetry` en cada fin de worker | — | Transcript del worker | Una línea en `log.jsonl` | `~/.claude/hooks/orch-telemetry:82-102` |

Si una revisión pedida devuelve `RECHAZADO`, los hallazgos van al usuario y solo se arreglan si lo pide; ver [routing.md](routing.md#paso-2-tabla-a-respuestas-de-worker-y-acciones-sensibles). Ejemplos completos en [examples/](examples/implementacion-con-rechazo.md).

## Invariantes

La columna "Impuesto por" distingue lo que Claude Code garantiza de lo que depende de que el modelo obedezca la política.

| Invariante | Impuesto por | Fuente |
|---|---|---|
| Ningún worker lanza subagentes. | Claude Code: `disallowedTools: Agent` o lista `tools` sin `Agent`, y `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1` (el E2E comprueba que con profundidad 1 un subagente sin restricciones no recibe la herramienta `Agent`); `/orch-doctor` (`env`) avisa si la profundidad no es 1 | `~/.claude/agents/*.md:7`, `~/.claude/settings.json:3` |
| Cada worker usa siempre su modelo, effort y maxTurns del frontmatter. | Claude Code (el `model:` del frontmatter tiene prioridad sobre `CLAUDE_CODE_SUBAGENT_MODEL`) | `~/.claude/agents/*.md:4-6` |
| Ningún worker supera effort `medium`. | CI: `EffortCapTests` sobre los archivos del repo; una instalación o un agente de proyecto pueden divergir | `~/.claude/agents/*.md:5`, `~/.claude/orchestrator/policy.md:37` |
| `clasificador` y `Explore` nunca ven CLAUDE.md. | Claude Code (`omitClaudeMd: true`) | `~/.claude/agents/clasificador.md:8`, `~/.claude/agents/Explore.md:8` |
| `clasificador` nunca ejecuta comandos ni edita. | Claude Code (`tools: Read, Grep, Glob`) | `~/.claude/agents/clasificador.md:7` |
| Nunca se ejecuta un force push ni un borrado remoto de rama vía Bash. | Claude Code: `permissions.deny` + hook `block-force-push` (exit 2; también ante alias de git, `GIT_CONFIG_*` o un shell que lee de un pipe; falla cerrado) | `~/.claude/settings.json:7-10`, `~/.claude/hooks/block-force-push` |
| Siempre se pide confirmación humana antes de una referencia explícita a `.env`, claves o credenciales en Bash, Grep o Read. | Claude Code: hook `guard-secrets` + `Read(**/.env*)`/`Edit(**/.env*)` en `ask` | `~/.claude/hooks/guard-secrets`, `~/.claude/settings.json:51`, `:55` |
| Se registra una línea de telemetría cuando un worker con nombre y transcript termina con un reporte. No hay línea si se detiene por `maxTurns` o por un error de API (no se dispara `SubagentStop`), y en `claude -p` depende de la versión: con 2.1.312 salía antes de que corriera el hook `async` (E2E), con 2.1.322 sí deja línea (auditoría del 2026-11-11). | Claude Code: hook `SubagentStop` | `~/.claude/settings.json:81-91`, `~/.claude/hooks/orch-telemetry:86-87` |
| `Explore`, `verificador` nunca editan archivos. | Claude Code: hook `guard-workers` (exit 2) para las herramientas de escritura y las escrituras por Bash que reconoce, salvo en un temporal fuera del proyecto. No cubre intérpretes, scripts ni lo que escriban los tests ([ADR 0013](decisions/0013-hooks-cerrados-y-workers-de-solo-lectura.md)) | `~/.claude/hooks/guard-workers`, `~/.claude/agents/Explore.md:10`, `~/.claude/agents/verificador.md:12` |
| La revisión (específica o independiente) solo se hace cuando la ordena el usuario, sobre el alcance que nombra. | Solo política ([ADR 0022](decisions/0022-revision-solo-a-peticion.md)) | `~/.claude/orchestrator/policy.md:48-51` |
| Nunca se lanza `verificador` sobre un gate determinista en rojo. | Solo política | `~/.claude/orchestrator/policy.md:47` |
| El `verificador` nunca recibe el razonamiento del implementador. | Solo política | `~/.claude/orchestrator/policy.md:53` |
| Nunca más de 1 diseño (en línea o `arquitecto`) ni más de 2 ciclos por tarea sin aprobación. | Solo política; el contador vive en el logbook `estado.md` y `orch-resume` lo reinyecta tras compactar o reanudar | `~/.claude/orchestrator/policy.md:35-36`, `:38` |
| Las acciones sensibles siempre pasan por AskUserQuestion. | Solo política, salvo lo cubierto por permisos y hooks | `~/.claude/orchestrator/policy.md:15`, `:57-58` |
| Una config de proyecto nunca relaja la política. | Solo política | `~/.claude/orchestrator/policy.md:73` |

## Estado y memoria entre pasos

| Estado | Dónde vive | Quién lo lee |
|---|---|---|
| Contadores de presupuesto (diseños, en el contador `arquitecto: N/1`, y ciclos), tramos o subtareas con ola y `depende de`, último veredicto y siguiente paso | Contexto del router y, si la tarea tiene diseño, tiene más de un tramo o subtarea o no se puede retomar solo con la petición y el diff, el logbook `<raíz git>/.claude/work/<tarea>/estado.md` (`~/.claude/orchestrator/policy.md:38`). Tras compactar o reanudar, el hook `orch-resume` imprime el logbook activo y sus contadores mandan | Router; `orch-resume` en `SessionStart` |
| Plan y reportes largos | `<raíz git>/.claude/work/` | Router y workers por ruta |
| Telemetría | `~/.claude/orchestrator/log.jsonl` | Solo `stats.py` / `/orch-stats`; el router no la consulta al enrutar |
| Memoria persistente de workers | No existe (ningún worker declara `memory:`) | — |

Sin repo git, los workers no escriben archivo y el detalle va resumido en su salida (`~/.claude/orchestrator/policy.md:44`).
