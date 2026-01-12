# Payment Gateway System

A full-stack, professional-grade payment gateway implementation featuring multi-method processing (Card & UPI), hosted checkout, and a comprehensive merchant dashboard.

## 🚀 Features

- **Multi-method Support**: Process payments via Credit/Debit Cards and UPI.
- **Asynchronous Processing**: Background workers handle payment processing and refund logic using Redis queues.
- **Hosted Checkout**: Professional, embeddable checkout UI that integrates seamlessly via SDK.
- **Merchant Dashboard**:
  - View Payment Records in real-time.
  - Configure Webhooks with HMAC security.
  - Delivery logs with manual retry capability.
  - Integrated API Documentation.
- **Secure Architecture**: 
  - API Authentication (Key/Secret).
  - HMAC-SHA256 Webhook signatures.
  - Idempotency support for critical operations.
- **Microservices Architecture**: Orchestrated via Docker Compose.

## 🛠 Tech Stack

- **Backend**: Java 17, Spring Boot, Spring Data JPA, Hibernate, Redisson (Redis client).
- **Frontend**: React, Axios, Vanilla CSS (Premium Aesthetics).
- **Infrastructure**: PostgreSQL, Redis, Docker, Docker Compose.

## 📦 Getting Started

### Prerequisites
- Docker & Docker Desktop
- Node.js (Optional, for local frontend dev)
- Java 17 & Maven (Optional, for local backend dev)

### Setup & Run
1. Clone the repository.
2. Run the entire stack:
   ```bash
   docker-compose up --build
   ```
3. Access the services:
   - **Dashboard**: `http://localhost:3000`
   - **Checkout**: `http://localhost:3001`
   - **API Server**: `http://localhost:8000`

## 🧪 Demo
Open `demo.html` in your browser to test the integration using the provided Test Merchant credentials.

## 📄 API Documentation
Documentation is available directly within the Merchant Dashboard under the "API Documentation" section.
