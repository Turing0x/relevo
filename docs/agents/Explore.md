---
name: Explore
summary: Búsqueda de solo lectura en muchos archivos; devuelve conclusión y rutas, no volcados.
model: haiku (effort low, maxTurns 20)
source: ~/.claude/agents/Explore.md
---
Ficha del worker `Explore` del orquestador. Sustituye al agente integrado de Claude Code del mismo nombre. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/`.

## Rol
Localiza archivos, símbolos y convenciones en una búsqueda amplia y devuelve una conclusión con evidencia `archivo:línea` (`~/.claude/agents/Explore.md:3`, `:13-17`).

NO modifica nada (`:10`). NO lee `.env`, secretos ni credenciales (`:12`). NO lee archivos enteros salvo que sea imprescindible (`:11`). NO decide qué hacer con el resultado: eso lo hace el router en línea (`~/.claude/orchestrator/policy.md:21`).

## Cuándo se invoca
Tarea de tipo `busqueda` que no es de ≤2 archivos conocidos o que no cabe en 1 lote de ≤2 llamadas (~10k tokens), o cuando en línea ya van >3 búsquedas secuenciales. Ver [../routing.md](../routing.md#paso-3-tabla-b-ruta-inicial-por-tipo) y `~/.claude/orchestrator/policy.md:28`. Claude Code también puede lanzarlo por su cuenta, como al `Explore` integrado `[VERIFICAR: que el archivo de usuario sustituye al integrado; ver ../audit-pending.md]`.

## Input
El brief. NO ve CLAUDE.md ni la política (`omitClaudeMd: true`, `~/.claude/agents/Explore.md:8`): todas sus reglas están en su prompt. NO ve el historial del chat. Schema: [../contracts/brief.schema.json](../contracts/brief.schema.json).

## Output
Su salida final sigue siempre el contrato de abajo. Lo que escribe en archivos va en formato para modelos (`~/.claude/orchestrator/policy.md` §10, `~/.claude/agents/Explore.md:18`), salvo «formato humano» en el brief.
Texto de ≤12 líneas (`~/.claude/agents/Explore.md:13-17`): primero `ESTADO: OK | NO_ENCONTRADO | PENDIENTE_APROBACION`, luego `Conclusión`, `Evidencia` (una por línea) y `No encontrado`. Si la búsqueda exige leer un secreto: `ESTADO: PENDIENTE_APROBACION` y `PENDIENTE_APROBACION: <acción>` (`:12`). La línea `ESTADO` es la que lee `orch-telemetry`; sin ella el registro queda `SIN_ESTADO`. Schema: [../contracts/explore-output.schema.json](../contracts/explore-output.schema.json).

## Tools y permisos
`Read`, `Grep`, `Glob`, `Bash` (`~/.claude/agents/Explore.md:7`).

**Destructivo posible:** con `Bash` puede escribir o borrar. El hook `guard-workers` bloquea las escrituras que reconoce fuera de un temporal (redirecciones, `tee`, `sed -i`, `rm`, `git stash`…; no intérpretes ni scripts, [ADR 0013](../decisions/0013-hooks-cerrados-y-workers-de-solo-lectura.md)). Lo mitigan además los permisos `ask` de `rm -r`, `git clean` y otros, y el hook `guard-secrets` para secretos (`~/.claude/settings.json`, `~/.claude/hooks/guard-workers`, `~/.claude/hooks/guard-secrets`).

## Por qué este modelo
Búsqueda de alto volumen y bajo razonamiento: haiku es el más barato y aísla el ruido del contexto del router. Ver [../decisions/0002-modelo-por-rol.md](../decisions/0002-modelo-por-rol.md).

## Modos de fallo
| Síntoma | Causa probable | Respuesta del orquestador |
|---|---|---|
| Resultado insuficiente | Búsqueda difícil para haiku a effort low | El router sigue en línea (`~/.claude/orchestrator/policy.md:17`) |
| Cita `archivo:línea` que no coincide | Evidencia inventada o desplazada | La comprobación del router abre 1 cita; si no coincide, `Explore` insuficiente (`~/.claude/orchestrator/policy.md:54`) |
| Pide leer un secreto | La respuesta está en `.env` o credenciales | `PENDIENTE_APROBACION` → AskUserQuestion (`~/.claude/orchestrator/policy.md:15`) |
| Llega a 20 turnos | Búsqueda demasiado amplia | Vuelve al router con una nota de límite de turnos y sin `ESTADO`; no se dispara `SubagentStop` y no queda línea en `log.jsonl` (E2E con Claude Code 2.1.312, [../audit-pending.md](../audit-pending.md) #2); por eso `/orch-stats` no lo cuenta en `tope` |
| Reporte sin `ESTADO` | Incumple el contrato | No especificado; telemetría `SIN_ESTADO` (`/orch-stats` lo muestra en la columna de estados) |

## Ejemplo
Ilustrativo (no hay trazas reales de este worker).

Input: "¿Dónde se valida el JWT y qué librería se usa?"
Output:
```
ESTADO: OK
Conclusión: el JWT se valida en el middleware auth con jsonwebtoken.
Evidencia: `src/middleware/auth.js:12` — jwt.verify(token, secret)
Evidencia: `package.json:18` — "jsonwebtoken": "^9.0.0"
No encontrado: validación en el frontend
```

## Código
- `~/.claude/agents/Explore.md`
- `~/.claude/orchestrator/policy.md:17`, `:21`, `:28`, `:54`
