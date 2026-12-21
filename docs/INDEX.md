# Documentación del orquestador de agentes

Punto de entrada. Explica qué es el orquestador, qué contiene cada archivo de esta carpeta y en qué orden leerlos. Las rutas de código son absolutas desde `~/.claude/`.

## Qué es

El orquestador es una política en lenguaje natural (`~/.claude/orchestrator/policy.md`) que la sesión principal de Claude Code carga en cada sesión y aplica como router. Reparte cada tarea entre trabajo en línea y seis workers (haiku, sonnet, opus) según su tipo. Permisos y hooks de Claude Code imponen lo crítico para la seguridad; el resto depende de que el modelo obedezca la política.

## Archivos

| Archivo | Contiene | Léelo cuando |
|---|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Propósito, cuándo no delegar, componentes, diagrama, recorrido de una tarea, invariantes (impuestos o solo de política), estado | Necesites el modelo mental completo |
| [GLOSSARY.md](GLOSSARY.md) | Definición de cada término con su ubicación en el código | Un término no esté claro |
| [routing.md](routing.md) | Tablas de decisión: clasificación, tabla A, tabla B, verificación, escalado, presupuesto, casos sin regla | Quieras saber quién ejecuta algo y con qué modelo |
| [agents/clasificador.md](agents/clasificador.md) | Ficha de `clasificador` (haiku) | — |
| [agents/Explore.md](agents/Explore.md) | Ficha de `Explore` (haiku) | — |
| [agents/rapido.md](agents/rapido.md) | Ficha de `rapido` (haiku) | — |
| [agents/implementador.md](agents/implementador.md) | Ficha de `implementador` (sonnet) | — |
| [agents/arquitecto.md](agents/arquitecto.md) | Ficha de `arquitecto` (opus) | — |
| [agents/verificador.md](agents/verificador.md) | Ficha de `verificador` (opus) | — |
| [contracts/brief.schema.json](contracts/brief.schema.json) | Brief router → worker | Escribas o valides un brief |
| [contracts/clasificador-output.schema.json](contracts/clasificador-output.schema.json) | JSON de `clasificador` | — |
| [contracts/explore-output.schema.json](contracts/explore-output.schema.json) | Reporte de `Explore` | — |
| [contracts/rapido-output.schema.json](contracts/rapido-output.schema.json) | Reporte de `rapido` | — |
| [contracts/implementador-output.schema.json](contracts/implementador-output.schema.json) | Reporte de `implementador` | — |
| [contracts/arquitecto-output.schema.json](contracts/arquitecto-output.schema.json) | Reporte de `arquitecto` | — |
| [contracts/verificador-output.schema.json](contracts/verificador-output.schema.json) | Reporte de `verificador` | — |
| [contracts/telemetry-record.schema.json](contracts/telemetry-record.schema.json) | Línea de `log.jsonl` | Analices la telemetría |
| [failure-modes.md](failure-modes.md) | Fallos, detección, respuesta del sistema y del humano | Algo salga mal |
| [examples/implementacion-con-rechazo.md](examples/implementacion-con-rechazo.md) | Recorrido con `implementador`, gates y un `RECHAZADO` | Quieras ver el flujo completo |
| [examples/busqueda-amplia.md](examples/busqueda-amplia.md) | Recorrido con `Explore` y trabajo en línea | — |
| [examples/accion-sensible.md](examples/accion-sensible.md) | Recorrido con aprobación humana, permisos y hooks | — |
| [decisions/0001-politica-con-refuerzo-duro.md](decisions/0001-politica-con-refuerzo-duro.md) | Por qué texto + hooks y no código | Quieras cambiar el diseño |
| [decisions/0002-modelo-por-rol.md](decisions/0002-modelo-por-rol.md) | Modelo, effort y maxTurns por worker | — |
| [decisions/0003-delegar-por-motivo.md](decisions/0003-delegar-por-motivo.md) | Delegar solo con motivo; umbrales en línea | — |
| [decisions/0004-verificacion-dos-gates.md](decisions/0004-verificacion-dos-gates.md) | Gate determinista + `verificador` opus | — |
| [decisions/0005-contrato-de-salida-corto.md](decisions/0005-contrato-de-salida-corto.md) | Reportes cortos y `.claude/work/` | — |
| [decisions/0006-telemetria-por-hook.md](decisions/0006-telemetria-por-hook.md) | Hook `orch-telemetry` y `/orch-stats` | — |
| [decisions/0007-presupuesto.md](decisions/0007-presupuesto.md) | 1 `arquitecto` y 2 ciclos por tarea | — |
| [decisions/0008-guard-secrets-ask.md](decisions/0008-guard-secrets-ask.md) | Hook `guard-secrets` con `ask` | — |
| [decisions/0009-riesgo-declarado-y-recheck.md](decisions/0009-riesgo-declarado-y-recheck.md) | Lista de alto riesgo, línea `Riesgo:`, recheck y severidad con base | — |
| [decisions/0010-fuente-unica-logbook-y-backups.md](decisions/0010-fuente-unica-logbook-y-backups.md) | Tabla B generada desde `routing.json`, logbook `estado.md` con el hook `orch-resume`, y backups del instalador con retención | — |
| [decisions/0011-doctor-y-e2e.md](decisions/0011-doctor-y-e2e.md) | `/orch-doctor` (diagnóstico de solo lectura) y E2E con modelo falso; hallazgos sobre `SubagentStop` y `maxTurns` | Algo de la instalación no funcione, o actualices Claude Code |
| [decisions/0012-verificacion-por-niveles.md](decisions/0012-verificacion-por-niveles.md) | Tres niveles de `verificador`, tope de effort `medium` y datos que lo justifican | Quieras revisar cuándo se verifica |
| [decisions/0013-hooks-cerrados-y-workers-de-solo-lectura.md](decisions/0013-hooks-cerrados-y-workers-de-solo-lectura.md) | Hooks que fallan cerrado, más casos de `block-force-push` y `guard-secrets`, y `guard-workers` para los workers de solo lectura | Un hook bloquee algo legítimo |
| [decisions/0014-verificador-solo-en-lo-principal.md](decisions/0014-verificador-solo-en-lo-principal.md) | El `verificador` solo para riesgo medio o alto, docs que actúan como código, rutas obligatorias y cambios grandes | Notes revisiones de más o de menos |
| [decisions/0015-descomponer-y-paralelizar-por-olas.md](decisions/0015-descomponer-y-paralelizar-por-olas.md) | Partir la petición en subtareas con dependencias y lanzar las independientes en olas paralelas | Veas trabajo en serie que podía ir a la vez |
| [decisions/0016-haiku-para-busqueda-y-mecanica.md](decisions/0016-haiku-para-busqueda-y-mecanica.md) | Coste como motivo para delegar: búsqueda amplia y trabajo mecánico a haiku (`Explore`, `rapido`) | Veas que haiku no trabaja |
| [decisions/0017-salida-para-modelos.md](decisions/0017-salida-para-modelos.md) | Todo lo escrito es para otro modelo salvo README, chat y lo que el usuario pida legible; `formato de salida: humano` por proyecto | Un worker escriba prosa que nadie lee, o necesites docs legibles |
| [decisions/0018-calidad-del-implementador.md](decisions/0018-calidad-del-implementador.md) | Reglas de calidad del `implementador` y aviso de complejidad evitable del `verificador`, con la auditoría de diffs que las justifica | Quieras revisar qué se exige al código que escribe un worker |
| [decisions/0019-coste-por-rol-y-contexto.md](decisions/0019-coste-por-rol-y-contexto.md) | Experimento del `verificador` nivel 1 en sonnet (terminado por el ADR 0022) con criterio de reversión, `arquitecto` `maxTurns` 35, compact instructions, cierre de tarea y coste en `/orch-stats` (sus umbrales de la tabla B los sustituye el ADR 0016) | Quieras revisar o revertir una medida de coste |
| [decisions/0020-recorte-de-salida-de-tests.md](decisions/0020-recorte-de-salida-de-tests.md) | Hook `trim-test-output`: por qué un wrapper y no `\| tail`, regex, exclusiones y `[VERIFICAR]` de permisos | Una salida de tests llegue recortada o completa sin esperarlo |
| [decisions/0021-diseno-en-linea.md](decisions/0021-diseno-en-linea.md) | Con sesión principal opus el diseño se hace en línea y solo las olas de varios tramos van a `implementador`; experimento con reversión | Quieras saber por qué no se lanzó `arquitecto`, o revertirlo |
| [decisions/0022-revision-solo-a-peticion.md](decisions/0022-revision-solo-a-peticion.md) | Revisión solo cuando la ordena el usuario, sobre el alcance que nombra: específica en línea o independiente con `verificador`; fin de los niveles automáticos y del experimento sonnet | Quieras saber por qué no se revisó algo, o pedir una revisión |
| [decisions/0023-instalador-reescribe-el-bloque.md](decisions/0023-instalador-reescribe-el-bloque.md) | Reinstalar reescribe el bloque de relevo en `CLAUDE.md`; `/orchestrator-init` limpia y `/orch-doctor` avisa de las claves de proyecto que quitó el 0022 | Un cambio de la plantilla no llegue a tu `CLAUDE.md` |
| [audit-pending.md](audit-pending.md) | Comprobaciones en ejecución: cerradas por el E2E y pendientes (`[VERIFICAR]`) | Hagas la auditoría |
| [audits/2026-11-11-auditoria.md](audits/2026-11-11-auditoria.md) | Auditoría completa del orquestador: hallazgos, métricas y pruebas de la sesión del 2026-11-11 | Quieras saber qué falla y por qué |
| [audits/2026-11-11-plan-de-mejora.md](audits/2026-11-11-plan-de-mejora.md) | Plan de mejora por etapas derivado de la auditoría | Quieras saber qué se corrige y en qué orden |
| [avances.md](avances.md) | Registro de lo hecho desde 0.1.0: fases, PR, verificación, instalación y pendientes | Quieras saber en qué punto está el proyecto |

## Orden de lectura recomendado

1. Este archivo.
2. [GLOSSARY.md](GLOSSARY.md).
3. [ARCHITECTURE.md](ARCHITECTURE.md).
4. [routing.md](routing.md).
5. La ficha del agente que te interese en `agents/`.
6. [failure-modes.md](failure-modes.md).
7. Un ejemplo de `examples/`.
8. `decisions/` y [audit-pending.md](audit-pending.md) si vas a cambiar el sistema.

## Fuera de alcance

No se documentan: hooks, servidores MCP, plugins y sus agentes que el usuario tenga instalados por su cuenta ni los integrados de Claude Code (`general-purpose`, `Plan`, `claude-code-guide`, `statusline-setup`). Única relación: los subagentes sin `model:` usan sonnet por `CLAUDE_CODE_SUBAGENT_MODEL` (`~/.claude/settings.json:4`). Las instrucciones operativas están en `~/.claude/CLAUDE.md` y `~/.claude/orchestrator/policy.md`; esta carpeta las describe sin copiarlas.
