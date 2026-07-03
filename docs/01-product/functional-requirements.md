# Functional Requirements

## Introduction

This document defines the functional requirements for the Human Resources Platform MVP.

The objective of the MVP is to digitalize the management of employee requests, document generation, document storage and HR communication while introducing AI only where it creates measurable business value.


# FR-001 Authentication & Authorization
## Authentication
### FR-001
The system shall allow users to securely log in using their company email and password.
### FR-002
The system shall authenticate users using JWT authentication.
### FR-003
The system shall prevent unauthenticated users from accessing protected resources.
### FR-004
The system shall automatically redirect authenticated users to their dashboard.
### FR-005
The system shall allow users to securely log out.


## Authorization
### FR-006
The system shall grant access according to the authenticated user's role.
### FR-007
The system shall support the following user roles:

- Employee
- Manager
- Human Resources (HR)
### FR-008
Employees shall only access their own requests and documents.
### FR-009
Managers shall only access requests submitted by employees under their responsibility.
### FR-010
HR users shall have access to all HR management features.



# FR-011 Dashboard
### FR-011
The system shall display a personalized dashboard after login.
### FR-012
Employees shall view:

- Recent requests
- Request status
- Notifications
- Personal documents
### FR-013
Managers shall view:

- Pending approvals
- Team requests
- Notifications
### FR-014
HR shall view:

- Pending requests
- Recently generated documents
- Recent employee activity
- Platform statistics (future)



# FR-015 Employee Requests
### FR-015
Employees shall be able to create new requests.
### FR-016
The system shall support multiple request types including:

- Annual Leave
- Sick Leave
- Remote Work
- Maternity Leave
- Paternity Leave
- Administrative Certificate
- Salary Certificate
- Other HR Requests
### FR-017
The system shall validate required information before submitting a request.
### FR-018
The system shall allow employees to upload supporting documents.
### FR-019
The system shall assign a status to every request.
### FR-020
Employees shall be able to consult the complete history of their requests.
### FR-021
Employees shall receive notifications whenever the status of a request changes.



# FR-022 Approval Workflow
### FR-022
Managers shall be able to approve or reject requests requiring managerial validation.
### FR-023
HR shall be able to approve or reject requests.
### FR-024
HR shall be able to provide a reason when rejecting a request.
### FR-025
The system shall record the approval history of every request.
### FR-026
The system shall notify employees after every approval decision.



# FR-027 Document Management
### FR-027
The system shall allow employees to upload required supporting documents.
### FR-028
The system shall securely store uploaded documents.
### FR-029
Employees shall only access their own documents.
### FR-030
HR shall be able to consult employee documents.
### FR-031
The system shall categorize documents by document type.
### FR-032
The system shall maintain version history of generated documents (future).



# FR-033 Contract & Document Generation
### FR-033
HR shall be able to generate employment contracts using predefined templates.
### FR-034
The system shall automatically populate templates using employee information.
### FR-035
The system shall generate downloadable PDF documents.
### FR-036
Generated documents shall automatically be stored in the employee's document repository.
### FR-037
The system shall support multiple document templates.



# FR-038 Notifications
### FR-038
The system shall notify employees when a request is approved.
### FR-039
The system shall notify employees when a request is rejected.
### FR-040
The system shall notify managers when approval is required.
### FR-041
HR shall receive notifications when new requests are submitted.



# FR-042 AI Assistant (RAG)
### FR-042
Employees shall be able to ask HR-related questions through an AI assistant.
### FR-043
The AI assistant shall answer questions using the company's Employee Handbook and HR documentation.
### FR-044
The AI assistant shall cite the relevant document section when answering.
### FR-045
The AI assistant shall refuse to answer questions outside its knowledge base whenever possible.



# FR-046 AI-Assisted Document Generation
### FR-046
HR shall be able to describe the document to generate using natural language.
### FR-047
The AI shall extract relevant employee information when appropriate.
### FR-048
The system shall validate extracted information before generating the final document.
### FR-049
The final document shall always be generated from an approved company template.



# FR-050 Search
### FR-050
Users shall be able to search their documents.
### FR-051
HR shall be able to search employees.
### FR-052
HR shall be able to filter requests by:

- Status
- Employee
- Department
- Request Type



# FR-053 Audit & Traceability
### FR-053
The system shall record important user actions.
### FR-054
The system shall record document generation events.
### FR-055
The system shall record approval decisions.
### FR-056
The system shall record user authentication events.



# FR-057 Future Features (Out of MVP)
The following features are intentionally excluded from the MVP:

- Recruitment Management
- Payroll
- Performance Evaluation
- Training Management
- Employee Performance Analytics
- Advanced Reporting Dashboard
- Calendar Synchronization
- Electronic Signature