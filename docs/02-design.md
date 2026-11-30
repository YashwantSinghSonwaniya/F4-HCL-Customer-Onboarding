# Stage 2 — System Design

## 1. Solution Overview

We propose an AI-powered individual customer onboarding platform for a retail banking scenario.

The system extracts information from uploaded documents, validates customer details, identifies discrepancies, and assists human reviewers in making informed decisions.

## 2. High-Level Architecture

The system consists of five layers:

1. **Frontend:** Customer onboarding interface, document upload, application dashboard, and reviewer workspace.
2. **Backend API:** Handles applications, document processing, validation, review decisions, and audit records.
3. **AI Processing:** Extracts structured information from uploaded documents and identifies potential discrepancies.
4. **Validation Engine:** Performs deterministic checks against submitted customer information.
5. **Database:** Stores customer applications, document metadata, extracted fields, validation results, review decisions, and audit logs.

## 3. End-to-End Workflow

1. Customer enters personal information.
2. Customer uploads synthetic identity and address documents.
3. Backend receives and stores document metadata and files.
4. AI extracts relevant fields into structured data.
5. Validation engine compares extracted fields with submitted information.
6. System generates discrepancy flags and missing-information alerts.
7. Reviewer examines evidence and AI recommendations.
8. Reviewer approves, rejects, or requests corrections.
9. System records the decision and audit history.

## 4. Proposed Technology Stack

- Frontend: React.js
- Backend: Python FastAPI
- Database: SQLite
- AI: LLM API with structured JSON extraction
- Document processing: PDF and image processing
- Testing: Pytest and frontend testing tools
- Version control: Git and GitHub

## 5. Core Modules

### Customer Onboarding
Collect personal information and accept document uploads.

### AI Document Extraction
Extract customer name, date of birth, address, document number, and other relevant fields.

### Validation Engine
Check required fields, formats, document expiry, and consistency between submitted and extracted information.

### Review Dashboard
Display application status, extracted information, discrepancies, and reviewer actions.

### Audit Trail
Record processing events, validation results, reviewer decisions, and timestamps.

## 6. Proposed Data Model

### Customer
- customer_id
- full_name
- date_of_birth
- email
- phone
- address
- application_status

### Document
- document_id
- customer_id
- document_type
- file_reference
- extracted_data
- extraction_status

### ValidationResult
- validation_id
- customer_id
- check_type
- result
- explanation
- severity

### Review
- review_id
- customer_id
- reviewer_action
- reviewer_notes
- reviewed_at

### AuditLog
- log_id
- customer_id
- event_type
- event_details
- created_at

## 7. Proposed API Endpoints

- POST /api/customers — Create customer application.
- GET /api/customers — List applications.
- GET /api/customers/{id} — Get application details.
- POST /api/customers/{id}/documents — Upload documents.
- POST /api/customers/{id}/process — Start extraction and validation.
- GET /api/customers/{id}/results — Retrieve processing results.
- POST /api/customers/{id}/review — Submit reviewer decision.
- GET /api/customers/{id}/audit — Retrieve audit history.

## 8. Security and Privacy

- Use synthetic customer data only.
- Validate uploaded file types and sizes.
- Never expose API keys in frontend code.
- Restrict reviewer actions through authentication and authorization.
- Validate AI output before storing or using it.
- Maintain audit records of important actions.

## 9. External Integrations

External identity verification and screening services will be simulated for the prototype. The system will clearly distinguish simulated results from actual verification.

## 10. Human-in-the-Loop Design

AI will assist with document extraction and discrepancy identification. It will not independently approve or reject customers.

A human reviewer will make the final onboarding decision.