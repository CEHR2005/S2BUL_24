# Movie Rating Application

An academic full-stack application for rating and reviewing movies, built with React/TypeScript, FastAPI, SQLAlchemy and PostgreSQL.

The project demonstrates REST API design, JWT authentication, relational data modeling, ratings and demographic statistics. Backend pytest tests and frontend Vitest tests live in the linked component repositories. Their presence does not imply a verified coverage percentage.

- [Backend source and tests](https://github.com/CEHR2005/S2BUL_24-BackEnd)
- [Frontend source and tests](https://github.com/CEHR2005/S2BUL_24-FrontEnd)

## Project Structure

- `frontend/`: React application built with Vite
- `backend/`: FastAPI application with PostgreSQL database
- `docker-compose.yml`: Docker Compose configuration for running the entire application

## Prerequisites

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Getting Started

1. Clone the repository:

```bash
git clone --recurse-submodules https://github.com/CEHR2005/S2BUL_24.git
cd S2BUL_24
```

For an existing clone, initialize the component repositories first:

```bash
git submodule update --init --recursive
```

2. Start the application using Docker Compose:

```bash
docker compose up --build
```

This will start three services:
- Frontend: React application running on http://localhost:5173
- Backend: FastAPI application running on http://localhost:8000
- PostgreSQL: Database running on localhost:5432

3. Access the application:
   - Frontend: http://localhost:5173
   - Backend API documentation: http://localhost:8000/docs

## Local demo scope

The checked-in Compose configuration uses development credentials, publishes the database port and starts development servers. Run it in a trusted local environment; it is not a production deployment configuration. Replace the JWT secret and database credentials and review service exposure before deploying it elsewhere.

This README describes the checked-in configuration; the application was not re-run as part of the portfolio documentation update.

## Development

### Frontend

The frontend is a React application built with Vite. It includes:
- User authentication
- Movie listing and details
- Rating and commenting on movies
- User profiles
- Statistics visualization

### Backend

The backend is a FastAPI application with the following features:
- RESTful API endpoints
- PostgreSQL database integration with SQLAlchemy
- JWT authentication
- CORS configuration for frontend integration
- Swagger UI documentation

## API Documentation

The API documentation is available at http://localhost:8000/docs when the application is running.

## Environment Variables

### Backend

- `DATABASE_URL`: PostgreSQL connection URL
- `SECRET_KEY`: Secret key for JWT token generation
- `CORS_ORIGINS`: Comma-separated list of allowed origins for CORS

### Frontend

- `VITE_API_URL`: URL of the backend API

Advanced Programming_S2BUL_24. st2218026. Arsentii Bieliaiev