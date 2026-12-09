# 0015 — Descomponer en subtareas y paralelizar por olas

ADR del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/` salvo indicación.

## Contexto
El usuario ve que el router lanza un solo `implementador` y avanza de uno en uno aunque queden partes independientes. Causas en la política anterior:
- Solo había descomposición dentro de un plan de `arquitecto`, y la tabla B se aplicaba a la petición entera: una de 3-5 archivos iba a un único `implementador` aunque tuviera partes independientes, y una más grande, a `arquitecto` aunque no hubiera nada que diseñar. Eso también explica los `tope` de `maxTurns` en `/orch-stats` (14 de 147 en un proyecto real).
- El paralelismo pedía unidades de "~100+ líneas cada una", un tamaño que el router no conoce antes de implementar: ante la duda, en serie.
- El plan de `arquitecto` listaba tramos sin dependencias, así que el router no sabía cuáles podían ir juntos, y la tabla A decía "`implementador` por tramo".
- No había regla para el gate 1 con varios workers escribiendo a la vez ni para re-briefar solo una parte tras un RECHAZADO.

## Decisión
`~/.claude/orchestrator/policy.md` §3, §2A, §4 y §5; `agents/arquitecto.md` e `agents/implementador.md`.
- **Descomponer antes de delegar.** Si la petición enumera cosas distintas o toca funcionalidades o módulos separables, el router la parte primero en subtareas con objetivo, superficie, criterios y `depende de`, y aplica la tabla B a cada subtarea. `arquitecto` solo si hay diseño que decidir o una subtarea de >5 archivos o complejidad ≥4 no se puede partir sin diseño. Cada subtarea independiente es un worker; solo se juntan las triviales, sin dejar en un worker dos grupos independientes. Las de más de ~200 líneas o 5 archivos se parten otra vez.
- **Olas.** Las subtareas sin dependencias pendientes y con superficies disjuntas forman una ola, y sus workers se lanzan en el mismo mensaje, máximo 4 a la vez; las sobrantes entran según se libera hueco. Cuentan como compartidos aunque nadie los nombre: índices o barrels, registro de rutas, config, lockfiles, migraciones numeradas, snapshots y fixtures. Cada archivo compartido tiene una sola subtarea dueña. La ola siguiente, con lo que dependía de la actual, sale cuando termina toda la ola y el gate 1 está en verde: una dependiente nunca se construye sobre trabajo sin gate. En la duda, olas distintas, nunca un worker más grande.
- **Gate 1 al cerrar la ola**, no mientras otro worker escribe. El rojo de una ola es 1 ciclo y vuelve en paralelo a cada dueño de archivos que fallan (un archivo sin dueño, a la subtarea que lo tocó). Tras un RECHAZADO, re-brief solo a las subtareas con bloqueantes, en paralelo.
- **Verificación.** Multitramo de `arquitecto`: como antes, nivel 2 al final. Subtareas del router sin `arquitecto`: un solo §5.2 sobre el diff conjunto tras la última ola ([0014](0014-verificador-solo-en-lo-principal.md)).
- **`arquitecto`** maximiza tramos independientes, declara `depende de` y olas, y da un único tramo dueño a cada archivo compartido. Salida: `Tramos: <nº> en <k> olas — …`.
- **`implementador`** con «workers en paralelo» en el brief: no ejecuta formateadores ni fixers sobre todo el repo ni git que cambie el árbol (`stash`, `checkout`, `reset`), verifica solo su ámbito y anota los fallos ajenos en `Pendientes`.
- Presupuesto sin cambios: 2 ciclos y 1 `arquitecto` por tarea.

## Alternativas
- Un worktree por worker. Descartada por ahora: aísla mejor, pero obliga a fusionar y a repetir la instalación de dependencias en cada worktree. Las superficies disjuntas y el gate por ola bastan.
- Más de 4 workers por ola. Descartada: más coste y más choques en el gate por poco tiempo ganado.
- Ciclos por subtarea. Descartada: relajaría el presupuesto de [0007](0007-presupuesto.md).

## Consecuencias
- Más llamadas a la vez y menos tiempo de reloj. El coste en tokens apenas cambia: el mismo trabajo, repartido.
- Riesgo de choque entre workers si un archivo compartido no se detecta. Lo mitigan la lista de compartidos implícitos, el gate por ola y la regla "en la duda, olas distintas".
- Con subtareas, el logbook se crea siempre y guarda ola, `depende de` y estado de cada una.
- Sustituye el umbral de ~100+ líneas de [0009](0009-riesgo-declarado-y-recheck.md).
