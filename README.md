# Multi-Utility LangGraph Chatbot

A Streamlit chatbot that combines Groq-hosted Llama 3.3 with PDF retrieval,
web search, calculator, and stock-price tools. Conversation history is stored
in a local SQLite database, and uploaded PDFs are indexed in memory with FAISS.

## Features

- Chat using `llama-3.3-70b-versatile` through Groq
- Upload PDFs and ask questions about their contents
- Search the web with DuckDuckGo
- Calculate basic arithmetic operations
- Retrieve a stock quote with the Alpha Vantage tool
- Create and switch between conversation threads
- Persist conversation checkpoints in `chatbot.db`
- Stream assistant responses in the Streamlit interface

## Project Structure

```text
chatbot_frontend.py
chatbot_groq.py
chatbot.db
raw/
  requirements.txt
  demo.py
  langgraph_backend.py
  langgraph_backend_database.py
  langgraph_mcp_backend.py
  langgraph_tool_backend.py
  streamlit_frontend.py
  streamlit_frontend_mcp.py
  streamlit_frontend_streaming.py
  streamlit_frontend_threading.py
  streamlit_frontend_tool.py
  streanlit_frontend_database.py
```

The main application is `chatbot_frontend.py`, backed by `chatbot_groq.py`.

## Requirements

- Windows or another environment supported by Python
- Python 3.10 or newer
- A Groq API key
- Internet access for Groq, Hugging Face model downloads, web search, and
  stock-price requests

## Installation

From Windows PowerShell, open the project directory and create a virtual
environment:

```powershell
cd C:\path\to\Chatbot-v1.0-main
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

Install the runtime packages:

```powershell
python -m pip install streamlit langchain-groq langchain-huggingface
python -m pip install langchain-community langchain-text-splitters
python -m pip install langgraph langgraph-checkpoint-sqlite
python -m pip install python-dotenv faiss-cpu requests pypdf ddgs
python -m pip install sentence-transformers
```

The bundled [raw/requirements.txt](raw/requirements.txt) contains a frozen
package list recorded for the original environment. It can be used for a
reproducible-style installation:

```powershell
python -m pip install -r raw\requirements.txt
```

## Configuration

Set the Groq API key as an environment variable before starting the app.

PowerShell:

```powershell
$env:GROQ_API_KEY="your-groq-api-key"
```

Command Prompt:

```bat
set GROQ_API_KEY=your-groq-api-key
```

Alternatively, create a `.env` file in the project root:

```dotenv
GROQ_API_KEY=your-groq-api-key
```

Do not commit `.env`, API keys, or credentials to Git.

## Run the Application

With the virtual environment active:

```powershell
python -m streamlit run chatbot_frontend.py
```

Streamlit normally opens the app at:

```text
http://localhost:8501
```

To bind explicitly to the local interface:

```powershell
python -m streamlit run chatbot_frontend.py --server.address 127.0.0.1 --server.port 8501
```

## Usage

1. Open the Streamlit URL.
2. Use **New Chat** to create a conversation thread.
3. Upload a PDF from the sidebar.
4. Ask questions about the document or use general tools.
5. Select an earlier thread from **Past conversations** to reopen it.

PDFs are indexed per thread and conversation checkpoints are stored in
`chatbot.db`.

## Security Note

API keys must be kept private. If a key has been shared in chat, a terminal
command, logs, screenshots, or source control, revoke it and generate a new
key. The stock-price service may also require replacing or securing its API
credential before production use.
