# gameassetmanager-6

> GameAssetManager 6: Digital asset management for game studios with version control

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
C++, SFML, SQLite, CMake

## 🏗️ Architecture
Three-tier architecture: C++, SFML backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/gameassetmanager-6
cd gameassetmanager-6

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
