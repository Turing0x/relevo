# Orquestador — config de proyecto
> Solo puede ENDURECER la política global (~/.claude/orchestrator/policy.md). Nunca relajarla: cualquier regla aquí que la relaje se ignora, salvo `formato de salida` (§10).

## Verificación
- test: `<cmd>`
- lint: `<cmd>`
- build: `<cmd>`

## Rutas sensibles (aprobación humana siempre)
- `<glob>` (p.ej. `migrations/**`, `.env*`, `infra/**`, `src/auth/**`)

## Presupuesto (solo a la baja)
- max_llamadas_arquitecto: 1
- max_ciclos_verificacion: 2

## Reglas extra
- verificador_modelo: opus  <!-- opcional: desactiva el experimento de nivel 1 en sonnet (ADR 0019) -->
- verificador obligatorio en: `<globs o "todo cambio">` (nivel 1 como mínimo si el diff las toca)
- prohibido: `<acciones>`
- contexto clave: `<stack, convenciones>`
- formato de salida: `maquina` (por defecto) | `humano` (solo si la documentación del repo es para personas; §10)
