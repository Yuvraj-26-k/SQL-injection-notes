# SQL Injection (SQLi) – Study Notes & Security Concepts

Welcome to this repository dedicated to structured learning and documentation of SQL Injection (SQLi), one of the most widely discussed web application security vulnerabilities in cybersecurity.

This repository contains educational notes designed to provide a clear understanding of SQL Injection concepts, database interaction fundamentals, common vulnerability patterns, security awareness, and modern defensive practices. The content is intended for learning, academic study, and ethical cybersecurity education.

SQL Injection occurs when user-controlled input is improperly handled and interpreted as part of a database query. Understanding this vulnerability helps learners recognize insecure coding patterns and appreciate the importance of secure application development.

Topics included in this repository may cover:

- Introduction to SQL Injection (SQLi)
- Fundamentals of databases and SQL queries
- How improper input handling creates vulnerabilities
- Common categories of SQL Injection
- Authentication and input validation concepts
- Secure coding practices
- Parameterized queries and prepared statements
- Defensive approaches for web applications
- Database security awareness
- Learning resources and cybersecurity references

The objective of this repository is to organize notes in a structured and easy-to-understand manner for students, beginners, and technology enthusiasts who want to strengthen their understanding of application security concepts.

This repository does not promote unauthorized access, exploitation, or harmful activity. The purpose is educational only and focused on responsible learning, ethical conduct, and cybersecurity awareness.

Whether you are beginning your journey into cybersecurity or building stronger knowledge of web application security principles, these notes aim to provide a clean and professional reference for study and revision.
<---------------------------------------------------------------------------------------------------------->

## Defensive query review

Bind user-supplied values through the database driver's parameter interface. Keep table names, column names, and sort directions in application-controlled allowlists when they must vary. Run the application with a database role limited to its required operations.

```python
def find_customer(connection, customer_name):
    return connection.execute(
        "SELECT id FROM customers WHERE name = ?",
        (customer_name,),
    ).fetchone()
```

For a regression test, verify that a legitimate name containing an apostrophe, such as `O'Connor`, is handled as data and returns the expected record. Use an isolated test database and verify the application's read-only path leaves existing rows intact.
