# NutriSnap — AI Meal Nutrition Analyzer

A lightweight, static web app that analyzes a meal from an image and shows a clean nutrition summary. It connects to an n8n workflow that uses an AI model (Google Gemini via n8n’s LangChain nodes) to identify food items and estimate macronutrients and calories.

## What’s inside

- Frontend (static)
  - `index.html` — Landing page (no analyzer UI here). Buttons link to the upload page.
  - `upload.html` — Image upload + preview + Analyze. Posts the image to your n8n webhook.
  - `analysis.html` — Renders totals, per-macro pie charts, detected item names, and the uploaded image.
  - `styles.css` — Theme and component styles (gradients, rings, animations, inputs, etc.).
  - `app.js` — All client logic (upload flow, webhook call, session storage, analysis rendering).

- Backend (n8n)
  - Webhook endpoint accepts multipart image uploads and forwards the image to an AI Agent.
  - AI Agent uses a Chat Model (Google Gemini) and a Structured Output Parser to return JSON with totals and per-item estimates.
  - Responds to the webhook with the structured JSON payload that the frontend uses directly.

## Page flow

Landing → Upload → Analysis

1) Landing (`index.html`)
   - CTA buttons link to `upload.html`.

2) Upload (`upload.html`)
   - Accepts JPG/PNG up to 5MB.
   - Shows a preview and an Analyze button.
   - On Analyze, sends `multipart/form-data` with a field named `image` to the n8n webhook.
   - Stores the preview and the response in `sessionStorage`.
   - Redirects to `analysis.html`.

3) Analysis (`analysis.html`)
   - Loads structured results from `sessionStorage`.
   - Shows uploaded image, totals (protein/carbs/fat/calories), and three mini pie charts (one per macro).
   - Lists detected items with their names, quantities, and macro grams.
   - Shows a meal-level name (prefers API-provided name → uploaded file name → first item name).

## Data contract (frontend ⇄ n8n)

Frontend expects a JSON array of n8n items, where the first item’s `output` has:

```
{
  "status": "success",
  "food": [
    { "name": string, "quantity": string, "calories": number, "protein": number, "carbs": number, "fat": number },
    // ...more items
  ],
  "total": { "calories": number, "protein": number, "carbs": number, "fat": number },
  // Optional (if your Agent provides it): mealName | meal_name | name | title | dish | foodName | food_name
}
```

In `app.js`, we read it as `const result = data[0]?.output;` and render the UI based on `result.total` and `result.food`.

## n8n workflow (backend)

Here’s the workflow you provided (can be imported into n8n). It creates a POST webhook at `/webhook/meal_ai`, routes the image to an AI Agent (Gemini), parses the output to a fixed JSON shape, then replies to the request:

```json
{
  "name": "meal analysis agent",
  "nodes": [
    {
      "parameters": { "httpMethod": "POST", "path": "meal_ai", "responseMode": "responseNode", "options": {} },
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.1,
      "position": [0, 0],
      "id": "0d1a9853-33fc-4155-876c-bdc21a00e598",
      "name": "Webhook",
      "webhookId": "dfa243d6-1581-406b-9a24-b670eac8a4e5"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=Analyze the dish in this image and provide a detailed nutritional breakdown, including estimated calories, macronutrients (protein, carbs, fats), and any notable micronutrients or health considerations.",
        "hasOutputParser": true,
        "options": { "passthroughBinaryImages": true }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 2.2,
      "position": [208, 0],
      "id": "dcc92c6d-32f0-4efe-8f1d-4bd9a0d03842",
      "name": "AI Agent"
    },
    {
      "parameters": { "options": {} },
      "type": "@n8n/n8n-nodes-langchain.lmChatGoogleGemini",
      "typeVersion": 1,
      "position": [80, 208],
      "id": "344054f0-0ac1-472f-903b-39d477ca4397",
      "name": "Google Gemini Chat Model",
      "credentials": { "googlePalmApi": { "id": "7UjBTNFtwu9M9nSa", "name": "Google Gemini(PaLM) Api account" } }
    },
    {
      "parameters": {
        "jsonSchemaExample": "{\n  \"status\": \"success\",\n  \"food\": [\n    {\n      \"name\": \"Grilled Chicken Breast\",\n      \"quantity\": \"150g\",\n      \"calories\": 240,\n      \"protein\": 45,\n      \"carbs\": 0,\n      \"fat\": 5\n    },\n    {\n      \"name\": \"Steamed Broccoli\",\n      \"quantity\": \"100g\",\n      \"calories\": 35,\n      \"protein\": 3,\n      \"carbs\": 7,\n      \"fat\": 0\n    }\n  ],\n  \"total\": {\n    \"calories\": 275,\n    \"protein\": 48,\n    \"carbs\": 7,\n    \"fat\": 5\n  }\n}\n"
      },
      "type": "@n8n/n8n-nodes-langchain.outputParserStructured",
      "typeVersion": 1.3,
      "position": [496, 224],
      "id": "11c31240-98cc-447b-8d45-2039dea2f979",
      "name": "Structured Output Parser"
    },
    {
      "parameters": { "respondWith": "allIncomingItems", "options": {} },
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.4,
      "position": [544, 0],
      "id": "f0470586-808a-4708-aeca-da7dd76f3efa",
      "name": "Respond to Webhook"
    }
  ],
  "connections": {
    "Webhook": { "main": [[{ "node": "AI Agent", "type": "main", "index": 0 }]] },
    "Google Gemini Chat Model": { "ai_languageModel": [[{ "node": "AI Agent", "type": "ai_languageModel", "index": 0 }]] },
    "Structured Output Parser": { "ai_outputParser": [[{ "node": "AI Agent", "type": "ai_outputParser", "index": 0 }]] },
    "AI Agent": { "main": [[{ "node": "Respond to Webhook", "type": "main", "index": 0 }]] }
  },
  "active": true,
  "settings": { "executionOrder": "v1" },
  "versionId": "340f28ed-2e29-4fcf-a010-6cc482105de8",
  "meta": { "templateCredsSetupCompleted": true, "instanceId": "728aaa7394373d272ff094c8b5c26b828ab1c90a2ab6789059e3ed1a67d1f981" },
  "id": "m0fcxwWJLXmyH9mO",
  "tags": []
}
```

Key configuration notes:
- Webhook Node
  - Method: POST
  - Path: `meal_ai` → public URL will be `https://<your-subdomain>.app.n8n.cloud/webhook/meal_ai` (use the Production URL when workflow is Active)
  - Response Mode: responseNode (so the downstream Respond to Webhook determines the response)
- AI Agent
  - Prompt: asks the model to analyze the image and provide nutrition details
  - Options: `passthroughBinaryImages: true` (very important so the image is forwarded to the model)
  - Connect `Google Gemini Chat Model` to the Agent’s `ai_languageModel`
  - Connect `Structured Output Parser` to the Agent’s `ai_outputParser`
- Structured Output Parser
  - Use the shown example to enforce JSON shape
- Respond to Webhook
  - Respond with: All Incoming Items (so the frontend receives the parsed data array)

## Connecting frontend to n8n (webhook)

1) Deploy/activate the n8n workflow
   - In n8n, click Activate. Copy the Production Webhook URL from the Webhook node (it looks like `https://<your>.app.n8n.cloud/webhook/meal_ai`).

2) Point the frontend to your webhook
   - In `app.js`, update the `fetch` URL (search for `webhook/meal_ai`). It is currently:
     - `https://ajaychanumolu05.app.n8n.cloud/webhook/meal_ai`
   - Replace with your own n8n domain if needed.

3) Test locally
   - Open `index.html` in a browser and click Analyze Your Meal.
   - Or serve the folder with any static server (recommended). The app posts the image to your n8n webhook.

4) Verify the JSON shape
   - The frontend reads `data[0].output`.
   - Ensure the Respond to Webhook returns an array where the first item has an `output` field matching the schema above.

## CORS tips (if needed)

Most n8n Cloud setups work fine for cross-origin POSTs from localhost or `file://`. If your browser blocks requests with CORS errors, add headers in the response:
- Use an HTTP Response node or configure `Respond to Webhook` headers to include:
  - `Access-Control-Allow-Origin: *`
  - `Access-Control-Allow-Headers: Content-Type`
  - `Access-Control-Allow-Methods: POST, OPTIONS`

Also, ensure you handle preflight (OPTIONS) if your setup triggers it.

## Frontend details

- Upload limits
  - Types: JPEG/PNG only
  - Size: up to 5MB (client-side check)
- Session storage keys
  - `ns_preview`: base64 preview of the uploaded image (shown in Analysis)
  - `ns_result`: raw JSON array returned by n8n (used to render Analysis)
  - `ns_filename`: uploaded file’s base name (used as a fallback meal name)
- Charts
  - Three mini pie charts (one for Protein, Carbs, Fat). Arc fill percentages are scaled to fixed reference values (Protein 50g = 100%, Carbs 100g = 100%, Fat 50g = 100%). This can be changed to proportional-of-total if preferred.
- Meal name resolution
  - Prefers any of: `mealName | meal_name | name | title | dish | foodName | food_name`
  - Falls back to uploaded filename (no extension)
  - Finally, falls back to the first item’s name

## Run/deploy

- Local: open `index.html` directly, or serve statically with any HTTP server.
- Hosting: any static host (GitHub Pages, Netlify, Vercel static, S3/CloudFront, etc.). Just ensure your n8n URL is publicly reachable.

## Troubleshooting

- 400/415 errors from webhook: Make sure the request is `multipart/form-data` with field name `image` (the app already does this).
- Empty/invalid JSON: Confirm your Agent + Parser node connections and that `Respond to Webhook` is set to return incoming items.
- Model errors: Verify Gemini credentials in n8n and that image passthrough is enabled.
- No item names: The model may fail to detect. Check `data[0]` in DevTools Network → Response.

## Customize

- Change the prompt in the AI Agent to tune outputs (add dietary flags, allergens, cuisine type, etc.).
- Extend the parser schema to include micronutrients and render them similarly to macros.
- Switch the macro chart to proportional-of-total grams instead of fixed scales.
