# Mini proyecto RAG — hoy
## Objetivo del día
Construir un demo RAG pequeño que responda preguntas solo con el artículo base de Taranis Black, y entender cada parte: chunk, embedding, búsqueda y generación.

## Corpus
Archivo del Mock Kit: `03_Marketing_Articulo_base_y_guia_de_tono.docx` / `.pdf`
Ruta: `workspace/goals/alura-latam-ai-builder-challenge/files/mock-kit/`

## Prompt para el agente arquitecto en Antigravity (copiar y pegar)

Quiero un mini proyecto RAG, solo como aprendizaje, con el artículo base de Taranis Black como único corpus.

Requisitos:
1. Usa solo el archivo `03_Marketing_Articulo_base_y_guia_de_tono` como fuente. No inventes datos fuera de ese artículo.
2. Divide el artículo en chunks pequeños, con título de sección en cada chunk.
3. Genera embeddings y guárdalos en una base vectorial local y simple (propón la más sencilla, sin servicios de pago).
4. Cuando pregunte, busca los 3 chunks más relevantes y pásalos como contexto al LLM.
5. El LLM debe responder solo con ese contexto. Si la respuesta no está en el artículo, debe decir que no está en el documento.
6. Cada respuesta debe citar de qué parte del artículo salió.
7. Deja un documento corto explicando, en español sencillo: qué es un chunk, qué es un embedding, qué hace la búsqueda vectorial y qué hace el LLM en este flujo.
8. No conectes nada a producción. Es un demo local de aprendizaje.

Preguntas de prueba:
- ¿Qué dice el artículo sobre ergonomía activa y ausentismo?
- ¿Qué impacto menciona en productividad y concentración?
- ¿Cuánto cuesta una silla ErgoPro? (esta NO debe responderla con el artículo, porque el precio está en el catálogo, no en el artículo base)

## Qué revisar al final (15 minutos)
- ¿Las respuestas citan el artículo o inventan?
- ¿La tercera pregunta se negó correctamente?
- ¿Puedes explicar en tus palabras qué es un chunk y qué es un embedding?

## Frases en inglés para hoy
1. I build a RAG system. It searches my documents first, then the model answers.
2. A chunk is a small piece of a document.
3. An embedding turns text into numbers, so we can search by meaning.
4. If the answer is not in the document, the system says so.
