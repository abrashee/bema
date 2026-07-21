# Bema

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-documentation-blue.svg)](README.md)
[![Architecture](https://img.shields.io/badge/architecture-available-green.svg)](docs/architecture.md)
[![Docs](https://img.shields.io/badge/docs-public-brightgreen.svg)](docs/development.md)

> Bema is a documentation-first repository for an insurance microservices platform. It serves as the public entry point for recruiters, hiring managers, software engineers, and technical interviewers who want to understand the platform quickly and evaluate its engineering maturity.

## Table of Contents

- [Project Overview](#project-overview)
- [Why This Repository Exists](#why-this-repository-exists)
- [Features](#features)
- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [Microservices Overview](#microservices-overview)
- [Repository Structure](#repository-structure)
- [Deployment Overview](#deployment-overview)
- [Screenshots](#screenshots)
- [API Documentation](#api-documentation)
- [Security Features](#security-features)
- [Observability](#observability)
- [CI/CD](#cicd)
- [Getting Started](#getting-started)
- [Repository Links](#repository-links)
- [Future Improvements](#future-improvements)
- [License](#license)
- [Contact](#contact)

## Project Overview

Bema is a production-oriented insurance platform built using a modular microservices architecture. The project is intended to demonstrate enterprise-grade software engineering practices, including authentication, API gateway routing, observability, containerization, security hardening, and cloud deployment.

This repository is intentionally documentation-only. It is not a second implementation of the platform and does not duplicate application code from any existing repository. Its purpose is to provide a concise, professional overview of the system for technical stakeholders and prospective contributors.

### Core Goals

- Present the platform as a credible enterprise architecture reference.
- Provide a structured overview for recruiters, hiring managers, and technical reviewers.
- Explain the services, infrastructure, security posture, and operational model.
- Support quick onboarding to the broader codebase without overwhelming the reader.

### Target Audience

- Recruiters evaluating engineering depth and architectural maturity.
- Hiring managers looking for evidence of platform thinking and delivery discipline.
- Software engineers assessing service boundaries and design tradeoffs.
- Technical interviewers using the repository as a discussion anchor.

### Project Scope

The platform includes the following areas of concern:

- Authentication and identity management.
- API routing and service composition.
- Policy and claims workflows.
- Data persistence, caching, and operational monitoring.
- Containerized deployment on OCI infrastructure.

## Why This Repository Exists

This repository exists to make the platform understandable in a short time. A technical reader should be able to understand the context, architecture, and operational posture of the system in under five minutes.

> This repository is designed as a public-facing landing page for the broader platform. It should be easy to read, easy to scan, and easy to share during interviews, hiring reviews, or engineering discussions.

The documentation deliberately emphasizes clarity, architecture, and professional presentation rather than implementation detail. It is optimized for GitHub browsing and can be used as the entry point into the overall solution.

## Features

### Authentication

The platform includes a dedicated identity layer for user sign-in, session handling, and credential validation. Authentication is designed to support secure access across services and to provide a consistent trust boundary for downstream requests.

### Authorization

Role-based access control and service-level authorization patterns are part of the platform design. Access is expected to be enforced according to user roles, resource ownership, and explicit business rules.

### JWT

JSON Web Tokens are used as a standard mechanism for issuing and validating access credentials. Token-based authorization helps decouple the client experience from backend session state and enables stateless request handling where appropriate.

### Role Based Access Control

The platform is designed to support user roles such as customer, internal operator, support staff, and administrator. These roles help define what each actor can view, update, or process within the system.

### REST APIs

The services are designed around RESTful interfaces that expose business capabilities clearly and consistently. APIs are intended to be version-aware, documented, and suitable for service-to-service communication.

### Microservices

The solution uses independently scoped services for identity, users, policies, claims, and gateway responsibilities. The architecture is structured to allow separation of concerns while maintaining a predictable operational model.

### Redis Caching

Redis is used to improve read performance for high-traffic access patterns and to support scenario-specific caching strategies without hard-coding them into the application logic.

### Docker

The platform uses containerization to increase portability and simplify deployment. Docker is used as the packaging primitive for runtime environments and service dependencies.

### Observability

The platform is designed to expose metrics, traces, and structured logs so operational teams can understand the health of services and investigate issues efficiently.

### Logging

Structured logging is used to make operational data easy to search and interpret. Logs are intended to be emitted in a standard format and correlated across requests.

### Metrics

Prometheus is included as the metrics collection layer so that services can expose runtime data such as request rates, latencies, error rates, and resource usage.

### Tracing

Distributed tracing is part of the platform design to connect a single user request across multiple services. This supports faster diagnosis and better root-cause analysis.

### Health Checks

Each service is expected to expose health endpoints that can be monitored by orchestration tools and deployment workflows.

### Containerization

Applications and dependencies are expected to be containerized to enable repeatable deployment and predictable runtime behavior across environments.

### OCI Deployment

The deployment model is intended for Oracle Cloud Infrastructure, where services can be operated with reasonable network isolation, managed infrastructure, and operational resilience.

## Architecture Overview

Bema follows a layered, cloud-ready architecture designed for clarity and operational maturity. The system is organized around a user-facing frontend, an API gateway, domain services, shared data services, and an observability layer.

### System Flow

1. Users interact with the Angular frontend.
2. Requests are routed through the API gateway.
3. Domain services handle identity, users, policies, and claims.
4. Shared storage and caching components support persistence and performance.
5. Telemetry and monitoring data are emitted to the observability stack.

flowchart LR
    A[Browser] --> B[Angular Frontend]
    B --> C[API Gateway]

    C --> D[Identity Service]
    C --> E[User Service]
    C --> F[Policy Service]
    C --> G[Claim Service]

    D --> H[(PostgreSQL)]
    E --> H
    F --> H
    G --> H

    D --> I[(Redis)]
    E --> I
    F --> I
    G --> I

    D --> J[Prometheus]
    J --> K[Grafana]
    D --> L[OpenTelemetry]
    L --> M[Tempo]

### Architectural Principles

- Domain-oriented service boundaries.
- Centralized ingress and routing through the gateway.
- Clear separation between business logic and platform concerns.
- Observable runtime behavior through metrics, logs, and traces.
- Deployment readiness for containerized environments and OCI infrastructure.

### Architecture Summary

The design emphasizes modularity, operational transparency, and maintainability. It is intentionally structured so that each component can be understood independently while still fitting into a coherent platform story.

## Technology Stack

| Area | Technology |
|------|------------|
| Language | Java 21 |
| Backend Framework | Spring Boot 3 |
| Security | Spring Security |
| Gateway | Spring Cloud Gateway |
| Data Access | Spring Data JPA |
| Authentication | JWT |
| Additional Service | NestJS |
| Frontend | Angular |
| Database | PostgreSQL |
| Caching | Redis |
| Containerization | Docker, Docker Compose |
| Monitoring | Prometheus, Grafana |
| Tracing | OpenTelemetry, Tempo / Jaeger |
| Cloud | Oracle Cloud Infrastructure |

## Microservices Overview

| Service | Responsibility | Notes |
|--------|----------------|-------|
| Frontend | User-facing experience | Angular-based portal for users and administrators |
| API Gateway | Request routing and aggregation | Entry point for external traffic |
| Identity Service | Authentication and token issuance | Manages login, session, and JWT flows |
| User Service | User records and account lifecycle | Maintains profile and account data |
| Policy Service | Insurance policy lifecycle | Handles policy creation and policy state |
| Claim Service | Claim intake and processing | Supports workflow and status transitions |
| Infrastructure | Deployment and platform operations | Docker Compose, service orchestration, environment configuration |

## Repository Structure

bema/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   ├── security.md
│   ├── observability.md
│   ├── api.md
│   ├── development.md
│   └── repositories.md
├── architecture/
│   ├── system-architecture.drawio
│   ├── deployment.drawio
│   ├── service-diagram.drawio
│   └── images/
├── screenshots/
│   ├── dashboard.png
│   ├── login.png
│   ├── swagger.png
│   ├── grafana.png
│   └── prometheus.png
└── assets/
    ├── banner.png
    └── logo.png

### Repository Intent

This repository intentionally focuses on the documentation surface of the platform rather than implementation details. Each supporting document is written to help readers understand the system from a business, engineering, and operational perspective.

## Deployment Overview

The deployment flow is intentionally described at a high level.

Developer
  ↓
GitHub
  ↓
GitHub Actions
  ↓
Container Images
  ↓
OCI VM
  ↓
Docker Compose
  ↓
Microservices

### Deployment Notes

- Source changes are expected to flow through version control and automation.
- Container images are treated as deployable artifacts.
- OCI is the target cloud environment for runtime hosting.
- Docker Compose is used as the deployment orchestration mechanism for the documented operational model.

## Screenshots

The following areas are reserved for future screenshots and diagrams.

### Dashboard

![Dashboard placeholder](screenshots/Dashboard.png)

### Login Experience

![Login placeholder](screenshots/Landing-Page.png)

### Policy Page

![Policy page placeholder](screenshots/Policy-Page.png)

### Claims Page

![claims page placeholder](screenshots/Claims-Page.png)


## API Documentation

The platform is expected to provide API documentation through a combination of OpenAPI-style contracts and service-specific documentation resources.

### API Documentation Goals

- Provide a consistent contract for frontend and service integration.
- Enable the engineering team to validate client expectations.
- Support interactive exploration of endpoints during development and review.

### Suggested Documentation Areas

- Authentication endpoints.
- User management endpoints.
- Policy lifecycle endpoints.
- Claims processing endpoints.
- Health and readiness endpoints.

### Placeholder Reference

The detailed API reference is documented separately in [docs/api.md](docs/api.md).

## Security Features

The platform is intended to be secured by a layered model that combines application controls and platform safeguards.

| Feature | Description |
|---------|-------------|
| JWT | Token-based authentication for service access |
| Refresh Tokens | Supports session continuation without repeated credential prompts |
| Password Hashing | Protects stored credentials using strong one-way hashing |
| Rate Limiting | Reduces abuse and throttles suspicious traffic |
| Brute Force Protection | Helps guard against repeated login attempts |
| CORS | Controls cross-origin access for browser clients |
| Security Headers | Adds baseline protection for browser-based interactions |
| Secrets Management | Keeps runtime secrets outside source control |
| Input Validation | Reduces injection risk and malformed request attacks |
| Role Based Access Control | Restricts access according to identity and role |

## Observability

Observability is a core platform concern and is described in more detail in [docs/observability.md](docs/observability.md).

### Prometheus Metrics

Metrics expose health and throughput information for services and infrastructure components.

### Grafana Dashboards

Dashboards make it easier to inspect service health, request patterns, and failure conditions.

### Distributed Tracing

Tracing allows teams to follow requests as they move across services and identify bottlenecks or regressions.

### OpenTelemetry

OpenTelemetry is the standard instrumentation layer used to collect telemetry signals in a vendor-neutral way.

### Structured Logging

Structured logs make troubleshooting easier and support search, filtering, and correlation.

## CI/CD

The platform is expected to follow a professional delivery lifecycle that emphasizes repeatability and review.

### Delivery Flow

1. Code is developed in a feature branch.
2. Automated checks validate formatting, build readiness, and basic test expectations.
3. Container images are built and tagged.
4. Deployment is performed in a controlled environment.
5. Operational signals are reviewed after release.

### Expected Practices

- Version-controlled infrastructure and documentation.
- Environment-specific deployment guards.
- Traceable changes and review processes.
- Monitoring and rollback readiness.

## Getting Started

The repository itself is documentation-oriented. To get started with the project materials:

1. Read this README to understand the platform at a glance.
2. Review the architecture overview in [docs/architecture.md](docs/architecture.md).
3. Review the deployment overview in [docs/deployment.md](docs/deployment.md).
4. Explore the security and observability docs for operational context.
5. Use the repository links section to navigate to the related implementation repositories when they become available.

### Suggested Reading Order

- [docs/architecture.md](docs/architecture.md)
- [docs/deployment.md](docs/deployment.md)
- [docs/security.md](docs/security.md)
- [docs/observability.md](docs/observability.md)
- [docs/api.md](docs/api.md)
- [docs/development.md](docs/development.md)
- [docs/repositories.md](docs/repositories.md)

## Repository Links

The following table provides a high-level map of the intended repository structure.

| Repository | Description |
|------------|-------------|
| Frontend | Angular application |
| API Gateway | Spring Cloud Gateway |
| Identity Service | Authentication and JWT |
| User Service | User management |
| Policy Service | Insurance policy management |
| Claim Service | Claims processing |
| Infrastructure | Docker Compose and deployment |

### Placeholder URLs

Use the following placeholders until the implementation repositories are published:

- Frontend: https://github.com/abrashee/bema-frontend
- API Gateway: https://github.com/abrashee/bema-api-gateway
- Identity Service: https://github.com/abrashee/bema-identity-service
- User Service: https://github.com/abrashee/bema-user-service
- Policy Service: https://github.com/abrashee/bema-policy-service
- Claim Service: https://github.com/abrashee/bema-claim-service
- Infrastructure: https://github.com/abrashee/bema-infrastructure

## Platform Narrative

The Bema platform is intended to be read as a professional systems engineering artifact rather than a toy example. It demonstrates how a modern insurance platform might be structured around clear domain boundaries, secure identity flows, operational monitoring, and container-based deployment.

### What a Reviewer Should Understand Quickly

A reviewer should be able to answer the following questions after reading this repository:

- What problem domain the platform serves.
- Which services exist and what responsibilities they own.
- How the platform is routed and secured.
- Which data and caching layers support the runtime experience.
- How the system is monitored and operated in production.
- How the documentation is organized for onboarding and technical review.

### Why the Architecture Matters

The architecture deliberately separates concerns across distinct service responsibilities. This makes the system easier to reason about and communicate during interviews, architecture reviews, and hiring discussions. It reflects a maturity model that values modularity, observability, and clear operational boundaries.

### Business Context

The insurance domain requires a careful balance between customer experience, data integrity, policy management, and claims operations. A platform of this type is expected to support secure access, auditable workflows, and dependable service availability. The Bema architecture is intended to reflect those needs at a high level.

### Engineering Signal

This repository is designed to provide strong engineering signal without exposing implementation details. A reader should be able to infer that the system is built with modern cloud-native practices, a layered security posture, and a preference for operational transparency.

### Documentation as a Product

Because the repository is documentation-first, the quality of the writing, structure, and clarity of the diagrams matters. The repository is intended to be professional, concise, and easy to scan on GitHub. It should feel like a mature open-source project landing page rather than a personal experiment or a code dump.

### Suggested Review Path

For a short review session, the recommended path is:

1. Read the overview and features sections.
2. Review the architecture diagram and service descriptions.
3. Review the security and observability sections.
4. Review the deployment and repository map.
5. Use the supporting docs for deeper context.

## Future Improvements

The documentation can evolve over time as the platform matures.

- Add a complete architecture decision record set.
- Add sequence diagrams for the major business workflows.
- Add live screenshots from the deployed environment.
- Add an operational runbook and incident response guide.
- Add a contribution guide and governance model.
- Add links to implementation repositories as they become available.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Contact

For questions about the platform documentation or repository structure, use the placeholder contact channel below.

- Project Maintainer: 
- GitHub Issues: https://github.com/abrashee/bema/issues
- Documentation: https://github.com/abrashee/bema
