---
name: verificador
summary: Cuando el usuario la pide, revisa de forma independiente el alcance que él nombra y devuelve un veredicto.
model: opus (effort medium, maxTurns 35)
source: ~/.claude/agents/verificador.md
---
Ficha del worker `verificador` del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/`.

## Rol
Lee el diff real, lo contrasta con los criterios, lanza tests puntuales si sospecha algo (la suite entera solo si el brief no trae el gate 1) y busca bugs, casos borde, regresiones, secretos, acciones sensibles no aprobadas y cambios fuera de alcance (`~/.claude/agents/verificador.md:9-11`).

- **Severidad con base.** Bloqueante es un defecto causado por el cambio que no se reproduce en `base_commit`; para comprobarlo usa una copia temporal (`mktemp -d` + `git archive`), nunca el workspace. Siempre bloqueante: criterio de aceptación incumplido, regresión introducida por el fix de un ciclo anterior, ignorar en silencio una opción explícita, cambiar una salida que nadie pidió cambiar, secretos o acción sensible no aprobada. Lo que ya fallaba en la base es advertencia (`:13`).
- **Precision gate.** Solo hallazgos defendibles con evidencia (`archivo:línea`, comando o salida); nada de estilo salvo que oculte un defecto. Limpio: `Hallazgos: ninguno` (`:14`).
- **Modo recheck.** Revisa solo `recheck_findings` y marca cada uno `resuelto` o `persiste`; todo hallazgo nuevo es advertencia. `RECHAZADO` solo si persiste alguno o aparece uno de los "siempre bloqueante" (`:15`).

- **Alcance.** Revisa a fondo solo el `alcance` que nombró el usuario (un paso, un input, un formulario completo) y nada más; de fuera solo avisa, como advertencia, si el cambio de dentro lo rompe. En modo normal es una revisión completa dentro del alcance y avisa además de complejidad evitable visible en el diff, siempre como `[advertencia]`, nunca bloqueante y sin comandos extra (ADR 0018). No repite la suite si el brief trae el gate 1 en verde (`:10`).

NO edita archivos, tampoco vía `Bash` (`:12`). NO verifica su propio trabajo (`:3`). NO recibe el razonamiento del implementador (`:9`; `~/.claude/orchestrator/policy.md:53`).

## Cuándo se invoca
Solo cuando el usuario pide una revisión independiente, con el alcance que él nombra ([ADR 0022](../decisions/0022-revision-solo-a-peticion.md), `~/.claude/orchestrator/policy.md:50`). Ni el riesgo, ni el tamaño del diff, ni un diseño, ni la config de proyecto lo lanzan. Una revisión pedida sin «independiente» la hace el router en línea (`:49`).
- `modo: normal`: revisión completa dentro del alcance (`nivel: 2`, `motivo: revision`).
- `modo: recheck`: si el usuario pide revisar de nuevo solo lo que falló.

Siempre con contexto limpio y nunca la instancia que implementó. Ver [../routing.md](../routing.md#paso-4-verificación-gate-determinista-y-revisión-a-petición).

## Input
Petición original literal del usuario, `alcance` literal, criterios de aceptación, lista de archivos, `base_commit`, `modo` (`normal` | `recheck`, con `recheck_findings`), `nivel` con `motivo` y, si lo hubo, resultado del gate 1 (`~/.claude/orchestrator/policy.md:53`, `~/.claude/agents/verificador.md:9`). Ve CLAUDE.md de usuario y de proyecto. NO ve el historial del chat ni el razonamiento del implementador. Schema: [../contracts/brief.schema.json](../contracts/brief.schema.json).

## Output
Su salida final sigue siempre el contrato de abajo. Lo que escribe en archivos va en formato para modelos (`~/.claude/orchestrator/policy.md` §10, `~/.claude/agents/verificador.md:24`), salvo «formato humano» en el brief.
Texto, máx. 8 hallazgos ordenados por severidad (`~/.claude/agents/verificador.md:17-23`):
- `VEREDICTO: APROBADO | RECHAZADO`. `RECHAZADO` solo con ≥1 bloqueante.
- `Causa: diseño | implementación | —`. Diseño: el enfoque es incorrecto. Implementación: el plan vale pero el código falla.
- `Hallazgos: [bloqueante|advertencia] archivo:línea — problema — fix sugerido | ninguno`
- `Recheck: <hallazgo previo> — resuelto | persiste` (solo en modo recheck)
- `Comandos: <comando> → <resultado> | ninguno`
- `Nivel: 2 (<motivo>) | recheck`. El motivo es un slug sin espacios (`revision`).

Schema: [../contracts/verificador-output.schema.json](../contracts/verificador-output.schema.json).

## Tools y permisos
`Read`, `Grep`, `Glob`, `Bash` (`~/.claude/agents/verificador.md:7`). Sin `Edit`, `Write` ni `Agent`.

**Destructivo posible:** con `Bash` puede escribir o borrar. El hook `guard-workers` bloquea las escrituras que reconoce fuera de un temporal fuera del proyecto (redirecciones, `tee`, `sed -i`, `rm`, `git stash`, `git checkout`…); no detecta intérpretes, scripts ni lo que escriban los tests ([ADR 0013](../decisions/0013-hooks-cerrados-y-workers-de-solo-lectura.md)). Para reproducir en base sigue valiendo `git archive <base_commit> | tar -x -C "$d"` con `d=$(mktemp -d)`.

## Por qué este modelo
Opus con contexto limpio: la independencia viene del contexto, no del cambio de modelo, y una revisión que el usuario pide expresamente se hace con el modelo más fuerte. Effort medium ([../decisions/0012-verificacion-por-niveles.md](../decisions/0012-verificacion-por-niveles.md)). Ver [../decisions/0022-revision-solo-a-peticion.md](../decisions/0022-revision-solo-a-peticion.md).

## Modos de fallo
| Síntoma | Causa probable | Respuesta del orquestador |
|---|---|---|
| `RECHAZADO` | Defecto en el alcance | Hallazgos al usuario en la consolidación final; se arregla solo si lo pide (`~/.claude/orchestrator/policy.md:18`, `:20`) |
| `RECHAZADO`, `Causa: diseño`, y el usuario pide cambiar el enfoque | Enfoque incorrecto | Replan por la vía que diseñó, en línea o `arquitecto` (`~/.claude/orchestrator/policy.md:19`) |
| Hallazgo nuevo en recheck | Defecto fuera de `recheck_findings` | Advertencia; va a la consolidación final |
| Sin `base_commit` en el brief | Brief incompleto | No especificado `[VERIFICAR]` |
| Sin `Causa` | Incumple el contrato | Se informa al usuario tal cual |

## Ejemplo
Real en métricas. `~/.claude/orchestrator/log.jsonl` registra 4 llamadas el 2026-10-22: 3 `APROBADO` y 1 `RECHAZADO`. Media: 6,8 turnos, 118 s, opus-5-5, effort high. El contenido de esas revisiones no se reproduce.

Forma de la salida (ilustrativa):
```
VEREDICTO: RECHAZADO
Causa: implementación
Hallazgos: [bloqueante] src/validators/user.js:14 — acepta "a@b" sin dominio — usar regex con TLD
Comandos: pnpm test → 42 passed
Nivel: 1 (tamano)
```

## Código
- `~/.claude/agents/verificador.md`
- `~/.claude/orchestrator/policy.md:18-20`, `:27`, `:36`, `:47-54`
