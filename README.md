# Diary (Kodland)

A small Flask diary app, built as a teaching project for my Python students at Kodland. Users sign up, log in and write diary cards that only they can see.

## What it does

- Sign-up and login with sessions
- Create cards with a title, a subtitle and text
- Each user only sees their own cards
- Data stored in SQLite through Flask-SQLAlchemy

> It's a classroom exercise: passwords are stored in plain text, so it's not meant for real use.

## Running it

The app lives in `M4L1 - Prueba/diary/` and uses Pipenv:

```bash
cd "M4L1 - Prueba/diary"
pipenv install
pipenv run python main.py
```
