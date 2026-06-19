# AI Recruitment System - Architecture

## Overview

The AI Recruitment System is a modular AI-powered hiring platform designed to automate candidate evaluation, resume screening, interview preparation, and candidate scoring.

The system follows a Modular Monolith Architecture where each AI domain is isolated into its own module while sharing a common infrastructure layer.

This approach provides:

* Clear separation of responsibilities
* Easy maintainability
* Faster development for MVP
* Future migration path to microservices
* Independent AI engine evolution

---

# High-Level Architecture

Frontend
│
▼

FastAPI API Layer
│
├── Parser Module
├── ATS Engine
├── Screening AI
├── Interview AI
├── Scoring Engine
│
▼

Shared Services
│
├── Gemini AI
├── Supabase Storage
├── PostgreSQL
├── Redis
└── Logging System
│
▼

Celery Workers

---

# System Flow

### Resume Upload

1. Candidate uploads resume.
2. Resume is stored in Supabase Storage.
3. File URL is saved in PostgreSQL.
4. Parsing task is triggered.

### Resume Parsing

1. Parser downloads resume from storage.
2. Resume text is extracted.
3. Structured candidate profile is generated.
4. Parsed information is stored in PostgreSQL.

### ATS Evaluation

1. ATS Engine receives parsed resume.
2. Job Description is loaded.
3. Gemini evaluates compatibility.
4. ATS score is generated.
5. ATS result is stored.

### AI Screening

1. Screening AI analyzes:

   * Experience
   * Skills
   * ATS score
2. Candidate strengths and weaknesses are generated.
3. Screening recommendation is saved.

### Interview Preparation

1. Interview AI generates:

   * Technical questions
   * Behavioral questions
   * Follow-up questions
2. Questions are stored for future interviews.

### Final Scoring

1. ATS score is collected.
2. Screening score is collected.
3. Interview score is collected.
4. Final hiring score is generated.

---

# Repository Structure

ai-recruitment-system/
│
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
│   ├── raw/
│   ├── processed/
│   ├── resumes/
│   └── samples/
│
├── parsers/
│   ├── router.py
│   ├── schema.py
│   ├── service.py
│   ├── prompts.py
│   └── tasks.py
│
├── ats_engine/
│   ├── router.py
│   ├── schema.py
│   ├── service.py
│   ├── prompts.py
│   └── tasks.py
│
├── screening_ai/
│   ├── router.py
│   ├── schema.py
│   ├── service.py
│   ├── prompts.py
│   └── tasks.py
│
├── interview_ai/
│   ├── router.py
│   ├── schema.py
│   ├── service.py
│   ├── prompts.py
│   └── tasks.py
│
├── scoring/
│   ├── router.py
│   ├── schema.py
│   ├── service.py
│   ├── prompts.py
│   └── tasks.py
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
├── .env
├── .env.example
├── .gitignore
│
├── README.md
└── ARCHITECTURE.md

---

# Module Responsibilities

## parsers/

Purpose:

Extract structured information from resumes.

Responsibilities:

* PDF processing
* DOCX processing
* Resume text extraction
* Candidate profile generation

Main Files:

* router.py
* schema.py
* service.py
* prompts.py
* tasks.py

---

## ats_engine/

Purpose:

Evaluate candidate-job compatibility.

Responsibilities:

* Skill matching
* Keyword matching
* ATS score generation
* Resume ranking

Main Files:

* router.py
* schema.py
* models.py
* service.py
* prompts.py
* tasks.py

---

## screening_ai/

Purpose:

Perform AI-based candidate screening.

Responsibilities:

* Experience evaluation
* Skill analysis
* Candidate recommendations
* Risk identification

Main Files:

* router.py
* schema.py
* models.py
* service.py
* prompts.py
* tasks.py

---

## interview_ai/

Purpose:

Generate interview content.

Responsibilities:

* Technical questions
* HR questions
* Adaptive questioning
* Follow-up generation

Main Files:

* router.py
* schema.py
* models.py
* service.py
* prompts.py
* tasks.py

---

## scoring/

Purpose:

Generate final candidate rankings.

Responsibilities:

* ATS aggregation
* Screening aggregation
* Interview aggregation
* Final recommendation

Main Files:

* router.py
* schema.py
* models.py
* service.py
* prompts.py
* tasks.py

---

# Shared Utilities

## utils/gemini_client.py

Centralized Gemini integration.

Responsibilities:

* Model initialization
* Prompt execution
* Response parsing
* Retry handling

---

## utils/storage.py

Storage abstraction layer.

Responsibilities:

* Upload files
* Download files
* Delete files
* Generate URLs

---

## utils/logger.py

Centralized logging system.

Responsibilities:

* Application logs
* AI activity logs
* Error logs
* Worker logs

---

# Data Storage Strategy

## Supabase Storage

Stores:

* Resume PDFs
* DOCX files
* Generated reports

Database stores only:

* Metadata
* File URLs
* Candidate records

Large files are never stored directly in PostgreSQL.

---

## PostgreSQL

Stores:

* Candidates
* Jobs
* ATS scores
* Screening results
* Interview questions
* Final rankings

---

# Background Processing

Redis is used as the message broker.

Celery handles:

* Resume parsing
* ATS processing
* AI screening
* Batch candidate evaluation

Heavy AI operations should never block API requests.

---

# Logging Strategy

All modules use centralized logging.

Log Types:

* application.log
* parser.log
* ats.log
* screening.log
* interview.log
* scoring.log

Each log entry should include:

* Timestamp
* Module
* Event
* Status
* Execution time

---

# Testing Strategy

Unit Tests

Purpose:

Validate individual functions.

Examples:

* Resume parsing tests
* ATS scoring tests
* Screening tests

Integration Tests

Purpose:

Validate complete workflows.

Examples:

* Resume → ATS pipeline
* ATS → Screening pipeline
* Full candidate evaluation flow

---

# Design Principles

1. Single Responsibility

Each module owns one business domain.

2. AI Isolation

Prompt logic remains inside the module that owns it.

3. Shared Infrastructure

Database, storage, logging, and AI clients remain centralized.

4. Async Processing

Heavy AI operations run through Celery.

5. Future Scalability

Every module can be extracted into its own microservice with minimal changes.

---

# Future Expansion

Planned future modules:

* voice_ai/
* video_interviews/
* behavioral_analysis/
* machine_tests/
* salary_negotiation/
* offer_management/
* notifications/

The current architecture is intentionally designed to support these modules without major restructuring.

---

Version: 1.0

Status: Day 3 Repository Setup

Architecture Style: Modular Monolith

Primary Stack:

* FastAPI
* PostgreSQL
* Supabase Storage
* Gemini
* Redis
* Celery
* Docker
