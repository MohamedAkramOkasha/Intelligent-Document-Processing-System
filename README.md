# Intelligent Document Processing System

[![CI](https://github.com/MohamedAkramOkasha/Intelligent-Document-Processing-System/actions/workflows/ci.yml/badge.svg)](https://github.com/MohamedAkramOkasha/Intelligent-Document-Processing-System/actions/workflows/ci.yml)

Upload an invoice, receipt or contract and get clean, structured data back. When the system isn't sure about a result, it asks a person to check it.

## How it works

1. **Read** the file: PDF, image, Word or text. Scans and photos are read with OCR (Tesseract).
2. **Identify** the document type: invoice, receipt, contract or other.
3. **Extract** the fields with an LLM: Gemini, Groq or any OpenAI-compatible API.
4. **Check** the result: do the totals add up, do the dates make sense, does each value appear in the document?
5. **Decide**: confident results are approved automatically, and the rest go to a review queue.
6. **Export** approved data to Excel, CSV or JSON.

It also runs without an API key, using simple built-in rules instead of an LLM. Those results are less reliable, so more of them go to review.

## Run it with Docker

```bash
git clone https://github.com/MohamedAkramOkasha/Intelligent-Document-Processing-System.git
cd Intelligent-Document-Processing-System
cp .env.example .env
docker compose up --build -d
```

Then open:

- **App:** http://localhost:8501
- **API docs:** http://localhost:8000/docs

## Run it with Python

You need Python 3.11 or newer, and [Tesseract](https://tesseract-ocr.github.io/tessdoc/Installation.html) for scans and photos.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
cp .env.example .env

uvicorn app.api.main:app --port 8000     # terminal 1
streamlit run ui/app.py                  # terminal 2
```

## Add an API key

Put one of these in `.env`, then restart:

```ini
# Google Gemini: https://aistudio.google.com/apikey
LLM_PROVIDER=gemini
GEMINI_API_KEY=your-key
```

```ini
# Groq (free tier): https://console.groq.com/keys
LLM_PROVIDER=groq
LLM_API_KEY=your-key
```

## Try the samples

The `samples/` folder has fictional documents to upload. One of them, `invoice_quickfix_errors.txt`, has wrong totals on purpose, so you can see it land in the review queue.

## Run the tests

```bash
pytest
```

## Built with

Python, FastAPI, Streamlit, Pydantic, SQLAlchemy, Tesseract and Docker.

## More details

- [Reference](docs/reference.md): all settings, API endpoints, scoring and validation rules
- [Architecture](docs/architecture.md): how the code is designed

## License

[MIT](LICENSE)
