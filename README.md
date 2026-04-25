# ASP.NET Core Product Catalog API

A layered ASP.NET Core Web API for an e-commerce product catalog inspired by Talabat-style applications.  
The project focuses on building a structured backend with separated layers for API presentation, business logic, shared DTOs, and data persistence.

## Overview

This API provides the foundation for an e-commerce backend that handles product-related operations and prepares the structure for wider features such as baskets, orders, and user identity.

The project is organized using a layered architecture to keep responsibilities separated and make the codebase easier to maintain, test, and extend.

## Features

- Product API endpoints for basic product operations
- Layered project structure with Core, Infrastructure, Shared, and API layers
- DTO organization for products, baskets, orders, and identity
- Repository and service-based architecture
- Entity Framework Core integration
- Database seeding on application startup
- Swagger documentation for testing API endpoints
- CORS configuration for frontend integration
- Custom exception middleware for centralized error handling
- Static file support for serving product images

## Tech Stack

- ASP.NET Core Web API
- C#
- Entity Framework Core
- SQL Server
- Swagger / Swashbuckle
- LINQ
- Repository Pattern
- Service Layer

## Project Structure

```text
aspnet-core-product-catalog-api
│
├── Core
│   └── Domain contracts, entities, and core business definitions
│
├── Infrastructure
│   └── Database context, repositories, persistence, and data access logic
│
├── Shared
│   └── DTOs for products, baskets, orders, and identity
│
└── TalabatDemo
    └── API layer, controllers, middleware, configuration, and application startup
