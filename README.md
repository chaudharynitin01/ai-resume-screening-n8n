# AI Resume Screening Automation using n8n

This n8n workflow automatically analyzes uploaded resumes and classifies candidates as Shortlisted or Rejected.

## Workflow

1. User uploads a resume PDF through Chat Trigger.
2. Extract From File reads the resume text.
3. AI Agent analyzes the resume.
4. Structured Output Parser returns structured JSON.
5. IF node checks the candidate status.
6. Candidate details are saved in Google Sheets.
7. Gmail sends a selection or rejection email.

## Technologies Used

- n8n
- Ollama
- Qwen3:4B
- Google Sheets
- Gmail
- Structured Output Parser

## Screening Rule

A candidate is shortlisted only when both Python and FastAPI are clearly mentioned in the resume.

## Workflow Structure

```text
Chat Trigger
    ↓
Extract From File
    ↓
AI Agent
    ├── Ollama Chat Model
    └── Structured Output Parser
    ↓
IF Node
    ├── Shortlisted → Google Sheets → Gmail
    └── Rejected → Google Sheets → Gmail


## Setup
Import the workflow JSON into n8n.
Connect Ollama credentials.
Select the qwen3:4b model.
Connect Google Sheets credentials.
Connect Gmail credentials.
Select your Google Sheet.
Test the workflow by uploading a resume PDF.
# AI Resume Screening Automation using n8n

This n8n workflow automatically analyzes uploaded resumes and classifies candidates as Shortlisted or Rejected.

## Workflow

1. User uploads a resume PDF through Chat Trigger.
2. Extract From File reads the resume text.
3. AI Agent analyzes the resume.
4. Structured Output Parser returns structured JSON.
5. IF node checks the candidate status.
6. Candidate details are saved in Google Sheets.
7. Gmail sends a selection or rejection email.

## Technologies Used

- n8n
- Ollama
- Qwen3:4B
- Google Sheets
- Gmail
- Structured Output Parser

## Screening Rule

A candidate is shortlisted only when both Python and FastAPI are clearly mentioned in the resume.

## Workflow Structure

```text
Chat Trigger
    ↓
Extract From File
    ↓
AI Agent
    ├── Ollama Chat Model
    └── Structured Output Parser
    ↓
IF Node
    ├── Shortlisted → Google Sheets → Gmail
    └── Rejected → Google Sheets → Gmail


## Setup
Import the workflow JSON into n8n.
Connect Ollama credentials.
Select the qwen3:4b model.
Connect Google Sheets credentials.
Connect Gmail credentials.
Select your Google Sheet.
Test the workflow by uploading a resume PDF.