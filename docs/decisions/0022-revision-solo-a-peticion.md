# 0022 — Revisión solo a petición del usuario

ADR del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/` salvo indicación.

## Contexto
Hasta ahora la política decidía sola cuándo revisar. Tras el gate determinista en verde, §5.2 elegía un nivel según el riesgo, el tamaño del diff, si había diseño o si había rutas "verificador obligatorio" en el proyecto, y lanzaba el `verificador`. Desde [0012](0012-verificacion-por-niveles.md) y [0014](0014-verificador-solo-en-lo-principal.md) se había ido recortando, pero seguía siendo obligatorio en la mayoría de cambios. Según [0019](0019-coste-por-rol-y-contexto.md), además, es la segunda partida de coste después del `implementador` (122 llamadas y unos 76 $ en 30 días).

El usuario no quiere esas revisiones por defecto. Quiere pedirlas él cuando le hagan falta, y con el alcance exacto que le interese, por ejemplo: "del formulario, revisa solo el paso 2", "del paso 3, el input de nombres" o "hazme una revisión independiente del formulario completo".

## Decisión
- **§5.2**: la revisión solo se hace por orden explícita del usuario. El router no la lanza ni la exige por riesgo, tamaño, diseño, replan, tipo de archivo ni config de proyecto. Sin orden de revisión, la tarea pasa del gate 1 en verde a §7, y §7 dice «revisión: no pedida».
- **Alcance literal**: se revisa a fondo lo que nombra el usuario y nada más. De fuera del alcance solo se avisa, como advertencia, si el cambio de dentro lo rompe.
- **Dos tipos**:
  - **Específica** (por defecto, si el usuario no dice «independiente»): la hace el router en línea. Lee el código y el diff del alcance, lo contrasta con lo pedido, busca bugs, casos borde y regresiones y ejecuta tests puntuales. Los hallazgos van con `archivo:línea`.
  - **Independiente** (el usuario dice «independiente» o pide que no la haga quien lo hizo): la hace el `verificador` en opus, con contexto limpio y nunca la instancia que implementó. Es una revisión completa dentro del `alcance`, con `nivel: 2` y `motivo: revision`. Si el usuario pide revisar otra vez solo lo que falló, va en `modo: recheck`.
- **Después de una revisión** (A4-A6): los hallazgos van al usuario y no se arregla nada por iniciativa propia. Si pide arreglarlos, se hace un re-brief al mismo ejecutor; si pide cambiar el enfoque, un replan. Una nueva revisión solo se hace si la vuelve a pedir.
- **Ciclos** (§3): el contador `ciclos: N/2` pasa a contar solo los gates 1 en rojo. Un arreglo que pide el usuario abre su propia cuenta.
- **§8 y `project-template.md`**: desaparecen `verificador obligatorio en` y `verificador_modelo`. Una config de proyecto no puede hacer obligatoria la revisión.
- **Fin del experimento sonnet** de [0019](0019-coste-por-rol-y-contexto.md) (M3): una revisión independiente que se pide expresamente va siempre en opus.
- **Lo que se queda**: el gate determinista (§5.1), la comprobación del router (§5.3), los hooks, los permisos y las aprobaciones de §6. Nada de eso es una revisión.
- **Telemetría y `/orch-stats`**: siguen leyendo `nivel` y `motivo`. `MOTIVOS` pasa a ser solo `revision`, y los slugs antiguos (`MOTIVOS_ANTERIORES`) siguen siendo válidos para las líneas viejas del log. Los schemas no cambian, salvo el campo `alcance` del brief.

## Por qué
La revisión cuesta tiempo y dinero, y el usuario sabe mejor que una regla de umbrales qué parte del trabajo le preocupa. Con un alcance acotado ("solo el paso 2"), la revisión es más barata y más útil que una general del diff. La red automática que queda es el gate 1, que sigue siendo obligatorio cuando hay código.

## Alternativas
- **Dejar la revisión obligatoria solo para riesgo alto.** Descartada por decisión del usuario: no quiere ninguna revisión que no haya pedido.
- **Que el router proponga una revisión al cerrar las tareas de riesgo.** Descartada: sería una exigencia encubierta y el usuario la pidió fuera.
- **Hacer siempre la revisión específica con el `verificador`.** Descartada: el usuario distingue la específica de la independiente, y una específica en línea no paga un arranque en frío.

## Consecuencias
- Un cambio de riesgo alto puede cerrarse solo con el gate 1. El riesgo final sigue en §7 para que el usuario decida si pide una revisión.
- Quedan sustituidos en lo que obligaba a revisar: [0004](0004-verificacion-dos-gates.md) (el segundo gate), [0012](0012-verificacion-por-niveles.md) (los niveles 0, 1 y 2 automáticos), [0014](0014-verificador-solo-en-lo-principal.md) (los disparadores) y [0019](0019-coste-por-rol-y-contexto.md) M3 (el experimento sonnet). En [0021](0021-diseno-en-linea.md), "el diseño en línea lleva nivel 2" deja de aplicar, y su criterio de reversión (a) ya no se puede medir, porque no hay revisiones automáticas con `motivo: arquitecto`. Queda su criterio (b) y la comparación de coste.
- `/orch-stats` mostrará muchas menos llamadas al `verificador`. Una revisión específica en línea no deja línea en la telemetría, porque no hay worker.
- Las instalaciones existentes cuyo `.claude/orchestrator.md` todavía tenga `verificador obligatorio en` lo ven ignorado por §8. `/orchestrator-init` lo borra y `/orch-doctor` avisa ([0023](0023-instalador-reescribe-el-bloque.md)).
- Solo es texto de política, sin enforcement más allá de los tests de consistencia ([0001](0001-politica-con-refuerzo-duro.md)).
