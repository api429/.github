<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/api429/.github/raw/main/assets/lockup-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://github.com/api429/.github/raw/main/assets/lockup-light.png">
    <img alt="API429" src="https://github.com/api429/.github/raw/main/assets/lockup-light.png" width="360">
  </picture>
</p>

<p align="center"><b>API429 — Multi-Model AI API Gateway (OpenAI-compatible &amp; Anthropic Messages)</b></p>

<p align="center">
  <img alt="OpenAI-compatible" src="https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic%20%2B%20Gemini-0d0e10?labelColor=0d0e10&color=c8f03c&style=flat-square">
  <img alt="base URL" src="https://img.shields.io/badge/base%20URL-gateway.api429.com%2Fv1-0d0e10?labelColor=0d0e10&color=f2f1ec&style=flat-square">
</p>

[Explore the platform](https://api429.com/?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=quickstart)

### Unified AI API gateway &amp; open-source starter kits

We build **[API429](https://api429.com/?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)** — a single API key and unified balance for text, image, video, and voice models, including **Claude 5.5**, **GPT 6.1 Sol**, **Gemini 3.8 Flash**, **Nano Banana 2 &amp; Nano Banana 3** (`gemini-nano-banana-3`), **Lancelot Video** (`lancelot-video`), and **ElevenLabs v4**.

Here we publish MIT-licensed tools, workflow starters, and offline verifiers for production integrations.

### Everyday developer tools

| Task | Start here |
|---|---|
| Check a website | [Site SEO MCP](https://github.com/api429/site-seo-mcp) inspects a saved HTML page or an approved public HTTPS host from an MCP client or terminal. |
| Monitor prices | [Price Watch Agent](https://github.com/api429/price-watch-agent) tracks price and stock changes for products with structured offers. |
| Audit AI spend | [AI Spend Dashboard](https://github.com/api429/ai-spend-dashboard) shows cost by day, model and project from a CSV or a Usage Ledger report. |
| Build a Telegram assistant | [Telegram Agent Builder](https://github.com/api429/telegram-agent-builder) lets you test FAQ replies locally before connecting a bot. |
| Find a source | [PDF Citation Search](https://github.com/api429/pdf-citation-search) returns matching passages with page numbers and optional OCR. |
| Review code in VS Code | [Selection Assistant](https://github.com/api429/api429-vscode/releases) sends a selected snippet for explanation, review or tests after confirmation. |
| Compare model answers | [Model Compare Studio](https://github.com/api429/model-compare-studio) runs one prompt across two or three models and exports a pair for Blind Answer Lab. |

Remote model calls require a key and may incur charges. Try the built-in examples first where available.

### Search and campaign tools

| Task | What to try |
|---|---|
| Find pages to review | [Search Console Opportunities](https://github.com/api429/search-console-opportunities) compares CTR with other rows in a similar position range in your own export. |
| Check what changed | [Page Change Brief](https://github.com/api429/page-change-brief) compares two saved HTML files and points to the exact lines where robots directives, canonical links or text changed. |
| Tag campaign links | [Campaign Link Studio](https://github.com/api429/campaign-link-studio) builds UTM links in your browser, catches conflicting tags and exports a CSV. |

All three work locally with sample data. Page Change Brief also offers an optional AI ranking step that requires a key and confirmation.

### Tools for small shops

| Task | Try it locally |
|---|---|
| Decide what to reorder | [Stock Cover Planner](https://github.com/api429/stock-cover-planner) estimates shortages from the last 30 days of sales. |
| Compare suppliers | [Quote Compare](https://github.com/api429/quote-compare) checks minimum orders, pack sizes and shipping for a full basket. |
| Check a product feed | [Catalog Preflight](https://github.com/api429/catalog-preflight) catches common Yandex Market XML errors before you upload. |
| Find items that need attention | [Review Inbox](https://github.com/api429/review-inbox) groups reviews by product, rating and theme. You can optionally draft one reply through API429. |

**Try a complete purchase calculation.** Open the planner demo and select **Supplier basket · CSV**. Put the file next to `compare.py` in Quote Compare. Run the following command with Python 3.11 or later.

```sh
python3 compare.py basket.local.csv examples/offers.csv --currency USD
```

The sample basket needs 23 bags of coffee and 13 packs of tea. Hill delivers both for $55.80. Port charges $57.00. The third vendor only supplies tea. The CSV keeps the exact quantities so each vendor's pack size is applied once.

### Tools you can try without an API key

| Task | Repository | What to expect |
|---|---|---|
| Compare two models or prompt versions | [blind-answer-lab](https://github.com/api429/blind-answer-lab) | Open index.html and vote on five examples before seeing the model labels. |
| Ask a question about a handbook | [docs-answer-agent](https://github.com/api429/docs-answer-agent) | Find a passage by line number. Read the selected excerpts before opting into a model call. |
| Find a quote in a video | [transcript-search-mcp](https://github.com/api429/transcript-search-mcp) | Search local SRT and WebVTT files from an MCP client and get timecodes with neighboring lines. |
| Route a support ticket with Vercel AI SDK | [ai-sdk-gateway-starter](https://github.com/api429/ai-sdk-gateway-starter) | Try a streaming response and a validated routing decision with a local fixture. |
| Check a Codex, Cursor or Claude Code config | [mcp-config-doctor](https://github.com/api429/mcp-config-doctor) | Find a misplaced token reference without printing the token. |
| Connect Open WebUI | [open-webui-connection-kit](https://github.com/api429/open-webui-connection-kit) | Check a sample environment offline. The optional local chat setup uses a real key. |
| Reproduce a broken streaming response | [chat-stream-fixtures](https://github.com/api429/chat-stream-fixtures) | Serve five predictable test cases on localhost, including a cut stream and an HTTP 429. |
| Debug tool calls in a saved stream | [llm-stream-inspector](https://github.com/api429/llm-stream-inspector) | Reassemble interleaved arguments and check the end of the stream. |
| Estimate token costs from a JSONL file | [llm-usage-ledger](https://github.com/api429/llm-usage-ledger) | Apply your own rates and see which records are missing prices or usage. |
| Turn timestamped transcripts into subtitles | [whisper-caption-kit](https://github.com/api429/whisper-caption-kit) | Convert timed Whisper JSON to SRT or WebVTT and adjust the timing. |
| Test a retry policy | [retry-lab](https://github.com/api429/retry-lab) | Replay a 10,000-job experiment and compare extra requests across four batch sizes. |

#### Try a failed stream in two terminals

Clone [chat-stream-fixtures](https://github.com/api429/chat-stream-fixtures) and [llm-stream-inspector](https://github.com/api429/llm-stream-inspector) into the same parent directory. From that directory, run `python3 chat-stream-fixtures/server.py` in one terminal. In the second, use Node.js 22 or later and curl.

```sh
curl -fsS http://127.0.0.1:8765/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"truncated","stream":true,"messages":[{"role":"user","content":"test"}]}' \
  | node llm-stream-inspector/cli.js
```

The inspector should report a missing `[DONE]` marker and exit with status 1. Change `truncated` to `tools` and run again to see two complete tool calls. Stop the server with Ctrl+C.

### Starter kits

| Repository | What it does |
|---|---|
| [**429-survival-kit**](https://github.com/api429/429-survival-kit) | Tell rate limits, quota caps and overloads apart. Backoff with jitter, retry budgets, fallback models for any OpenAI-compatible API. MIT |
| [**claude-code-api429-starter**](https://github.com/api429/claude-code-api429-starter) | Run **Claude Code CLI** via `ANTHROPIC_BASE_URL=https://gateway.api429.com` (`POST /v1/messages`) + offline config verifier. MIT |
| [**comfyui-api429-nano-banana-starter**](https://github.com/api429/comfyui-api429-nano-banana-starter) | ComfyUI workflow &amp; offline verifier for **Nano Banana 2** (`gemini-3.1-flash-image`) and **Nano Banana 3** (`gemini-nano-banana-3`). MIT |
| [**api429-lancelot-video-pipeline**](https://github.com/api429/api429-lancelot-video-pipeline) | Python 3.10+ CLI for **Lancelot Video** (`lancelot-video`: 10s 720p clips with audio, `16:9` &amp; `9:16`, up to 10 references, `$0.01` promo). MIT |
| [**wb-ozon-cards-api429-starter**](https://github.com/api429/wb-ozon-cards-api429-starter) | Wildberries &amp; Ozon seller pipeline: structured SKU copy, **Nano Banana 3** product visuals, review replies &amp; batch cost estimator. MIT |
| [**n8n-api429-workflow-starter**](https://github.com/api429/n8n-api429-workflow-starter) | Non-active **n8n** HTTP Request workflow template (`POST /v1/chat/completions`) + offline validator. MIT |
| [**telegram-bot-api429-starter**](https://github.com/api429/telegram-bot-api429-starter) | Zero-dependency Python 3.10+ private **Telegram bot** (chat + ElevenLabs TTS) with `update_id` duplicate protection. MIT |

### Supported wire contracts

| Protocol | Endpoint | Auth header |
|---|---|---|
| OpenAI Chat Completions | `POST https://gateway.api429.com/v1/chat/completions` | `Authorization: Bearer $API429_API_KEY` |
| OpenAI Responses API (Codex CLI) | `POST https://gateway.api429.com/v1/responses` | `Authorization: Bearer $API429_API_KEY` |
| Anthropic Messages (Claude Code) | `POST https://gateway.api429.com/v1/messages` | `x-api-key: $ANTHROPIC_API_KEY` |
| Google GenerateContent | `POST https://gateway.api429.com/v1beta/models/{model}:generateContent` | `x-goog-api-key: $API429_API_KEY` |
| Image Generation (Nano Banana 2/3, GPT Image 2) | `POST https://gateway.api429.com/v1/images/generations` | `Authorization: Bearer $API429_API_KEY` |
| Video Generation (Lancelot Video) | `POST https://gateway.api429.com/v1/videos/generations` | `Authorization: Bearer $API429_API_KEY` |
| Text-to-Speech (ElevenLabs v4) | `POST https://gateway.api429.com/v1/audio/speech` | `Authorization: Bearer $API429_API_KEY` |
| Available models for your key | `GET https://gateway.api429.com/v1/models` | `Authorization: Bearer $API429_API_KEY` |

### Documentation &amp; machine-readable specs

- **Docs &amp; Quick Start:** [api429.com/docs](https://api429.com/docs?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) · [English Docs](https://api429.com/en/docs?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- **Live Model Catalog &amp; Rates:** [api429.com/models](https://api429.com/models?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) · [Pricing Comparisons](https://api429.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- **Migration &amp; Guides:** [OpenRouter Alternative](https://api429.com/openrouter-alternative?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) · [Nano Banana API](https://api429.com/nano-banana-api?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) · [Video API](https://api429.com/video-api?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)
- **For LLMs &amp; Agents:** [llms.txt](https://api429.com/llms.txt?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide) · [OpenAPI 3.1](https://api429.com/api/public/openapi.json?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)

### Billing &amp; test balance

- One prepaid USD balance across all models and API429 Studio ([api429.com/studio](https://api429.com/studio?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide))
- Payment methods: Russian bank card, B2B bank invoice with closing accounting documents, USDT and TON
- Welcome credit: **$10** ($3 for confirming Discord or subscribing to Telegram via [@api429bonus_bot](https://t.me/api429bonus_bot) + $7 after a $5+ top-up) + **$0.50** in Studio after email confirmation

**[Create an API429 account](https://client.api429.com/admin-panel/front-max/client/registration?utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=guide)**

[API429 on G2](https://www.g2.com/products/api429/reviews) · [Capterra](https://www.capterra.com/p/10312667/API429/) · [GetApp](https://www.getapp.com/all-software/a/api429/) · [Software Advice](https://www.softwareadvice.com/product/820204-API429/) · X: [@api429com](https://x.com/api429com) · Support: support@api429.com

<sub>OpenAI, Anthropic, Google, xAI and ElevenLabs are trademarks of their respective owners. API429 is not affiliated with them.</sub>
