
# 🍔 Droppy — Food Delivery Management System

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-23-ED8B00?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

## Overview

Droppy is a desktop food delivery management system inspired by modern delivery platforms such as Bolt Food and Wolt.

The application simulates the food ordering and delivery process, connecting customers, delivery drivers and administrators within a single system.

Developed as a university project at Pavol Jozef Šafárik University (UPJŠ), with a focus on object-oriented programming, relational databases, ORM, software design patterns and automated testing.

## Features

### Customer

- User registration and authentication
- Browse companies and available products
- Filter companies by category
- Add products to a shopping cart
- Place orders
- Manage delivery addresses
- Select payment methods
- Track order status

### Delivery Driver

- Browse available delivery orders
- Accept delivery requests
- Manage delivery status
- Update driver availability
- Complete assigned deliveries

### Administrator

- Manage companies
- Manage products
- Manage delivery drivers

### System Features

- Role-based application functionality
- Password hashing using BCrypt
- Persistent data storage
- Order lifecycle management
- PostgreSQL database running in Docker
- Automated data access layer testing

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Core programming language |
| JavaFX | Desktop graphical user interface |
| FXML | User interface definition |
| Hibernate ORM | Object-relational mapping |
| PostgreSQL | Relational database |
| Docker Compose | Database environment |
| Maven | Build and dependency management |
| BCrypt | Password hashing |
| JUnit 5 | Automated testing |
| Lombok | Boilerplate code reduction |
| SLF4J | Application logging |


### Design Patterns

- Data Access Object (DAO)
- Factory Pattern
- Model-View-Controller (MVC)


## Getting Started

### Prerequisites

Make sure the following tools are installed:

- JDK 21
- Apache Maven
- Docker
- Docker Compose

### 1. Clone the repository

```bash
git clone https://github.com/Dexawiz/Droppy.git
cd Droppy
```

### 2. Start the database

```bash
docker compose up -d
```

### 3. Run the application

```bash
mvn clean javafx:run
```

The JavaFX application should launch after Maven resolves the required dependencies.

### 4. Stop the database

```bash
docker compose down
```

## Testing

The project includes JUnit 5 tests for the data access layer.

Test coverage includes operations related to:

- Addresses
- Orders
- Order items

Tests use a separate database configuration to isolate test data from application data.

To run the tests, make sure the test database is available and execute:

```bash
mvn test
```

## Educational Purpose

This project was developed as part of the PAZ1c programming course at Pavol Jozef Šafárik University in Košice, Slovakia.

The main objectives were to gain practical experience in:

- Object-oriented programming
- Desktop application development
- Relational database design
- Object-relational mapping
- Software design patterns
- Automated testing
- Dependency management
- Containerized development environments

Droppy is an educational simulation and is not intended for real-world commercial food delivery or payment processing.

## Author

## Authors

- **Nazar Popovych** — [@Dexawiz](https://github.com/Dexawiz)
- **Veronika Baškovská** — [@c0nfusedf0x](https://github.com/c0nfusedf0x)

GitHub: [@Dexawiz](https://github.com/Dexawiz)
