# atta vs relevo: qué aprender

Dec 7, 2026 · @Raul

## Resumen

De atta se pueden adoptar 10 ideas sin relajar la política de relevo. No hace falta reescribir nada ni añadir dependencias. Las cinco que más rinden son estas: hooks que fallen cerrado y cubran más formas de saltárselos, reglas por worker aplicadas con hook (el `verificador` de solo lectura de verdad), un suelo de riesgo calculado sobre el diff real, la comprobación del alcance en el gate 1 y que un rojo heredado de la base no gaste ciclo.

atta es una "fábrica" de agentes para Claude Code en Python (solo stdlib, MIT, versión `0.2.0`, Python 3.10 o superior; último merge en `main` el 06-12-2026). Le pones la label `atta` a un issue y lo lleva hasta un PR contra `develop`: evalúa el issue, escribe una especificación, construye, pasa checks, revisa y mergea si el riesgo lo permite. No resuelve el mismo problema que relevo. atta es un pipeline autónomo, sin sesión abierta, que lanza cada agente con `claude -p --agent atta-<rol>`. relevo es una política que decide, dentro de la sesión, qué modelo hace cada tarea. Por eso no sirve como base, pero sí como cantera.

La lección es la misma que con gentle-ai, llevada más lejos: todo lo mecánico (estados, riesgo, alcance, gates, merge, guardas) es código determinista que "ningún prompt convence", y el modelo solo aporta juicio en un artefacto cuya primera línea valida el código. relevo ya hace eso con la tabla B, el logbook y los hooks. Lo que falta es aplicarlo al riesgo, al alcance y a las reglas de cada worker.

## Lo que no se toca

Son los mismos diez puntos de [Gentle AI vs relevo: qué aprender](Gentle%20AI%20vs%20relevo%20qu%C3%A9%20aprender.md#lo-que-no-se-toca), con dos matices posteriores:

- Desde el [ADR 0012](decisions/0012-verificacion-por-niveles.md), el `verificador` va por niveles (0, 1 o 2) y todo worker tiene effort `medium` como máximo.
- El presupuesto ([ADR 0007](decisions/0007-presupuesto.md)) sigue en 1 llamada a `arquitecto` y 2 ciclos por tarea. Ninguna idea de este documento lo sube.

Lo que más choca con atta es el principio 3 (delegar solo por motivo, [ADR 0003](decisions/0003-delegar-por-motivo.md)) y el 6 (acciones sensibles con aprobación humana): atta reparte cada issue entre hasta 12 agentes y, con riesgo bajo, mergea sin preguntar.

## Cómo funciona atta en Claude Code

atta separa tres capas: GitHub (issues, PR, labels), la *espina* (el CLI `atta`, dueño de todo el estado) y los agentes de Claude Code, que solo leen archivos y escriben un artefacto. El estado vive en `atta/jobs/<id>/` dentro de cada proyecto: `job.json`, `events.jsonl` y un `.md` por paso.

### Flujo: rondas sobre una máquina de estados

- **Un issue, un job.** `intake` (la Exploradora acepta, rechaza o pide información y fija un riesgo inicial) → `spec` (la Guía escribe criterios verificables y `FILES:`) → `spec-review` (la Vigía, solo con riesgo medio o alto) → `build` (la Cortadora, en su worktree y rama `atta/<id>`) → `gate` (el Filtro, un script) → `review` → `approve` (la Reina) → `merging`.
- **Rondas.** Cada vuelta `build → gate → review` es una ronda: hasta 3 por contador y 6 en total. Al tope, el job pasa a `needs-human`.
- **Siguiente paso calculado.** `atta next` decide qué agente lanzar; el conductor (`atta work`) o `/atta run` solo ejecutan lo que dice. El modelo no decide la transición.
- **Artefacto con veredicto.** Cada rol escribe un único archivo cuya primera línea es un veredicto (`DECISION:`, `STATUS:`, `VERDICT:`, `GATE:`, `REFUTE:`), que la espina valida.

### Riesgo calculado sobre el diff

`atta/spine/risk.py` clasifica el diff `<base>...HEAD` cuando pasa el gate. Las categorías coinciden casi una a una con el §6bis de relevo: `data`, `security`, `contracts`, `concurrency`, `delivery` y `untested`.

- Las reglas son datos (`risk_rules` en `config.json`): globs de ruta, regex sobre líneas añadidas y regex sobre líneas borradas. Un símbolo borrado solo cuenta si no reaparece con el mismo nombre en una línea añadida, lo que detecta funciones o flags públicos renombrados.
- `untested`: archivos fuente cambiados sin ningún test cambiado. No cuenta un cambio que solo toca comentarios o docstrings.
- El riesgo efectivo es `max(intake, reglas, efectivo previo)`: **nunca baja**. Si sube, se replanifica la revisión con el nuevo riesgo y queda registrado.
- **Historial de retrabajo.** Un archivo que otro job necesitó 2 o más rondas para cerrar sube el riesgo a medio como mínimo.
- **Checks por niveles.** Un check con `when: risk>=medium` se salta en riesgo bajo.

### El Filtro y el alcance

- **Tipos de rojo.** Todo fallo del gate es `config` (lo arregla una persona: no hay checks, falta el binario, rama equivocada), `code` (vuelve a build) o `base`: todos los checks fallidos fallaban ya en la base, calculada una vez y guardada en caché por SHA (`baseline.py`). `base` va a una persona sin gastar ronda.
- **Rutas protegidas y worktree limpio** antes de ejecutar nada.
- **Alcance** (`scope.py`): un archivo cambiado fuera del `FILES:` de la especificación es un aviso, o rojo con `scope.enforce: true`. Desde la ronda 2, los archivos tocados tienen que salir de los `path:line` de los hallazgos de la ronda anterior ("corrección acotada"). Los tests y los lockfiles nunca cuentan.

### Revisión y Refutador

- Reviewers según riesgo y superficie: `code` siempre, `security` y `resilience` en alto, `ux` y `ui` si hay interfaz, y un Rastreador adversarial solo en alto.
- **Refutador.** Antes de que un `CHANGES` abra otra ronda, comprueba cada hallazgo `blocker` o `major` contra el diff (solo lectura, `git diff`, `blame`). Lo marca `REFUTED` solo con evidencia concreta; ante la duda, `UPHELD`. Un hallazgo refutado no abre ronda.

### Guard, modelos y memoria

- **Guard** (`atta/spine/guard.py`, unas 1.900 líneas): hook `PreToolUse` que **falla cerrado** (entrada ilegible o error interno = deny). Cubre heredocs, `| sh`, `bash -c`, `eval`, `xargs`, `find -exec`, `pwsh -EncodedCommand` decodificado, `GIT_CONFIG*` y `GIT_ALIAS*` en el entorno, `git -c alias.*|url.*|core.hooksPath`, `gh pr merge`, `gh api` de escritura sobre merges, refs o protección de ramas, y `curl` de escritura contra la API de GitHub. También niega escribir fuera del worktree del job, también por redirección o `tee`.
- **Reglas por agente.** El guard distingue subagente de sesión principal por `agent_id` en el payload (y por `agent_type` con prefijo `atta-` en las ejecuciones headless) y le niega al subagente los comandos del orquestador.
- **Modelos por tier.** T0-T1 haiku, T2 sonnet, T3 opus. Riesgo bajo: haiku y sonnet; medio: sonnet, con la Cortadora en opus desde la ronda 2; alto: opus en build, seguridad, Rastreador, Refutador y Reina.
- **Fallback** (`fallback.py`): solo por cuota, rate limit o red, nunca por contexto ni por rechazo. El sustituto nunca es más caro que el modelo que falló; si la cadena se agota, espera.
- **Coste.** `events.jsonl` guarda `cost_usd` por etapa sumando el `total_cost_usd` de cada ejecución.
- **Memoria cultivada** (`memory.py`): las líneas `PREVENTION:` de revisiones con hallazgos que el Refutador no tumbó se agrupan por similitud (Jaccard de tokens ≥ 0,6) en un archivo por lección, con casos y rutas. Se inyectan en el prompt solo las que coinciden por ruta, con un presupuesto de caracteres. Una lección que se repite y se puede mecanizar (regla de `ast-grep` o test) abre un issue (*ratchet*).

### Herramientas alrededor

- **`atta doctor`**: PATH, configuración, checks, `gh`, labels y hook.
- **Hormiguero**: dashboard local en `127.0.0.1:8765` con el estado de cada job, lo que espera a una persona y el coste.
- **`atta watch`**: servicio de usuario (launchd, systemd o Programador de tareas) con un conductor por proyecto.
- 87 archivos de tests, también de navegador para el dashboard.

## Comparativa

relevo gana en coste por tarea, en control humano y en simplicidad. atta gana en todo lo que convierte en código: riesgo, alcance, gates y la profundidad del guard.

| Aspecto | relevo | atta | Ventaja |
| --- | --- | --- | --- |
| Unidad de trabajo | Petición dentro de la sesión | Issue de GitHub → PR, sin sesión abierta | Según el objetivo |
| Quién decide el siguiente paso | El router, con la política y la tabla B | `atta next`, código | atta en fiabilidad, relevo en flexibilidad |
| Elección de modelo | Por tipo de tarea y riesgo (tabla B + `clasificador`) | Por tier y riesgo, opus al repetir ronda | Empate; relevo delega menos |
| Agentes por tarea | 0 a 3 típicos, solo con motivo | Hasta 12 roles por issue | relevo |
| Riesgo | Declarado: `clasificador` + línea `Riesgo:` del worker | Declarado en intake + calculado sobre el diff, nunca baja | atta |
| Alcance | `## Superficie permitida` en el brief, sin comprobar | `FILES:` comprobado en el gate; corrección acotada a los hallazgos | atta |
| Rojo heredado de la base | Cuenta como ciclo | `KIND: base`, no gasta ronda | atta |
| Hallazgos dudosos | Precision gate y "no reproducible en base" dentro del `verificador` | Refutador aparte antes de abrir ronda | relevo en coste, atta en rigor |
| Guard de comandos | `block-force-push` (44 líneas), `guard-secrets`; ambos fallan abierto | 1.900 líneas, falla cerrado, reglas por agente | atta |
| Solo lectura del `verificador` | Solo por prompt | Reglas por agente aplicadas con hook | atta |
| Acciones sensibles | Siempre con aprobación humana | Auto-merge a `develop` en riesgo bajo | relevo |
| Estado | Logbook `estado.md` + `orch-resume` | `job.json` + `events.jsonl`, un único escritor | atta en granularidad |
| Telemetría | Tokens y duración por worker (`/orch-stats`) | Coste en USD por etapa | atta |
| Fallback de modelo | No hay | Por cuota o red, nunca más caro | atta |
| Memoria entre tareas | No hay | Lecciones por ruta desde las revisiones | atta |
| Tamaño | Unas 600 líneas de prompts y hooks + scripts | Unas 25.000 líneas de Python + dashboard | relevo |

## Qué adoptar

Son 10 ideas. Todas añaden reglas o herramientas y ninguna relaja la política. Esfuerzo: S son menos de 2 horas, M es un día y L, varios días.

| # | Idea | Cómo en relevo | Archivos | Esfuerzo |
| --- | --- | --- | --- | --- |
| 1 | Hooks que fallen cerrado y cubran más formas | `block-force-push` deniega si no puede leer el JSON. Cubre `eval`, `git -c alias.*\|url.*\|remote.*`, `GIT_CONFIG*`/`GIT_ALIAS*` en el entorno, pipe o heredoc a un shell y `pwsh -EncodedCommand`. `guard-secrets` pide OK (`ask`) si no puede leer la entrada. Un test por caso, tomando la lista de `guard.py` | `hooks/`, `tests/` | M |
| 2 | Reglas por worker con hook | Hook `PreToolUse` nuevo (`guard-workers`): con `agent_type` `verificador`, `Explore` o `clasificador`, niega Write, Edit, MultiEdit, NotebookEdit y escrituras por Bash (redirección, `tee`, `sed -i`, `git checkout/restore/stash`) dentro del repo; permite `mktemp -d` | `hooks/`, `templates/settings.example.json`, instalador, `doctor.py` | M |
| 3 | Suelo de riesgo sobre el diff | `orchestrator/riesgo.py`: clasifica `git diff <base_commit>` en los elementos 1-6 del §6bis con reglas en JSON (globs + regex de líneas añadidas y borradas). Riesgo final = `max(declarado, calculado)`. El mismo script devuelve el nivel del §5.2 | `orchestrator/`, `policy.md` §1 y §5, `routing.json` o `riesgo.json` | M |
| 4 | Alcance comprobado en el gate 1 | `orchestrator/alcance.py`: diff fuera de `## Superficie permitida` → advertencia en §7, o rojo si `.claude/orchestrator.md` lo pide. En `modo: recheck`, los archivos tocados tienen que salir de `recheck_findings`. Tests y lockfiles no cuentan | `orchestrator/`, `policy.md` §4 y §5 | S |
| 5 | Rojo heredado de la base | Si el gate 1 falla, el router repite solo los checks rojos sobre `git archive <base_commit>` en un tmpdir. Si también fallan ahí, no gasta ciclo y va a §7 como pendiente del usuario | `policy.md` §3 y §5 | S |
| 6 | Comprobar un bloqueante antes de gastar ciclo | Tras un RECHAZADO, el router abre 1 cita `archivo:línea` de un bloqueante y comprueba que está en el diff. Si no lo está, la trata como ESCALAR dudoso: pregunta antes de reabrir el ciclo. Es la versión barata del Refutador, como §5.3 hace con `Explore` | `policy.md` §2A y §5.3 | S |
| 7 | Coste en `/orch-stats` | `orch-telemetry` ya guarda tokens; `stats.py` los multiplica por una tabla de precios local y muestra USD por tarea y por modelo | `orchestrator/stats.py`, `docs/` | S |
| 8 | Fallback de modelo | Si un worker vuelve con error de cuota o rate limit, el router puede reintentar una vez con el modelo inmediatamente más barato que sirva para el rol, nunca uno más caro, y lo anota en §7. Para `verificador` y `arquitecto`, nunca a haiku: se para y se avisa | `policy.md` §2A | S |
| 9 | Historial de retrabajo | `riesgo.py` lee `log.jsonl`: un archivo que ya consumió 2 ciclos en otra tarea sube el riesgo a medio como mínimo | `orchestrator/riesgo.py`, `hooks/orch-telemetry` | M |
| 10 | Lecciones desde los rechazos | El `verificador` añade `Prevención: <regla>` a cada bloqueante. Un script las agrupa por ruta en `.claude/work/lecciones/` y el router incluye en el brief solo las de las rutas de la superficie, con tope de caracteres | `verificador.md`, `orchestrator/`, `policy.md` §4 | L |

### Detalle de las cinco prioritarias

**1. Hooks que fallen cerrado.** Hoy los dos hooks de bloqueo terminan con `sys.exit(0)` si no pueden leer la entrada. Además, `block-force-push` solo reconoce `git` como primera palabra de un segmento y solo abre `sh/bash/zsh -c`. Comprobado leyendo el parser, sin ejecutarlo: lo esquivan `eval "git push -f"`, `git -c alias.p='push --force' p` y `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=alias.p GIT_CONFIG_VALUE_0='push -f' git p`. No conviene portar el `guard.py` entero (1.900 líneas, Windows y PowerShell incluidos): basta con su lista de casos como tests y la regla de fallar cerrado. Es seguridad (§6bis 2): `verificador` nivel 2.

**2. Reglas por worker con hook.** El [ADR 0001](decisions/0001-politica-con-refuerzo-duro.md) pide que lo crítico no dependa solo del prompt, y hoy "el `verificador` no edita" es solo prompt. Que un revisor modifique el workspace invalida el gate 1 y la revisión. `orch-telemetry` ya lee `agent_type` del payload, así que el dato está. Hay que comprobar que `PreToolUse` también lo recibe en un subagente: se añade como fila de `audit-pending.md` y como caso del E2E. Mismo nivel de riesgo que la idea 1.

**3. Suelo de riesgo sobre el diff.** El [ADR 0009](decisions/0009-riesgo-declarado-y-recheck.md) añadió la línea `Riesgo:`, pero sigue siendo declarada por quien hizo el cambio. Un script con las mismas categorías da un mínimo que el worker no puede rebajar. Las reglas van en JSON, como la tabla B, para que `make docs-check` compruebe que los números del §6bis y del script coinciden. El nivel del verificador (§5.2) se calcula ya leyendo el diff; sacarlo del mismo script elimina una decisión del router.

**4. Alcance en el gate 1.** La superficie ya existe en el brief y en `brief.schema.json`, así que el coste es pequeño. Empezar como advertencia y dejar que el proyecto la endurezca a rojo encaja con el §8 (el proyecto solo endurece). La corrección acotada del recheck es la pieza que cierra el hueco del segundo ciclo: hoy un recheck puede tocar archivos que nadie revisó.

**5. Rojo heredado de la base.** Con un presupuesto de 2 ciclos, gastar uno en un fallo que ya existía es caro. La técnica ya está en `verificador.md` (`git archive <base_commit> | tar -x -C "$d"`). Hay que limitarla a los checks rojos para no duplicar la suite, y no aplicarla si el gate no tiene `base_commit`.

## Qué no adoptar

| Pieza de atta | Por qué no | Choca con |
| --- | --- | --- |
| Fábrica autónoma (`atta work`, `atta watch`, `claude -p` headless) | relevo trabaja dentro de la sesión del usuario; un servicio residente es otro producto | Principio 9 |
| Auto-merge a la rama de integración | El control de git lo tiene el usuario | Principio 6 |
| 12 roles por issue (Exploradora, Guía, Vigía, Reina…) | Cada worker arranca en frío; relevo delega solo con motivo | Principio 3 |
| Refutador como agente aparte | Una llamada más por ciclo; el `verificador` ya exige "no reproducible en base". La idea 6 da casi lo mismo gratis | Principios 5 y 7 |
| Rastreador adversarial y varias lentes de revisión | Varias llamadas a opus por revisión | Principio 5 |
| Spec y spec-review obligatorios | El `arquitecto` ya hace de plan cuando hace falta; el resto no lo necesita | Principio 3 |
| Hormiguero (dashboard) | `/orch-stats` cubre lo necesario sin servidor | Principio 9 |
| Ratchet que abre issues | Acción externa: en relevo necesita aprobación (§6) | Principio 6 |
| Opus en build desde la ronda 2 | Sube el coste del segundo ciclo, que en relevo ya es un recheck barato | Principio 5 |

## Plan por fases

Dos fases. Según CONTRIBUTING, los cambios en hooks, agentes y política necesitan revisión extra: un PR por fase.

1. **Fase 1, refuerzo duro (0.3.0).** Ideas 1, 2 y 5. Hooks que fallan cerrado, `guard-workers` y el rojo heredado. ADR 0013. Nueva fila en `audit-pending.md` para `agent_type` en `PreToolUse`, cubierta con el E2E de `tests/e2e/`.
2. **Fase 2, riesgo y alcance en código (0.4.0).** Ideas 3, 4, 6, 7 y 8. `riesgo.py` y `alcance.py` con reglas en JSON, comprobación de un bloqueante, coste en `/orch-stats` y fallback. ADR 0018.

Las ideas 9 y 10 esperan a tener datos: comparar `/orch-stats` a los 30 días (rechazos por nivel, ciclos consumidos, archivos que repiten). Si los rechazos se concentran en pocos archivos, entran en una fase 3.

### Prompt para Claude Code (fase 1)

```
Repo: relevo. Implementa la fase 1 de docs/atta vs relevo qué aprender.md (ideas 1, 2 y 5). Referencia: atta/spine/guard.py de github.com/esneyder/atta (MIT; cita la fuente en el ADR). No relajes ninguna regla de orchestrator/policy.md; solo añade.

1. hooks/block-force-push: fallar cerrado ante JSON ilegible (exit 2 con mensaje). Detectar además: eval "…", git -c alias.*/url.*/remote.*/core.hooksPath, GIT_CONFIG*/GIT_ALIAS* como prefijo, export o env, pipe o heredoc a sh/bash/zsh, pwsh -EncodedCommand (decodificar base64 UTF-16LE). Un test por caso en tests/.
2. hooks/guard-secrets: si no puede leer la entrada, devolver "ask" en vez de exit 0. Test.
3. hooks/guard-workers (nuevo, PreToolUse, matcher Write|Edit|MultiEdit|NotebookEdit|Bash): si agent_type es verificador, Explore o clasificador, deny para escrituras de archivo y para Bash con redirección/tee/sed -i/git checkout|restore|stash|reset dentro de la raíz git; permitir mktemp -d y escrituras bajo el tmp del sistema. Fallar cerrado. Registrar en templates/settings.example.json, relevo_install.py, uninstall y /orch-doctor.
4. policy.md §3/§5: si el gate 1 falla, repetir solo los checks rojos sobre git archive <base_commit> en un tmpdir; si también fallan ahí, no cuenta como ciclo y va a §7 como pendiente del usuario.
5. docs/audit-pending.md: fila nueva "PreToolUse recibe agent_type dentro de un subagente", con test en tests/e2e/.
6. ADR docs/decisions/0013-guard-cerrado-y-reglas-por-worker.md; actualizar ARCHITECTURE.md (invariantes), failure-modes.md y CHANGELOG [Unreleased].

Python 3.9 stdlib. Riesgo §6bis 2 y 5 → verificador nivel 2. make check en verde. No hagas commit ni push sin pedirme confirmación.
```

## Fuentes

Se revisó el commit `d0e967d` de `main` (06-12-2026): `Merge pull request #136 from esneyder/develop`.

- [atta (repositorio)](https://github.com/esneyder/atta)
- [Arquitectura](https://github.com/esneyder/atta/blob/main/docs/design/arquitectura.md)
- [Guía completa](https://github.com/esneyder/atta/blob/main/docs/GUIA.md)
- [Guard (`guard.py`)](https://github.com/esneyder/atta/blob/main/atta/spine/guard.py)
- [Riesgo por reglas (`risk.py`)](https://github.com/esneyder/atta/blob/main/atta/spine/risk.py)
- [Alcance del diff (`scope.py`)](https://github.com/esneyder/atta/blob/main/atta/spine/scope.py)
- [El Filtro (`gate.py`)](https://github.com/esneyder/atta/blob/main/atta/spine/gate.py)
- [Base en caché (`baseline.py`)](https://github.com/esneyder/atta/blob/main/atta/spine/baseline.py)
- [Memoria cultivada (`memory.py`)](https://github.com/esneyder/atta/blob/main/atta/spine/memory.py)
- [Fallback de modelo (`fallback.py`)](https://github.com/esneyder/atta/blob/main/atta/spine/fallback.py)
- [Eventos y coste (`events.py`)](https://github.com/esneyder/atta/blob/main/atta/spine/events.py)
- [Refutador (`atta-refutador.md`)](https://github.com/esneyder/atta/blob/main/atta/templates/claude/agents/atta-refutador.md)

De relevo: `orchestrator/policy.md`, `agents/verificador.md`, `hooks/block-force-push`, `hooks/guard-secrets`, `hooks/orch-telemetry`, `docs/audit-pending.md` y `docs/avances.md` de la copia local.
