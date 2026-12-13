---
name: implementador
summary: Implementa features o fixes acotados de 1-5 archivos según un brief con criterios de aceptación.
model: sonnet (effort medium, maxTurns 40)
source: ~/.claude/agents/implementador.md
---
Ficha del worker `implementador` del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/`.

## Rol
Implementa el objetivo del brief dentro de la superficie permitida, sigue el estilo del código vecino y ejecuta el comando de verificación (`~/.claude/agents/implementador.md:9-11`). También ejecuta cada tramo de un plan de `arquitecto` (`~/.claude/orchestrator/policy.md:21`, `:30`).

Reglas de calidad (`~/.claude/agents/implementador.md:12-16`, ADR 0018): simplicidad (sin parámetros, exports ni helpers sin llamador, sin guardas de casos imposibles), comentarios solo de lo que el código no dice, eficiencia (sin O(n²) evitable ni trabajo repetido), pasos (test puntual al iterar, suite una vez al final) y un repaso final del diff que quita lo huérfano.

NO toca nada fuera de la superficie permitida: devuelve `AMPLIAR` (`:10`). NO toma decisiones de diseño: devuelve `ESCALAR` (`:18`). NO ejecuta acciones sensibles: devuelve `PENDIENTE_APROBACION` (`:17`). NO lanza subagentes (`disallowedTools: Agent`, `:7`).

## Cuándo se invoca
- Tipo `implementacion` que no cabe en línea y no es de complejidad ≥4 ni de >5 archivos (`~/.claude/orchestrator/policy.md:31`).
- `ESCALAR` de `rapido` (`~/.claude/orchestrator/policy.md:17`).
- Cada tramo de un plan de `arquitecto`, y cada tramo de una ola de ≥2 tramos de un plan en línea; un tramo solo en su ola de un plan en línea, salvo de riesgo alto, lo implementa el router (`~/.claude/orchestrator/policy.md:21`).
- Re-brief cuando el usuario pide arreglar hallazgos de una revisión, o tras gate determinista en rojo (`~/.claude/orchestrator/policy.md:20`, `:47`).
- En paralelo con otros `implementador`, uno por subtarea de la misma ola (archivos disjuntos, sin dependencias pendientes), cada uno con su código, tests y docs (`~/.claude/orchestrator/policy.md:37`). Con «workers en paralelo» en el brief no ejecuta formateadores sobre todo el repo ni git que cambie el árbol, y verifica solo su ámbito (`~/.claude/agents/implementador.md:10`).

Ver [../routing.md](../routing.md).

## Input
El brief: objetivo, sección `## Superficie permitida` (rutas o globs estrechos, nunca `.` ni absolutas), criterios de aceptación, comando de verificación, límites y ruta del plan si existe (`~/.claude/orchestrator/policy.md:42`). En un re-brief, también los hallazgos del `verificador`. Ve CLAUDE.md de usuario y de proyecto, y con ellos la política y la config de proyecto. NO ve el historial del chat. Schema: [../contracts/brief.schema.json](../contracts/brief.schema.json).

## Output
Su salida final sigue siempre el contrato de abajo. Lo que escribe en archivos va en formato para modelos (`~/.claude/orchestrator/policy.md` §10, `~/.claude/agents/implementador.md:27`), salvo «formato humano» en el brief.
Texto de ≤8 líneas (`~/.claude/agents/implementador.md:20-26`):
- `ESTADO: OK | ESCALAR: <motivo> | AMPLIAR: <archivos+motivo> | PENDIENTE_APROBACION: <acción>`
- `Archivos:`
- `Verificación: <comando> → <resultado>`
- `Pendientes:`
- `Riesgo: <N>[,<N>] (<motivo>) | ninguno`: elementos de la lista de alto riesgo que toca el diff. Antes de `ninguno` comprueba si toca código compartido usado por comportamiento no pedido (= 3) (`:19`, `:25`; `~/.claude/orchestrator/policy.md:60-67`). Entra en el riesgo final (`~/.claude/orchestrator/policy.md:11`).
- Detalle largo en `.claude/work/<tarea>.md`.

Schema: [../contracts/implementador-output.schema.json](../contracts/implementador-output.schema.json).

## Tools y permisos
Todas las tools salvo `Agent` (`~/.claude/agents/implementador.md:7`).

**Destructivo posible:** edita, crea y puede borrar archivos con `Write`, `Edit` y `Bash`. Lo mitigan los permisos `ask`/`deny` de `~/.claude/settings.json`, los `Edit(<ruta>)` de la config de proyecto en `.claude/settings.json` del repo, y los hooks `block-force-push` y `guard-secrets`.

## Por qué este modelo
Sonnet es el modelo de código equilibrado; effort medium: tope de todo worker (ADR 0012). Ver [../decisions/0002-modelo-por-rol.md](../decisions/0002-modelo-por-rol.md).

## Modos de fallo
| Síntoma | Causa probable | Respuesta del orquestador |
|---|---|---|
| `ESCALAR` | Hace falta diseño | Replan por la vía que diseñó (en línea o `arquitecto`), o AskUserQuestion si ya hubo diseño (`~/.claude/orchestrator/policy.md:19`) |
| `AMPLIAR` | Brief incompleto | Re-brief si sigue en alcance; si no, preguntar (`~/.claude/orchestrator/policy.md:16`) |
| Gate determinista en rojo | Bug o test roto | Re-brief al mismo ejecutor; cuenta como ciclo (`~/.claude/orchestrator/policy.md:47`) |
| Declara un elemento de riesgo que el clasificador no vio | El diff real toca más de lo previsto | El riesgo final sube y consta en la consolidación final; no lanza revisión (`~/.claude/orchestrator/policy.md:11`, `:48`) |
| Sin línea `Riesgo:` | Incumple el contrato | Riesgo mínimo medio (`~/.claude/orchestrator/policy.md:67`) |
| Segundo gate determinista en rojo | Calidad insuficiente | Parar y reportar (`~/.claude/orchestrator/policy.md:36`) |
| Llega a 40 turnos | Tarea mal acotada | Vuelve al router con una nota de límite de turnos y sin `ESTADO`; no se dispara `SubagentStop` y no queda línea en `log.jsonl` (E2E con Claude Code 2.1.312, [../audit-pending.md](../audit-pending.md) #2) |

## Ejemplo
Ilustrativo.

Input (brief): "Objetivo: validar formato de email en registro. Archivos: `src/routes/auth.js`, `src/validators/user.js`, `test/auth.test.js`. Criterio: 400 con email inválido. Verificación: `pnpm test`."
Output:
```
ESTADO: OK
Archivos: src/validators/user.js, src/routes/auth.js, test/auth.test.js
Verificación: pnpm test → 42 passed
Pendientes: ninguno
Riesgo: ninguno
```

## Código
- `~/.claude/agents/implementador.md`
- `~/.claude/orchestrator/policy.md:11`, `:16-21`, `:31`, `:37`, `:42-44`, `:47`, `:60-67`
