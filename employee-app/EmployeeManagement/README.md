# Employee Management API

This is the ASP.NET Core backend API for the Employee Management App.
It stores employee data and provides endpoints for the Angular frontend.

## Features

- Get all employees
- Get one employee by ID
- Add a new employee
- Update employee information
- Delete an employee
- Swagger UI in development

## Technologies Used

- ASP.NET Core
- C#
- .NET 9
- Entity Framework Core in-memory database

## API Endpoints

```text
GET    https://localhost:7147/api/employee
GET    https://localhost:7147/api/employee/{id}
POST   https://localhost:7147/api/employee
PUT    https://localhost:7147/api/employee/{id}
DELETE https://localhost:7147/api/employee/{id}
```

## Run The API

From this folder, run:

```bash
dotnet run
```

The API uses the HTTPS profile at:

```text
https://localhost:7147
```

In development, Swagger is available at:

```text
https://localhost:7147
```

## Notes

- The API uses an in-memory database.
- Employee data is reset when the API restarts.
- Start this API before running the Angular frontend.
