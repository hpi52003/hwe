# Auto Grade

Handwritten answer-sheet pipeline: **Chandra-2 OCR → question-paper mapping → Qwen3-VL whole-booklet grading → human review**.

## Your setup (no Ollama required)

Both services only need an **OpenAI-compatible** `/v1/chat/completions` endpoint:

| Service | Default URL | Model |
|---------|-------------|-------|
| Chandra-2 OCR | `http://localhost:8001/v1` | `chandra` |
| Qwen3-VL grading | `http://localhost:11435/v1` | `qwen3-vl:8b` |

Configure these in `backend/.env` (copy from `backend/.env.example`).

## Step-by-step: how to run

### Step 1 — Start your model servers

Make sure both containers/servers are running and reachable:

```bash
curl http://localhost:8001/v1/models
curl http://localhost:11435/v1/models
```

If these fail, fix your Docker/server setup before continuing.

### Step 2 — Configure backend

```bash
cd backend
cp .env.example .env
```

Edit `.env` if your ports differ. Set `GRADING_MAX_MODEL_LEN` to match your Qwen server's actual context window (check `--max-model-len` or equivalent on your server).

### Step 3 — Install and run backend

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8090 --reload
```

Health check:

```bash
curl http://localhost:8090/api/health
```

### Step 4 — Install and run frontend

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:8083**

### Step 5 — Prepare question paper JSON

Create a JSON file (see `samples/question_paper.example.json`):

```json
{
  "title": "Midterm Exam",
  "questions": [
    {
      "id": "1",
      "part": "Part A",
      "text": "Define photosynthesis.",
      "max_marks": 5,
      "model_answer": "Process by which plants convert light to chemical energy..."
    },
    {
      "id": "2",
      "text": "Answer the following:",
      "max_marks": 10,
      "sub_questions": [
        { "id": "2a", "text": "Name the organelle.", "max_marks": 2, "model_answer": "Chloroplast" },
        { "id": "2b", "text": "Write the equation.", "max_marks": 4, "model_answer": "6CO2 + 6H2O → C6H12O6 + 6O2" }
      ]
    }
  ]
}
```

Fields:
- `id` — question number (must match labels in the answer sheet, e.g. `1`, `2a`)
- `part` — optional section name
- `text` — question text shown to the grader
- `max_marks` — maximum score
- `model_answer` — reference answer for grading
- `sub_questions` — optional nested items with their own id/text/marks

### Step 6 — Upload and grade

1. Open **Auto grade** at http://localhost:8083
2. Upload or paste your **question paper JSON**
3. Choose the **answer sheet** (PDF or image)
4. Click **Add to queue** — script gets ID **1, 2, 3…**
5. Select the script in the **Queue**, click **OCR**
6. Review OCR segments and their **mapping** to question-paper IDs
7. Click **Grading** — whole booklet is graded in one call against the question paper
8. Review scores, evidence quotes, override if needed

## Why sometimes 3 answers, sometimes 5?

This is **not** caused by ports or PDF→PNG conversion. Root cause:

**Chandra-2 hits its per-call output token limit** (`OCR_MAX_OUTPUT_TOKENS`, default 2048). Denser handwriting uses more tokens, so generation stops mid-page — sometimes after 3 answers, sometimes after 5.

**Fix in this codebase:** `ocr_service.py` detects truncation (`finish_reason == "length"`) and auto-continues until the page is complete. The UI shows `auto-continued ×N` when this happened.

**Secondary cause:** If OCR doesn't preserve question labels (`Q1`, `1)`, etc.), segmentation may merge or split incorrectly. After OCR, check the **mapping badges** (→ Q1 exact / Unmapped) against your question paper JSON.

## Question paper vs embedded questions

Some answer sheets include printed questions; some don't. Always upload the **question paper JSON** separately — grading uses that as the source of truth, not whatever Chandra reads from the page. OCR segments are mapped to paper question IDs by normalized labels.

If a student didn't write an answer, grading marks it **Not attempted** with score 0.

## Whole-booklet grading

Grading sends the **full OCR transcript + entire question paper** to Qwen in one call (examiner-style). If the combined prompt exceeds `GRADING_MAX_MODEL_LEN`, grading is flagged rather than silently truncated — raise your Qwen server's context window and update `.env` to match.

## API

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/scripts/upload` | Upload answer sheet + optional question paper JSON |
| PUT | `/api/scripts/{id}/question-paper` | Attach/update question paper |
| POST | `/api/scripts/{id}/ocr` | Run OCR + segmentation + mapping |
| POST | `/api/scripts/{id}/grade` | Whole-booklet grading |
| POST | `/api/scripts/{id}/override` | Human score override |
| GET | `/api/scripts/{id}` | Get script record |
| GET | `/api/scripts` | List queue (sorted by Script 1, 2, 3…) |
| GET | `/api/health` | Config check |

## Tuning

- `OCR_MAX_OUTPUT_TOKENS` — per OCR call cap; continuation loop handles overflow
- `OCR_MAX_CONTINUATIONS` — safety cap (default 6)
- `GRADING_MAX_MODEL_LEN` — must match your Qwen server context window
- `GRADING_MAX_OUTPUT_TOKENS` — increase if grading JSON gets truncated on large papers
