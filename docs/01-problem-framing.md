# Stage 1 — Problem Framing

## 1. Project Title
AI-Powered Individual Customer Onboarding and KYC Verification Platform

## 2. Industry Assumption
Retail Banking

The challenge brief does not specify an industry. We assume a retail banking organisation onboarding individual customers.

## 3. Problem Statement
Traditional customer onboarding involves collecting personal information and supporting documents, extracting details, checking consistency, and reviewing applications manually.

This process can result in:
- Incomplete applications due to missing information or documents.
- Manual effort in extracting and verifying document details.
- Inconsistencies between submitted information and supporting documents.
- Delays in identifying discrepancies.
- Limited visibility into application status and review decisions.

## 4. Candidate Problems

### Problem 1 — Incomplete Applications
Applications may be submitted with missing mandatory fields or supporting documents, resulting in repeated corrections and delays.

### Problem 2 — Document Verification and Data Inconsistency
Manually comparing customer-submitted information with uploaded identity and address documents is time-consuming and error-prone.

### Problem 3 — Limited Review Traceability
Reviewers may lack a consistent record of detected discrepancies, decisions, reasons, and corrective actions.

## 5. Selected Problem
**Document Verification and Data Inconsistency**

We selected this problem because it combines document processing, AI-assisted information extraction, deterministic validation, and human review in one focused workflow.

## 6. Proposed Solution
Build an AI-powered onboarding platform that:

1. Collects individual customer information.
2. Accepts synthetic identity and address documents.
3. Extracts relevant information using AI.
4. Compares extracted information with submitted details.
5. Runs deterministic validation checks.
6. Flags missing information and discrepancies.
7. Presents evidence and recommendations to a human reviewer.
8. Records decisions and actions in an audit trail.

## 7. Expected Benefits
- Reduce manual document-data extraction effort.
- Identify missing information and discrepancies earlier.
- Improve consistency of application reviews.
- Provide transparent explanations for review decisions.
- Maintain an auditable history of application processing.

## 8. Assumptions and Constraints
- The solution assumes a retail banking onboarding scenario.
- All customer records and documents will be synthetic.
- External identity verification and screening services will be simulated.
- AI extraction results will not be treated as verified facts.
- Final approval or rejection will remain a human decision.
- The prototype will not perform real KYC or government database verification.

## 9. Success Metrics
- Accuracy of extracted fields against synthetic ground-truth data.
- Percentage of seeded discrepancies correctly detected.
- Missing-document detection rate.
- Processing time per application.
- Reviewer ability to understand and verify AI-generated findings.

## 10. Scope
The prototype will demonstrate one complete customer onboarding and document review workflow, rather than attempting to build a production banking platform.