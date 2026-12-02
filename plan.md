# Plan: Mini proyecto RAG

**Meta:** terminar el demo RAG de Taranis Black.
**Dedicación:** 30 minutos al día. **Duración:** 5 días.
**Regla:** cada día se construye un paso del RAG.

## Día 1 — El corpus y los chunks
**Construir:** cargar solo el artículo base de Taranis Black y dividirlo en chunks pequeños, con el título de sección en cada chunk.

## Día 2 — Embeddings y base vectorial
**Construir:** generar embeddings y guardarlos en una base vectorial local y simple, sin servicios de pago.

## Día 3 — Búsqueda y respuesta
**Construir:** al preguntar, buscar los 3 chunks más relevantes y pasarlos como contexto al LLM. El LLM responde solo con ese contexto y cita la parte del artículo.

## Día 4 — Prueba de fuego
**Construir:** correr las 3 preguntas de prueba y revisar: ¿citan el artículo o inventan? La tercera (precio de la ErgoPro) debe negarse, porque el precio está en el catálogo, no en el artículo.

## Día 5 — Cierre
**Construir:** dejar el documento corto en español sencillo explicando chunk, embedding, búsqueda vectorial y qué hace el LLM.

## Reglas del plan
- Todo en Antigravity, demo local, nada a producción.
- El artículo base es la única fuente del RAG. Nada del catálogo, nada de internet.
- Si un día no se puede construir, se sigue al día siguiente sin saltarse el paso.
