# 0013 — Hooks que fallan cerrado y workers de solo lectura

ADR del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/` salvo indicación.

## Contexto
Fase 1 de la comparativa `docs/atta vs relevo qué aprender.md` del repo (ideas 1 y 2). La referencia es `atta/spine/guard.py` de [atta](https://github.com/esneyder/atta) (MIT, commit `d0e967d`): de ahí salen los casos de evasión y la regla de fallar cerrado. No se copia código, solo los casos y el criterio.
- `block-force-push` y `guard-secrets` fallaban abierto: con una entrada ilegible o un error interno salían con 0 y dejaban pasar la llamada ([0008](0008-guard-secrets-ask.md), [../failure-modes.md](../failure-modes.md)).
- `block-force-push` tenía huecos conocidos, registrados como fallos esperados en los tests: `eval "git push -f"` y un alias de git. Tampoco veía las variables `GIT_CONFIG_*`, que crean alias o redefinen el push sin escribir `git push -f`, ni `pwsh -EncodedCommand`, ni un shell que lee sus órdenes de un pipe.
- Que `Explore` y `verificador` no editen era solo prompt ([../ARCHITECTURE.md](../ARCHITECTURE.md#invariantes)): los dos tienen `Bash`, que puede escribir. Un revisor que toca el workspace invalida el gate 1 y su propia revisión ([0004](0004-verificacion-dos-gates.md)).
- `[VERIFICAR]` de la comparativa: que `PreToolUse` recibe `agent_type` dentro de un worker. Verificado con Claude Code 2.1.337: llegan `agent_type` y `agent_id`; en la sesión principal no llegan ([../audit-pending.md](../audit-pending.md) #9).

## Decisión
- **Los tres hooks de PreToolUse fallan cerrado.** Una entrada que no es un objeto JSON, un `tool_input` que no es un objeto o un error interno: `block-force-push` y `guard-workers` bloquean (exit 2) y `guard-secrets` pide confirmación (`ask`, nunca `deny`, como en [0008](0008-guard-secrets-ask.md)). Una entrada legible sin nada que revisar (`{}`, `command: null`) sigue pasando. `orch-telemetry` y `orch-resume` no cambian: nunca bloquean.
- **`block-force-push`** (`~/.claude/hooks/block-force-push`) además bloquea:
  - `eval` con el argumento entre comillas, here-strings (`<<<`), `pwsh -Command` y `-EncodedCommand` (decodificado de base64 UTF-16LE; si no se decodifica, bloquea) y `cmd /c`. Los shells y `eval` solo cuentan como orden, no como argumento (`cat a | grep sh` pasa), saltando `sudo`, `env`, `timeout`, `xargs` y asignaciones.
  - `git -c` y `git --config-env` con claves `alias.*`, `remote.*`, `url.*`, `include.*`, `includeIf.*` o `core.hooksPath`, y `git config` que escribe esas claves (leerlas pasa).
  - `GIT_CONFIG*` y `GIT_ALIAS*` en el entorno: como prefijo, con `export`/`env`, `$env:` o `SetEnvironmentVariable`.
  - Un shell o `pwsh` que lee sus órdenes de un pipe o de stdin (`curl … | sh`, `bash < f`, `bash -s`). Un heredoc a un shell se revisa línea a línea; `bash script.sh` sigue sin verse.
  - `git push` con argumentos de `xargs`.
- **`guard-secrets`** (`~/.claude/hooks/guard-secrets`) aplica lo mismo a los secretos: revisa here-strings, `pwsh` (también codificado), `cmd /c`, los valores de `git -c` y de `GIT_CONFIG*`/`GIT_ALIAS*` (con `!` de alias de shell), y pide OK cuando no puede ver lo que se ejecuta (shell que lee de un pipe o de stdin, `pwsh -EncodedCommand` ilegible).
- **Hook nuevo `guard-workers`** (`~/.claude/hooks/guard-workers`, PreToolUse `Write|Edit|MultiEdit|NotebookEdit|Bash`, timeout 5 s). Solo actúa si `agent_type` es `verificador`, `Explore` o `clasificador`; el resto de workers y la sesión principal no se tocan. Para ellos:
  - Write, Edit, MultiEdit y NotebookEdit solo dentro de un directorio temporal del sistema (`tempfile.gettempdir()`, `/tmp`, `/var/tmp`, `$TMPDIR`…) y fuera del proyecto (`$CLAUDE_PROJECT_DIR` y la raíz git del `cwd`). Un proyecto o un home que cuelgan de `/tmp` siguen protegidos.
  - En Bash, lo mismo para redirecciones (`>`, `>>`, `>|`, `&>`, `<>`, `>& archivo`), `tee`, `sed`/`perl -i`, `rm`, `mv`, `cp`/`install`/`ln` (destino), `touch`, `mkdir`, `chmod`, `truncate`, `dd of=`, `tar` (extraer o crear), `unzip`, `patch`, `curl -o/-O`, `wget`, `mktemp -p`, `find -delete`/`-exec`/`-fprint` y los subcomandos de git que no están en una lista de solo lectura (`git stash`, `checkout`, `restore`, `reset`, `commit`, `fetch`…), salvo con `git -C` a un temporal.
  - Un destino con una variable solo vale si es `$TMPDIR`/`$TMP`/`$TEMP` o una variable asignada una sola vez con `$(mktemp …)` sin `-p` ni plantilla con ruta. `cd` y `pushd` se siguen; tras un subshell `( … )` o un `cd` que no se puede resolver, una ruta relativa se niega.
  - Se niega lo que no se puede revisar: un shell o `pwsh` que lee de un pipe o de stdin, `xargs` con una orden que escribe, comillas o heredocs sin cerrar, y más de 8 niveles de anidamiento.
  - Tokenizador propio (comillas, `$(…)`, comillas invertidas, heredocs con su cuerpo como datos salvo cuando alimentan un shell): `grep "a > b"` y `cat <<EOF` con texto pasan.
  - Bloquea con exit 2 y el motivo en stderr, con la receta para trabajar en una copia: `d=$(mktemp -d); git archive HEAD | tar -x -C "$d"`, la que ya usa el `verificador` para reproducir en base.
- **Registro.** `templates/settings.example.json` añade el grupo; el instalador y el desinstalador lo tratan como al resto, desde la plantilla y el manifest. `/orch-doctor` lo cuenta en `hooks:executable` y exige en `hooks:registered` que su matcher cubra las cinco herramientas.
- **Pruebas.** Un caso por variante en `tests/test_block_force_push.py`, `tests/test_guard_secrets.py` y `tests/test_guard_workers.py`, positivos y negativos. El E2E (`tests/e2e/`) lanza un `verificador` real que intenta escribir en el repo y hacer `git stash` (bloqueados), escribe en `mktemp -d` (permitido), y comprueba que la sesión principal sigue escribiendo.

## Alternativas
- Copiar `guard.py` entero (unas 1.900 líneas). Descartada: cubre Windows, PowerShell y un modelo de jobs que relevo no tiene, y los hooks de relevo son archivos sueltos y legibles ([0001](0001-politica-con-refuerzo-duro.md)).
- Un módulo compartido entre hooks para el análisis de shell. Descartada por ahora: el instalador y `/orch-doctor` tratan cada archivo de `hooks/` como un hook ejecutable. El tokenizador de `guard-workers` es más preciso que el troceo por regex de los otros dos; si hace falta unificar, irá en otro ADR.
- Quitar `Bash` a `Explore` y al `verificador`. Descartada: el `verificador` necesita ejecutar tests y reproducir en base, y `Explore` usa `git log`, `rg` y similares.
- `deny` en `guard-secrets` ante una entrada ilegible. Descartada: el hook pide, no bloquea ([0008](0008-guard-secrets-ask.md)); `ask` ya es fallar cerrado para él.
- Bloquear también la sesión principal y los workers que editan. Descartada: este hook protege la independencia de la revisión, no sustituye a `permissions.ask`.

## Consecuencias
- Sustituye la consecuencia de [0008](0008-guard-secrets-ask.md) "ante una excepción interna, el hook sale con 0" y la regla de CONTRIBUTING sobre fail-open. Ningún permiso ni regla de la política se relaja.
- Más falsos positivos, asumidos. `block-force-push`: `curl … | sh`, `GIT_CONFIG_NOSYSTEM=1 git status` y `git -c remote.origin.url=… fetch` se bloquean; el usuario los ejecuta con `!`. `guard-secrets`: pide OK en un `… | sh`. `guard-workers`: un `perl -i` sobre un temporal y destinos con variables que no salen de `mktemp` se niegan.
- Huecos que siguen: `git` en una variable (`$G push -f`, fallo esperado en los tests), scripts (`bash push.sh`, también fallo esperado), intérpretes (`python -c` que escribe), `make`/`npm` y lo que escriben los tests (cachés, cobertura) dentro del repo, y un enlace simbólico creado dentro del temporal que apunta al repo (`ln -s "$PWD" "$d/r"; echo x > "$d/r/a"`): las rutas con variable no se resuelven en disco. Es defensa en profundidad, no un sandbox.
- `guard-workers` depende de que Claude Code mande `agent_type` en `PreToolUse`. Si un cambio lo quita, el hook deja pasar todo sin avisar; el E2E (`make e2e`) lo detecta, y hay que repetirlo al actualizar Claude Code ([../audit-pending.md](../audit-pending.md) #9).
- Un agente de proyecto con el nombre `verificador` o `Explore` (§8) hereda la restricción, porque el hook mira el nombre.
