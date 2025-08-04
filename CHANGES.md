# CHANGES.md

## 🔍 Major Issues Identified in Original Code
- Used raw SQL queries with string interpolation → prone to SQL injection.
- No password hashing — stored passwords as plain text.
- No input validation or error handling.
- Poor separation of concerns (all logic in `app.py`).
- No status codes or consistent responses.

## ✅ Changes Made
- Migrated backend to Node.js + Express for better scalability and async support.
- Used SQLite with parameterized queries to prevent SQL injection.
- Passwords are now securely hashed using `bcryptjs`.
- Organized code into frontend/backend folders.
- Added proper status codes and structured JSON responses.
- Implemented error handling for all endpoints.

## ⚖️ Trade-offs / Assumptions
- Used SQLite for simplicity, assuming lightweight requirements.
- Did not add user sessions or tokens since the scope is limited to login.
- Assumed React frontend was not disallowed (UI not the focus, but necessary for testing).

## 🚀 What I'd Improve with More Time
- Add input validation using `Joi` or `Zod`.
- Add unit/integration tests using `Jest` or `Supertest`.
- Use TypeScript for type safety.
- Use Docker for environment setup.

## 🤖 AI Tools Used
- **ChatGPT**: Assisted in planning structure and refactoring code.
- Final code reviewed and modified manually.
