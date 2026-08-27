# Clean Architecture — Customer API (.NET 10)

Este proyecto recrea la solución original con dos variantes de Clean Architecture,
ambas sobre el mismo dominio de ejemplo: **Customer**.

## Estructura

```
clean architecture/
├── CleanArchitecture.Full/      # CQRS con MediatR + FluentValidation
└── CleanArchitecture.Simple/    # Service layer + DataAnnotations
```

Cada solución tiene 4 capas:

- **Domain**: entidad `Customer` e interfaz `ICustomerRepository` (sin dependencias externas).
- **Application**:
  - *Full*: Commands/Queries (CQRS) manejados por MediatR, validados con FluentValidation
    a través de un `ValidationBehavior` (pipeline behavior).
  - *Simple*: un `ICustomerService`/`CustomerService` que encapsula la lógica de negocio,
    validado con DataAnnotations.
- **Infrastructure**: `AppDbContext` (EF Core InMemory), `CustomerRepository` y un `DbSeeder`
  con 3 clientes de ejemplo.
- **Api**: expone los mismos endpoints de dos formas — Controllers (`api/customers`) y
  Minimal API (`api/minimal/customers`) — más documentación OpenAPI vía Scalar.

## Cómo correrlo

Requiere el SDK de **.NET 10**.

```bash
cd "clean architecture/CleanArchitecture.Full"
dotnet run --project src/CleanArchitecture.Full.Api

# o la variante simple
cd "clean architecture/CleanArchitecture.Simple"
dotnet run --project src/CleanArchitecture.Simple.Api
```

En desarrollo, la Api monta Scalar en `/scalar` (Swagger-like UI) y siembra
3 clientes de ejemplo en la base InMemory al arrancar.

## Endpoints (idénticos en ambas variantes)

| Método | Ruta (Controllers)        | Ruta (Minimal API)                |
|--------|----------------------------|------------------------------------|
| GET    | /api/customers              | /api/minimal/customers            |
| GET    | /api/customers/{id}          | /api/minimal/customers/{id}        |
| POST   | /api/customers              | /api/minimal/customers            |
| PUT    | /api/customers/{id}          | /api/minimal/customers/{id}        |
| DELETE | /api/customers/{id}          | /api/minimal/customers/{id}        |
