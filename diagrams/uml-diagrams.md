# UML Diagrams

Source is Mermaid (renders on GitHub). To edit in diagrams.net: **Arrange → Insert → Advanced → Mermaid**, paste the code, then save the `.drawio` file and export PNG/PDF. Diagrams trace to the SRS (FR IDs in brackets).

## 1. Use-case diagram
Actors: Student, Faculty, Librarian, Administrator, Email Service (external). [FR-01–FR-15]

```mermaid
flowchart LR
    S([Student]) --- UC1(Search books)
    S --- UC2(Reserve book)
    S --- UC3(View loans and fines)
    F([Faculty]) --- UC1
    F --- UC2
    F --- UC3
    F --- UC4(Renew loan)
    L([Librarian]) --- UC5(Issue book)
    L --- UC6(Return book)
    L --- UC7(Manage books and copies)
    L --- UC8(Manage members)
    A([Administrator]) --- UC9(Generate reports)
    A --- UC10(Configure loan rules and fines)
    UC5 -.->|include| UC11(Login)
    UC6 -.->|include| UC11
    UC6 -.->|extend| UC12(Calculate fine)
    UC13(Send overdue notice) --- E([Email Service])
```
**Explanation:** Students and faculty search, reserve and view loans; faculty can also renew. Librarians run issue/return and maintain catalogue and members. Administrators configure rules and create reports. The email service sends reminders (FR-10). Fine calculation extends returning only when a book is late.

## 2. Class diagram
```mermaid
classDiagram
    class Book { +String isbn +String title +String author +String subject +searchByKeyword() }
    class BookCopy { +String barcode +String status +String shelfLocation +markAvailable() +markBorrowed() }
    class Member { +String memberId +String name +String email +String type +Date expiry +boolean canBorrow() }
    class Librarian { +String staffId +String name +issueBook() +returnBook() +addBook() }
    class Loan { +int loanId +Date issueDate +Date dueDate +Date returnDate +double fine +calculateFine() +renew() }
    class Reservation { +int reservationId +Date reservedOn +Date expiresOn +String status +cancel() }
    class Notification { +int id +String type +Date sentOn +send() }
    Book "1" --> "1..*" BookCopy : has
    Member "1" --> "0..5" Loan : borrows
    BookCopy "1" --> "0..*" Loan : lent in
    Librarian "1" --> "0..*" Loan : issues
    Member "1" --> "0..*" Reservation : places
    Book "1" --> "0..*" Reservation : reserved for
    Loan "1" --> "0..*" Notification : triggers
```
**Explanation:** A Book has one or more physical BookCopies. A Member holds at most five active Loans (FR-05); each Loan links one copy, one member and the issuing librarian. Reservations link members to books (FR-09). Notifications are generated from loans (FR-10).

## 3. Sequence diagram: borrowing a book [FR-05, FR-06]
```mermaid
sequenceDiagram
    actor L as Librarian
    participant UI as LMS UI
    participant M as Member
    participant C as BookCopy
    participant Ln as Loan
    L->>UI: Scan member ID and copy barcode
    UI->>M: canBorrow()
    M-->>UI: true / false (loans, fines, expiry)
    alt Member not eligible
        UI-->>L: Show rejection reason
    else Eligible
        UI->>C: check status
        C-->>UI: Available
        UI->>Ln: create Loan(dueDate by member type)
        UI->>C: markBorrowed()
        UI-->>L: Confirm issue and due date
    end
```
**Explanation:** The system checks eligibility first, then copy availability, then creates the loan and updates the copy. Rejections explain the reason (US-04).

## 4. Activity diagram: return and overdue handling [FR-07, FR-08, FR-09, FR-10]
```mermaid
flowchart TD
    A([Start: book returned]) --> B[Librarian scans copy barcode]
    B --> C[System finds active loan]
    C --> D{Returned after due date?}
    D -- Yes --> E[Calculate fine]
    E --> F[Record fine on member account]
    D -- No --> G[Close loan]
    F --> G
    G --> H{Active reservation?}
    H -- Yes --> I[Hold copy 3 days and notify member]
    H -- No --> J[Mark copy Available]
    I --> K([End])
    J --> K
    L([Loan not returned by due date]) --> M[Send daily overdue notice]
    M --> D
```
**Explanation:** Returning a copy closes the loan, adds a fine if late, then either holds the copy for the next reservation or makes it available. Not-returned loans trigger daily overdue notices until returned.
