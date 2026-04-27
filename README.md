# Build-and-Deploy-an-End-to-End-AI-Agent-Chatbot-with-Docker


## 📌 Overview

This project implements a **production-ready AI Agent Chatbot** using **LangGraph, LangChain, FastAPI, and Streamlit**, enabling dynamic reasoning, tool usage, and real-time interaction through a web interface.

The system integrates **LLMs (via ChatGroq)** with external tools and provides a **full-stack pipeline** from backend API to frontend UI, with optional Docker deployment.

---

## 🧠 Key Features

* ✔️ ReAct-based AI Agent using LangGraph
* ✔️ FastAPI backend for scalable API serving
* ✔️ Streamlit frontend for interactive UI
* ✔️ Dynamic model selection (LLaMA3 / Mixtral)
* ✔️ Tool integration (Tavily Search)
* ✔️ Modular and extensible architecture
* ✔️ Ready for Docker deployment

---

## ⚙️ System Architecture

### 🔹 Backend (FastAPI)

* Handles API requests
* Initializes LLM dynamically
* Runs LangGraph ReAct Agent
* Returns structured responses

### 🔹 AI Agent (LangGraph + LangChain)

* Uses ReAct reasoning framework
* Integrates external tools (search)
* Processes user queries step-by-step

### 🔹 Frontend (Streamlit)

* User-friendly chat interface
* Model selection dropdown
* Displays final AI responses

---

## 🔁 Workflow

1. User enters prompt in Streamlit UI
2. Request sent to FastAPI `/chat` endpoint
3. Backend:

   * Initializes selected LLM
   * Creates agent using LangGraph
   * Executes reasoning workflow
4. Agent uses tools if required
5. Response returned and displayed

---

## 🧩 Tech Stack

* Python
* FastAPI
* Streamlit
* LangChain
* LangGraph
* ChatGroq (LLM API)
* Tavily Search API
* Uvicorn

---

## 📦 Installation

### 1️⃣ Clone the Repository

```bash id="cln1"
git clone <your-repo-url>
cd project-folder
```

### 2️⃣ Create Virtual Environment

```bash id="venv1"
python -m venv .venv
source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows
```

### 3️⃣ Install Dependencies

```bash id="dep1"
pip install fastapi uvicorn streamlit requests langchain langgraph langchain_groq langchain_community
```

---

## 🔑 Environment Variables

Set your API keys:

```bash id="env1"
export GROQ_API_KEY=your_key
export TAVILY_API_KEY=your_key
```

Or in Python:

```python id="env2"
os.environ["GROQ_API_KEY"] = "your_key"
os.environ["TAVILY_API_KEY"] = "your_key"
```

---

## ▶️ Running the Application

### Start FastAPI Backend

```bash id="run1"
python app.py
```

Backend runs at:

```
http://127.0.0.1:8000
```

---

### Start Streamlit Frontend

```bash id="run2"
streamlit run app_ui.py
```

---

## 🧪 API Usage

### Endpoint:

```
POST /chat
```

### Sample Request:

```json id="req1"
{
  "system_prompt": "You are a helpful AI assistant",
  "model_name": "llama3-70b-8192",
  "messages": ["What is AI?"]
}
```

---

## 💡 Supported Models

* `llama3-70b-8192`
* `mixtral-8x7b-32768`

---

## 🖥️ UI Features

* System prompt customization
* Model selection dropdown
* Chat input box
* Clean response display

---

## 🐳 Docker (Optional Deployment)

### Sample Dockerfile

```dockerfile id="dock1"
FROM python:3.10

WORKDIR /app
COPY . .

RUN pip install --no-cache-dir -r requirements.txt

CMD ["python", "app.py"]
```

### Build & Run

```bash id="dock2"
docker build -t ai-agent-chatbot .
docker run -p 8000:8000 ai-agent-chatbot
```

---

## 📊 Example Use Cases

* AI assistants
* Research automation
* Real-time Q&A systems
* Tool-augmented chatbots
* Enterprise AI workflows

---

## 🔮 Future Enhancements

* Add memory (conversation history)
* Integrate vector DB (RAG)
* Multi-agent orchestration
* Authentication & rate limiting
* Deploy on cloud (AWS/GCP)

---

## 📜 License

This project is for educational and development purposes.

---

## 👨‍💻 Author

Hari Sankar
