# Website Summarizer (Ollama)

A lightweight project that extracts and summarizes web pages using a local Ollama model. The workflow is:

1. Run a local Ollama server.
2. Scrape website content with `scraper.py`.
3. Open and run the notebook `website-summarizer.ipynb` to generate summaries.

---

## Prerequisites

- **Ollama** installed and available on your PATH. You will need to run the Ollama server locally.
- **Python 3.8+** (3.10+ recommended).
- A working terminal / command line.
- Optionally: **Cursor**, **VS Code**, or another Jupyter-capable environment.

---

## Quick Setup

### 1. Start Ollama

Open a terminal and run:

```bash
ollama serve
```

This must be running before you use the notebook.

### 2. Create a virtual environment (if you don’t have one)

From the project root:

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

After activation your prompt should show `(.venv)`.

### 4. Install Python dependencies

Install the required packages into the activated `.venv`:

```bash
pip install markdown requests openai beautifulsoup4 ipykernel
```

> Tip: You can also create a `requirements.txt` with these packages and run `pip install -r requirements.txt`.

### 5. (Optional) Register the `.venv` kernel with Jupyter

If the notebook kernel does not show up, run:

```bash
python -m ipykernel install --user --name=.venv --display-name ".venv"
```

Then select the `.venv` kernel in your Jupyter/Notebook UI.

---

## Run the project

1. Make sure `ollama serve` is running.
2. Open this project in Cursor (or your preferred Jupyter environment).
3. Open the notebook file `website-summarizer.ipynb` and select the `.venv` kernel.
4. Open a terminal in the same folder (project root) and ensure the `.venv` is activated.
5. Run the scraper to collect website content:

```bash
python scraper.py
```

6. Return to `website-summarizer.ipynb` and run each cell in order.

---

## Troubleshooting

- **`ModuleNotFoundError: No module named 'markdown'`** — make sure the `.venv` is activated and run `pip install markdown` inside it.
- **Notebook kernel not showing** — run the ipykernel install command above and restart Jupyter/your editor.
- **`ollama` command not found** — ensure Ollama is installed and the CLI is on your PATH.
- If you see environment conflicts, recreate the venv (`python -m venv .venv`) and reinstall dependencies.

---

## Project layout

```
/ (project root)
├─ .venv/                 # virtual environment
├─ scraper.py             # scraper script that fetches website content
├─ website-summarizer.ipynb
├─ README.md
```

---
