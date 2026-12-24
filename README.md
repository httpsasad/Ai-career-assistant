# Ai-career-assistant
 AI Career Assistant

An AI-powered full-stack career platform that analyzes resumes, matches candidates with job descriptions, generates personalized cover letters, and provides role-specific interview preparation.









🌟 Overview

AI Career Assistant is a production-style full-stack application built to make the job-search process smarter and more personalized.

Instead of providing a generic AI chatbot, the platform combines:

Resume parsing

ATS-style scoring

Job-description matching

Semantic embeddings

Retrieval-Augmented Generation (RAG)

LLM-powered recommendations

Personalized cover letters

AI interview preparation

Interview-answer evaluation

Job URL extraction

Resume analysis history

Downloadable PDF reports

JWT-based authentication

The application is designed around one central idea:

Use the candidate's actual resume context to generate useful, job-specific career guidance while minimizing unsupported AI-generated claims.

🖥️ Application Preview

Dashboard



Resume Analysis & ATS Scoring



AI Interview Preparation



These visuals represent the application UI and feature flow implemented in the project and are included to make the repository easier to understand at a glance.

## Screenshots

> Captured locally with a demo account and a synthetic demo resume, using the app's offline fallback responses (no LLM API key configured).

![Dashboard with demo resume and ATS activity](screenshots/dashboard.png)
*Dashboard (demo account and demo data).*

![Analyze Resume upload form](screenshots/upload-resume.png)
*Resume upload and optional job-description form.*

![Analysis results with ATS score, skills match and suggestions](screenshots/analysis-result.png)
*Analysis result for a demo resume — offline fallback suggestions, no LLM key.*

![Interview preparation questions with answer tips](screenshots/interview-prep.png)
*Interview prep questions (offline fallback, no LLM key).*

![Cover letter generator with demo company and generated letter](screenshots/cover-letter.png)
*Cover-letter generator with demo data — offline fallback text, no LLM key.*

✨ Key Features

📄 AI Resume Analysis

Upload a resume in:

PDF

DOCX

TXT

The backend extracts the resume text, cleans it, and uses an LLM to structure information such as:

Name

Email

Phone

Summary

Skills

Experience

Education

Certifications

Total experience

📊 ATS-Style Resume Scoring

The platform calculates an ATS-style score using a hybrid approach:

Component

Weight

Semantic similarity between resume & job description

40%

Keyword / skill overlap

40%

Resume structure & formatting heuristics

20%

The result also includes:

Matching skills

Missing skills

Resume improvement suggestions

Recommended career roles

Note: This is an application-level ATS-style scoring system, not an official score from a commercial ATS vendor.

🎯 Job Description Matching

Users can provide a target job description and receive:

Matching skills

Missing skills

Relevant recommendations

Job-fit insights

Career role suggestions

This helps candidates understand exactly where their resume aligns with a target position.

🧠 RAG-Powered Career Suggestions

Resume content is:

Split into smaller chunks

Converted into embeddings using sentence-transformers

Stored with the resume

Retrieved using cosine similarity when an AI task needs context

Passed to the LLM as relevant resume context

This RAG workflow is used for:

Resume improvement suggestions

Career role recommendations

Cover-letter generation

Interview question generation

The goal is to ground AI output in the candidate's actual resume instead of relying only on the model's general knowledge.

🤖 Dual LLM Provider with Fallback

The application supports two LLM providers:

Primary

Groq

Fallback

OpenAI

If the primary provider fails or is unavailable, the backend automatically attempts the fallback provider.

There is also an offline fallback response layer for selected structured tasks when no usable LLM provider is available.

This makes the application more resilient during development and testing.

✉️ AI Cover Letter Generator

Generate personalized cover letters using:

Resume context

Job description

Company name

Role title

Selected tone

The generator is explicitly instructed not to invent unsupported candidate facts.

A streaming endpoint is also available for progressive AI output.

🎤 AI Interview Preparation

Generate role-specific interview questions across:

Technical

Behavioral

Situational

Each generated question includes a short answering tip.

Users can also submit their own interview answers and receive:

Score

Strengths

Improvement areas

Sample improved answer

🔗 Job URL Import

The application can extract job-posting information from a supplied URL, including available:

Job title

Company

Job description

Requirements

The scraper uses HTTP fetching and HTML parsing with BeautifulSoup.

📚 Resume & Career History

Authenticated users can keep track of:

Uploaded resumes

Resume analyses

Cover letters

Interview question sets

Analysis comparisons

The history API also supports comparing previous analyses.

📑 Professional PDF Reports

Resume analysis results can be exported as downloadable PDF reports using ReportLab.

🔐 Authentication & Security

The backend includes:

User registration

Login

Access tokens

Refresh tokens

JWT validation

Password hashing with bcrypt

Protected routes

User-owned resources

🏗️ System Architecture

                    ┌──────────────────────────┐
                    │        React UI          │
                    │ React + Vite + Tailwind  │
                    └────────────┬─────────────┘
                                 │
                           REST / Axios
                           JWT Bearer Auth
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │       FastAPI API        │
                    │      Python Backend      │
                    └────────────┬─────────────┘
                                 │
            ┌────────────────────┼────────────────────┐
            │                    │                    │
            ▼                    ▼                    ▼
      Resume Parser        ATS / Matching       RAG Services
      PDF/DOCX/TXT         Embeddings           Chunk + Retrieve
            │                    │                    │
            └────────────────────┼────────────────────┘
                                 │
                  ┌──────────────┴──────────────┐
                  │                             │
                  ▼                             ▼
          LLM Integration                Database Layer
       Groq → OpenAI fallback         PostgreSQL / SQLite
                  │
                  ▼
       Sentence Transformers
         Local Embeddings

🧩 Backend API Modules

Module

Purpose

/api/auth

Registration, login, refresh tokens, current user

/api/resumes

Resume upload, retrieval, listing, deletion

/api/analysis

ATS scoring, job matching, analysis, reports

/api/cover-letters

AI cover-letter generation and streaming

/api/interview

Interview generation and answer evaluation

/api/history

Career history and analysis comparison

/api/scraper

Job URL / job-description extraction

FastAPI automatically exposes interactive API documentation at:

http://localhost:8000/docs

🛠️ Technology Stack

Frontend

React 18

Vite

Tailwind CSS

React Router

Axios

React Markdown

Recharts

Lucide React

Backend

Python 3.11+

FastAPI

Uvicorn

SQLAlchemy

Pydantic

Pydantic Settings

Database

PostgreSQL

SQLite development fallback

SQLAlchemy ORM

pgvector dependency / extension support

AI / ML

Groq

OpenAI

Sentence Transformers

all-MiniLM-L6-v2

NumPy

Scikit-learn

RAG

Cosine similarity

Documents & Web Extraction

pypdf

pdfplumber

python-docx

ReportLab

BeautifulSoup4

HTTPX

Security

JWT

bcrypt

python-jose

CORS

📁 Project Structure

ai-career-assistant/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── deps.py
│   │   │   └── routes/
│   │   │       ├── analysis.py
│   │   │       ├── auth.py
│   │   │       ├── cover_letter.py
│   │   │       ├── history.py
│   │   │       ├── interview.py
│   │   │       ├── resume.py
│   │   │       └── scraper.py
│   │   │
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   └── security.py
│   │   │
│   │   ├── db/
│   │   │   ├── database.py
│   │   │   └── models.py
│   │   │
│   │   ├── schemas/
│   │   │   └── schemas.py
│   │   │
│   │   ├── services/
│   │   │   ├── ats_service.py
│   │   │   ├── embedding_service.py
│   │   │   ├── llm_service.py
│   │   │   ├── rag_service.py
│   │   │   ├── report_service.py
│   │   │   ├── resume_parser.py
│   │   │   └── scraper_service.py
│   │   │
│   │   └── main.py
│   │
│   ├── .env.example
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   └── client.js
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── .gitignore
└── README.md

⚙️ Installation & Setup

1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/ai-career-assistant.git
cd ai-career-assistant

2. Backend Setup

Create and activate a virtual environment:

cd backend

python -m venv venv

Windows:

venv\Scripts\activate

Linux / macOS:

source venv/bin/activate

Install dependencies:

pip install -r requirements.txt

3. Configure Environment Variables

Copy the example file:

cp .env.example .env

On Windows:

copy .env.example .env

Update .env:

DATABASE_URL=postgresql+psycopg2://postgres:postgres@localhost:5432/career_assistant

SECRET_KEY=your-long-random-secret-key

GROQ_API_KEY=your-groq-api-key
GROQ_MODEL=llama-3.3-70b-versatile

OPENAI_API_KEY=your-openai-api-key
OPENAI_MODEL=gpt-4o-mini

EMBEDDING_MODEL=all-MiniLM-L6-v2
EMBEDDING_DIM=384

CORS_ORIGINS=http://localhost:5173
ENV=development

🔑 API Keys

Groq is used as the primary LLM provider.

OpenAI is supported as an automatic fallback.

The local embedding model does not require an external API key.

4. PostgreSQL Setup

Create the database:

createdb career_assistant

Make sure your PostgreSQL installation has the pgvector extension available if you intend to use the vector extension.

The application attempts to enable the extension at startup when using PostgreSQL.

Development Fallback

If PostgreSQL is unavailable, the backend automatically falls back to:

career_assistant.db

using SQLite.

5. Start the Backend

From the backend directory:

uvicorn app.main:app --reload --port 8000

Backend:

http://localhost:8000

API documentation:

http://localhost:8000/docs

Health check:

http://localhost:8000/health

6. Start the Frontend

Open another terminal:

cd frontend
npm install
npm run dev

Frontend:

http://localhost:5173

The Vite development server proxies /api requests to the FastAPI backend.

🔐 Environment Variables

Variable

Purpose

Required

DATABASE_URL

Database connection

Yes

SECRET_KEY

JWT signing secret

Yes

ALGORITHM

JWT algorithm

No

ACCESS_TOKEN_EXPIRE_MINUTES

Access-token lifetime

No

REFRESH_TOKEN_EXPIRE_DAYS

Refresh-token lifetime

No

GROQ_API_KEY

Primary LLM API key

Recommended

GROQ_MODEL

Groq model

No

OPENAI_API_KEY

LLM fallback

Optional

OPENAI_MODEL

OpenAI fallback model

No

EMBEDDING_MODEL

Local embedding model

No

EMBEDDING_DIM

Embedding dimension

No

CORS_ORIGINS

Allowed frontend origins

Yes

ENV

Application environment

No

Security: Never commit .env or real API keys to GitHub. The repository's .gitignore excludes backend/.env.

🔄 Core Application Flow

1. User registers / logs in
          ↓
2. JWT authentication is established
          ↓
3. User uploads a resume
          ↓
4. Resume text is extracted
          ↓
5. Structured resume data is generated
          ↓
6. Resume is chunked
          ↓
7. Local embeddings are generated
          ↓
8. Resume chunks + embeddings are stored
          ↓
9. User provides a job description
          ↓
10. ATS-style scoring + skill matching
          ↓
11. Relevant resume chunks are retrieved
          ↓
12. RAG context is sent to the LLM
          ↓
13. AI generates:
      ├── Suggestions
      ├── Role recommendations
      ├── Cover letter
      └── Interview questions
          ↓
14. User can evaluate interview answers
          ↓
15. Analysis/history can be stored
          ↓
16. Complete analysis can be exported as PDF

🧠 RAG Pipeline

Resume
  │
  ▼
Text Extraction
  │
  ▼
Chunking
  │
  ▼
Sentence Transformer
  │
  ▼
384-D Embeddings
  │
  ▼
Stored Resume Chunks
  │
  ▼
User Query / Job Description
  │
  ▼
Query Embedding
  │
  ▼
Cosine Similarity
  │
  ▼
Top Relevant Resume Chunks
  │
  ▼
LLM Context
  │
  ▼
Grounded AI Response

Important Implementation Detail

The current implementation stores embedding arrays in the database model as JSON and performs cosine-similarity ranking in Python. The project also includes pgvector as a dependency and attempts to enable the PostgreSQL vector extension, leaving room for a future migration to native database-side vector indexing such as HNSW/IVFFlat.

🧪 Development Notes

The project is structured as a two-part application:

frontend/
    React UI

backend/
    FastAPI REST API

This separation makes it easier to:

Develop frontend and backend independently

Replace the UI without rewriting backend services

Add mobile or other clients later

Scale AI services independently

Add production deployment infrastructure

🚀 Future Improvements

Potential next steps include:

Native PostgreSQL pgvector column + ANN indexing

WebSocket / SSE streaming for more AI workflows

Multi-resume comparison against one job description

Resume version diffing

Advanced ATS analytics

LinkedIn / Indeed browser extension

Admin analytics dashboard

Cloud deployment with Docker

Automated testing and CI/CD

Rate limiting and API observability

Background task processing for heavy AI workloads



🏆 Why This Project Stands Out

This project demonstrates more than basic CRUD development.

It combines:

Full-Stack Engineering
→ React + FastAPI + REST APIs

AI Engineering
→ LLM integration + structured generation

RAG
→ Embeddings + retrieval + grounded generation

Machine Learning
→ Semantic similarity + vector representations

Backend Architecture
→ Modular services + API routes + ORM

Security
→ JWT authentication + bcrypt password hashing

Document Intelligence
→ PDF/DOCX/TXT parsing + structured extraction

Career Automation
→ ATS scoring + job matching + cover letters + interview coaching

👨‍💻 Author

Your Name

Full-Stack Developer | AI/ML Enthusiast

If you found this project useful, consider giving the repository a ⭐.

📄 License

This project is available under the MIT License.

You are free to use, modify, and distribute the project according to the license terms.
