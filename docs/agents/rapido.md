---
name: rapido
summary: Ejecuta tareas mecánicas exactamente como se piden, sin rediseñar.
model: haiku (effort low, maxTurns 25)
source: ~/.claude/agents/rapido.md
---
Ficha del worker `rapido` del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/`.

## Rol
Hace cambios mecánicos sin diseño en uno o varios archivos: renombrar, mover, imports, formatear archivos concretos, boilerplate, textos, config, docs descriptivas, fixtures, listar dependencias, ejecutar tests o build con salida larga (`~/.claude/agents/rapido.md:3`, `:9`; `~/.claude/orchestrator/policy.md:29`).

NO rediseña (`:9`). NO toma decisiones de diseño: devuelve `ESCALAR`; un cambio mecánico que cruza módulos no es motivo. Con «workers en paralelo» en el brief no ejecuta formateadores sobre todo el repo ni git que cambie el árbol (`:10`). NO ejecuta acciones sensibles: devuelve `PENDIENTE_APROBACION` (`:11`). Siempre declara la línea de riesgo (`:12`).

## Cuándo se invoca
Tarea de tipo `mecanica` que no es de ≤1 archivo, ≤10 líneas y salida corta (la de tests/build llega ya recortada si `trim-test-output` está activado, ADR [0020](../decisions/0020-recorte-de-salida-de-tests.md)), y toda subtarea mecánica de una ola (`~/.claude/orchestrator/policy.md:37`). Ver [../routing.md](../routing.md#paso-3-tabla-b-ruta-inicial-por-tipo) y `~/.claude/orchestrator/policy.md:29`.

## Input
El brief. Ve CLAUDE.md de usuario y de proyecto (no declara `omitClaudeMd`), y por tanto la política con la instrucción para workers de `~/.claude/orchestrator/policy.md:2`. NO ve el historial del chat (`~/.claude/orchestrator/policy.md:42`). Schema: [../contracts/brief.schema.json](../contracts/brief.schema.json).

## Output
Su salida final sigue siempre el contrato de abajo. Lo que escribe en archivos va en formato para modelos (`~/.claude/orchestrator/policy.md` §10, `~/.claude/agents/rapido.md:18`), salvo «formato humano» en el brief.
Texto de ≤8 líneas (`~/.claude/agents/rapido.md:13-17`):
- `ESTADO: OK | ESCALAR | PENDIENTE_APROBACION: <acción>`
- `Resultado:` en búsqueda, `archivo:línea` más ≤1 línea; en cambio, rutas tocadas.
- `Riesgo: <N>[,<N>] (<motivo>) | ninguno`: elementos de la lista de alto riesgo que toca el diff; sin cambios, `ninguno`. Antes de `ninguno` comprueba si toca código compartido usado por comportamiento no pedido (= 3) (`~/.claude/orchestrator/policy.md:60-67`).
- Detalle largo en `.claude/work/<tarea>.md`; solo la ruta en la salida.

No tiene `AMPLIAR` en su contrato. Schema: [../contracts/rapido-output.schema.json](../contracts/rapido-output.schema.json).

## Tools y permisos
`Read`, `Grep`, `Glob`, `Bash`, `Edit` (`~/.claude/agents/rapido.md:7`). Sin `Write` ni `Agent`.

**Destructivo posible:** modifica archivos con `Edit` y puede borrar con `Bash`. Lo mitigan los permisos `ask` (`rm -r`, `git clean`, `git reset --hard`…) y los hooks `block-force-push` y `guard-secrets`.

## Por qué este modelo
Trabajo sin juicio de diseño; haiku a effort low es el más barato. Ver [../decisions/0002-modelo-por-rol.md](../decisions/0002-modelo-por-rol.md).

## Modos de fallo
| Síntoma | Causa probable | Respuesta del orquestador |
|---|---|---|
| `ESCALAR` | La tarea requiere diseño | Pasa a `implementador` (`~/.claude/orchestrator/policy.md:17`) |
| `PENDIENTE_APROBACION` | Acción sensible | AskUserQuestion (`~/.claude/orchestrator/policy.md:15`) |
| Sin línea `Riesgo:` | Incumple el contrato | Riesgo mínimo medio (`~/.claude/orchestrator/policy.md:67`) |
| `OK` con cambios de código | — | Gate determinista; revisión solo si el usuario la pide (`~/.claude/orchestrator/policy.md:21`) |
| Necesita archivos fuera del brief | No tiene `AMPLIAR` en su contrato | No especificado |
| Llega a 25 turnos | Tarea grande | Vuelve al router con una nota de límite de turnos y sin `ESTADO`; no se dispara `SubagentStop` y no queda línea en `log.jsonl` (E2E con Claude Code 2.1.312, [../audit-pending.md](../audit-pending.md) #2) |

## Ejemplo
Ilustrativo.

Input (brief): "Renombra `getUser` a `fetchUser` en `src/`. Verificación: `pnpm test`."
Output:
```
ESTADO: OK
Resultado: src/api/user.ts, src/pages/profile.tsx, src/hooks/useUser.ts
Riesgo: ninguno
```

## Código
- `~/.claude/agents/rapido.md`
- `~/.claude/orchestrator/policy.md:11`, `:17`, `:21`, `:29`, `:60-67`
