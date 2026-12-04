# Job Portal System (Java)

Object-oriented console **Job Portal System** built in **Java**, enabling employers to publish job listings and candidates to register, authenticate, and submit applications.

---

## Architecture & Core Models

- **`User`** — Role-based user accounts (`EMPLOYER` and `APPLICANT`) with duplicate-username validation.
- **`Job`** — Job listings storing title, description, and posting employer.
- **`Application`** — Tracks candidate applications mapped to published job titles.
- **`JobPortal`** — Interactive CLI controller managing registration, authentication, job posting, and application workflows.

---

## Project Structure

```text
Elevate-Labs-Final-Project---Job-Portal-System/
├── JobPortal.java                                           # Core OOP models & CLI application
├── DHARSHAN R - Elevate labs Internship Project Final Report.pdf
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/Dharshanreddy003/Elevate-Labs-Final-Project---Job-Portal-System.git
cd Elevate-Labs-Final-Project---Job-Portal-System
javac JobPortal.java
java JobPortal
```
