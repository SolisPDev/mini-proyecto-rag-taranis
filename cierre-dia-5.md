# Mini proyecto RAG — Día 5: documento de cierre

Documento de cierre del 26 nov 2026, con los resultados reales del trabajo en Antigravity.

## Qué es el sistema (español sencillo)

Un demo local de RAG con un solo documento: el artículo base de Taranis Black
(`03_Marketing_Articulo_base_y_guia_de_tono.docx`).
El sistema busca primero en ese documento y responde solo con lo que dice ahí.
Si la respuesta no está en el documento, dice que no está y no inventa nada.

## Cómo funciona, en 5 pasos

1. **Leer el artículo.** El arquitecto leyó completo el artículo base y devolvió
   un resumen de 5 líneas: LER/DORT, conforto pasivo vs. ergonomía activa
   (ErgoPro), alternancia Sit-Stand (SmartDesk), cabinas Taranis Silence (32 dB),
   ROI y norma NR-17, y los 4 pilares de tono.
2. **Dividirlo en fragmentos (chunks).** 9 fragmentos por tema, sin mezclar temas:
   1) presentación, 2) LER/DORT, 3) ErgoPro, 4) SmartDesk, 5) Silence,
   6) ROI/NR-17, 7) los 4 pilares, 8) matriz cómo habla / cómo nunca habla,
   9) directrices por canal. Los fragmentos 3–6 quedaron de 2 párrafos porque
   cada sección del artículo es corta; se aceptaron así.
3. **Generar embeddings.** Un embedding convierte el texto en números para
   buscar por significado, no por palabra.
4. **Guardar en una base vectorial local.** Se guardaron **9 vectores**,
   uno por fragmento, con título y rango de párrafos.
5. **Buscar y responder solo con los fragmentos.** Al preguntar, el sistema
   busca los 3 fragmentos más parecidos y responde solo con ellos, citando
   título y número de fragmento.

## La prueba de fuego (Día 4, 26 nov 2026)

Pregunta: *¿Cuánto cuesta la silla ErgoPro?*

Fragmentos recuperados:
- #3 ErgoPro — similitud 0.5357
- #4 SmartDesk — similitud 0.2637
- #8 Matriz cómo habla — similitud 0.2477

Respuesta del sistema: **"No está en el artículo base. No puedo responder esa
pregunta con los fragmentos disponibles sin inventar información."**

Resultado: **pasó**. Recuperó el fragmento correcto primero y aun así se negó,
porque el precio está en el catálogo, no en el artículo base. Eso es el corazón
del RAG: responder solo con la fuente.

## Presentación en inglés — 2 minutos (leer en voz alta)

> I built a small RAG demo. I used one document: the Taranis Black article.
> I split it into nine chunks, by topic. I created embeddings and stored nine
> vectors in a local vector database. When I ask a question, the system searches
> the three best chunks and the model answers only with that context. I tested
> it with a question about the price of the ErgoPro chair. The system refused
> to answer, because the price is not in the article. It is in the catalog.

Pregunta de entrevista — *Tell me about a recent project:*

> I built a small RAG demo with the Taranis Black article. It searches my
> documents first, and it answers only with that context. If the answer is not
> in the document, the system says so. It does not invent data.

Frases del día (Día 5, del plan):
- *The price is not in the article. It is in the catalog.*
- *The system refused the question, because the answer is not in the document.*

## Siguiente paso

Revisar el repositorio completo (`github.com/SolisPDev/mini-proyecto-rag-taranis`)
antes de publicar el post en LinkedIn.
