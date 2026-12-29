# Leer, escribir y reescribir en Jira

Contenido: ejemplos de llamadas · escribir · contenido que se puede perder · formato markdown · reescribir · cierre.

## Ejemplos de llamadas

Son ejemplos de un conector de Atlassian, **no un requisito**. Usar la herramienta disponible y revisar sus parámetros reales, que pueden diferir.

- Leer: `getJiraIssue` con `cloudId`, `issueIdOrKey` y `responseContentFormat: "markdown"`.
- Escribir: `editJiraIssue` con `cloudId`, `issueIdOrKey`, `fields: { "description": "…" }` y `contentFormat: "markdown"`.

Comprobar que la lectura devolvió los comentarios; una herramienta puede no incluirlos si no se piden.

## Escribir

Requiere la confirmación descrita en "Límites" de `SKILL.md`.

1. Releer el destino justo antes de escribir. Si cambió desde la última lectura, no pisar: mostrar la diferencia y pedir confirmación de nuevo.
2. Revisar el contenido que se puede perder (ver abajo).
3. En Jira no hay edición parcial: cada escritura reemplaza toda la descripción, así que enviar el documento completo.
4. Releer lo que quedó guardado y hacer el **autochequeo**: están las secciones fijas, las tablas se ven bien, no hay texto roto por el formato, las comillas y separadores " · " están completos, la coherencia interna se cumple.
5. Si hay un error de formato, decírselo al usuario con franqueza, mostrar la corrección y pedir confirmación antes de reenviar el documento completo.
6. Si la escritura falla o queda en duda, releer antes de reintentar.

## Contenido que se puede perder

Reescribir una descripción en markdown puede eliminar imágenes, adjuntos incrustados, paneles, menciones u otros bloques que ya tenga. Se avisa **antes de pedir la confirmación** (ver el flujo en `SKILL.md`). Si al releer aparece contenido de este tipo que no se había avisado, detenerse, avisarlo y pedir confirmación de nuevo.

## Formato markdown para Jira

Estos errores rompen el ticket:

- Los asteriscos de un dato enmascarado (`****`) se convierten en negrita. Escapar (`\*\*\*\*`) o describirlo con palabras.
- Los corchetes de marcadores (`[Nombre]`, `[[Fecha]]`) se interpretan como enlaces. Escapar (`\[Nombre\]`).
- Dentro de celdas de tabla no usar saltos de línea ni pipes sueltos; separar elementos con ` · `.
- Los links van como `[Ver en Figma](url)`. Nunca un node ID suelto.
- Listas anidadas: línea en blanco antes y cuatro espacios.
- Montos de ejemplo con su moneda local, según el perfil.

## Reescribir un Hand Off ya escrito

Cuando el usuario pide sumar una sección o corregir algo:

1. Leer la versión actual del destino. Puede haber sido editada a mano: respetar esas ediciones.
2. Aplicar solo el cambio pedido sobre esa versión.
3. Activar o desactivar la sección condicional correspondiente y actualizar la lista de "Secciones que no aplican" de la ficha.
4. Recalcular el estado de preparación y revisar las referencias cruzadas.
5. Si el cambio dejaría referencias colgantes, avisarlo y ofrecer el ajuste en lugar de reescribir todo.
6. Mostrar las diferencias, avisar del contenido que se puede perder, pedir confirmación y seguir los pasos de "Escribir".

## Cierre de cada escritura

Decir en pocas líneas:

- Qué se escribió y dónde, y que se releyó tras guardar.
- Que estado y asignación no cambiaron (o qué cambió y que no fue la skill).
- El estado de preparación calculado y los bloqueantes más importantes.
- Las secciones condicionales que se activaron u omitieron.
- Una sola pregunta de seguimiento.
