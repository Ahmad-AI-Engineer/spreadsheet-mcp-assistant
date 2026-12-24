# Excel AI Analyst with MCP

Upload Excel workbooks and ask questions or request edits in plain English. A LangChain agent backed by an Excel MCP server reads, edits, and charts workbooks through natural conversation.

```
Browser (Next.js chat)
        ↓ /api/*
    FastAPI backend
        ↓ tool calls
    Excel MCP server (uvx)
        ↓
    .xlsx workbooks
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, TypeScript |
| Backend | Python, FastAPI |
| Agent | LangChain (tool-calling agent) |
| LLM | OpenRouter (any tool-calling model) |
| Excel tools | Excel MCP server via `uvx` |
| Deployment | Docker Compose |

---

## What it does

- **Upload** `.xlsx` / `.xls` workbooks via drag-and-drop
- **Preview** sheet data as tables in the browser
- **Ask questions** — agent reads cells, formulas, and ranges
- **Request edits** — agent writes values, creates formulas, and formats cells
- **Chart generation** — agent creates chart source data on a hidden `_ChartData` sheet; visible `Charts` sheet contains the charts
- **Download** the edited workbook
- **Delete** workbooks you no longer need

---

## Quickstart

```bash
cp .env.example .env        # add OPENROUTER_API_KEY
docker compose up --build -d
# Frontend: http://localhost:3000
# API docs: http://localhost:8003/docs
```

---

## Project Structure

```
backend/
  main.py               — FastAPI app, file upload/delete endpoints
  agents/
    graph.py            — LangChain agent graph
    chart_prepare.py    — Chart data preparation agent
    chart_review.py     — Chart review/correction agent
    formula_cache.py    — Formula caching for performance
frontend/
  app/                  — Next.js App Router pages
  components/           — Chat UI, file manager, table preview
workbooks/              — Uploaded and agent-created files (bind mount)
samples/                — Example .xlsx files for testing
docs/
  architecture.md       — Request flow and workbook lifecycle
```

---

## Key Design Points

- **MCP integration** — Excel operations go through the Model Context Protocol server (`uvx`), keeping the agent layer clean of direct file manipulation
- **Chart separation** — chart source data lives on a hidden `_ChartData` sheet; the visible `Charts` sheet contains only rendered charts
- **Write previews** — after any write range operation, the agent returns a short table preview in chat so the user can verify the edit
- **File persistence** — `workbooks/` is a Docker bind mount, so files survive `docker compose down`

---

## Configuration

| Variable | Description |
|---|---|
| `OPENROUTER_API_KEY` | Required |
| `FRONTEND_PORT` | Host port for Next.js (default `3000`) |
| `BACKEND_PORT` | Host port for FastAPI (default `8003`) |
| `BACKEND_INTERNAL_URL` | Backend URL baked into Next.js build (custom topologies) |
| `UPLOAD_DIR` | Workbook storage path inside Docker (`/excel_files`) |

---

## Running Tests

```bash
cd backend
python -m unittest discover -s tests -v
```

MCP integration tests require `uvx` on `PATH`.

---

## License

MIT
