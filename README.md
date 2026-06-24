# Advanced AI Chat Application

A ChatGPT-like conversational AI application built using **LangGraph**, **Streamlit**, **Groq LLMs**, and **SQLite**. The application supports persistent memory, multi-session conversations, real-time response streaming, and conversation history management.

## Features

- 💬 ChatGPT-style conversational interface
- 🧠 Persistent memory using LangGraph Checkpointing
- 📂 SQLite-backed conversation storage
- 🔄 Multi-thread chat management
- ⚡ Real-time token streaming responses
- 📜 Conversation history retrieval
- 🎯 Stateful workflow orchestration with LangGraph
- 🖥️ Interactive Streamlit frontend

## Tech Stack

- Python
- Streamlit
- LangGraph
- LangChain
- Groq API (Llama 3.3 70B)
- SQLite

## Project Structure

```text
├── streamlit_frontend_database.py   # Streamlit UI
├── langgraph_database_backend.py    # LangGraph workflow & database logic
├── chatbot.db                       # SQLite database (generated automatically)
├── requirements.txt                 # Project dependencies
├── .env                             # API keys and environment variables
└── README.md
```

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd advanced-chat-application
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/Mac**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

## Running the Application

```bash
streamlit run streamlit_frontend_database.py
```

The application will start on:

```text
http://localhost:8501
```

## How It Works

1. User sends a message through the Streamlit interface.
2. LangGraph manages conversation state.
3. SQLite Checkpointer stores messages and conversation history.
4. Groq-hosted Llama model generates responses.
5. Responses are streamed back to the UI in real time.
6. Users can create, switch, and resume conversations seamlessly.

## Future Enhancements

- Retrieval-Augmented Generation (RAG)
- Document Upload & Chat
- User Authentication
- Conversation Search
- Export Chat History
- Multi-LLM Support

## Author

**Abdul Khazmuddin**
M.Tech CSE, IIT Patna