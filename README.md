# Library-Management-System
# Library Management System

A beginner-friendly Library Management System project for the Software Engineering / Project-Based Learning submission. The uploaded project report describes a **Java console application**. This repository includes that Java implementation and a separate browser-based web adaptation for demonstration.

## Team

- B. Anand Kishore — 2025DAMBT10492
- G. Mukesh — 2025DAMBT10538
- G. Hari Charan — 2025DAMBT10543
- G. Srinivasa Reddy — 2025DAMBT10550
- G. Harshal — 2025DAMBT10551

**Course:** Object Oriented Programming in Java  
**Year/Semester:** II B.Tech — I Semester (2026–27)  
**Guide:** Mr. M. Kishore Babu  
**Institution:** Vasireddy Venkatadri International Technological University

## Project overview

The system supports these core library operations:

1. Add a book with a unique positive ID, title, and author.
2. Display all stored books and their availability.
3. Search for a book by ID.
4. Issue a book when it is available.
5. Return a book when it is issued.
6. Exit the application.

Each book is represented by a `Book` object containing `id`, `title`, `author`, and `available`.

## Repository structure

```text
Library_Management_System/
├── README.md
├── LibraryManagementSystem_Presentation.pptx
├── src/
│   └── LibraryManagementSystem.java
├── web/
│   └── index.html
└── docs/
    └── (add the original project report PDF here)
```

## Run the Java console application

Requirements: JDK 8 or later.

```bash
cd src
javac LibraryManagementSystem.java
java LibraryManagementSystem
```

The console version uses `ArrayList<Book>` for in-memory storage. **Book records are cleared when the Java program exits.** It does not include a database, login, member records, or network API.

## Run the web adaptation

Open `web/index.html` in a modern browser. No installation, server, database, or external library is required.

The web adaptation provides add, list, search (ID/title/author), edit, issue, return, and delete actions. It saves its records in the browser's `localStorage`, so records normally remain in that browser after closing and reopening the page. Clearing browser site data or using a different browser/device can remove or hide those records. This is local browser storage, not a shared online database.

## APIs

The original Java console project does not develop or call any external API. The web adaptation also runs locally and does not call a remote API.

## Concepts demonstrated

- Java classes and objects
- Constructor and instance fields
- `ArrayList`
- `Scanner` input
- Methods and helper methods
- `for`, `do-while`, and `while` loops
- `switch` and `if-else`
- Input validation and basic error handling
- Browser HTML, CSS, JavaScript, and `localStorage` in the web adaptation

## Important scope note

The report's original implementation is a classroom-level console demonstration. The web page is an additional adaptation created for presentation and demonstration; it is not the implementation described in the original report. Neither version is a production library platform.

## Suggested GitHub upload steps

1. Create a **public** GitHub repository named `Library-Management-System`.
2. Upload this folder's contents, keeping the folder structure.
3. Add the final project report PDF to `docs/`.
4. Check that the PPTX, Java source, web page, and README are visible in the repository.
5. Copy the public repository URL and submit it in the Google Form shared by your faculty.

## Future enhancements

- Persist Java records in MySQL or another database.
- Add member accounts and librarian login.
- Record borrower and issue/return dates.
- Add overdue tracking and fine calculation.
- Add role-based access and automated tests.

