# SECURIXA

### AI/ML-Based Intelligent Website Vulnerability Detection and Security Auditing Platform

> **Academic project concept** · Artificial Intelligence, Machine Learning, and Cybersecurity

SECURIXA is a proposed platform that helps website owners review basic security configuration issues through a clear, evidence-based workflow. A user submits a website they own or have explicit permission to assess. The platform is intended to run safe website checks, explain observations, prioritize review, and produce an audit report.

## Problem statement

Website security findings can be difficult for students, small teams, and website owners to interpret. Scan results may use unfamiliar terms, provide little context, or include observations that need human review. Users need a controlled way to inspect basic website security settings and understand what they may want to fix.

## Proposed solution

SECURIXA will provide a simple workflow:

1. The user enters an authorized website URL and confirms permission to assess it.
2. The platform validates the target and runs bounded, non-destructive checks.
3. Results include the observed evidence, an explanation, and a suggested remediation.
4. An experimental ML component may help classify and prioritize reviewed observations.
5. The user reviews scan history and generates a security report.

ML predictions are intended only as decision support. They must remain separate from scanner evidence and must never be presented as proof that a vulnerability exists.

## Project objectives

- Assess selected website security settings using safe, read-only checks.
- Present findings and evidence in language that is understandable to students and website owners.
- Explore ML methods for classifying and prioritizing structured scanner observations.
- Study false positives through human review and clearly document model limitations.
- Keep scan history and provide useful JSON/PDF reports.
- Build the project with free and open-source technologies where practical.

## Proposed features

- Website URL validation and authorization confirmation.
- HTTP security-header checks.
- Basic TLS certificate and configuration checks.
- Cookie security-attribute checks.
- CORS configuration observations.
- Basic information-disclosure checks.
- Findings dashboard, scan history, and remediation guidance.
- ML-based classification or severity estimation as an experimental feature.
- JSON and PDF report generation.

## Scope and safety

The planned first scope is **website URLs only**. SECURIXA is intended for websites the user owns or has explicit permission to assess. Initial checks are planned to be bounded and non-destructive.

Out of scope for this project concept:

- GitHub repository or source-code scanning.
- Source-code, ZIP, or other file uploads.
- Unrestricted crawling or autonomous exploitation.
- Testing websites without authorization.

## Proposed technology stack

| Component | Proposed technology |
|---|---|
| Frontend | React, JavaScript, HTML, CSS |
| Backend API | Python, FastAPI, Pydantic |
| Database | PostgreSQL |
| Machine learning | scikit-learn, pandas, NumPy |
| Security checks | Purpose-built safe checks; tools such as OWASP ZAP or SSLyze may be evaluated later |
| Reports | JSON and PDF generation |
| ML compute | Kaggle Notebooks for free CPU/GPU resources when appropriate |

Technology choices may change as the project is evaluated. A GPU is not assumed to be necessary for the planned scikit-learn baselines.

## High-level architecture

```text
React web application
        │
        ▼
FastAPI backend ─── Safe website-check service
        │                    │
        ▼                    ▼
 PostgreSQL       Structured observations and evidence
        │
        ├── ML analysis (experimental, separately labeled)
        └── JSON/PDF report generation
```

## Planned project milestones

1. Project foundation and requirements.
2. Frontend pages and user experience.
3. URL authorization and safe website checks.
4. Dataset research and ML baseline evaluation.
5. Scanner and ML integration.
6. Scan history and report generation.
7. Final integration, documentation, and demo preparation.

## Team

- **Khodawala Faizan** — backend development and cybersecurity.
- **Matin Khatri** — frontend development and AI/ML research.
- **Shared** — architecture, integration, documentation, and project review.

## Project status

This README describes the initial project concept and proposed scope. Implementation details and current limitations will be documented as milestones progress. No ML result should be treated as validated until it has been evaluated on an appropriate, independently reviewed dataset.
