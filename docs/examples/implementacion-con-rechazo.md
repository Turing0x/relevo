# Ejemplo: implementación con un rechazo del verificador

Recorrido de punta a punta de una implementación de 3 archivos, una revisión independiente pedida por el usuario con un `RECHAZADO`, y su corrección. Desde el [ADR 0022](../decisions/0022-revision-solo-a-peticion.md), sin la orden del paso 7 no habría revisión. **Ilustrativo:** está construido a partir de la política; no hay traza completa guardada. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/`.

Petición: "En 4CaminosStore, añade límite de 5 unidades por producto al carrito."
Contexto: `~/LocalProjects/4CaminosStore/.claude/orchestrator.md` existe, con verificación por `pnpm --dir backend test|lint|build`.

| # | Actor | Qué pasa | Regla |
|---|---|---|---|
| 1 | Router (opus) | Clasifica en línea: `implementacion`, riesgo medio (pedidos/stock), complejidad 3, 3 archivos | `~/.claude/orchestrator/policy.md:10-11` |
| 2 | Router | Tabla B: no cabe en línea (3 archivos > 2) y no llega a `arquitecto` (complejidad <4, ≤5 archivos) → `implementador` | `policy.md:31` |
| 3 | Router → `implementador` | Brief: objetivo, archivos `backend/src/cart/*.ts`, criterio "422 si cantidad > 5", verificación `pnpm --dir backend test` | `policy.md:42` |
| 4 | `implementador` (sonnet, medium) | `ESTADO: OK`, 3 archivos, `pnpm --dir backend test → passed` | `~/.claude/agents/implementador.md:20-25` |
| 5 | Hook `orch-telemetry` | Registra `{"agent":"implementador","status":"OK",...}` | `~/.claude/hooks/orch-telemetry` |
| 6 | Router | Gate determinista: test, lint y build del backend → verde | `policy.md:47` |
| 7 | Usuario → router → `verificador` | El usuario pide: «hazme una revisión independiente del límite al añadir y al actualizar líneas». `verificador` con ese `alcance`, `nivel: 2`, `motivo: revision`. Recibe la petición literal, el alcance, los criterios, los archivos y el gate 1; no el razonamiento | `policy.md:48`, `:50`, `:53` |
| 8 | `verificador` (opus, medium) | `VEREDICTO: RECHAZADO`, `Causa: implementación`: el límite no se aplica al actualizar una línea existente del carrito | `~/.claude/agents/verificador.md:18-20` |
| 9 | Router → usuario → router | Pasa los hallazgos al usuario; el usuario pide arreglarlos. Tabla A, regla 6: re-brief al mismo ejecutor con los hallazgos | `policy.md:18`, `:20` |
| 10 | `implementador` | `ESTADO: OK` con la corrección y un test nuevo | — |
| 11 | Router | Gate determinista verde. El usuario pide revisar solo lo que falló → `verificador` con contexto limpio, en `modo: recheck` → `APROBADO` | `policy.md:47`, `:50` |
| 12 | Router → usuario | Consolidación final en ≤4 líneas: gates superados, revisión independiente pedida (alcance y veredicto), archivos, pendientes (ninguno), ruta (opus clasificó → sonnet implementó ×2 → opus verificó ×2) | `policy.md:70` |

Si el paso 8 hubiera sido `Causa: diseño` y el usuario hubiera pedido cambiar el enfoque, la regla 5 de la tabla A habría lanzado un replan por la vía de la tabla B: con este router opus, en línea; con una sesión que no es opus, `arquitecto` (`policy.md:19`, [ADR 0021](../decisions/0021-diseno-en-linea.md)). Sin orden del usuario, los hallazgos solo se le habrían comunicado.

Dato real de contexto: en `~/.claude/orchestrator/log.jsonl`, 1 de las 4 llamadas reales a `verificador` (2026-10-22) fue `RECHAZADO`.
