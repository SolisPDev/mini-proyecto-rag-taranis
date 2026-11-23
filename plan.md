# Plan: Mini proyecto RAG + inglés (plus)

**Meta:** terminar el demo RAG de Taranis Black y, a la vez, poder explicarlo en inglés en una entrevista.
**Nivel:** básico. **Dedicación:** 30 minutos al día. **Duración:** 5 días.
**Regla:** cada día se construye algo del RAG y se practica en inglés justo lo que se construyó. Nada de inglés general: solo lo del proyecto.

## Cómo se reparten los 30 minutos cada día
- **15 min — construir:** un paso del RAG en Antigravity, con el prompt del mini proyecto.
- **15 min — inglés:** leer en voz alta las frases del día, responder una pregunta en inglés sobre lo que se hizo, y escribir 2 líneas en inglés en el documento del proyecto.

## Día 1 — El corpus y los chunks
**Construir:** cargar solo el artículo base de Taranis Black y dividirlo en chunks pequeños, con el título de sección en cada chunk.
**Inglés del día:**
- *A chunk is a small piece of a document.*
- *I split the document into small chunks.*
- Pregunta para responder: *What is a chunk?* → *A chunk is a small piece of a document. It has a title, and the system searches it.*

## Día 2 — Embeddings y base vectorial
**Construir:** generar embeddings y guardarlos en una base vectorial local y simple, sin servicios de pago.
**Inglés del día:**
- *An embedding turns text into numbers, so we can search by meaning.*
- *I store the embeddings in a local vector database.*
- Pregunta para responder: *What is an embedding?* → *An embedding turns text into numbers. The system uses it to search by meaning, not by word.*

## Día 3 — Búsqueda y respuesta
**Construir:** al preguntar, buscar los 3 chunks más relevantes y pasarlos como contexto al LLM. El LLM responde solo con ese contexto y cita la parte del artículo.
**Inglés del día:**
- *I build a RAG system. It searches my documents first, then the model answers.*
- *If the answer is not in the document, the system says so.*
- Pregunta para responder: *How does your RAG system work?* → *It searches my documents first, then the model answers only with that context.*

## Día 4 — Prueba de fuego
**Construir:** correr las 3 preguntas de prueba y revisar: ¿citan el artículo o inventan? La tercera (precio de la ErgoPro) debe negarse, porque el precio está en el catálogo, no en el artículo.
**Inglés del día:**
- *The price is not in the article. It is in the catalog.*
- *The system refused the question, because the answer is not in the document.*
- Pregunta para responder: *What happens when the answer is not in the document?* → *The system says so. It does not invent data.*

## Día 5 — Cierre en inglés
**Construir:** dejar el documento corto en español sencillo explicando chunk, embedding, búsqueda vectorial y qué hace el LLM, y una versión de 5 líneas en inglés.
**Inglés del día — presentación final (leer en voz alta, 2 minutos):**
> *I built a small RAG demo. I used one document: the Taranis Black article. I split it into chunks. I created embeddings and stored them in a local vector database. When I ask a question, the system searches the three best chunks and the model answers only with that context. If the answer is not in the document, the system says so.*

**Pregunta de entrevista para cerrar:**
- *Tell me about a recent project.* → *I built a small RAG demo with the Taranis Black article. It searches my documents first, and it answers only with that context.*

## Reglas del plan
- Todo en Antigravity, demo local, nada a producción.
- El artículo base es la única fuente del RAG. Nada del catálogo, nada de internet.
- Si un día no se puede construir, se practica solo el inglés de ese día con las frases, y se sigue al día siguiente sin saltarse el paso.
- Al terminar los 5 días, Antonio me cuenta qué explicó el agente y qué frase le costó más, y seguimos con entrevistas: presentarse, experiencia end-to-end y ETL artesanal.
