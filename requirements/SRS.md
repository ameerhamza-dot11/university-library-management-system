<<<<<<< HEAD
# Software Requirements Specification (SRS)

## University Library Management System (LMS)

**Prepared By:** Ameer Hamza  
**Department:** Computer Software Engineering  
**University:** UET Mardan  
**Version:** 1.0  
**Date:** 12 November 2026

---

# Revision History

| Version | Date | Description | Author |
|---|---|---|---|
| 1.0 | 12 November 2026 | Initial SRS document | Ameer Hamza |

# Table of Contents

1. Introduction
2. Overall Description
3. Stakeholder Characteristics
4. Functional Requirements
5. Non-Functional Requirements
6. External Interface Requirements
7. Assumptions and Constraints
8. Acceptance Criteria and Priorities
9. Requirements Traceability Matrix
10. Conclusion

# 1. Introduction

## 1.1 Purpose

The purpose of this Software Requirements Specification (SRS) is to describe the requirements of the University Library Management System. It explains the system's features, users, limitations, and expected behavior.

This document will guide the design and development planning of the proposed system.

## 1.2 Project Scope

The University Library Management System is designed to improve university library management activities.

The system will provide the following services:

- User registration and login.
- Book searching and viewing.
- Book borrowing and returning.
- Book reservations.
- Book and member management.
- Overdue book tracking.
- Borrowing history.
- Library activity reports.

The project focuses on requirements analysis, SRS documentation, UML diagrams, and UI/UX prototyping. Complete software implementation is outside the scope of this assignment.

## 1.3 Definitions and Abbreviations

| Term | Meaning |
|---|---|
| LMS | Library Management System |
| SRS | Software Requirements Specification |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| UML | Unified Modeling Language |
| UI | User Interface |
| UX | User Experience |
| Student | A registered university student |
| Librarian | A person responsible for library operations |
| Administrator | A person responsible for supervising the system |

# 2. Overall Description

## 2.1 Product Perspective

The University Library Management System is a proposed computerized system for managing university library activities.

It will replace or reduce manual record-keeping and provide a centralized way to manage books, members, borrowing, returning, and reservations.

## 2.2 Product Functions

The main functions of the system include:

1. User registration and authentication.
2. Book searching and viewing.
3. Book borrowing and returning.
4. Book reservation.
5. Book record management.
6. Member management.
7. Overdue book tracking.
8. Borrowing history.
9. Report generation.

## 2.3 User Classes

The system will support the following user types:

- Students: Search, reserve, and view borrowing history.
- Faculty Members: Search and borrow academic books.
- Librarians: Manage books, members, borrowing, and returns.
- University Administrators: View library activity reports.
- System Administrators: Manage accounts, permissions, and system settings.

# 3. Stakeholder Characteristics

| Stakeholder | Characteristics | Main Responsibilities |
|---|---|---|
| Students | Basic computer knowledge | Search and reserve books, view borrowing history |
| Faculty Members | Academic users | Search and borrow academic resources |
| Librarians | Familiar with library operations | Issue and return books, manage records |
| University Administration | Supervisory users | Monitor library activities and reports |
| System Administrator | Technical knowledge | Manage accounts, permissions, and settings |

# 4. Functional Requirements

Functional requirements describe what the system must do.

| ID | Requirement | Description |
|---|---|---|
| FR-01 | User Login | The system shall allow registered users to log in using valid credentials. |
| FR-02 | User Registration | The system shall allow new users to register. |
| FR-03 | Search Books | Students shall be able to search for books by title, author, or category. |
| FR-04 | View Book Details | Users shall be able to view book information and availability. |
| FR-05 | Borrow Books | Librarians shall be able to issue available book copies to eligible members. |
| FR-06 | Return Books | Librarians shall be able to record returned books. |
| FR-07 | Reserve Books | Students shall be able to reserve books according to library policy. |
| FR-08 | Manage Books | Librarians shall be able to add, update, and remove book records. |
| FR-09 | Manage Members | Librarians shall be able to manage student and faculty records. |
| FR-10 | Track Overdue Books | The system shall identify books returned after their due dates. |
| FR-11 | View Borrowing History | Members shall be able to view their borrowing history. |
| FR-12 | Generate Reports | Authorized staff shall be able to generate library activity reports. |

# 5. Non-Functional Requirements

Non-functional requirements describe the quality and performance of the system.

| ID | Requirement | Description |
|---|---|---|
| NFR-01 | Performance | Book searches should return results within 3 seconds under normal conditions. |
| NFR-02 | Security | The system shall protect user accounts through secure authentication. |
| NFR-03 | Usability | The system shall provide a simple and user-friendly interface. |
| NFR-04 | Availability | The system should be available during university library operating hours. |
| NFR-05 | Reliability | The system should maintain accurate borrowing and returning records. |
| NFR-06 | Maintainability | The system should allow authorized developers to update and maintain it. |

# 6. External Interface Requirements

## 6.1 User Interface

The system will provide a simple and understandable graphical user interface.

The planned interface will include:

- Login Screen
- Student Dashboard
- Book Search and Results Screen
- Book Details and Reservation Screen
- Librarian Issue and Return Dashboard

## 6.2 Hardware Interface

The system is expected to operate on computers, laptops, and other supported devices with suitable hardware.

## 6.3 Software Interface

The proposed project will use the following tools during its design and documentation:

- Git and GitHub for version control.
- diagrams.net for UML diagrams.
- Figma for UI/UX prototyping.
- A suitable web browser for accessing the proposed system.

## 6.4 Communication Interface

The proposed system will require an internet or university network connection for users to access its services.

# 7. Assumptions and Constraints

## 7.1 Assumptions

1. Students and faculty members will have registered accounts.
2. Librarians will be responsible for managing book records.
3. Each physical book copy will have a unique identification number.
4. Valid membership will be required to borrow books.
5. The university will provide computers and internet access.

## 7.2 Constraints

1. The project must follow university assignment requirements.
2. The project must be completed within the given deadline.
3. GitHub will be used for version control.
4. diagrams.net will be used for UML diagrams.
5. Figma will be used for UI prototyping.
6. Complete software implementation is not required for this assignment.

# 8. Acceptance Criteria and Priorities

Acceptance criteria describe how we will determine whether a requirement has been satisfied.

Priority levels:

- High: Essential system functionality.
- Medium: Important functionality.
- Low: Additional functionality.

| Requirement ID | Acceptance Criteria | Priority |
|---|---|---|
| FR-01 | Valid credentials allow login; invalid credentials display an error. | High |
| FR-02 | A user can submit registration details and receive confirmation. | High |
| FR-03 | Searching by title, author, or category displays matching books. | High |
| FR-04 | Book details and availability are displayed correctly. | High |
| FR-05 | A librarian can issue an available book copy to an eligible member. | High |
| FR-06 | A returned book is recorded and its availability is updated. | High |
| FR-07 | A student can submit a reservation and view its status. | Medium |
| FR-08 | A librarian can add, update, and remove book records. | High |
| FR-09 | A librarian can manage member records. | High |
| FR-10 | The system identifies records with return dates later than their due dates. | High |
| FR-11 | A member can view borrowing records with issue and return dates. | Medium |
| FR-12 | Authorized staff can generate library activity reports. | Medium |
| NFR-01 | Search results appear within 3 seconds under normal conditions. | High |
| NFR-02 | Unauthorized users cannot access protected accounts. | High |
| NFR-03 | Users can navigate the main screens easily. | Medium |
| NFR-04 | The system is accessible during library operating hours. | High |
| NFR-05 | Borrowing and return records remain accurate. | High |
| NFR-06 | Authorized developers can maintain the system. | Medium |

# 9. Requirements Traceability Matrix

A Requirements Traceability Matrix connects system requirements with related user stories and planned system models.

| Requirement ID | Related User Story | Planned Design |
|---|---|---|
| FR-01 | User Story 1 | Use Case Diagram |
| FR-02 | User Story 1 | Use Case Diagram |
| FR-03 | User Story 2 | Use Case Diagram |
| FR-04 | User Story 3 | Class Diagram |
| FR-05 | User Story 5 | Sequence Diagram |
| FR-06 | User Story 6 | Activity Diagram |
| FR-07 | User Story 4 | Use Case Diagram |
| FR-08 | User Story 7 | Class Diagram |
| FR-09 | User Story 7 | Class Diagram |
| FR-10 | User Story 6 | Activity Diagram |
| FR-11 | User Story 8 | Class Diagram |
| FR-12 | User Story 9 | Use Case Diagram |
| NFR-01 | User Story 2 | Performance Requirement |
| NFR-02 | User Story 1 | Security Requirement |
| NFR-03 | User Story 2 | UI Prototype |
| NFR-04 | User Story 1 | Availability Requirement |
| NFR-05 | User Story 5 and 6 | Class Diagram |
| NFR-06 | All System Requirements | System Design |

# 10. Conclusion

This Software Requirements Specification describes the main requirements of the University Library Management System.

It identifies the system's purpose, scope, stakeholders, functional requirements, non-functional requirements, interfaces, assumptions, and constraints.

This document will serve as a foundation for UML modeling and UI/UX prototyping. It will also help ensure that the proposed system meets the needs of students, librarians, faculty members, and university administration.
=======
# Software Requirements Specification
## University Library Management System (LMS)

*Structured following IEEE/ISO-style SRS principles as guidance only; formal compliance with the standard has not been checked.*

### Revision History
| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 2026-11-24 | Team | First draft |
| 0.2 | 2026-12-01 | Team | Added AI review changes |
| 1.0 | 2026-12-04 | Team | Baseline |

### Table of Contents
1. Introduction · 2. Overall Description · 3. Functional Requirements · 4. Non-Functional Requirements · 5. External Interfaces · 6. Constraints, Assumptions, Dependencies · 7. Acceptance Criteria and Priorities · 8. Traceability Matrix

---
## 1. Introduction
**1.1 Purpose.** Specifies requirements for a system managing books, members, borrowing, returns, reservations and overdue notifications at a university library.
**1.2 Scope.** Web-based LMS for students, faculty, librarians and administrators. Payment, e-books and inter-library loans are excluded.
**1.3 Definitions.**
| Term | Meaning |
|---|---|
| Book | A title in the catalogue (ISBN, author) |
| Copy | A physical item of a book with a unique barcode |
| Loan | A borrowing record for one copy |
| Reservation | A request for a book with no available copy |
| LMS | Library Management System |

## 2. Overall Description
**2.1 Product perspective.** Stand-alone web system integrated with the university email service and student records.
**2.2 Stakeholder characteristics.**
| User | Characteristics |
|---|---|
| Student | Frequent, non-technical, mostly on mobile or browser |
| Faculty | Occasional, needs longer loans |
| Librarian | Daily expert user, needs speed |
| Administrator | Configures rules, views reports |

## 3. Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall authenticate users with university ID and password. | High |
| FR-02 | The system shall let users search books by title, author, ISBN or subject. | High |
| FR-03 | The system shall show availability of each book (number of available copies). | High |
| FR-04 | The system shall let librarians add, edit and remove books and copies. | High |
| FR-05 | The system shall let librarians issue a copy to a member, rejecting the issue if the member has 5 active loans, unpaid fines or an expired membership. | High |
| FR-06 | The system shall set the due date automatically (14 days for students, 30 days for faculty). | High |
| FR-07 | The system shall let librarians record returns and update copy status. | High |
| FR-08 | The system shall calculate fines for late returns at the rate set by the administrator. | Medium |
| FR-09 | The system shall let members reserve a book with no available copy and hold a returned copy for 3 days. | Medium |
| FR-10 | The system shall send reminder 2 days before the due date and daily overdue notices. | Medium |
| FR-11 | The system shall let members view current loans, reservations and fines. | High |
| FR-12 | The system shall log all catalogue and loan changes with user and time. | Medium |
| FR-13 | The system shall let librarians register and deactivate members. | High |
| FR-14 | The system shall let administrators generate and export borrowing and overdue reports. | Medium |
| FR-15 | The system shall let a member renew a loan once if no reservation exists. | Low |

## 4. Non-Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| NFR-01 | Search results shall appear within 3 seconds for up to 100,000 books. | High |
| NFR-02 | Passwords shall be stored hashed and all traffic shall use HTTPS. | High |
| NFR-03 | The system shall be available 99% of library opening hours. | Medium |
| NFR-04 | A first-time student shall complete a search and reservation within 2 minutes. | Medium |
| NFR-05 | The system shall support 200 concurrent users. | Medium |
| NFR-06 | The interface shall work on current Chrome, Firefox, Edge and mobile browsers. | Medium |

## 5. External Interface Requirements
- **User interface:** web UI, responsive, English; screens in `ui-prototype/`.
- **Hardware:** barcode scanner (keyboard-emulation) for copies and member cards.
- **Software:** university SMTP email service; student/staff records for membership validation.
- **Communication:** HTTPS.

## 6. Constraints, Assumptions, Dependencies
- **Constraints:** academic deadlines; free tools; design-only deliverable.
- **Assumptions:** valid university IDs; barcoded copies; fixed loan rules.
- **Dependencies:** university email service; student records system.

## 7. Acceptance Criteria and Priorities
Acceptance criteria are defined per user story in `stakeholders-requirements.md` (US-01 to US-09). Priorities (High/Medium/Low) are shown in the requirement tables. A requirement is accepted when all linked criteria pass.

## 8. Traceability Matrix
| Requirement | User story | Acceptance criteria | Diagram |
|---|---|---|---|
| FR-01 | all | – | Use case |
| FR-02, FR-03 | US-01 | US-01 AC1–AC3 | Use case |
| FR-04, FR-12 | US-06 | US-06 AC1–AC3 | Class |
| FR-05, FR-06 | US-04 | US-04 AC1–AC3 | Sequence |
| FR-07, FR-08 | US-05 | US-05 AC1–AC3 | Activity |
| FR-09 | US-02 | US-02 AC1–AC3 | Class, use case |
| FR-10 | US-08 | US-08 AC1–AC2 | Activity |
| FR-11 | US-03 | US-03 AC1–AC2 | Use case |
| FR-13 | US-04 | US-04 AC2 | Class |
| FR-14 | US-07 | US-07 AC1–AC3 | Use case |
| FR-15 | US-09 | US-09 AC1–AC2 | Use case |
| NFR-01 | US-01 | US-01 AC1 | – |
| NFR-04 | US-02 | – (usability test) | UI prototype |
>>>>>>> a58fdad (My first commit)
