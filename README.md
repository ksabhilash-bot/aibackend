# AI Recruitment System

AI-powered recruitment platform built with FastAPI, Gemini AI, PostgreSQL, Supabase Storage, Redis, and Celery.

This project aims to automate the candidate evaluation lifecycle through resume parsing, ATS scoring, AI screening, interview question generation, and candidate ranking.

---

The repository currently includes:

- Resume Parsing Module
- ATS Scoring Engine
- AI Screening Engine
- Interview Question Generator
- Candidate Scoring Engine
- Logging System
- Testing Framework
- Docker Environment Setup

Future phases will extend the system with voice interviews, video interviews, behavioral analysis, machine tests, salary negotiation, and offer management.

---

## Technology Stack

### Backend

- FastAPI
- Python 3.12+

### AI

- Google Gemini
- LangChain

### Database

- PostgreSQL

### File Storage

- Supabase Storage

### Background Jobs

- Celery
- Redis

### Testing

- Pytest

### Containerization

- Docker
- Docker Compose

---

## Project Structure

```text
ai-recruitment-system/

├── app/
│   ├── main.py
│   └── api.py
│
├── config/
│   ├── settings.py
│   ├── database.py
│   └── celery.py
│
├── data/
│
│
│
├── parsers/
├── ats_engine/
├── screening_ai/
├── interview_ai/
├── scoring/
│
├── utils/
│   ├── logger.py
│   ├── gemini_client.py
│   ├── storage.py
│   ├── helpers.py
│   └── constants.py
│
├── tests/
│   ├── unit/
│   └── integration/
│
├── logs/
│
├── Dockerfile
├── docker-compose.yml
│
├── requirements.txt
├── requirements-dev.txt
│
├── README.md
└── ARCHITECTURE.md
```

---

## Module Overview

### parsers/

Responsible for extracting structured information from resumes.

Features:

- PDF text extraction
- DOCX text extraction
- Candidate profile generation

---

### ats_engine/

Responsible for ATS-based resume evaluation.

Features:

- Skill matching
- Keyword matching
- ATS scoring
- Resume ranking

---

### screening_ai/

Responsible for AI candidate screening.

Features:

- Experience analysis
- Skill evaluation
- Candidate recommendations

---

### interview_ai/

Responsible for interview preparation.

Features:

- Technical question generation
- Behavioral question generation
- Follow-up questions

---

### scoring/

Responsible for final candidate ranking.

Features:

- ATS score aggregation
- Screening score aggregation
- Final recommendation

---

## Setup Instructions

### Clone Repository

```bash
git clone <repository-url>
cd ai-recruitment-system
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file:

```env
# Gemini
GEMINI_API_KEY=your_api_key

# PostgreSQL
DATABASE_URL=postgresql://user:password@localhost:5432/recruitment

# Redis
REDIS_URL=redis://localhost:6379

# Supabase
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
SUPABASE_BUCKET=resumes
```

---

## Run Development Server

```bash
uvicorn app.main:app --reload
```

Application:

```text
http://localhost:8000
```

Swagger Documentation:

```text
http://localhost:8000/docs
```

---

## Running Tests

Run all tests:

```bash
pytest
```

Run unit tests:

```bash
pytest tests/unit
```

Run integration tests:

```bash
pytest tests/integration
```

---

## Logging

Logs are stored inside:

```text
logs/
```

Example log files:

```text
application.log
parser.log
ats.log
screening.log
interview.log
scoring.log
```

Each log entry contains:

- Timestamp
- Module
- Event
- Status
- Execution Time

---

## Development Standards

### Code Style

- Follow PEP 8
- Use type hints
- Use descriptive naming
- Keep functions focused on a single responsibility

### API Standards

- FastAPI routers per module
- Pydantic schemas for validation
- Consistent response format

### AI Standards

- Prompts stored separately in `prompts.py`
- No hardcoded prompts inside services
- Centralized Gemini client

### Testing Standards

- Unit tests for business logic
- Integration tests for workflows
- New features should include tests

---

## Architecture

Refer to:

```text
ARCHITECTURE.md
```

for detailed system architecture and design decisions.

---

## Version

Current Version: 0.1.0

Status: Day 3 Repository Setup

Architecture Pattern: Modular Monolith
