# AI Document Question-Answer Chatbot

A simple, fully-working **RAG (Retrieval-Augmented Generation)** pipeline that answers
questions strictly from the content of a PDF document — built entirely with
open-source tools plus Google's free Gemini API for generation.

Everything is combined into a single Jupyter notebook, **`RAG_Workshop.ipynb`**, so you
can run it step by step, cell by cell, and see exactly what each stage does before
moving to the next.

## How it works

```
PDF  →  extract & chunk text  →  embed chunks  →  store in Chroma (vector DB)
                                                          │
User question  →  embed question  →  search Chroma  →  top-k relevant chunks
                                                          │
                                        chunks + question → Gemini → answer
```

The notebook walks through this in three sections:

1. **Setup** — imports, shared config (chunk size, embedding model, Gemini model, etc.)
2. **Ingest** — reads a PDF, splits it into chunks, embeds each chunk, and stores it in
   a local Chroma vector database. You run this once per document.
3. **Retrieve** — takes a question, embeds it, and searches Chroma for the most
   relevant chunks. You can inspect similarity scores here before any LLM is involved.
4. **Generate** — sends the retrieved chunks + question to Gemini with a strict
   "answer only from this context" instruction, and prints the grounded answer.

---

## 1. Create and activate a virtual environment (recommended python version - 3.11.n)


A virtual environment keeps this project's dependencies isolated from everything
else on your machine.

```bash
# create it
python3 -m venv venv

# activate it
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows
```

You'll know it worked when your terminal prompt starts with `(venv)`.

> **Using VS Code?** It may pop up a notification offering to create a virtual
> environment for you automatically — clicking "Create" does the same thing as the
> commands above, so either approach works.

## 2. Install dependencies

```bash
pip install -r requirements.txt
```

This installs PDF parsing, chunking, embeddings (sentence-transformers — this pulls in
PyTorch, so it's a larger download, ~2-3GB), the Chroma vector database, the Gemini
SDK, and Jupyter (to run the notebook).

---

## 3. Get a free Google Gemini API key

Refer the work document - "Generate_Gemini_API.docx"

## 4. Store your API key in a `.env` file

In the project's root folder, create a file named exactly `.env` (no filename before
the dot) and add this line:

```
GEMINI_API_KEY=your_actual_key_here
```

**Important formatting rules:**
- No quotes around the key.
- No spaces around the `=`.
- No `export` keyword — that's a shell command, not valid inside a `.env` file.

The notebook automatically reads this file via `python-dotenv` — you don't need to
manually set environment variables in your terminal.

> This project's `.gitignore` already excludes `.env`, so your key won't accidentally
> get pushed to GitHub if you fork or extend this repo.

---

## 5. Add a PDF to work with

Place any text-based PDF (not a scanned image) into the `documents/` folder. A
syllabus, a textbook chapter, a research paper, a company handbook — anything works.

```
rag-pipeline/
├── documents/
│   └── your_file.pdf         ← put your PDF here
├── chroma_db/                 (created automatically once you run the ingest cell)
├── RAG_Workshop.ipynb          ← open and run this
├── requirements.txt
├── .env                        ← you created this in step 4
```

## 6. Open the notebook

```bash
jupyter notebook RAG_Workshop.ipynb
```

This opens the notebook in your browser. (You can also open it directly in VS Code if
you have the Jupyter extension installed — just click the `.ipynb` file and VS Code
will render it the same way.)

Make sure the notebook's kernel is set to your project's virtual environment (`venv`),
not your system Python — otherwise it won't find the installed packages. In Jupyter,
check **Kernel → Change Kernel**; in VS Code, click the kernel picker in the top-right
of the notebook and select the `venv` interpreter.

## 7. Run the notebook, cell by cell

Run each cell in order using **Shift + Enter**. Here's what to expect at each stage:

**Setup cell** — loads all imports and shared config (chunk size, embedding model name,
Gemini model, similarity threshold). Should just print confirmation with no errors.

**Ingest cells** — before running, edit the `PDF_PATH` variable to point to your PDF:
```python
PDF_PATH = r"path\to\your\documents\your_file.pdf"
```
Then run the cell. First run will also download the embedding model (~80MB, cached
after that). You'll see output ending with something like:
```
Stored 47 chunks in Chroma at ./chroma_db.
```
You only need to re-run this section when you switch to a different PDF.

**Retrieve cells** — edit the `query` variable to your question, then run:
```python
query = "What is AI?"
```
This prints the top matching chunks with similarity scores and page numbers, with no
LLM call yet — good for sanity-checking retrieval on its own.

**Generate cells** — run `generate_answer(query)` with your question. This performs
retrieval, sends the retrieved chunks to Gemini with the grounding system prompt, and
prints the answer plus which pages it came from. If the question can't be answered from
the document, it will say so explicitly instead of guessing:
```
I don't have that information in the document.
```

---

## Troubleshooting

**"Failed to send telemetry event ... capture() takes 1 positional argument but 3 were given"**
Harmless. This is a known bug in Chroma's anonymous usage-telemetry code and has
nothing to do with your data or results. Safe to ignore.

**`EnvironmentError: GEMINI_API_KEY is not set`**
Check that your `.env` file is in the same folder as the notebook, is named exactly
`.env`, and contains `GEMINI_API_KEY=your_key` with no quotes or extra spaces. Also
confirm the Setup cell (which calls `load_dotenv()`) has actually been run before the
Generate cell.

**`ValueError: Missing key inputs argument!` from `genai.Client()`**
This means the API key isn't reaching the client. Double-check the `.env` file
formatting, and make sure you re-ran the Setup cell after creating/editing `.env` —
notebooks don't automatically re-read `.env` unless `load_dotenv()` is re-executed.

**Retrieval returns results but generation says "I don't have that information"**
The similarity threshold (`MIN_SIMILARITY` in the Setup cell) may be filtering out
genuinely relevant chunks. Run the Retrieve cell with your question first to see the
actual similarity scores, and lower the threshold if correct matches are scoring just
below it. This is normal tuning, not a bug — similarity scores vary by embedding model
and how specific your question is.

**VS Code shows "An environment file is configured but terminal environment injection is disabled"**
Safe to dismiss. This refers to a separate VS Code setting
(`python.terminal.useEnvFile`) unrelated to how this notebook loads `.env` — it's
loaded directly via `python-dotenv` in the Setup cell.

**Notebook can't find installed packages / `ModuleNotFoundError`**
The notebook's kernel isn't pointed at your `venv`. Select the correct kernel (see step
8) and re-run the Setup cell.

---

## Project structure

```
rag-pipeline/
├── documents/            # drop PDFs here
├── chroma_db/              # auto-created; persistent vector store
├── RAG_Workshop.ipynb       # the full pipeline: setup, ingest, retrieve, generate
├── requirements.txt
├── .env                     # your Gemini API key 
```
