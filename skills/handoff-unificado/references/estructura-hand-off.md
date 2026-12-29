# Estructura del Hand Off unificado

Plantilla de las 15 secciones (0 a 14). La numeración es fija. Las secciones **Fijas** siempre aparecen; las **Condicionales** se omiten si no aplican y se anotan en la ficha.

Convención de estado en todas las tablas: `Definido` · `Por confirmar` · `No extraído` · `No definido` · `No aplica`.

## Contenido

- Encabezado del documento
- 0. Ficha y estado de preparación
- 1. Alcance
- 2. Diferencias respecto a lo existente
- 3. Pantallas, estados y assets
- 4. Componentes del DS (condicional)
- 5. Textos
- 6. Colores y tokens
- 7. Medidas, layout y responsive
- 8. Interacción y motion (condicional)
- 9. Reglas de negocio
- 10. Criterios de aceptación
- 11. Accesibilidad (condicional)
- 12. Datos, dependencias y analytics (condicional)
- 13. Pendientes y discrepancias
- 14. Equipo y recursos
- Lectura de Figma
- Variaciones por tipo de módulo
- Lista de verificación final

---

## Encabezado del documento

`## Hand Off — <Nombre del módulo> (<Marca/país> · <Fase si aplica>)`

Cada sección se titula con `###` y su número.

## 0. Ficha y estado de preparación (Fija)

| Campo | Valor |
| --- | --- |
| Módulo | Nombre del módulo y qué entrega |
| Marca / mercado | Del perfil |
| Dispositivos | Desktop · Mobile · otros |
| Tarea / HU | Claves de los tickets. Si no hay HU, "Sin HU asociada" |
| Figma | Link a la sección vigente |
| Verificado contra Figma | Fecha de la lectura. Si no se leyó el Figma: "No verificado; textos y colores tomados del ticket (actualizado el DD/MM/AAAA)" |
| Perfil de proyecto | Nombre del perfil, o "Sin perfil" |
| Secciones que no aplican | Números y motivo de una línea, o "Ninguna" |
| Pendientes | Total · de los cuales bloqueantes (se cuentan desde la sección 13) |
| Estado de preparación | Listo para dev / Listo con pendientes / No listo para dev |

Regla de cálculo del estado: sin filas en la 13 → Listo para dev. Filas sin bloqueantes → Listo con pendientes. Al menos una bloqueante → No listo para dev.

## 1. Alcance (Fija)

Dos párrafos cortos como máximo:

1. Qué entrega este Hand Off, para qué dispositivos y en qué fase.
2. Qué queda fuera o es solo contexto (pantallas previas que no se rediseñan) y de dónde salen las reglas.

Si no hay HU, decirlo aquí en una línea.

## 2. Diferencias respecto a lo existente (Fija)

Viñetas. Una por cambio. Tres tipos, en este orden:

- **Cambia:** lo que se agrega o modifica.
- **No cambia:** lo que se mantiene y el lector podría dudar.
- **Se descarta:** lo que el Figma muestra pero queda fuera de alcance ("no se implementa").

Nombrar la referencia (ticket anterior, versión, otro país). Si no hay referencia, escribir "Módulo nuevo".

## 3. Pantallas, estados y assets (Fija)

Tabla principal, una fila por estado:

| Estado | Desktop | Mobile |
| --- | --- | --- |
| Inicial | [Ver en Figma](url) | [Ver en Figma](url) |
| Con selección / con error / carga / vacío | ... | ... |
| Éxito / error de servicio | Definido en `<ticket>` o "No definido" | Ídem |

- Los estados que faltan por diseñar se listan con Estado "No definido" y pasan a la sección 13.
- Si el flujo tiene pantallas previas que son solo contexto, agregar una segunda tabla rotulada **Contexto (flujo existente, solo contexto)** con las mismas columnas.
- Enlace al diagrama de flujo si existe.
- Notas del Figma para desarrollo: copiarlas como viñetas, citando que son notas del Figma.

## 4. Componentes del DS (Condicional)

Activar si el módulo reutiliza componentes con props ocultas, o necesita uno nuevo o modificado.

| Elemento | Componente (biblioteca) | Observación | Estado |
| --- | --- | --- | --- |
| Opción de motivo (×6) | Nombre del componente con [link] | Variantes y estados usados; si hay props ocultas, decirlo | Por confirmar |

Debajo, tres viñetas:

- **Nuevos:** lista, o "ninguno confirmado".
- **Modificados:** qué cambia respecto al DS.
- **Por confirmar:** si el uso es válido o necesita variante propia, y quién decide.

## 5. Textos (Fija)

Transcribir el copy de interfaz **tal cual**, en el idioma del mercado.

| Elemento | Texto | Estado |
| --- | --- | --- |
| Título | "..." | Definido |
| Descripción | "..." | Definido (dato variable viene del sistema) |
| Botón primario / secundario | "..." | Definido |
| Error del campo / banner / toast | "..." | Definido / Por confirmar |

Reglas:

- Una fila por elemento y estado. Si varios estados comparten un texto, indicarlo en la fila.
- Datos variables (correo enmascarado, monto, nombre): decir que son ejemplo y de dónde vienen.
- Si el contenido viene de un CMS: límite de caracteres, cantidad máxima y si hay texto libre.
- Si el contenido es solo de un mercado, decirlo.
- Los textos de capa del Figma que difieren del copy renderizado no se resuelven: van a la sección 13.

## 6. Colores y tokens (Fija)

Aclaración inicial de una línea: biblioteca de referencia, colección, modo en que se resolvieron los valores y cómo se obtuvieron ("resueltos desde variables" o "tomados del ticket, no leídos como variables vivas").

| Token | Hex | Uso / estados | Estado |
| --- | --- | --- | --- |
| Nombre exacto del token | #RRGGBB | Dónde se usa y en qué estado | Definido |

- Los componentes se implementan con el token, no con el hex directo.
- Un token con valor distinto entre ticket y DS → Por confirmar y a la sección 13.
- Colores sin token asociado: agrupar en una fila "Sin atribuir" con Estado "Por confirmar".
- No incluir colores de pantallas previas que son solo contexto.
- Agrupar en sub-tablas con título en negrita cuando haya grupos claros (por ejemplo "Feedback de error").

## 7. Medidas, layout y responsive (Fija)

| Propiedad | Valor | Estado |
| --- | --- | --- |
| Contenedor en Desktop | Tipo y ancho | Definido (nota del Figma) |
| Contenedor en Mobile | Tipo y ancho | Definido |
| Tamaño de elementos clave | Ancho × alto | Definido |
| Grilla del DS | Columnas / gutter / margen por dispositivo | Definido |
| Breakpoints | Valores en px | No definido |
| Tipografía | Familia, tamaño, peso por elemento | No extraído |
| Espaciados y radios | Valores | No extraído |

Si el ticket solo trae dimensiones, escribirlo al inicio y dejar el resto como "No extraído". No inventar valores.

## 8. Interacción y motion (Condicional)

Activar si hay selección, transiciones, animación o comportamiento que no se deduce de los estados.

| Evento | Respuesta visual | Estado |
| --- | --- | --- |
| Tocar una opción | Se marca y se desmarca la anterior | Definido |
| Cerrar el panel | Qué ocurre con lo ingresado | Definido |
| Apertura y cierre | Animación, duración, easing | No definido |
| Bloqueo de scroll / backdrop | Comportamiento | No definido |

Aquí va **cómo responde la interfaz**. Lo que decide el sistema (qué se guarda, cuándo continúa el flujo) va en la sección 9.

## 9. Reglas de negocio (Fija)

Un solo lugar para el comportamiento.

| # | Regla | Fuente | Estado |
| --- | --- | --- | --- |
| R1 | Redactada como hecho verificable | HU / nota del Figma / diagrama / UX / documento de reglas | Definido |

- Citar siempre la fuente. Marcar "Confirmado por <rol>" cuando el usuario lo validó en el chat.
- Una regla que el diseño contradice no se resuelve aquí: se registra la regla vigente y el conflicto va a la sección 13.
- Si el flujo continúa en otro módulo, decir "fuera de este alcance" y nombrar dónde sigue.

## 10. Criterios de aceptación (Fija)

- **Con HU:** enlazar a los criterios de la HU y listar aquí solo los derivados del Figma que la HU no cubre. No duplicar.
- **Sin HU:** derivarlos de la sección 9 y decirlo ("este Hand Off no tiene HU; se derivan de las reglas").

Formato, uno por comportamiento verificable:

> **CA1.** Dado `<contexto>`, cuando `<acción>`, entonces `<resultado observable>`.

Cubrir como mínimo: camino feliz, cada estado de error definido, cada límite (intentos, tiempos, longitud) y qué **no** debe ocurrir (por ejemplo, que no se muestre un modal de éxito).

## 11. Accesibilidad (Condicional, casi siempre aplica)

| Requisito | Detalle | Estado |
| --- | --- | --- |
| Estructura semántica | Por ejemplo, grupo de opciones con la pregunta como etiqueta del grupo | Por confirmar |
| Foco y teclado | Orden de foco, navegación, foco al abrir y al cerrar | No definido |
| Estados sin depender solo del color | Cómo se distingue selección, error y deshabilitado | Por confirmar |
| Contraste | Pares de color a validar (remite a la sección 6) | Por confirmar |
| Lectores de pantalla | Anuncio de errores y cambios dinámicos | No definido |

Si ni el ticket ni el Figma dicen nada, escribirlo: "Sin definiciones en el ticket ni en las notas del Figma" y dejar las filas como "No definido". No omitir la sección en silencio.

## 12. Datos, dependencias y analytics (Condicional)

| Tema | Detalle | Estado |
| --- | --- | --- |
| Origen del contenido | CMS, servicio, sistema | Definido |
| Qué se guarda y cuándo | Evento que dispara el guardado | Por confirmar |
| Endpoint y payload | Contrato | No definido |
| Error al guardar | Comportamiento | No definido |
| Eventos de analytics | Nombre, disparador, parámetros | No definido |

Marcar como "No definido" lo que las fuentes no dicen; no proponer nombres de evento ni endpoints.

## 13. Pendientes y discrepancias (Fija)

| # | Pendiente | Sección afectada | ¿Bloquea dev? | Responsable | Fuente |
| --- | --- | --- | --- | --- | --- |
| 1 | Hecho comprobable + decisión por tomar | Número | Sí / No | Rol o "Por asignar" | Ticket / frame / documento |

- Orden: bloqueantes primero.
- Cada "Por confirmar", "No extraído" y "No definido" de las otras secciones tiene su fila aquí.
- Sin pendientes: "Sin pendientes al momento de la entrega". Esto solo es válido si **ninguna** tabla del documento tiene un estado pendiente.
- Incluir las discrepancias entre fuentes (HU contra Figma, Figma contra Figma, Figma contra reglas) y los problemas de calidad del archivo.

Ejemplos de redacción:

- Bueno: "El copy del aviso dice que los beneficios terminan de inmediato; el documento de reglas indica que se mantienen hasta fin del período. Confirmar a qué caso corresponde este flujo."
- Malo: "Revisar el copy del aviso."

## 14. Equipo y recursos (Fija)

Equipo:

| Rol | Nombre | Responsabilidad |
| --- | --- | --- |
| UX | | Definición de flujo, estados y Hand Off |
| BA | | Reglas y criterios del módulo |
| PO | | Definiciones de negocio |
| TL | | Implementación |

Recursos:

| Recurso | Referencia |
| --- | --- |
| Tarea / HU | Claves |
| Figma | [Ver en Figma](url) |
| Biblioteca de componentes | Link |
| Biblioteca de tokens | Link |
| Documento de reglas | Nombre del archivo |

Los nombres salen del ticket y del perfil. Si un rol no está asignado, escribir "Sin asignar".

---

## Lectura de Figma

Todo acceso es de solo lectura.

1. **Resolver la sección vigente.** Los links de la HU se rompen cuando se reconstruye una sección. Si un node ID no existe, listar las secciones de la página y usar la vigente; informar que los links quedaron desactualizados.
2. **Recorrer subsecciones.** Los estados de error suelen estar en una subsección propia.
3. **Textos por frame.** Extraer los visibles ordenados por posición. Separar los comunes de los propios de cada estado. Leer completos los textos de modales.
4. **Colores resueltos.** Leer el valor del token en el modo del perfil, no solo el color pintado. Detectar nodos en el modo equivocado y fills sin variable.
5. **Componentes.** Anotar el componente del DS de cada elemento y si usa props ocultas.
6. **Medidas.** Ancho y alto de contenedor y de elementos clave, por dispositivo.
7. **Screenshot** de los frames dudosos.
8. **Notas.** Copiar las notas para desarrollo. Si una nota es de un widget que no se puede leer, decirlo y pedir revisión manual.
9. **Registrar la fecha** de la verificación en la ficha.

## Variaciones por tipo de módulo

| Tipo de módulo | Secciones que suelen activarse | Qué cuidar |
| --- | --- | --- |
| Modal o panel con formulario | 4, 8, 11, 12 | Estados de error, foco, límites de intentos |
| Pantalla de listado o detalle | 4, 8, 12 | Estados vacío, carga y error de servicio |
| Cambio solo visual (copy, color) | Ninguna condicional | Diferencias muy claras y tabla de tokens o textos |
| Flujo multipantalla | 4, 8, 12 | Mapa de pantallas, contexto previo, dónde continúa |
| Contenido desde CMS | 12 | Límites de caracteres y de cantidad, alcance por mercado |

## Lista de verificación final

Antes de mostrar o publicar:

- [ ] Las secciones fijas están presentes y en el orden 0 a 14.
- [ ] Las condicionales omitidas figuran en la ficha con su motivo.
- [ ] Todo estado pendiente tiene su fila en la sección 13.
- [ ] El contador y el estado de preparación de la ficha coinciden con la 13.
- [ ] Las referencias cruzadas apuntan a secciones que existen.
- [ ] La fecha de verificación contra Figma está escrita (o dice que no hubo verificación).
- [ ] Cada regla y cada texto citan o dejan clara su fuente.
- [ ] Los criterios de aceptación cubren camino feliz, errores y límites.
- [ ] No hay node IDs sueltos, solo links con etiqueta.
- [ ] No hay marcadores de imagen genéricos ni valores inventados.
- [ ] El formato es compatible con el destino (en Jira: asteriscos y corchetes escapados).
