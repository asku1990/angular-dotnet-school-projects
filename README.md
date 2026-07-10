# APS.NET Angular School Projects

This folder contains two school projects built with Angular and ASP.NET Core.
Each project has a frontend Angular application and a backend Web API.

## Projects

### Book App

The book app shows a simple list of books in an Angular frontend.
The data comes from an ASP.NET Core API that returns sample book information.

Main folders:

- `book-app/book-list-app` - Angular frontend
- `book-app/BookApi` - ASP.NET Core backend API

### Employee App

The employee app is a small employee management system.
It can show employees, add new employees, edit employee information, and delete employees.

Main folders:

- `employee-app/employee-management-app` - Angular frontend
- `employee-app/EmployeeManagement` - ASP.NET Core backend API

## Technologies Used

- Angular 18
- TypeScript
- ASP.NET Core
- C#
- Entity Framework Core in-memory database in the employee app

## How To Run

Each app needs the backend API and the Angular frontend running at the same time.

### Run a backend API

Open a terminal in the backend folder and run:

```bash
dotnet run
```

Backend folders:

- `book-app/BookApi`
- `employee-app/EmployeeManagement`

### Run an Angular frontend

Open another terminal in the frontend folder and run:

```bash
pnpm install
pnpm start
```

Frontend folders:

- `book-app/book-list-app`
- `employee-app/employee-management-app`

The Angular app runs at:

```text
http://localhost:4200
```

## Notes

- The book API uses sample data inside the controller.
- The employee API uses an in-memory database, so saved employees are reset when the backend restarts.
- These projects were made for learning Angular frontend development with ASP.NET Core backend APIs.
