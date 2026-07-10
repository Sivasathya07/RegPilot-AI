# RegPilot AI
### AI-Powered Agentic Compliance Assistant for SEBI Regulations

## Overview

RegPilot AI is an AI-powered compliance automation platform designed to help SEBI-regulated organizations efficiently manage regulatory circulars and compliance requirements. The system leverages Agentic AI, Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and OCR to transform lengthy regulatory documents into actionable compliance workflows.

The platform automatically summarizes SEBI circulars, identifies regulatory changes, determines impacted departments, generates compliance tasks, extracts deadlines, assesses compliance risks, and provides intelligent reminders through a centralized dashboard.

---

## Problem Statement

**Agentic Compliance – From Regulatory Text to Operational Action**

Financial institutions spend significant time manually reading SEBI circulars to identify regulatory changes, assign responsibilities, and track compliance deadlines. This manual process is time-consuming, error-prone, and increases regulatory risk.

---

## Proposed Solution

RegPilot AI automates the compliance lifecycle by:

- Reading SEBI circulars automatically
- Summarizing regulatory updates
- Detecting regulatory changes
- Identifying affected departments
- Generating compliance checklists
- Extracting important deadlines
- Assigning compliance tasks
- Tracking task completion
- Sending automated reminders
- Providing an AI-powered compliance assistant

---

## Key Features

- AI-powered document understanding
- OCR support for scanned circulars
- Multi-Agent AI workflow
- Retrieval-Augmented Generation (RAG)
- Compliance task generation
- Deadline extraction
- Department impact analysis
- Compliance risk assessment
- Intelligent chatbot for regulatory queries
- Compliance dashboard with task tracking

---

## Technology Stack

### Frontend
- React.js
- Tailwind CSS

### Backend
- FastAPI (Python)

### AI & LLM
- Groq API (Llama 3.3)
- LangChain
- LangGraph

### RAG
- ChromaDB
- Sentence Transformers (all-MiniLM-L6-v2)

### OCR
- Tesseract OCR

### Database
- MongoDB

### Authentication
- JWT Authentication
- Role-Based Access Control (RBAC)

### Notifications
- SMTP Email Service

---

## System Workflow

1. User uploads a SEBI circular (PDF or scanned document).
2. OCR extracts text from scanned documents.
3. Document is converted into vector embeddings.
4. Embeddings are stored in ChromaDB.
5. LangGraph coordinates multiple AI agents.
6. Groq Llama 3.3 analyzes the regulation.
7. AI generates:
   - Summary
   - Compliance checklist
   - Department mapping
   - Deadline extraction
   - Compliance risk assessment
8. MongoDB stores tasks, users, and compliance records.
9. React dashboard displays compliance progress.
10. Email reminders notify users before deadlines.

---

## Architecture

```
User
   │
React Dashboard
   │
FastAPI Backend
   │
──────────────────────────────────────
OCR (Tesseract)
        │
Document Parser
        │
Sentence Transformers
        │
ChromaDB (Vector Database)
        │
LangGraph AI Agents
        │
Groq API (Llama 3.3)
        │
MongoDB
        │
Dashboard & Notifications
```

---

## Future Enhancements

- Integration with Jira and Microsoft Teams
- WhatsApp and Slack notifications
- Multi-regulator support (SEBI, RBI, IRDAI, PFRDA)
- Compliance analytics dashboard
- Predictive compliance risk scoring
- Automatic regulation comparison across document versions

---

## Project Status

🚧 Idea Stage (Hackathon Submission)

This repository currently contains the proposed architecture, documentation, and project planning for the SEBI Securities Market TechSprint @ GFF 2026. Development will continue as the project progresses.

---

## Team

**Team Name:** *Elite Innovators*

**Members:**
- Sivasathya S
- Tharika Shree S
- Srimathi N

---

## License

This project is developed as part of the **SEBI Securities Market TechSprint @ Global FinTech Fest (GFF) 2026**.
