# ♻️ ReciCoin — Recycling Management & Rewards Platform

ReciCoin is a web application designed to encourage recycling by connecting individuals, recycling collection points, and companies through a points-based rewards system.

The platform allows users to schedule recyclable material drop-offs, earn points based on the type and weight of delivered materials, and redeem those points for products offered by registered companies.

## 🎯 Key Features

### 👤 User Management
- User registration and authentication.
- JWT-based authentication.
- Profile management.
- Points balance and transaction tracking.

### ♻️ Recycling Management
- Registration and management of collection points.
- Scheduling of recyclable material drop-offs.
- Appointment status management.
- Delivery confirmation and weight recording.
- Automatic reward point calculation based on material type and weight.

### 🏢 Company Management
- Company registration and authentication.
- Product registration and management.
- Product listing associated with registered companies.

### 🛒 Rewards Marketplace
- Product catalog.
- Product redemption using accumulated points.
- Redemption history and status tracking.
- Automatic deduction of points after redemption.

## ⚙️ Points System

The application calculates reward points according to the material type and delivered weight.

Current point rates implemented in the application:

| Material | Points per kg |
|---|---:|
| Plastic | 10 |
| Metal | 15 |
| Glass | 8 |
| Paper | 5 |
| Electronic Waste | 25 |

Points are recorded through a transaction system, allowing reward credits and redemption deductions to be tracked.

## 🛠️ Technologies & Tools

**Backend**
- Java 21
- Spring Boot 3.5.7
- Spring Web
- Spring Data JPA
- Hibernate

**Security**
- Spring Security
- JWT (JSON Web Tokens)
- BCrypt Password Encoding

**Database**
- PostgreSQL

**Frontend**
- Thymeleaf
- HTML
- CSS

**Development Tools**
- Gradle
- Maven Central
- Spring Boot Actuator
- Git

## 🏗️ Project Structure

The application follows a layered organization:

```text
src/main/java/org/ifpe/recicoin/
├── controllers/
├── entities/
│   ├── DTOs/
│   └── enums/
├── mapper/
├── repositories/
├── security/
├── service/
└── ReciCoinApplication.java

src/main/resources/
├── static/
│   └── css/
└── templates/
```

- **Controllers:** Handle HTTP requests and expose application endpoints.
- **Entities:** Represent the domain model and database relationships.
- **Repositories:** Handle database persistence through Spring Data JPA.
- **Services:** Encapsulate application logic and business rules.
- **Security:** Implements authentication and request protection.
- **Templates:** Provide the web application's user interface.

## 🚀 Getting Started

### Prerequisites

- Java 21 or later.
- PostgreSQL.
- Git.

### 1. Clone the repository

```bash
git clone https://github.com/jorgetorresjr/ReciCoin.git

cd ReciCoin
```

### 2. Configure the database

Create a PostgreSQL database named `recicoin`.

Update the database connection settings in `src/main/resources/application.properties` according to your local PostgreSQL configuration:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/recicoin
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD
```

Configure a strong JWT signing secret through the `JWT_SECRET` environment variable.

Do not commit database credentials or production secrets to the repository.

### 3. Run the application

On Linux or macOS:

```bash
./gradlew bootRun
```

On Windows:

```powershell
.\gradlew.bat bootRun
```

The application runs at:

```text
http://localhost:8080
```

## 🧪 Running Tests

Execute the automated tests using Gradle:

```bash
./gradlew test
```

## 📌 Project Scope

ReciCoin brings together recycling management, digital reward tracking, and a company-driven marketplace in a single application.

It explores backend development, RESTful APIs, authentication, relational database modeling, and the implementation of business rules in a Spring Boot application.

---

**Developed by Jorge Luís Torres**

[GitHub](https://github.com/jorgetorresjr) · [LinkedIn](https://www.linkedin.com/in/jorge-lu%C3%ADs-t/)
