# LangChain Research Assistant

A multi-agent research workflow built with LangChain, Groq, Tavily, and Streamlit. The project searches the web for relevant sources, scrapes the most useful page, writes a structured research report, and has a critic model review the output.

## Overview

This project demonstrates a research pipeline made of:

- a search agent that queries the web using Tavily
- a reader agent that scrapes a selected URL
- a writer chain that generates a research report
- a critic chain that evaluates the final report
- a Streamlit UI for interacting with the system

The main logic lives in:

- [src/agents/agents.py](src/agents/agents.py)
- [src/pipelines/pipleine.py](src/pipelines/pipleine.py)
- [src/tools/tools.py](src/tools/tools.py)
- [app.py](app.py)
- [main.py](main.py)

## Features

### Search agent
The search agent uses Tavily to find recent and relevant information about a topic.

### Reader agent
The reader agent scrapes the best URL returned by the search step and extracts readable content.

### Writer chain
The writer chain creates a structured report with:

- Introduction
- Key Findings
- Conclusion
- Sources

### Critic chain
The critic chain reviews the generated report and gives:

- a score
- strengths
- areas for improvement
- a verdict

### Streamlit interface
The app includes a styled UI that allows the user to submit a research topic and view the pipeline output.

## Project structure

```text
LangChain_Project/
├── app.py
├── main.py
├── pyproject.toml
├── requirements.txt
├── README.md
├── src/
│   ├── agents/
│   │   ├── __init__.py
│   │   └── agents.py
│   ├── pipelines/
│   │   ├── __init__.py
│   │   └── pipleine.py
│   ├── tools/
│   │   ├── __init__.py
│   │   └── tools.py
│   └── __init__.py
└── .env
```

## Tech stack

- Python 3.12+
- LangChain
- Groq LLM via `langchain-groq`
- Tavily search API
- BeautifulSoup + readability + trafilatura for scraping
- Streamlit for interface

## Environment variables

Create a `.env` file in the project root with the following values:

```env
TAVILY_API_KEY=your_tavily_api_key
GROQ_API_KEY=your_groq_api_key
```

## Installation

1. Clone the repository.
2. Create a virtual environment:

```bash
python -m venv .venv
```

3. Activate it:

On Windows:

```powershell
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

## Run the app

### Streamlit UI

```bash
streamlit run app.py
```

### Direct pipeline run

```bash
python main.py
```

## Example usage

The pipeline is designed to work like this:

```python
from src.pipelines.pipleine import run_research_pipeline

result = run_research_pipeline("Impact of AI on the future of work and employment")
print(result["report"])
print(result["feedback"])
```

## Notes

- The scraper uses several extraction strategies to improve article readability.
- The search and reading workflow is intentionally lightweight and easy to extend.
- The tool set can be expanded with additional agents or data sources for more complex research tasks.

## License

This project is intended for learning, experimentation, and research workflows.
