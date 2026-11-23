# Mini proyecto RAG + inglés

Un demo local de RAG que responde solo con el artículo base de Taranis Black, con un plan de 5 días para poder explicarlo en inglés en entrevistas.

## Qué hace el proyecto

- Usa como único corpus el artículo base de Taranis Black (`03_Marketing_Articulo_base_y_guia_de_tono`).
- Divide el artículo en chunks pequeños, con el título de sección en cada chunk.
- Genera embeddings y los guarda en una base vectorial local y simple, sin servicios de pago.
- Al preguntar, busca los 3 chunks más relevantes y los pasa como contexto al LLM.
- El LLM responde solo con ese contexto y cita de qué parte del artículo salió.
- Si la respuesta no está en el artículo, el sistema dice que no está en el documento. No inventa datos.

## Preguntas de prueba

- ¿Qué dice el artículo sobre ergonomía activa y ausentismo?
- ¿Qué impacto menciona en productividad y concentración?
- ¿Cuánto cuesta una silla ErgoPro? (esta NO debe responderla con el artículo, porque el precio está en el catálogo, no en el artículo base)

## Plan de 5 días (30 min al día)

Ver `plan.md`: cada día, 15 minutos para construir el RAG en Antigravity y 15 minutos de inglés sobre justo lo que se construyó ese día.

- Día 1 — Chunks
- Día 2 — Embeddings y base vectorial
- Día 3 — Búsqueda y respuesta
- Día 4 — Prueba de fuego
- Día 5 — Cierre en inglés (presentación de 2 minutos)

## Frases en inglés

Ver `english-phrases.md`.

## Reglas

- Demo local de aprendizaje. Nada a producción.
- El artículo base es la única fuente. Nada del catálogo, nada de internet.
- Todo el contenido de Taranis Black pertenece al Mock Kit del Challenge AI Builder (ONE / Alura Latam). Este repositorio es un proyecto de aprendizaje, no un producto de Taranis Black.
