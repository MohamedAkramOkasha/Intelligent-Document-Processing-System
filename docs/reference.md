# Reference

Detailed settings, API and rules. For a quick introduction see the [README](../README.md); for the design see [architecture.md](architecture.md).

## Configuration

Settings come from environment variables or `.env`. See [`.env.example`](../.env.example) for the full list.

| Variable | Default | Description |
|---|---|---|
| `LLM_PROVIDER` | `gemini` | `gemini`, `groq` (free tier) or `openai` (any OpenAI-compatible API: OpenRouter, Ollama, LM Studio, ...) |
| `GEMINI_API_KEY` | – | Google AI Studio key (provider `gemini`). If no LLM is configured, the rule-based extractor is used |
| `GEMINI_MODEL` | `gemini-3.8-flash` | Any Gemini model that supports JSON output |
| `LLM_API_KEY` | – | Key for `groq` / `openai` (also read from `GROQ_API_KEY` / `OPENAI_API_KEY`) |
| `LLM_MODEL` | `openai/gpt-oss-120b` (groq) | Chat model that supports JSON mode |
| `LLM_BASE_URL` | provider default | Endpoint for `openai`, e.g. `https://openrouter.ai/api/v1` or `http://host.docker.internal:11434/v1` |
| `LLM_VISION` | `false` | Send images to an OpenAI-compatible model (only if it supports vision) |
| `LLM_FALLBACK_PROVIDER` | – | Provider tried when the first is rate limited, over quota or failing, e.g. `groq` → `gemini`. One must be `gemini`, the other `groq`/`openai` |
| `LLM_CONCURRENCY` | `1` for groq, else unlimited | Max simultaneous requests per provider; extra workers queue instead of hitting the rate limit |
| `LLM_RATE_LIMIT_MAX_WAIT_S` | `90` | A per-minute rate limit pauses all requests to that provider until it resets (not counted as a retry); after waiting this long in total a request moves to the fallback |
| `LLM_SEND_FILES` | `true` | Attach the original PDF/image to the prompt (multimodal) |
| `LLM_MAX_RETRIES` | `3` | Retries with exponential backoff for transient errors. An overloaded (503) or unresponsive provider is not retried; it is skipped for 60 s |
| `OCR_ENABLED` / `OCR_LANGUAGES` | `true` / `eng` | Tesseract settings (`eng+ara+fra` for multilingual) |
| `OCR_DPI` | `300` | Rasterisation DPI for scanned PDF pages |
| `CONFIDENCE_THRESHOLD` | `0.80` | Minimum document score for auto-approval |
| `FIELD_CONFIDENCE_THRESHOLD` | `0.60` | A required field below this sends the document to review |
| `CLASSIFICATION_THRESHOLD` | `0.60` | Minimum document-type confidence |
| `BATCH_CONCURRENCY` | `4` | Parallel workers for parsing/OCR; LLM calls are additionally capped by `LLM_CONCURRENCY` |
| `DATABASE_URL` | SQLite in `DATA_DIR` | Any SQLAlchemy URL, e.g. PostgreSQL |
| `API_KEY` | – | If set, `/api/v1/*` requires the `X-API-Key` header |

## Using the system

**Upload & Process**: drop in one file for immediate processing, or several files to start a batch with a live progress bar. You can let the system detect the document type or set it yourself.

**Review Queue**: documents are listed least-confident first. For each one you get:
- the rendered pages (or the extracted text) on the left;
- every field on the right with a confidence badge: 🟢 ≥ 80 %, 🟡 60–80 %, 🔴 < 60 %. Hover over a field to see its signal breakdown (LLM / grounding / OCR), the supporting snippet from the document, and any rule violations;
- line items, parties and key-values as editable tables, where you can add or delete rows;
- **Approve**, **Save draft** or **Reject**. Saving re-runs validation and scoring right away.

**Documents**: search and filter all documents, see the original extraction next to the corrected data, download the source file, reprocess, re-open for review, or delete.

**Batches** and **Export**: track batch progress, then download Excel, CSV or JSON filtered by status, type or batch.

## REST API

Interactive documentation is at **`/docs`** (Swagger) and **`/redoc`**.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Liveness + LLM/OCR availability |
| `GET` | `/api/v1/stats` | Counts by status/type, average confidence, auto-approval rate |
| `POST` | `/api/v1/documents` | Upload one document (`?wait=false` to queue it instead) |
| `GET` | `/api/v1/documents` | List documents (`status`, `document_type`, `batch_id`, `q`, paging) |
| `GET` | `/api/v1/documents/{id}` | Full detail: extracted/corrected data, field confidences, issues |
| `GET` | `/api/v1/documents/{id}/file` | Original file |
| `GET` | `/api/v1/documents/{id}/pages/{n}` | Rendered page preview (PNG) |
| `POST` | `/api/v1/documents/{id}/reprocess` | Re-run extraction (optionally with a forced type) |
| `DELETE` | `/api/v1/documents/{id}` | Delete document and files |
| `GET` | `/api/v1/review/queue` | Documents awaiting review |
| `POST` | `/api/v1/review/{id}` | Submit corrections and approve or save |
| `POST` | `/api/v1/review/{id}/approve` · `/reject` | Approve as-is / reject |
| `GET` | `/api/v1/review/{id}/history` | Audit trail |
| `POST` | `/api/v1/batches` | Upload many files and process them concurrently |
| `GET` | `/api/v1/batches[/{id}]` | Batch progress and documents |
| `GET` | `/api/v1/export` | `format=xlsx\|csv\|json`, `status`, `document_type`, `batch_id`, `dataset=documents\|line_items` |

### Examples

```bash
# Process an invoice synchronously
curl -F "file=@samples/invoice_nimbus.pdf" http://localhost:8000/api/v1/documents

# Batch upload
curl -F "files=@a.pdf" -F "files=@b.png" -F "name=October AP" http://localhost:8000/api/v1/batches

# Correct two fields and approve
curl -X POST http://localhost:8000/api/v1/review/<id> -H "Content-Type: application/json" \
  -d '{"corrections": {"total_amount": 1278.00, "vendor.name": "Nimbus Cloud Solutions Ltd"},
       "reviewer": "alice", "comment": "fixed OCR error", "approve": true}'

# Export all approved invoices to Excel
curl -o invoices.xlsx "http://localhost:8000/api/v1/export?format=xlsx&document_type=invoice"
```

<details>
<summary>Example extraction result (abridged)</summary>

```json
{
  "document_type": "invoice",
  "classification_confidence": 0.98,
  "overall_confidence": 0.93,
  "needs_review": false,
  "data": {
    "invoice_number": "INV-2026-0042",
    "invoice_date": "2026-10-01",
    "due_date": "2026-10-31",
    "vendor": { "name": "Nimbus Cloud Solutions Ltd.", "tax_id": "GB123456789" },
    "customer": { "name": "Orbital Analytics GmbH" },
    "currency": "GBP",
    "line_items": [
      { "description": "Cloud hosting - Standard plan", "quantity": 3, "unit_price": 120.0, "amount": 360.0 }
    ],
    "subtotal": 1065.0, "tax_rate": 20.0, "tax_amount": 213.0, "total_amount": 1278.0
  },
  "fields": [
    { "path": "total_amount", "value": 1278.0, "confidence": 0.98,
      "llm_confidence": 0.99, "evidence_score": 1.0, "evidence": "Total (GBP) 1,278.00",
      "required": true, "needs_review": false, "issues": [] }
  ],
  "validation_issues": [],
  "extractor": "gemini:gemini-3.8-flash"
}
```
</details>

## How confidence scoring works

LLM self-reported confidence alone is poorly calibrated, so each field's score blends **independent signals** (`app/processing/confidence.py`):

| Signal | Weight | What it measures |
|---|---|---|
| LLM self-assessment | 0.45 | The model's per-field confidence, anchored by a rubric in the prompt |
| Evidence grounding | 0.35 | Whether the value actually appears in the document: format-aware for numbers (`1278` ↔ `1,278.00`) and dates (`2026-03-03` ↔ `March 3, 2026`), fuzzy matching for text. **This is what catches hallucinations.** |
| OCR quality | 0.20 | Mean Tesseract confidence of the words supporting the value (scanned documents only) |

Signals that don't apply (for example OCR on a digital PDF) are left out and the remaining weights are re-normalised. A rule violation then multiplies the score of every field it touches (×0.5 for errors, ×0.85 for warnings).

**Document score** = `0.6 × weighted mean (required fields ×3) + 0.4 × weakest required field`, scaled by classification confidence.

A document goes to review if **any** of the following is true:
- document score < `CONFIDENCE_THRESHOLD`;
- a required field < `FIELD_CONFIDENCE_THRESHOLD` (or missing);
- any validation **error**;
- document type uncertain;
- the data was extracted by the built-in rules instead of an LLM.

When a reviewer approves a document, every field is marked `human_verified` with confidence 1.0.

## Validation rules

| Type | Rules |
|---|---|
| All | required fields, ISO-4217 currency, e-mail format |
| Invoice / Receipt | `qty × unit_price = amount` per line · Σ line items = subtotal · subtotal + tax + shipping + tip − discount = total (tax-inclusive totals accepted) · tax-rate maths · non-negative total |
| Invoice | due date ≥ invoice date · no future or implausible (< 1990) dates · amount due ≤ total |
| Receipt | no future transaction date |
| Contract | expiration > effective date · at least 2 named parties · non-negative value |

Tolerance: `max(0.02, 0.5 %)` of the amount, so rounding differences don't raise flags.

## Exports

**Excel** (`.xlsx`) has these sheets, all with styled headers, frozen panes, auto-filter and red/amber/green confidence formatting:

| Sheet | Contents |
|---|---|
| Summary | One row per document: type, status, confidence, reference, date, counterparty, total, reviewer |
| Invoices / Receipts / Contracts / Other | All fields, flattened (`vendor.name`, `parties[0].role`, …) |
| Line Items | One row per line item across all documents |
| Validation Issues | Every rule violation |
| Low Confidence Fields | Unverified fields below the field threshold |

**CSV**: `dataset=documents` gives one row per document with every field; `dataset=line_items` gives one row per line item. Files are UTF-8 with a BOM so Excel opens them correctly.
**JSON**: final data plus validation issues.

Exports include only `approved` and `auto_approved` documents unless you pass `status`.

## Project structure

```
├── app/
│   ├── api/                 # FastAPI app, dependencies, routes (documents, review, batches, export, system)
│   ├── processing/
│   │   ├── parsers.py       # PDF / image / DOCX / text → pages + previews
│   │   ├── ocr.py           # Tesseract wrapper, pre-processing, word confidences
│   │   ├── llm.py           # Gemini, OpenAI-compatible and Fallback clients (JSON mode, multimodal, retries)
│   │   ├── prompts.py       # classification / extraction / repair prompts
│   │   ├── extractors.py    # LLMExtractor, HeuristicExtractor
│   │   ├── heuristics.py    # rule-based classifier + extractors (offline / fallback)
│   │   ├── validation.py    # Pydantic coercion + business rules
│   │   ├── confidence.py    # multi-signal confidence scoring + review routing
│   │   └── pipeline.py      # orchestration
│   ├── schemas/             # Pydantic models: document types, extraction result, API I/O
│   ├── services/            # document lifecycle, review, batches, export
│   ├── storage/             # SQLAlchemy models & session
│   ├── config.py            # pydantic-settings configuration
│   └── utils.py             # number/date parsing, nested-path helpers
├── ui/                      # Streamlit app (dashboard, upload, review, documents, batches, export)
├── tests/                   # pytest suite (fake LLM client, no network)
├── scripts/                 # sample generator, smoke test
├── docs/architecture.md
├── Dockerfile · docker-compose.yml · Makefile · pyproject.toml
└── .github/workflows/ci.yml
```

## Extending

**Add a document type** (for example a purchase order):
1. Add a Pydantic model and register it in `DOCUMENT_MODELS`, `REQUIRED_FIELDS` and `SUMMARY_FIELDS` (`app/schemas/documents.py`).
2. Add a `DocumentType` value and an extraction hint in `prompts.py`.
3. Optionally add business rules in `validation.py` and a heuristic extractor.

The UI and exports pick up new fields automatically.

**Swap the LLM**: implement the `Extractor` protocol (`classify` and `extract`) and pass it to `DocumentPipeline(extractor=...)`.

## Production notes

- **Scaling**: the worker pool runs inside the API process, so run uvicorn with **one worker per container** and scale by adding containers with a shared PostgreSQL `DATABASE_URL` and shared storage. For heavy workloads, move `process_document` to Celery/RQ/Arq; it is already a standalone, idempotent function.
- **Security**: set `API_KEY`, restrict `CORS_ORIGINS`, and put the services behind TLS. Uploaded documents may contain personal data, so encrypt the data volume and set a retention policy.
- **Cost control**: `LLM_SEND_FILES=false` sends text only. Classification attaches the file only when there's too little text to decide from. A forced `document_type` skips the classification call entirely.

## Roadmap

- [ ] Bounding-box highlighting of extracted values on the page preview
- [ ] Active learning: use reviewer corrections as few-shot examples
- [ ] Duplicate-invoice detection (file hash already stored)
- [ ] Webhooks / e-mail ingestion
- [ ] Role-based access control for reviewers
