# Stakeholder Analysis, User Stories and AI Review

## 1. Stakeholders and needs
| Stakeholder | Description | Needs |
|---|---|---|
| Student | Borrows and reserves books | Search catalogue, see availability, reserve, view loans/due dates/fines, get reminders |
| Faculty member | Borrows with longer period | Longer loans, reserve course material, renewals |
| Librarian | Daily operations | Issue/return quickly, manage catalogue, record fines, manage members |
| Library administrator | Manages the library | Reports, configure loan rules and fines, manage staff accounts |
| IT / University system | Provides email and student records | Secure integration, maintainable system |

## 2. Assumptions and constraints
1. Members have valid university IDs (assumption).
2. University email service is available for notifications (assumption).
3. Every book copy has a unique barcode (assumption).
4. Loan period 14 days students, 30 days faculty; fine rate set by admin (constraint).
5. Prototype and design only, no production data (constraint).

## 3. User stories and acceptance criteria
| ID | User story | Acceptance criteria |
|---|---|---|
| US-01 | As a student, I want to search books by title, author or ISBN, so that I can find what I need. | AC1: Results appear within 3 s for 100,000 records. AC2: Each result shows availability. AC3: "No results" message shown when nothing matches. |
| US-02 | As a student, I want to reserve a borrowed book, so that I get it when returned. | AC1: Reservation allowed only if no copy is available. AC2: Student gets a queue position. AC3: Notified within 1 h when the copy is available. |
| US-03 | As a student, I want to see my loans and due dates, so that I avoid fines. | AC1: Dashboard lists all active loans with due dates. AC2: Overdue loans are highlighted. |
| US-04 | As a librarian, I want to issue a book by scanning member ID and barcode, so that borrowing is fast. | AC1: Issue completes in under 30 s. AC2: Blocked if member has 5 loans, unpaid fines or expired membership. AC3: Due date is set automatically. |
| US-05 | As a librarian, I want to record a returned book, so that it becomes available again. | AC1: Copy status becomes Available. AC2: Fine calculated if late. AC3: Next reservation is notified. |
| US-06 | As a librarian, I want to add and edit books and copies, so that the catalogue stays current. | AC1: Mandatory fields are validated. AC2: Duplicate ISBN is flagged. AC3: Changes are logged. |
| US-07 | As an administrator, I want to generate overdue and borrowing reports, so that I can monitor the library. | AC1: Report filters by date range. AC2: Export to PDF/CSV. AC3: Generated within 10 s. |
| US-08 | As a student, I want overdue email reminders, so that I return books on time. | AC1: Reminder sent 2 days before due date. AC2: Overdue notice sent daily after the due date. |
| US-09 | As a faculty member, I want to renew a loan, so that I keep a book longer. | AC1: Renewal allowed once if no reservation exists. AC2: New due date shown immediately. |

## 4. AI review of requirements
Requirements were reviewed with an AI assistant for ambiguity, omissions, conflicts and testability.

| # | AI suggestion | Type | Decision | Justification |
|---|---|---|---|---|
| 1 | "Fast search" is ambiguous; give a number. | Ambiguity | Accepted | Changed to results within 3 s (NFR-01). |
| 2 | Add a maximum number of loans per member. | Omission | Accepted | Needed for FR-05 checks; set to 5. |
| 3 | Define what happens when a reserved copy is not collected. | Omission | Accepted | Reservation expires after 3 days (FR-09). |
| 4 | Faculty loan period conflicts with the single 14-day rule. | Conflict | Accepted | Loan period now depends on member type. |
| 5 | Add biometric login. | Scope | Rejected | Outside scope and budget; university credentials are enough. |
| 6 | Add a payment gateway for fines. | Scope | Rejected | Out of scope; fines are paid at the desk and recorded. |
| 7 | "Easy to use" is not testable. | Testability | Accepted | Replaced by: new user completes a search within 2 minutes (NFR-04). |
| 8 | Add audit log for catalogue changes. | Omission | Accepted | Added as FR-12 for accountability. |
