# Business Rules

## 1. Introduction
Business rules define the policies, constraints, and operational rules governing the HR platform. They originate from the company's internal procedures, the Employee Handbook, and HR best practices. These rules describe what is permitted, required, or prohibited independently of the software implementation.

The platform must enforce these rules to ensure consistency, security, traceability, and compliance with company policies.



# 2. Authentication Rules
### BR-001
Every user must authenticate before accessing the platform.
### BR-002
Each user account is associated with one unique employee.
### BR-003
A user may only access features corresponding to their assigned role.
### BR-004
User sessions must remain personal and must not be shared.
### BR-005
Administrative privileges are granted only by Human Resources or the system administrator.



# 3. Employee Rules
### BR-006
An employee may only access their own personal information.
### BR-007
An employee may only consult and download their own documents.
### BR-008
An employee may only submit requests concerning themselves.
### BR-009
Employees are responsible for providing complete and accurate information when submitting requests.
### BR-010
Supporting documents must be provided whenever required by the request type.
### BR-011
Employees must comply with the company's internal policies when submitting requests.
### BR-012
Employees are responsible for keeping their personal information up to date.



# 4. Request Rules
### BR-013
Every request must belong to exactly one employee.
### BR-014
Every request must have exactly one request type.
### BR-015
Every request must have one current status.
### BR-016
A request cannot be modified once it has been approved.
### BR-017
Cancelled requests remain archived for traceability.
### BR-018
Every request must maintain a complete history.
### BR-019
Requests requiring supporting documents cannot be processed until the required documents are provided.
### BR-020
Each request follows the company's approval workflow.



# 5. Approval Rules
### BR-021
Approval responsibilities depend on the request type.
### BR-022
Certain requests require manager approval before HR validation.
### BR-023
HR has the final administrative validation for HR-related requests.
### BR-024
Rejected requests must include a justification.
### BR-025
Every approval decision must be traceable.
### BR-026
Approval history cannot be deleted.
### BR-027
Users cannot approve their own requests.



# 6. Document Rules
### BR-028
Every uploaded document belongs to one employee.
### BR-029
Documents must be securely stored.
### BR-030
Documents must remain accessible only to authorized users.
### BR-031
Official HR documents cannot be modified after validation.
### BR-032
Document versions must remain identifiable.
### BR-033
Supporting documents remain associated with the originating request.
### BR-034
Documents classified as confidential must receive additional access restrictions.



# 7. Contract Rules
### BR-035
Employment contracts are generated only by Human Resources.
### BR-036
Contracts must be generated from approved company templates.
### BR-037
Every contract belongs to exactly one employee.
### BR-038
Contracts cannot be modified after validation without generating a new version.
### BR-039
Only HR and the concerned employee may consult employment contracts.
### BR-040
Generated contracts must be archived.



# 8. AI Rules
### BR-041
The AI assistant is intended to assist employees, not replace HR.
### BR-042
The AI assistant answers questions using approved company documentation.
### BR-043
If the requested information cannot be found in the knowledge base, the AI must indicate that it does not know.
### BR-044
The AI must never invent company policies.
### BR-045
Official company decisions are always made by authorized personnel, not by AI.
### BR-046
AI-generated documents require human validation before becoming official.



# 9. Security Rules
### BR-047
Employee personal data is confidential.
### BR-048
Access to confidential information follows the principle of least privilege.
### BR-049
Every important action must be traceable.
### BR-050
Passwords must never be stored in plain text.
### BR-051
Sensitive documents must be protected during storage and transmission.
### BR-052
Only authenticated users may upload documents.
### BR-053
Only authorized users may download confidential documents.
### BR-054
The platform must protect employee information against unauthorized access.



# 10. Compliance Rules
### BR-055
The platform shall respect the internal rules defined in the Employee Handbook.
### BR-056
Employee data shall be handled according to applicable data protection regulations.
### BR-057
HR documents shall be retained according to the company's retention policy.
### BR-058
All actions affecting employee records must remain auditable.



# 11. Future Rules
The following business rules are outside the scope of the MVP but should be considered for future versions:
- Recruitment workflows.
- Electronic signatures.
- Payroll management.
- Performance evaluations.
- Training management.
- Employee onboarding automation.
- Offboarding procedures.
- Integration with external HR systems.