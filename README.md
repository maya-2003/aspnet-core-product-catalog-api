# ASP.NET Core Product Catalog API

## Overview
A RESTful Product Catalog API built using ASP.NET Core Web API.  
The project is designed as a Talabat-style backend service for managing and retrieving product data, using a layered architecture to separate business logic, data access, and API presentation.

The application demonstrates clean backend development practices including services, repositories, data models, DTOs, and Entity Framework-based persistence.

---

## Features
- Retrieve product catalog data through RESTful API endpoints
- Manage product-related data using structured models and services
- Apply layered architecture for better maintainability
- Use repository and service patterns to separate responsibilities
- Handle database operations using Entity Framework Core
- Organize shared resources, infrastructure, and core business logic clearly

---

## Architecture
The project follows a layered architecture:

- **API Layer**
  - Handles HTTP requests and responses
  - Contains controllers and API routing

- **Core Layer**
  - Contains domain entities, interfaces, and core business logic

- **Infrastructure Layer**
  - Handles database access, repositories, and persistence logic

- **Shared Layer**
  - Contains shared DTOs, helpers, and reusable components

This structure helps keep the application scalable, maintainable, and easier to extend.

---

## Tech Stack
- ASP.NET Core Web API
- C#
- Entity Framework Core
- SQL Server
- LINQ
- Repository Pattern
- Service Layer

---

## Project Structure
```text
TalabatDemo
│
├── Core              # Domain entities, interfaces, and business rules
├── Infrastructure    # Data access, repositories, and database context
├── Shared            # DTOs and shared resources
└── TalabatDemo       # API layer, controllers, and application entry point
