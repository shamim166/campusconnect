# CampusConnect

A premium university campus platform that connects students with academic resources, jobs, clubs & events, blood donation, lost & found, marketplace, emergency contacts, and community services.

## Features

- Academic resources
- Jobs
- Clubs & events
- Blood donation
- Lost & found
- Marketplace
- Emergency contacts
- Community services

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Django 5.1.4, Django REST Framework, Simple JWT |
| Database | PostgreSQL, SQLite (local development) |
| Storage | Cloudinary |
| Frontend | React 19, Vite, Tailwind CSS 4, React Router, Axios, Framer Motion |
| Server | Gunicorn, WhiteNoise |

## Project Structure

```
.
├── backend/        # Django project (academic, accounts, blood_donation, clubs, ...)
│   ├── manage.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/       # React + Vite app
│   ├── package.json
│   └── src/
└── db.sqlite3      # Local development database
```

## Getting Started

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env        # fill in your own values
python manage.py migrate
python manage.py runserver
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Notes

- Never commit a real `.env` file — use `.env.example` as the template.
