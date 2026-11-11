# 0003 — Delegar por motivo, no por tamaño

ADR del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/` salvo indicación.

## Contexto
La versión anterior delegaba toda implementación de ≤5 archivos a `implementador` (`~/.claude/backups/orch-review-1792228240/orchestrator/policy.md`, línea 15).

## Decisión
"Delegar solo por aislamiento de contexto (lectura ruidosa), revisión independiente o paralelismo real. Si no, en línea: un worker arranca en frío y pierde contexto" (`~/.claude/orchestrator/policy.md:7`). Umbral en línea: ≤2 archivos en mecánica e implementación, ≤2 archivos conocidos en búsqueda (valor actual, ADR 0014) (`policy.md:28-31`).

Actualización ([0016](0016-haiku-para-busqueda-y-mecanica.md)): el coste es un cuarto motivo; en línea solo quedan búsquedas de ≤2 archivos en 1 lote de ≤2 llamadas y tareas mecánicas de 1 archivo y ≤10 líneas.

## Alternativas
- Delegar por tamaño (versión anterior). Descartada por el coste del arranque en frío y la pérdida de contexto.

## Consecuencias
- Menos llamadas a workers en tareas pequeñas.
- El router hace más trabajo en línea con el modelo de la sesión; si el trabajo crece, reclasifica (`policy.md:17`).
