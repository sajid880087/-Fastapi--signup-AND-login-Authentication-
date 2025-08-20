# -Fastapi--signup-AND-login-Authentication-

A simple FastAPI application that supports user signup and login with JWT-based authentication using SQLite.

## Features
- Signup endpoint (`/signup`)
- Login endpoint (`/login`) returning JWT access token
- Protected endpoint (`/me`) requiring a valid Bearer token

## Requirements
- Python 3.10+
- FastAPI, Uvicorn, SQLAlchemy, python-jose, bcrypt

## Setup
1. Create a virtual environment (recommended):
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```
2. Install dependencies:
   ```bash
   pip install fastapi uvicorn[standard] sqlalchemy python-jose[bcrypt] bcrypt
   ```
3. Run the app:
   ```bash
   uvicorn main:app --reload
   ```

## Usage
- Register a new user via `POST /signup` with JSON body `{ "username": "yourname", "password": "yourpass" }`.
- Login via `POST /login` with form data (`username`, `password`) to receive an access token.
- Access protected route `GET /me` using `Authorization: Bearer <token>`.

## Notes
- Edit `SECRET_KEY` in `main.py` before production use.
- SQLite database file is `users.db` (ignored by Git).