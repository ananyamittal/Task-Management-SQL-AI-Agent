# Task-Management-SQL-AI-Agent

A chatbot that manages a task list using natural language. Built with
Streamlit, LangChain and Groq, it talks to a SQLite database through a
SQL agent, so you can create, read, update and delete tasks by chatting.

## Features
- Natural-language CRUD on a `tasks` table (SQLite)
- SQL agent using LangChain's `SQLDatabaseToolkit`
- Conversation memory within a session
- Task lists shown as tables in the chat

## Setup
1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and add your key:
   - `GROQ_API_KEY` from console.groq.com
     
3. Run the app (the database is created automatically on first run):
   ```
   streamlit run ./3_sql_agent.py
   ```

## Example prompts
- "Add a task: finish RAG project"
- "Show my pending tasks"
- "Mark the RAG task as completed"
- "Delete the task with id 3"

## What I learned
- How SQL agents inspect a schema and generate queries
- Writing a system prompt that constrains agent behaviour
- Caching an agent in Streamlit with `st.cache_resource`

## Future improvements
- Add guardrails to block destructive queries
- Add an evaluation set to measure query accuracy
- Serve the agent through a FastAPI backend
