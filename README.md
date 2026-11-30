# DjangoProj: Ticket Board

A Django web app where users post **tickets**, discuss them in **nested comment threads**, and find them through **live search** and **pagination**. Redis caching keeps the pages fast, and the whole stack runs in Docker.

<!-- Add 1-2 screenshots here, e.g.: ![Main page](docs/main_page.png) -->

## Features

- Create tickets (title, description, author) without a page reload (AJAX)
- Comment on tickets and reply to comments (threaded replies, validated to belong to the same ticket)
- Live search across ticket titles and descriptions
- Pagination with an elided page range (10 tickets per page)
- Redis caching of the ticket list and search results, with cache invalidation when a new ticket is created
- Responsive layout styled with Tailwind CSS
- Short-lived signed URLs for private images (AWS CloudFront and MinIO / S3-compatible storage)
- Django admin panel for managing authors, tickets, and comments
- Automated tests (pytest, pytest-django, factory_boy)
- Docker Compose setup and a GitHub Actions deploy workflow

## Tech Stack

| Layer | Tools |
|---|---|
| Backend | Python 3.10, Django 5.1, Django REST Framework (serializers) |
| Database | PostgreSQL 15 |
| Cache | Redis 7 (`django-redis`) |
| Storage | AWS S3 / CloudFront, MinIO (via `boto3`) |
| Frontend | Django templates, vanilla JavaScript, Tailwind CSS |
| Testing | pytest, pytest-django, factory_boy, Faker |
| DevOps | Docker, Docker Compose, GitHub Actions |

## Project Structure

```
DjangoProj/
├── djangoApp/          # Main app: models, views, serializers, templates, static files
├── ticketProject/      # Django project settings and root URLs
├── tests/              # pytest tests and factories
├── docker-compose.yml  # web, db, redis, minio and test services
├── dockerfile          # App image
├── dockerfile.test     # Test image
└── .github/workflows/  # Deploy pipeline
```

## Data Model

- **Author**: first name, last name
- **Ticket**: title, description, date, author (FK)
- **Comment**: text, date, author (FK), ticket (FK), optional parent comment (self FK) for replies

## Getting Started

### Prerequisites

- Docker and Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/Siroj099/DjangoProj.git
cd DjangoProj
```

### 2. Create a `.env` file in the project root

```env
# PostgreSQL
DB_NAME=ticketdb
DB_USER=ticketuser
DB_PASSWORD=change_me
DB_PORT=5432

# Redis
REDIS_URL=redis://redis:6379/1

# MinIO (S3-compatible storage)
MINIO_ROOT_USER=minioadmin
MINIO_ROOT_PASSWORD=minioadmin
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin
MINIO_ENDPOINT=http://localhost:9000
MINIO_BUCKET_NAME=tickets

# AWS S3 / CloudFront (used for signed image URLs)
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_STORAGE_BUCKET_NAME=your_bucket
AWS_S3_REGION_NAME=eu-central-1
AWS_CLOUDFRONT_DOMAIN_NAME=https://your-distribution.cloudfront.net
AWS_CLOUDFRONT_KEY_ID=your_key_pair_id
AWS_SECRET_CLOUDFRONT_KEY=/path/to/cloudfront_private_key.pem
```

> **Note:** The main page generates signed image URLs on load, so the storage variables above must be set (the AWS and CloudFront values need real credentials and a private key file). Replace the placeholders with your own values.

### 3. Build and run

```bash
docker compose up --build web db redis minio1 minio2
```

The app container waits for PostgreSQL, applies migrations, and starts the dev server.

### 4. Open the app

- App: http://localhost:8080/djangoApp/hello/
- Admin: http://localhost:8080/admin/ (create a user first with the command below)
- MinIO console: http://localhost:9001

```bash
docker compose exec web python manage.py createsuperuser
```

## Running Tests

```bash
docker compose run --rm test
```

The tests cover ticket creation and search (see `tests/create_tests/`).

## API Endpoints

All of these are called via AJAX from the page and return JSON.

| Method | URL | Description |
|---|---|---|
| GET | `/djangoApp/hello/` | Main page (paginated ticket list) |
| GET | `/djangoApp/hello/search/?query=...&page=1` | Search tickets |
| POST | `/djangoApp/hello/create_ticket/` | Create a ticket |
| POST | `/djangoApp/hello/create_comment/` | Add a comment to a ticket |
| POST | `/djangoApp/hello/create_reply/` | Reply to a comment |

## Notes

- Settings are configured for development (`DEBUG=True`). Move `SECRET_KEY` and `ALLOWED_HOSTS` to environment variables before any production use.
- Deployment is handled by `.github/workflows/deploy.yml` (Docker build, then SSH deploy to a server).

## Author

**Sirojiddin**, Back-End Developer (Python, Django, DRF, FastAPI)
GitHub: [@Siroj099](https://github.com/Siroj099)
