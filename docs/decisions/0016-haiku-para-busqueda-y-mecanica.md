# 0016 — Haiku para búsqueda amplia y trabajo mecánico

ADR del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/` salvo indicación.

## Contexto
- En `/orch-stats` de un proyecto real (30 días, 374 llamadas), los workers haiku casi no aparecen: `Explore` 5 llamadas, frente a 182 de `verificador` y 147 de `implementador`. El usuario nota que haiku "no trabaja nunca".
- Causas en la política:
  - §0 solo permitía delegar por aislamiento de contexto, revisión independiente o paralelismo, no por coste. Un router opus hacía en línea, a precio de opus, búsquedas y cambios mecánicos que haiku hace igual.
  - Los umbrales en línea eran amplios: búsqueda de ≤3 archivos en ≤3 llamadas, hasta 5 búsquedas secuenciales, y mecánica de ≤2 archivos.
  - `rapido` se describía para "cambios triviales de una o dos líneas", así que nada mecánico de varios archivos le encajaba, y las subtareas mecánicas de una ola acababan en `implementador` (sonnet).
  - `clasificador` solo corre si la sesión principal no es opus; con opus es correcto que no aparezca.

## Decisión
- **§0:** el coste es un cuarto motivo para delegar. La búsqueda amplia y el trabajo mecánico van a haiku (`Explore`, `rapido`).
- **Tabla B** (`orchestrator/routing.json`):
  - búsqueda en línea solo con ≤2 archivos conocidos en 1 lote de ≤2 llamadas, y más de 3 búsquedas secuenciales → `Explore`;
  - mecánica en línea solo con 1 archivo, ≤10 líneas y salida corta.
- **§3:** una subtarea mecánica (renombrar, mover, imports, boilerplate, textos, config, docs descriptivas, fixtures) va a `rapido`, también dentro de una ola ([0015](0015-descomponer-y-paralelizar-por-olas.md)).
- **`rapido`:** su descripción cubre cambios mecánicos sin diseño de varios archivos. Un cambio mecánico que cruza módulos no es motivo de ESCALAR; el diseño sí, y va a `implementador`. Con «workers en paralelo» en el brief sigue la misma regla que `implementador` ([0015](0015-descomponer-y-paralelizar-por-olas.md)): nada de formateadores globales ni git que cambie el árbol. `maxTurns` sube de 15 a 25, porque ahora recibe subtareas de varios archivos; una subtarea mecánica para `rapido` debe caber en ~5 archivos.
- `clasificador` no cambia.

## Alternativas
- Pasar el gate 1 (tests y build) a `rapido`. Descartada: §5.3 obliga al router a reejecutar un comando, así que se duplicaría.
- Bajar `implementador` a haiku en tareas pequeñas. Descartada: haiku con criterio de diseño falla más, y ESCALAR cuesta otra vuelta.

## Consecuencias
- Más llamadas a haiku y menos tokens de opus y sonnet; las llamadas de `rapido` y `Explore` deberían crecer en `/orch-stats`.
- Cada delegación arranca en frío: en tareas muy pequeñas, algo más de latencia a cambio de coste. Por eso lo de 1 archivo y ≤10 líneas sigue en línea.
- Más ESCALAR de `rapido` si el router le pasa algo que no es mecánico. Si `/orch-stats` muestra ESCALAR >20 % en `rapido`, hay que acotar qué cuenta como mecánico. Si muestra `tope` en `rapido`, hay que partir más las subtareas mecánicas.
