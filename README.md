# 🤖 AI Resume Screening Automation using n8n

An AI-powered resume screening workflow built with **n8n**, **Ollama (Qwen3:4B)**, **Google Sheets**, and **Gmail**.

## 🚀 Features

- Upload resume PDF through Chat
- Extract text from PDF
- AI-based resume analysis
- Structured JSON output
- Automatic candidate screening
- Save results to Google Sheets
- Send automated Gmail notifications

## 🛠️ Tech Stack

- n8n
- Ollama
- Qwen3:4B
- Google Sheets
- Gmail
- Structured Output Parser

---

## 📋 Workflow

1. Upload Resume PDF
2. Extract Resume Text
3. AI Agent analyzes the resume
4. Structured Output Parser returns JSON
5. IF Node checks candidate status
6. Save candidate details to Google Sheets
7. Send Gmail notification

---

## 🧠 Screening Rule

The candidate is shortlisted **only if both Python and FastAPI are present** in the resume.

---

## 📊 Workflow Architecture

```text
Chat Trigger
      │
      ▼
Extract From File
      │
      ▼
AI Agent
 ├── Ollama Chat Model
 └── Structured Output Parser
      │
      ▼
IF Node
 ├── Shortlisted
 │      │
 │      ▼
 │ Google Sheets
 │      │
 │      ▼
 │ Gmail
 │
 └── Rejected
        │
        ▼
   Google Sheets
```

---

## 📸 Screenshots

### Workflow Overview

![Workflow](workflow-screenshot/workflow-overview.png)

### AI Agent Configuration

![AI Agent](workflow-screenshot/ai-agent-config.png)

### Workflow Execution

![Execution](workflow-screenshot/ai-agent-config2.png)

---

## ⚙️ Setup

1. Import the workflow into n8n.
2. Configure Ollama credentials.
3. Select **qwen3:4b**.
4. Configure Google Sheets credentials.
5. Configure Gmail credentials.
6. Upload a resume PDF and run the workflow.

---

## ⚠️ Note

This repository does **not** include credentials. Configure your own credentials before running the workflow.

---

## 👨‍💻 Author

**Nitin Chaudhary**
