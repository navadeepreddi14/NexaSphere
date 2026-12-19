![NexaSphere — Employee and department management](.github/readme-banner.svg)

![Java 25](https://img.shields.io/badge/Java%2025-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-0891B2?style=for-the-badge&logo=react&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7C3AED?style=for-the-badge&logo=vite&logoColor=white)

# NexaSphere

A full-stack employee directory and department management project. The React frontend communicates with Spring Boot REST APIs, backed by MySQL using Spring Data JPA.

## Features shown in the source

- Employee list, department list and summary counts.
- Add, edit and delete employee records with department assignment.
- Form validation, loading states and API error handling.
- Layered backend with controllers, services, repositories and entities.

## Architecture

```mermaid
flowchart LR
    A[React + Axios] <-->|REST API| B[Spring Boot controllers]
    B --> C[Services]
    C --> D[Spring Data JPA]
    D --> E[(MySQL)]
    classDef front fill:#CFFAFE,stroke:#0891B2,color:#164E63
    classDef back fill:#EDE9FE,stroke:#7C3AED,color:#371B66
    classDef db fill:#DCFCE7,stroke:#16A34A,color:#14532D
    class A front
    class B,C,D back
    class E db
```

## Source and local development

| Layer | Folder |
| --- | --- |
| Backend | [nexasphere-backend](nexasphere-backend/) |
| Frontend | [nexasphere-frontend](nexasphere-frontend/) |

The backend Maven configuration targets Java 25. Configure a local MySQL database and appropriate credentials before starting the server.

```bash
cd nexasphere-backend
./mvnw spring-boot:run
```

In a second terminal:

```bash
cd nexasphere-frontend
npm install
npm run dev
```

The frontend source expects the API at `http://localhost:8080/api`. Use synthetic employee data when exploring the application.
