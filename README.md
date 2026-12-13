# Enterprise Knowledge Assistant

This project is a role-aware Retrieval-Augmented Generation (RAG) application.
Users select a role, ask questions, and the backend retrieves relevant PDF chunks,
filters them through the role-based document registry, reranks them, and sends only
authorized context to an Ollama language model.

## Start locally

### 1. Backend

```powershell
cd E:\enterprise_rag-main\enterprise_rag-main
C:/Users/LENOVO/AppData/Local/Programs/Python/Python312/python.exe -m pip install -r requirements.txt
C:/Users/LENOVO/AppData/Local/Programs/Python/Python312/python.exe -m vector_store.build_index
C:/Users/LENOVO/AppData/Local/Programs/Python/Python312/python.exe -m uvicorn main:app --reload --port 8000
```

Optional LLM setup:

```powershell
# Install Ollama, then run:
ollama pull llama3.2
ollama serve
```

If Ollama is unavailable, the backend still starts and returns a grounded summary
from the authorized retrieved PDF context.

### 2. Frontend

Open a second terminal:

```powershell
cd E:\enterprise_rag-main\enterprise_rag-main\frontend
npm install
npm run dev
```

Open the Vite URL shown in the terminal, normally `http://localhost:5173`.

## API

- `GET /health` - backend health
- `GET /documents?role=employee` - authorized document list
- `POST /ask` - role-aware question answering
- `POST /upload` - upload and index a PDF

Interactive API documentation is available at `http://127.0.0.1:8000/docs`.
