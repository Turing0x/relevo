# 0023 — El instalador reescribe su bloque de `CLAUDE.md`

ADR del orquestador. Términos en [../GLOSSARY.md](../GLOSSARY.md). Rutas absolutas desde `~/.claude/` salvo indicación.

## Contexto
`plan_claude_md` (`scripts/relevo_install.py`) añadía el bloque `<!-- relevo:begin -->` … `<!-- relevo:end -->` al `CLAUDE.md` global y, si el bloque ya existía, no lo tocaba. Era solo una forma de no duplicarlo al reinstalar: ningún ADR decidió protegerlo, y [0019](0019-coste-por-rol-y-contexto.md) (M5) se limitó a constatarlo. La consecuencia es que un cambio de `templates/CLAUDE.md.example` nunca llegaba a las instalaciones existentes. Con [0021](0021-diseno-en-linea.md), el bloque antiguo seguía diciendo "siempre vía `arquitecto`", lo que contradice la tabla B, y había que corregirlo a mano.

## Decisión
- **Reinstalar reescribe el bloque.** Si `CLAUDE.md` tiene el bloque de relevo, `relevo_install.py install` sustituye lo que hay entre las marcas por la plantilla actual. El texto de fuera de las marcas no se toca nunca. Si el bloque ya coincide, no se escribe nada y el instalador sigue diciendo "nothing to do".
- **Respaldo y vista previa.** Antes de escribir, el instalador hace un backup de `CLAUDE.md`, como con `settings.json`. `--dry-run` muestra el diff.
- **Marca rota.** Una marca de inicio sin la de fin se deja tal cual.
- **Lo que no cambia.** Un `CLAUDE.md` con la línea `@orchestrator/policy.md` y sin bloque se sigue dejando tal cual (lo gestiona el usuario), y `--no-claude-md` sigue sin tocar el archivo.
- **`/orch-doctor`** mantiene el aviso de la frase antigua en `claude-md:import`, para instalaciones con `--no-claude-md` o hechas a mano. Además avisa si el `.claude/orchestrator.md` de un proyecto aún tiene `verificador obligatorio` o `verificador_modelo`, que [0022](0022-revision-solo-a-peticion.md) eliminó.
- **`/orchestrator-init`** borra esas dos líneas de un `.claude/orchestrator.md` existente y las muestra en su diff.

## Por qué
El bloque es de relevo: lo delimitan sus marcas y la desinstalación lo quita entero. Si no se actualiza, cada cambio de la plantilla obliga a editar a mano y el bloque puede contradecir la política que importa. Los archivos de proyecto no los gestiona el instalador, así que la limpieza va por `/orchestrator-init`, que ya corregía datos obsoletos, y la detección por `/orch-doctor`.

## Alternativas
- **Reescribir el bloque solo si coincide con una plantilla anterior conocida, para no pisar ediciones del usuario.** Descartada: exige guardar los hashes de cada versión, y el backup y `--dry-run` ya cubren las ediciones dentro del bloque.
- **Seguir con el aviso de `/orch-doctor` como única vía.** Descartada a petición del usuario: quiere que se corrija solo.

## Consecuencias
- Una edición manual dentro de las marcas se pierde al reinstalar; queda en el backup. Lo personal va fuera de las marcas.
- [0019](0019-coste-por-rol-y-contexto.md) M5 decía que un bloque instalado no se reescribe; ya no es así. Su "plan B" (aviso de `/orch-doctor` para bloques antiguos) queda cubierto por esta reescritura.
