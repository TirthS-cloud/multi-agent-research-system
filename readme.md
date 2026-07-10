# Multi-Agent Research System

A Multi-Agent AI Research System built using Python, Streamlit, and LangChain. The application coordinates multiple AI agents to perform research tasks, gather information, analyze results, and generate structured research reports.

## Features

- Multi-agent architecture
- AI-powered research workflow
- Automated information gathering
- Report generation
- Streamlit web interface
- Modular project structure
- Environment variable support

## Tech Stack

- Python
- Streamlit
- LangChain
- LangChain Community
- LangChain OpenAI / Groq (Configurable)
- Tavily Search API
- BeautifulSoup
- Requests
- Pandas

## Project Structure

```
.
├── app.py
├── agents.py
├── pipeline.py
├── tools.py
├── requirements.txt
├── .env.example
└── README.md
```

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/multi-agent-research-system.git

cd multi-agent-research-system

python -m venv venv

source venv/bin/activate

pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file.

For Groq:

```env
GROQ_API_KEY=YOUR_API_KEY
```

or for OpenAI:

```env
OPENAI_API_KEY=YOUR_API_KEY
```

## Run

```bash
streamlit run app.py
```

## Future Improvements

- Chat history
- Export research reports
- Multiple LLM provider support
- Better UI/UX
- Progress tracking
- Source citations
- Error handling improvements

## Disclaimer

This project was customized and configured from an open-source implementation for educational and learning purposes.