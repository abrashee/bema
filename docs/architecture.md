# Architecture Overview

## Purpose

This document summarizes the intended structure of the Bema insurance platform at a high level. It is intended for recruiters, hiring managers, software engineers, and technical interviewers who need a compact explanation of the platform's organization and service boundaries.

## System Context

The platform is organized around a browser-based frontend, an API gateway, and several backend services. Each service owns a clearly defined domain concern and communicates through a controlled interface.

## Core Architecture

- The Angular frontend presents the main user experience.
- The Spring Cloud Gateway handles inbound routing and request entry.
- Identity, user, policy, and claim services encapsulate distinct business capabilities.
- PostgreSQL serves as the main persistence layer.
- Redis provides caching and auxiliary performance support.
- Prometheus, Grafana, OpenTelemetry, and Tempo provide observability and operational visibility.

## Service Interaction Model

The major request flow is:

1. A user accesses the frontend.
2. The frontend calls the API gateway.
3. The gateway routes the request to the appropriate domain service.
4. The service interacts with PostgreSQL or Redis as needed.
5. Telemetry is emitted and collected by the observability stack.

## Mermaid Diagram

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

## Architectural Principles

- Service boundaries are domain-oriented.
- Authentication and routing are centralized through the gateway and identity layer.
- Operational visibility is treated as a first-class concern.
- Containerization supports consistency across environments.
- Deployment is documented at a high level for review and onboarding.

## Notes

This document is intentionally architecture-focused and does not include implementation code.
