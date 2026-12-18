# Mercado Libre Reviews & Preguntas Scraper

Saca las opiniones y las preguntas de cualquier producto de Mercado Libre en Chile, Argentina, México, Colombia, Perú y Uruguay, y te las deja en una tabla lista para Excel, CSV, JSON o Google Sheets. Lo hice porque necesitaba leer lo que decían los compradores de varios productos sin copiar opiniones a mano.

Si prefieres verlo funcionando antes de probarlo, grabé un tutorial corto en video:

https://www.youtube.com/watch?v=gTivXLYODZY

No guarda nombres ni apodos de quienes opinan o preguntan.

![Formulario de entrada con la URL de un producto](https://raw.githubusercontent.com/ENER90/mercadolibre-reviews-scraper/main/docs/screenshots/01-input.png)

## Qué datos obtienes

| Campo | Ejemplo real | Para qué sirve |
|---|---|---|
| `rating` | `5` | Estrellas de 1 a 5 |
| `text` | "Bien producto. Bajos de buena calidad. Sonido agradable…" | El comentario completo |
| `date` | `2024-11-18T16:46:25Z` | Cuándo se escribió |
| `likes` | `7` | Cuánta gente lo marcó como útil |
| `photoCount` | `3` | Cuántas fotos subió el comprador |
| `title` / `objectId` | "audifonos bluetooth in ear tws buds10 master g" / `MLC37981310` | De qué producto es |
| `country` / `siteId` | `Chile` / `MLC` | De qué país |

Si activas las preguntas, cada una sale en su propia fila con `question`, `answer`, `questionDate`, `answerDate` y `status`.

![Tabla de opiniones reales](https://raw.githubusercontent.com/ENER90/mercadolibre-reviews-scraper/main/docs/screenshots/02-output-table.png)

## Países soportados

Chile (`MLC`), Argentina (`MLA`), México (`MLM`), Colombia (`MCO`), Perú (`MPE`) y Uruguay (`MLU`). El país sale de la URL o del ID; **Default country (site)** solo se usa cuando el ID es un número sin prefijo.

## Cuánto cuesta

Pagas US$1 por cada 1.000 resultados. Cada opinión o pregunta cuenta como un resultado. Si un producto no tiene opiniones no se cobra nada.

| Ejemplo | Resultados | Costo |
|---|---|---|
| 1 producto con 100 opiniones | 100 | US$0,10 |
| 20 productos × 50 opiniones | 1.000 | US$1,00 |
| 100 productos × (100 opiniones + 20 preguntas) | 12.000 | US$12,00 |

Con el plan gratis de Apify (US$5 de crédito al mes) te alcanza para unas 5.000 opiniones al mes. Si activas el análisis con IA se suman US$0,20 por cada 1.000 opiniones analizadas, y los tokens los paga tu propia key.

Como referencia, una ejecución real con 20 opiniones y el análisis con IA activado tardó 74 segundos.

## Cómo usarlo

1. Crea una cuenta gratis en Apify y abre este actor.
2. En **Product / listing URLs** pega la URL del producto. Sirve la de catálogo (`…/p/MLC37981310`) o la de la publicación (`articulo.mercadolibre.cl/MLC-…`). Si tienes IDs sueltos, ponlos en **Item / product IDs**.
3. En **Max reviews per product** elige cuántas opiniones quieres por producto. Empieza con 20 para probar.
4. Si los IDs son números sin prefijo, elige el país en **Default country (site)**.
5. Aprieta **Start**. Cuando termine, los resultados aparecen en la pestaña **Output**, y desde ahí los bajas como Excel o CSV.
6. Opcional: marca **Include questions & answers** para traer también las preguntas. Para eso necesitas tu propia app gratuita de Mercado Libre (Client ID y Secret).

## Ejemplo de entrada

```json
{
  "startUrls": [{ "url": "https://www.mercadolibre.cl/audifonos-bluetooth-in-ear-tws-buds10-master-g/p/MLC37981310" }],
  "country": "MLC",
  "maxReviews": 20,
  "includeQuestions": false
}
```

## Ejemplo de salida

```json
{
  "type": "review",
  "siteId": "MLC",
  "country": "Chile",
  "objectId": "MLC37981310",
  "isCatalogProduct": true,
  "title": "audifonos bluetooth in ear tws buds10 master g",
  "rating": 5,
  "text": "Bien producto. Bajos de buena calidad. Sonido agradable…",
  "date": "2024-11-18T16:46:25Z",
  "likes": 7,
  "photoCount": 3
}
```

## Resumen con IA (opcional)

Si no quieres leer 500 opiniones, activa **AI insights per product** y pega tu key de Gemini (es gratis en aistudio.google.com) o de OpenAI en **AI API key**. Al final te agrega una fila por producto con el porcentaje de opiniones positivas, los pros y contras que más se repiten, lo que piden los clientes, citas textuales y un resumen. El idioma lo eliges en **AI output language**.

![Resumen con IA de un producto](https://raw.githubusercontent.com/ENER90/mercadolibre-reviews-scraper/main/docs/screenshots/03-output-json.png)

## Para qué lo uso

- Antes de traer un producto para vender, reviso de qué se quejan los compradores de la competencia.
- Si ya vendo algo, sigo las opiniones para ver si un lote salió malo.
- Comparo dos o tres modelos parecidos según lo que dice la gente y no según la ficha.
- Junto las preguntas frecuentes para mejorar la descripción de mi publicación.

## Integraciones

- **Google Sheets, Make, Zapier y n8n:** usa la app oficial de Apify con "Run Actor" (`ener90/mercadolibre-reviews-questions`) y después "Get dataset items".
- **API:** un POST devuelve los resultados directo:

```bash
curl -X POST "https://api.apify.com/v2/acts/ener90~mercadolibre-reviews-questions/run-sync-get-dataset-items?token=TU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls":[{"url":"https://www.mercadolibre.cl/.../p/MLC37981310"}],"maxReviews":20}'
```

```python
from apify_client import ApifyClient
client = ApifyClient("TU_TOKEN")
run = client.actor("ener90/mercadolibre-reviews-questions").call(run_input={"itemIds": ["MLC37981310"], "maxReviews": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["rating"], item.get("text"))
```

- **Agentes de IA:** agrégalo a tu servidor [Apify MCP](https://mcp.apify.com) (Claude, ChatGPT, Cursor) y pídele "analiza las opiniones de este producto de Mercado Libre".

## Limitaciones

- Las URLs de tipo `/up/MLCU…` no tienen opiniones públicas. Abre la publicación y copia su URL (`…/MLC-123456789-…`) o la de catálogo (`…/p/MLC123`).
- Las preguntas salen de la API oficial de Mercado Libre, así que piden tu propia app (Client ID y Secret, o un access token). Las opiniones no piden nada.
- En productos de catálogo, las preguntas se traen de hasta **Max listings per catalog product** publicaciones, porque cada vendedor tiene las suyas.

## Preguntas frecuentes

**¿Necesito cuenta de Mercado Libre?** Para las opiniones no. Para las preguntas necesitas una app gratuita en developers.mercadolibre.com.

**¿Qué pasa si una URL está mala?** La ejecución no se cae: esa URL sale como una fila `type: "error"` que explica qué pasó, y el resto sigue. Esa fila cuenta como un resultado (US$0,001).

**¿Puedo correrlo todos los días?** Sí. Guarda el input como Task y ponle un Schedule.

**¿Es legal?** Solo saca datos públicos y no guarda datos personales. Revisa igual los términos de Mercado Libre y las leyes de tu país para tu caso.

## Combínalo con mis otros actores

**¿Quieres analizar estas opiniones con IA?** Si juntaste opiniones de muchos productos, o quieres mezclarlas con reseñas de otras fuentes, pásalas a [AI Review Insights](https://apify.com/ener90/ai-review-insights). En **Apify dataset IDs with reviews** elige el dataset de esta ejecución y pega tu key de Gemini u OpenAI. Te devuelve el sentimiento de cada opinión y, por producto, los pros y contras más repetidos, los temas, lo que piden los clientes y citas textuales, en el idioma que elijas. Si solo quieres el resumen de cada producto de Mercado Libre, el análisis con IA incluido en este actor ya lo hace en la misma ejecución.

**¿También quieres vigilar precios?** [Mercado Libre Price Tracker](https://apify.com/ener90/mercadolibre-seller-price-monitor) revisa las tiendas oficiales de Mercado Libre y, en cada ejecución, te entrega solo lo que cambió: precios, descuentos y productos nuevos o retirados. Lo programas una vez al día o cada hora y te avisa por email, Slack o webhook.

## Otros actores míos

- [Chile Real Estate](https://apify.com/ener90/chile-real-estate-scraper): propiedades de Portal Inmobiliario y TocToc.

---

# English version

# Mercado Libre Reviews & Questions Scraper

This **Mercado Libre reviews scraper** extracts product reviews and, optionally, questions and answers from Mercado Libre in six Latin American countries: Chile, Argentina, Mexico, Colombia, Peru and Uruguay. Each review comes with its star rating, full text, date, helpful votes and photo count, ready to export to Excel, CSV, JSON or Google Sheets. It works with catalog URLs (`…/p/MLC…`) and listing URLs, and it does not store reviewer names or nicknames.

Short video tutorial (in Spanish, the steps are the same):

https://www.youtube.com/watch?v=gTivXLYODZY

![Input form with a product URL](https://raw.githubusercontent.com/ENER90/mercadolibre-reviews-scraper/main/docs/screenshots/01-input.png)

## What you get

| Field | Real example | What it is |
|---|---|---|
| `rating` | `5` | Stars, 1 to 5 |
| `text` | "Bien producto. Bajos de buena calidad. Sonido agradable…" | Full review text |
| `date` | `2024-11-18T16:46:25Z` | When it was written |
| `likes` | `7` | How many people marked it as helpful |
| `photoCount` | `3` | Photos uploaded by the buyer |
| `title` / `objectId` | "audifonos bluetooth in ear tws buds10 master g" / `MLC37981310` | Which product it belongs to |
| `country` / `siteId` | `Chile` / `MLC` | Which country |

With questions enabled, each question is a separate row with `question`, `answer`, `questionDate`, `answerDate` and `status`.

![Table of real reviews](https://raw.githubusercontent.com/ENER90/mercadolibre-reviews-scraper/main/docs/screenshots/02-output-table.png)

## Supported countries

Chile (`MLC`), Argentina (`MLA`), Mexico (`MLM`), Colombia (`MCO`), Peru (`MPE`) and Uruguay (`MLU`). The country is detected from the URL or ID; **Default country (site)** is only used for bare numeric IDs.

## How much it costs

US$1 per 1,000 results. Each review or question counts as one result. Products with no reviews cost nothing.

| Example | Results | Cost |
|---|---|---|
| 1 product with 100 reviews | 100 | US$0.10 |
| 20 products × 50 reviews | 1,000 | US$1.00 |
| 100 products × (100 reviews + 20 questions) | 12,000 | US$12.00 |

The Apify free plan (US$5 of monthly credit) covers about 5,000 reviews a month. The optional AI insights add US$0.20 per 1,000 reviews analyzed, and your own Gemini or OpenAI key pays for the tokens.

As a reference, a real run with 20 reviews and AI insights on took 74 seconds.

## How to use it

1. Create a free Apify account and open this Actor.
2. In **Product / listing URLs**, paste the product URL: a catalog URL (`…/p/MLC37981310`) or a listing URL (`articulo.mercadolibre.cl/MLC-…`). If you have IDs, put them in **Item / product IDs**.
3. Set **Max reviews per product**. Start with 20 to try it.
4. If your IDs are bare numbers without a prefix, pick the country in **Default country (site)**.
5. Click **Start**. Results appear in the **Output** tab, where you can download them as Excel or CSV.
6. Optional: turn on **Include questions & answers**. This needs your own free Mercado Libre app (Client ID and Secret).

## Input example

```json
{
  "startUrls": [{ "url": "https://www.mercadolibre.cl/audifonos-bluetooth-in-ear-tws-buds10-master-g/p/MLC37981310" }],
  "country": "MLC",
  "maxReviews": 20,
  "includeQuestions": false
}
```

## Output example

```json
{
  "type": "review",
  "siteId": "MLC",
  "country": "Chile",
  "objectId": "MLC37981310",
  "isCatalogProduct": true,
  "title": "audifonos bluetooth in ear tws buds10 master g",
  "rating": 5,
  "text": "Bien producto. Bajos de buena calidad. Sonido agradable…",
  "date": "2024-11-18T16:46:25Z",
  "likes": 7,
  "photoCount": 3
}
```

## AI summary (optional)

If you don't want to read 500 reviews, turn on **AI insights per product** and paste your Gemini key (free at aistudio.google.com) or OpenAI key in **AI API key**. The Actor adds one row per product with the share of positive reviews, the most repeated pros and cons, what customers ask for, real quotes and a summary. Choose the language in **AI output language**.

![AI summary of a product](https://raw.githubusercontent.com/ENER90/mercadolibre-reviews-scraper/main/docs/screenshots/03-output-json.png)

## Use cases

- **Competitor research:** see what buyers complain about before sourcing a product to sell on Mercado Libre.
- **Product monitoring:** follow reviews of your own listings to spot a bad batch.
- **Product comparison:** compare similar models by what customers say, not by the spec sheet.
- **Listing copy:** collect frequent questions to improve your product description.
- **LATAM e-commerce sentiment:** export Spanish-language reviews for sentiment analysis, voice-of-customer reports or LLM/RAG datasets.

## Integrations

- **Google Sheets, Make, Zapier and n8n:** use the official Apify app with "Run Actor" (`ener90/mercadolibre-reviews-questions`), then "Get dataset items".
- **API:** one POST returns the results directly:

```bash
curl -X POST "https://api.apify.com/v2/acts/ener90~mercadolibre-reviews-questions/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls":[{"url":"https://www.mercadolibre.cl/.../p/MLC37981310"}],"maxReviews":20}'
```

```python
from apify_client import ApifyClient
client = ApifyClient("YOUR_TOKEN")
run = client.actor("ener90/mercadolibre-reviews-questions").call(run_input={"itemIds": ["MLC37981310"], "maxReviews": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["rating"], item.get("text"))
```

- **AI agents:** add it to your [Apify MCP](https://mcp.apify.com) server (Claude, ChatGPT, Cursor) and ask "analyze the reviews of this Mercado Libre product".

## Limitations

- `/up/MLCU…` URLs have no public reviews. Open the listing and copy its URL (`…/MLC-123456789-…`) or the catalog URL (`…/p/MLC123`).
- Questions come from the official Mercado Libre API, so they need your own app (Client ID and Secret, or an access token). Reviews need nothing.
- For catalog products, questions are fetched from up to **Max listings per catalog product** listings, because each seller has its own questions.

## FAQ

**Do I need a Mercado Libre account?** Not for reviews. For questions you need a free app at developers.mercadolibre.com.

**What happens with a bad URL?** The run doesn't fail: that URL becomes a `type: "error"` row explaining what happened, and the rest continues. That row counts as one result (US$0.001).

**Can I run it every day?** Yes. Save the input as a Task and add a Schedule.

**Is it legal?** It only collects public data and stores no personal data. Check Mercado Libre's terms and your local laws for your use case.

## Combine it with my other Actors

**Want to analyze these reviews with AI?** If you collected reviews from many products, or want to mix them with reviews from other sources, send them to [AI Review Insights](https://apify.com/ener90/ai-review-insights). Pick this run's dataset in **Apify dataset IDs with reviews** and add your Gemini or OpenAI key. You get sentiment for each review and, per product, the top pros and cons, themes, feature requests and real quotes, in the language you choose. If you only need a summary per Mercado Libre product, the AI insights built into this Actor already do that in the same run.

**Want to track prices too?** [Mercado Libre Price Tracker](https://apify.com/ener90/mercadolibre-seller-price-monitor) checks Mercado Libre official stores and, on each run, outputs only what changed: prices, discounts, and new or removed listings. Schedule it daily or hourly and get alerts by email, Slack or webhook.

## More from me

- [Chile Real Estate Scraper](https://apify.com/ener90/chile-real-estate-scraper): property listings from Portal Inmobiliario and TocToc.
