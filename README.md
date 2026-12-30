
# AgriFlow – Agriculture Management Platform

[![CI](https://img.shields.io/github/actions/workflow/status/vanshvj2005/AgriFlow/django.yml?branch=main)](https://github.com/vanshvj2005/AgriFlow/actions)
[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-REST-green)](https://www.djangoproject.com/)
[![Flutter](https://img.shields.io/badge/Flutter-stable-02569B)](https://flutter.dev/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

AgriFlow is a full-stack agriculture management platform built with Django REST Framework and Flutter. It provides a centralized solution for managing farmers, crops, farm tasks, weather information, reminders, and administrative workflows through a cross-platform application.

## Overview

The project consists of three main components:

- `backend/` – Django backend, REST APIs, database configuration, and deployment files.
- `frontend/` – Flutter application for web and Android.
- `docs/` – Technical documentation, setup instructions, and integration guides.

## Key Features

- Token-based authentication supporting Admin and Farmer roles.
- REST APIs for crop, farmer, task, and weather management.
- Role-based permissions and request validation.
- API pagination and filtering.
- Farm task reminders and reminder generation.
- Cross-platform Flutter interface for web and Android.
- Docker and GitHub Actions integration.

## Technology Stack

- **Backend:** Python, Django, Django REST Framework
- **Frontend:** Flutter, Dart
- **Database:** SQLite, PostgreSQL
- **DevOps:** Docker, Docker Compose, GitHub Actions
- **API Development:** REST APIs, Token Authentication

## Project Structure

```text
AgriFlow/
├── backend/
│   ├── AgroAssist_Backend/
│   ├── api/
│   ├── import_templates/
│   ├── manage.py
│   ├── requirements.txt
│   ├── vercel.json
│   ├── Dockerfile
│   └── .env.example
├── frontend/
│   └── agro_assist_app/
├── docs/
├── .github/
├── .gitignore
├── docker-compose.yml
└── README.md
```

> Note: Existing internal Django and Flutter directory names are retained to avoid breaking imports and project configuration.

## Getting Started

### Prerequisites

- Python 3.11 or newer
- Flutter stable channel
- Git
- Docker Desktop (optional)

### Backend Setup

```bash
cd backend

python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install -r requirements.txt

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Backend runs locally at:

`http://127.0.0.1:8000/`

### Frontend Setup

```bash
cd frontend/agro_assist_app

flutter pub get
flutter run
```

### Docker Setup

```bash
docker compose up --build
```

The Docker configuration uses PostgreSQL and environment variables configured in `backend/.env`.

## Deployment

### Backend Deployment

The backend includes Vercel deployment configuration.

1. Import the repository into Vercel.
2. Configure the backend directory as the root directory.
3. Install dependencies using `pip install -r requirements.txt`.
4. Configure the required environment variables.
5. Configure the production database and allowed frontend origins.

### Environment Variables

Configure the following variables in the backend environment:

```env
SECRET_KEY=your-secret-key
DEBUG=False
ALLOWED_HOSTS=your-domain
DATABASE_URL=your-postgresql-url
CORS_ALLOW_ALL_ORIGINS=False
CORS_ALLOWED_ORIGINS=your-frontend-domain
CSRF_TRUSTED_ORIGINS=your-frontend-domain
```

Never commit actual secrets or credentials.

### Production Security

- Keep `DEBUG=False` in production.
- Use a managed PostgreSQL database.
- Configure HTTPS and secure cookies.
- Restrict CORS and CSRF origins.
- Use strong database credentials.
- Store secrets in environment variables.

## Development and Testing

### Backend Checks

```bash
cd backend

python manage.py check

python manage.py test AgroAssist_Backend.crops AgroAssist_Backend.farmers AgroAssist_Backend.tasks AgroAssist_Backend.weather
```

### Flutter Checks

```bash
cd frontend/agro_assist_app

flutter analyze
flutter test
```

## Documentation

The `docs/` directory contains additional technical documentation:

- Project Summary
- Beginner File Guide
- Change Log
- CSV Import Guide
- Flutter and Django Integration
- Implementation Notes
- Quick Start Guide
- Technical Integration Guide

## Engineering Highlights

- Django REST Framework-based backend architecture.
- Separation of backend APIs and Flutter frontend.
- Token-based authentication and role-based authorization.
- Database-backed crop, farmer, task, and weather workflows.
- Containerized development using Docker.
- Automated checks through GitHub Actions.

## Future Improvements

- Advanced crop analytics and reporting.
- Integration with additional weather data providers.
- Improved notification and reminder delivery.
- Enhanced offline support for the Flutter application.
- Additional automated API and integration tests.

## Contribution and Maintenance

This repository is maintained and extended by Vansh Jain. It builds upon an existing open-source implementation. Original source attribution and applicable MIT licence terms are retained.

Further development focuses on understanding, extending, testing, and improving the backend APIs and Flutter application.

## License

This project is distributed under the MIT License. See the `LICENSE` file for details.

## Repository

GitHub: https://github.com/vanshvj2005/AgriFlow
