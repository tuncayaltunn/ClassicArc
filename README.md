# ClassicArc - Northwind E-Commerce Application

A full-stack e-commerce application built on the classic Northwind database, demonstrating enterprise-level layered architecture patterns with **ASP.NET Core 7 Web API** and **Angular 14**.

This project was developed as part of a software development bootcamp, focusing on clean architecture principles and industry-standard design patterns.

## Tech Stack

### Backend
- **Runtime:** .NET 7
- **API:** ASP.NET Core Web API
- **ORM:** Entity Framework Core 7
- **Database:** PostgreSQL
- **IoC Container:** Autofac (with Castle DynamicProxy for AOP)
- **Validation:** FluentValidation
- **Authentication:** JWT Bearer Tokens

### Frontend
- **Framework:** Angular 14
- **UI:** Bootstrap 5
- **Notifications:** ngx-toastr
- **HTTP:** Angular HttpClient with Interceptors

## Architecture

The project follows an **N-Tier (Layered) Architecture** with clear separation of concerns:

```
ClassicArc/
├── Entities/        # Domain models & DTOs
├── DataAccess/      # Repository layer (EF Core implementations)
├── Business/        # Service layer (business rules, validation, aspects)
├── Core/            # Cross-cutting concerns (security, caching, AOP, utilities)
├── WebAPI/          # REST API controllers & configuration
├── ConsoleUI/       # Console test application
└── Frontend/        # Angular SPA client
```

### Design Patterns & Principles

- **Repository Pattern** - Generic base repository with entity-specific implementations
- **Aspect-Oriented Programming (AOP)** - Method interception via Autofac DynamicProxy for:
  - `ValidationAspect` - Automatic FluentValidation integration
  - `CacheAspect` / `CacheRemoveAspect` - In-memory response caching
  - `PerformanceAspect` - Execution time monitoring
  - `TransactionScopeAspect` - Declarative transaction management
  - `SecuredOperation` - Attribute-based authorization
- **Result Pattern** - Standardized `IResult` / `IDataResult<T>` response wrapping
- **DTO Pattern** - Data transfer objects for API communication
- **Dependency Injection** - Interface-based registration with Autofac

### Authentication & Authorization

- JWT-based authentication with PBKDF2 password hashing
- Role-based access control via operation claims
- Angular route guards and HTTP interceptors for token management

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products/getall` | List all products |
| GET | `/api/products/getbyid?id={id}` | Get product by ID |
| GET | `/api/products/getbycategory?categoryId={id}` | Filter products by category |
| GET | `/api/products/getproductdetails` | Get products with category details |
| POST | `/api/products/add` | Add a new product (requires auth) |
| GET | `/api/categories/getall` | List all categories |
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/register` | User registration |

## Getting Started

### Prerequisites

- [.NET 7 SDK](https://dotnet.microsoft.com/download/dotnet/7.0)
- [Node.js](https://nodejs.org/) (v14+)
- [PostgreSQL](https://www.postgresql.org/)
- [Angular CLI](https://angular.io/cli) (`npm install -g @angular/cli@14`)

### Backend Setup

1. Create a PostgreSQL database named `Northwind`
2. Update the connection string in `DataAccess/Concrete/EntityFramework/NorthwindContext.cs`
3. Update JWT settings in `WebAPI/appsettings.json`
4. Run the API:

```bash
cd WebAPI
dotnet run
```

The API will be available at `https://localhost:5173`

### Frontend Setup

```bash
cd Frontend/northwind
npm install
ng serve
```

The application will be available at `http://localhost:4200`

## Key Features

- Product listing with category-based filtering
- Real-time search with custom Angular pipes
- Shopping cart with VAT calculation
- User authentication (login/register)
- Role-based product management
- Response caching for improved performance
- Business rule validation (category product limits, duplicate name checks)

## Project Structure Highlights

**Business Rules Engine** - Composable business rules via `BusinessRules.Run()`:
- Maximum 10 products per category
- Duplicate product name prevention
- Category count limit enforcement

**Cross-Cutting Concerns** - Centralized via AOP aspects, keeping business logic clean and focused.

**Custom Exception Middleware** - Global error handling with standardized error responses.

## License

This project is for educational purposes.
