# cicd-endsem-lab

Hospital Management System (HMS) Backend - Docker Compose Deployment

## Overview
Spring Boot microservice with MySQL database, containerized using Docker Compose.

## Services
- **hospital-backend**: Spring Boot application (Port 8081)
- **mysql**: MySQL 8.0 database (Port 3307)

## Quick Start

### Prerequisites
- Docker
- Docker Compose

### Deployment
```bash
docker compose up -d
```

### API Endpoints
- `POST /auth/signup` - User registration
- `POST /auth/login` - User authentication (returns JWT token)

## Technology Stack
- Spring Boot 3.4.10
- Java 21
- MySQL 8.0
- JWT Authentication
- Docker & Docker Compose

