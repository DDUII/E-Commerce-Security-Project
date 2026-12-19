# E-Commerce Security Project

An online shop built to defend against the [OWASP Top 10](https://owasp.org/www-project-top-ten/) web security risks.

## Features
- Login with lockout, two-factor codes and alerts for new devices
- Email verification and password reset
- Rate limiting and reCAPTCHA
- Admin pages for products, users, cards and incident reports
- File health check that detects changed files and restores them from a backup

## Tools used
Python 3.9, Flask, MySQL, bcrypt, Flask-Limiter, reCAPTCHA

## How to run it
1. Create and activate a virtual environment:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   ```
2. Run `pip install -r requirements.txt fpdf2`. (`fpdf2` is used for PDF files and is missing from the list.)
3. Open `database/secprj.sql` in MySQL Workbench and run it.
4. Copy `.env.example`, name the copy `.env`, and fill in your own details.
5. Put your own reCAPTCHA keys in `app/__init__.py`.
6. Run `python run.py` and open `http://localhost:5000`.

The database starts without any accounts. To make an admin, register an account, then set both `status` and `role` to `admin` for it in the `user` table.

## About
Made in July and August 2022.
