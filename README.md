# 🧠 AI Document Summarizer (Python + Flask + Cohere API)

A simple **AI-powered document summarizer** built with **Python** and **Flask** that uses **Cohere API** to generate concise summaries from long documents or text inputs.

---

## 🚀 Features
- ✨ Summarizes long text into short, readable summaries  
- 🧠 Uses **Cohere API** for natural language understanding  
- ⚙️ RESTful API built with **Flask**  
- 📄 Supports plain text input  
- 🔐 Secure configuration using environment variables  

---

## 🧩 Tech Stack
- **Backend:** Flask (Python)  
- **AI Integration:** Cohere API  
- **HTTP Client:** requests / cohere SDK  
- **Package Management:** pip / virtualenv  

---

## 📸 Workflow
1. User sends a text input to the Flask endpoint.  
2. Flask backend calls **Cohere API** with the text.  
3. Cohere returns a summarized version.  
4. Flask returns the summary as JSON.  

---

## 📦 API Endpoints
| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/summarize` | Summarize document or text content |

**Example Request:**
```json
{
  "text": "Artificial Intelligence is transforming industries by automating tasks, improving efficiency, and driving innovation..."
}
