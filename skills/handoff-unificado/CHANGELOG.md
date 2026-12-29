# Changelog de handoff-unificado

Versionado semántico: **mayor** si cambia la estructura del Hand Off o las reglas de escritura; **menor** si se agrega capacidad; **parche** para correcciones. Antes de 1.0.0 la versión es candidata.

## 0.2.0 (candidata) - 2026-12-29

Evolución de 0.1.0. Mantiene las 15 secciones, los 5 estados y el flujo.

### Cambia el comportamiento
- Escribir requiere siempre dos pasos: borrador o diferencias y confirmación posterior. Antes, "escribe" o "publica" bastaban.
- "Listo para dev" solo cuando la sección 13 no tiene filas; antes se superponía con "Listo con pendientes".
- Los pedidos sobre historias de usuario se derivan a `user-story-builder` en vez de asumirse como Hand Off.
- Aviso antes de reemplazar una descripción con imágenes, adjuntos o paneles.

### Agrega
- Comportamiento sin Jira, sin Figma, sin perfil o sin poder releer el destino.
- Distinción entre aprobación solicitada y recibida.
- "Ajustes sugeridos a la HU" bajo la sección 13, fuera del contador.
- Perfil externo (adjunto o del proyecto) con prioridad; el perfil no puede relajar los límites.
- Perfil: tono, formatos locales, esquema de tokens y fecha de verificación.
- `references/lectura-figma.md`, con conocimiento técnico tomado de la versión antigua (handoff-ux), sin sus scripts.
- `references/publicacion-jira.md`, con ejemplos opcionales de llamadas.
- Entradas y salidas, y campo `compatibility`.

### Corrige
- La descripción decía 9 secciones fijas y 6 condicionales; son 11 y 4.
- Reglas repetidas entre `SKILL.md` y la plantilla.
- Ejemplos con sabor a un producto concreto.

### Quita
- La explicación histórica de los dos enfoques de origen.

## 0.1.0

Versión de origen: estructura unificada de 15 secciones.
