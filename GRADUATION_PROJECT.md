# Master Graduation Project: Distributed Banking System

## The Challenge
Build a production-grade banking system composed of microservices. This project will test your mastery of Java, Spring Boot, and System Design.

## System Architecture
The system will consist of three independent microservices communicating via REST or Message Queues (Bonus: Kafka/RabbitMQ).

### 1. User Service
- **Responsibility**: Manages user registration, authentication (JWT), and profiles.
- **Tech**: Spring Security, Spring Data JPA, PostgreSQL.

### 2. Account Service
- **Responsibility**: Manages bank accounts, balances, and transaction history.
- **Tech**: Spring Boot, Transactional Logic, ACID compliance.

### 3. Notification Service
- **Responsibility**: Sends emails/alerts for transactions.
- **Tech**: Async processing, Java MailSender.

## Requirements

### 1. Core Java & OOP
- Use **Records** for DTOs.
- Use **Custom Exceptions** for business errors (e.g., `InsufficientFundsException`).
- Use **Streams** for reporting logic.

### 2. Spring Boot & Data
- Implement **RESTful APIs** with proper status codes.
- Use **Spring Data JPA** for database interactions.
- Implement **Validation** (e.g., `@NotNull`, `@Email`).

### 3. Reliability & Testing
- Achieve >80% test coverage with **JUnit 5** and **Mockito**.
- Write **Integration Tests** using `@SpringBootTest`.

### 4. DevOps
- **Dockerize** each service with a `Dockerfile`.
- Use `docker-compose.yml` to spin up the entire system (Apps + Databases).

## Evaluation Criteria
- **Security**: are passwords hashed? Is the API secured?
- **Concurrency**: Can two users transfer money simultaneously without data corruption? (Optimistic Locking).
- **Clean Code**: SOLID principles and proper package structure.
