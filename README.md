# DeepRead Web App

A deployable web UI for [DeepRead](https://www.deepread.tech) — AI-native document processing: two engines, Extract and Deep Extract, measured against other vendors on [deepread.tech/benchmarks](https://www.deepread.tech/benchmarks).

## Deploy on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/template/deepread)

After deploying, set `DEEPREAD_API_KEY` as an environment variable. Get a free key (2,000 pages/month, no credit card) at [deepread.tech/dashboard](https://www.deepread.tech/dashboard).

## What DeepRead Does

DeepRead is a document AI platform with one API key:

- **OCR & Structured Extraction** — Extract Markdown text or typed JSON fields from PDFs and images. Each field carries a review flag (`needs_review`) and the reason, so you know exactly which values to check. Two engines: Extract ($15 per 1,000 pages) and Deep Extract ($35), chosen with `pipeline=extract` or `pipeline=deep-extract`
- **PDF Form Filling** (Enterprise plans) — Fill blank PDF forms with AI vision (works on scanned, non-editable forms — no AcroForm required)
- **PII Redaction** (Enterprise plans) — Detect and redact 14 types of PII (names, SSNs, credit cards, medical records, etc.) with irreversible black bars, built for HIPAA/GDPR redaction workflows
- **Human review** — name a reviewer with `reviewer_email` and DeepRead runs the review: they get a link, correct values, and your webhook receives the result

Enterprise plans also include searchable PDF, incognito processing, retention controls and bring-your-own LLM key.

## What This Web App Does

Four modes via simple drag-and-drop UI:

- **OCR Extract** — Upload PDF/image, get extracted text
- **Structured JSON** — Define a schema, get typed fields with review flags
- **Form Fill** — Upload a blank form and the values to fill (Enterprise plans; other plans get a `402`)
- **PII Redact** — Remove 14 PII types with irreversible black bars (Enterprise plans; other plans get a `402`)

A free key covers OCR Extract and Structured JSON (2,000 pages a month, 50 pages per document).

## Local Development

```bash
git clone https://github.com/deepread-tech/deepread-webapp.git
cd deepread-webapp
pip install -r requirements.txt
export DEEPREAD_API_KEY=sk_live_your_key
python app.py
# Open http://localhost:8080
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DEEPREAD_API_KEY` | Yes | Get free at [deepread.tech/dashboard](https://www.deepread.tech/dashboard) |
| `PORT` | No | Defaults to 8080 (Railway sets this automatically) |

## Stack

- Python 3.10+
- Flask (web framework)
- Gunicorn (production server)
- Requests (HTTP client for DeepRead API)

## Endpoints

- `GET /` — Upload UI
- `POST /extract` — Process document (returns DeepRead API response)
- `GET /health` — Health check (used by Railway)

## More from DeepRead

- **Examples**: [github.com/deepread-tech/deepread-demo](https://github.com/deepread-tech/deepread-demo) — Python, Node.js, cURL examples for OCR, structured extraction, form fill, PII redaction
- **n8n Node**: [n8n-nodes-deepread](https://www.npmjs.com/package/n8n-nodes-deepread) — drag-and-drop in n8n workflows
- **Claude Code**: `/plugin install deepread@claude-community`
- **Universal (50+ AI agents)**: `npx skills add deepread-tech/skills`

## License

MIT
