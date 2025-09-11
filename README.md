# Ecom - E-Commerce Web Application (Java + Maven)

Backend + basic frontend application for an E-Commerce platform.

## Features

- User authentication (login/signup)
- CRUD for products (/api/products): create, list, update, delete
- Shopping cart management
- Order placement and tracking
- Admin module for product and user management
- Business logic:
    - Cart total = sum of selected product prices
    - Order status = Pending → Confirmed → Delivered

## Validation

- username: required, min 3 chars
- password: required, min 6 chars
- product name: required, min 2 chars
- price: positive number
- quantity: positive integer

## Tech Stack

- **Java 17+**
- **Maven**
- **Hibernate ORM** (with XML configuration)
- **Servlets / JSP** for frontend
- **MySQL**
- **JUnit 5** for tests (optional)
- **IntelliJ IDEA**


