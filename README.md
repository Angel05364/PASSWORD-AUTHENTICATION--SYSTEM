# Password Security and User Authentication System

C Programming Assignment 2, Project 17

## About
A menu-driven C program that registers and logs in users without saving their passwords as readable text.

## Features
- Password strength check (8+ characters with uppercase, lowercase, digit and symbol)
- Random salt for each password
- Repeated SHA-256 hashing
- Account lockout after three failed logins
- Password change after login
- Asterisks while typing passwords on Windows

## How to Run (Dev-C++)
1. Open password_auth.c in Dev-C++.
2. Press *F11* to compile and run.

## Menu

1. Register
2. Login
3. Exit


## Files
| File | Description |
|---|---|
| password_auth.c | Source code |
| Password_Security_Report.pdf | Project report |
| Password_Security_Report.docx | Editable report |

## Limitations
This is a learning project, so do not enter real passwords. It uses rand() for salts and repeated SHA-256. Real systems should use a secure random generator and Argon2id or bcrypt.

## Authors
Lesley Angel Ncube  
Peter Anesu Chakaoneni
Luckmore Mahonye
