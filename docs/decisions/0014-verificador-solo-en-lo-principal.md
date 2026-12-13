# 0014 — Verificador solo en lo principal

ADR del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/` salvo indicación.

> Sustituido por [0022](0022-revision-solo-a-peticion.md): el `verificador` ya no tiene disparadores automáticos; solo lo lanza una orden del usuario.

## Contexto
- `/orch-stats` de un proyecto real, 30 días: 182 llamadas al `verificador` frente a 147 al `implementador`. De las de nivel 2, 32 de 100 fueron por `obligatorio`. El usuario nota que cambios sencillos tardan demasiado.
- Con [0012](0012-verificacion-por-niveles.md), el nivel 0 exigía no cambiar comportamiento o ≤50 líneas cubiertas por un test, y una ruta "verificador obligatorio" del proyecto forzaba nivel 2 aunque el cambio fuera de una línea.

## Decisión
Decisión explícita del usuario: el `verificador` se reserva para lo principal (`~/.claude/orchestrator/policy.md` §5.2).
- **Nivel 2:** riesgo final alto (1-5 de §6bis), salida de `arquitecto`, replan, tarea `revision`, o más de 200 líneas o 5 archivos de producción. Sin cambios.
- **Nivel 1:** hasta 200 líneas y 5 archivos de producción cuando hay riesgo medio, docs que actúan como código o una ruta "verificador obligatorio" del proyecto en el diff.
- **Nivel 0, sin verificador:** el resto. Riesgo final bajo (ningún 1-6), hasta 200 líneas y 5 archivos de producción. Basta el gate 1.
- Ya no se pide "cubierto por un test" de forma aparte: un cambio de comportamiento que ningún test detectaría es el elemento 6 (los cambios sin comportamiento no) de §6bis, riesgo medio, y por tanto nivel 1.

## Alternativas
- Mantener [0012](0012-verificacion-por-niveles.md) y pedir al usuario que acote las rutas obligatorias. Útil igualmente, pero no resuelve los cambios de riesgo bajo de más de 50 líneas.
- Verificador solo en riesgo alto. Descartada, como en 0012: el riesgo medio sigue teniendo nivel 1.

## Consecuencias
- Relaja la revisión: un defecto en un cambio de riesgo bajo de hasta 200 líneas solo lo ve el gate 1. Depende de que el riesgo final se calcule bien (§1, §6bis y la línea `Riesgo:` del worker); el router lee el diff antes de elegir nivel 0.
- Una ruta "verificador obligatorio" sigue garantizando revisión, ahora de foco. El proyecto que quiera nivel 2 en ella lo pide en su `.claude/orchestrator.md` (§8: el proyecto solo endurece).
- El nivel 0 no deja línea en `log.jsonl` ([0012](0012-verificacion-por-niveles.md)): el efecto se mide por la caída de llamadas al `verificador` en `/orch-stats` y por los `RECHAZADO` que queden en nivel 1 y 2.
