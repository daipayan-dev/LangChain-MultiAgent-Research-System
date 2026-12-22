# Multi-Agent Research Assistant

A LangChain-powered research workflow that searches the web, reads a relevant source, drafts a structured report, and asks a critic chain to review it. A Streamlit interface makes the workflow easy to try locally.

## What it does

- Searches for recent material with Tavily.
- Extracts readable content from a selected result.
- Produces a report with an introduction, key findings, conclusion, and sources.
- Reviews the draft and returns a score, strengths, improvement areas, and verdict.

## Built with

Python 3.12+, LangChain, Groq, Tavily, BeautifulSoup, readability-lxml, trafilatura, and Streamlit.

## Run locally

1. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/daipayan-dev/LangChain-MultiAgent-Research-System.git
   cd LangChain-MultiAgent-Research-System
   ```

2. Create and activate a virtual environment, then install dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows PowerShell: .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root and add your API keys:

   ```env
   GROQ_API_KEY=your_groq_api_key
   TAVILY_API_KEY=your_tavily_api_key
   ```

4. Start the interface:

   ```bash
   streamlit run app.py
   ```

Keep API keys private; do not commit your `.env` file. The application makes external search and model API calls, so valid credentials and network access are required.

## Project layout

```text
.
├── app.py                       # Streamlit interface
├── main.py                      # Command-line entry point
└── src/
    ├── agents/agents.py         # Agent and chain definitions
    ├── pipelines/pipleine.py    # Research workflow
    └── tools/tools.py           # Search and reading tools
```

Generated research is a starting point, not a substitute for checking the cited sources.