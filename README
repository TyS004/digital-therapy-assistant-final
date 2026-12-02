# Digital Therapy Assistant

An AI-powered full-stack therapy assistant designed to support therapists through contextual AI feedback, Retrieval-Augmented Generation (RAG), and intelligent integrations.

Built using Java, Spring Boot, Next.js, React, and Anthropic Claude.

## Overview

Digital Therapy Assistant combines modern web development with generative AI to create an application that supports therapy-related workflows.

The application uses a Java Spring Boot backend to handle authentication, data persistence, API endpoints, and AI integrations, while a Next.js frontend provides the user interface.

## Features

- **AI Integration:** Integrates Anthropic Claude to generate contextual AI responses.
- **RAG Architecture:** Uses Retrieval-Augmented Generation to provide responses informed by retrieved context.
- **Vector Search:** Supports semantic information retrieval using vector embeddings.
- **Authentication:** Implements Spring Security and JWT-based authentication.
- **MCP Integration:** Uses the Model Context Protocol to connect AI functionality with external tools.
- **Full-Stack Architecture:** Separates the Next.js frontend and Spring Boot backend.
- **CI/CD:** Includes GitHub Actions workflows for automated development and testing.
- **Containerization:** Uses Docker and Docker Compose for application deployment.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | Java 21, Spring Boot |
| Security | Spring Security, JWT |
| AI | Anthropic Claude, Spring AI, RAG |
| Database | H2, Spring Data JPA |
| Infrastructure | Docker, Terraform, AWS |
| Testing | JUnit, JaCoCo |
| API | REST, OpenAPI / Swagger |

## Architecture

The application follows a full-stack architecture:

- **Frontend:** Next.js and React handle the user interface.
- **Backend:** Spring Boot manages application logic and REST APIs.
- **AI Layer:** Claude and RAG provide contextual AI functionality.
- **Database:** Spring Data JPA manages persistent application data.
- **Infrastructure:** Docker and Terraform support deployment and infrastructure management.

## Project Structure

```text
digital-therapy-assistant-final/
├── frontend/
├── src/
├── data/
├── deploy/
│   └── terraform/
├── docs/
├── .github/
│   └── workflows/
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

## Getting Started

### Prerequisites

- Java 21
- Node.js and npm
- Maven
- Docker
- Anthropic API Key

### Environment Variables

Configure the required environment variables:

```env
ANTHROPIC_API_KEY=your_api_key
JWT_SECRET=your_jwt_secret
```

Never commit secrets or API keys to GitHub.

### Run with Docker

```bash
docker compose up --build
```

### Run Backend Locally

```bash
./mvnw spring-boot:run
```

### Run Frontend Locally

```bash
cd frontend
npm install
npm run dev
```

## API Documentation

The backend includes OpenAPI / Swagger documentation.

Once the backend is running, access:

`http://localhost:8080/swagger-ui/index.html`

## What I Learned

- Designing full-stack applications using Java and React.
- Implementing REST APIs and backend authentication.
- Integrating large language models into software applications.
- Building Retrieval-Augmented Generation pipelines.
- Working with vector databases and embeddings.
- Implementing CI/CD workflows.
- Containerizing applications with Docker.
- Exploring MCP integrations for AI-powered applications.