1. # Occams Advisory AI Assistant 🤖

A **Streamlit-based AI chatbot** for Occams Advisory.  
It scrapes the website, builds embeddings, and answers user questions **(`app.py`)**.  

---

2. ## 🚀 Workflow

1. **Scraper** → Downloads website content → `knowledge.json`  
2. **Chunking** → Splits content → `chunks.json`  
3. **Embeddings + FAISS** → Creates a semantic index → `faiss_index/`  
4. **Chatbot** → Uses Ollama (local LLM) + LangGraph → Streamlit UI  

[Scraper] → knowledge.json
      ↓
[Chunking] → chunks.json
      ↓
[Embeddings + FAISS] → faiss_index/
      ↓
[Retriever + LLM] → Chatbot (Streamlit UI)


3. Install Ollama

Ollama is required to run the local LLM.

Windows & macOS:
Download from https://ollama.com/download
 and install.

Linux:
curl -fsSL https://ollama.com/install.sh | sh


4. Pull the Model

This project uses Phi-3 Mini (a lightweight local LLM).

**ollama pull phi3:mini**

5. Run the model
 
**ollama run phi3:mini**


6. Check available models:

**ollama list**

7. Install Dependencies

In the VS Code terminal:

**pip install -r requirements.txt**

8. Run the Streamlit app:

**streamlit run main.py**

