# 0017 — Salida para modelos por defecto

ADR del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/` salvo indicación.

## Contexto
- El usuario no lee los documentos que generan los workers: planes, informes, auditorías, docs, ADR, CHANGELOG. Escritos como informe para humanos (contexto, tablas, conclusiones), cuestan tokens de salida y tiempo sin servirle.
- La política ya acortaba los reportes de los workers (§4, [0005](0005-contrato-de-salida-corto.md)), pero no lo que escriben en archivos. Además, "código, tests y docs van juntos" hacía que cada cambio arrastrara documentación no pedida.

## Decisión
Decisión explícita del usuario: nueva sección §10 de `~/.claude/orchestrator/policy.md`, que se carga en cada sesión con la política.
- **Por defecto, todo lo escrito lo lee otro modelo:** archivos de `.claude/work/`, planes, logbook, `HANDOFF.md`, informes, auditorías, revisiones, investigaciones, docs, ADR, CHANGELOG, commits y PR. El formato:
  - imperativo, una instrucción o hecho por línea (`archivo:línea` → acción → criterio);
  - hallazgos como `severidad · archivo:línea · problema · arreglo`;
  - sin introducción, resumen, conclusiones, tablas ni prosa;
  - el porqué, solo si evita un error.
- **Docs, ADR y CHANGELOG** solo si el usuario los pide o el proyecto los exige.
- **Commits y PR:** título de 1 línea y lista de cambios.
- **Comentarios en código:** solo donde el código no se explica solo.
- **Se quedan en formato humano:**
  - el README, en prosa mínima;
  - la respuesta del chat y §7;
  - los textos para terceros;
  - lo que el usuario pida «legible» o «para mí». El brief lo transmite con «formato humano».
- **Excepción por proyecto:** `formato de salida: humano` en `.claude/orchestrator.md`. Es la única relajación que admite §8. relevo la usa: su documentación es el producto (`.claude/orchestrator.md` del repo, importado desde `CLAUDE.md`).
- **Auditorías:** siempre en formato máquina, también en proyectos con `formato de salida: humano`. Solo cambian de formato si el usuario lo pide en la petición. Decisión explícita del usuario (2026-12-18): la excepción por proyecto cubre la documentación que es el producto, no las auditorías.
- **Workers:** una línea en `Explore`, `arquitecto`, `implementador`, `rapido` y `verificador`. `Explore` no carga CLAUDE.md, así que necesita la regla en su prompt. `clasificador` ya responde en JSON.

## Alternativas
- Hacer cumplir el formato con un hook sobre `Write`. Descartada: no se distingue prosa de instrucciones de forma fiable, y daría falsos positivos.
- Mantener la documentación del repo legible por defecto. Descartada por el usuario: solo el README.

## Consecuencias
- Menos tokens de salida y menos tiempo en tareas con planes, informes y docs. Medible en `/orch-stats` (`out~` por agente) antes y después.
- Un repo cuya documentación leen personas necesita `formato de salida: humano`; si no, sus docs se escriben en formato máquina o no se escriben.
- Es una regla de prompt, sin enforcement ([0001](0001-politica-con-refuerzo-duro.md)).
