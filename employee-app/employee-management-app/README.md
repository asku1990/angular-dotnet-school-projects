# Employee Management App

This is the Angular frontend for the employee management school project.
The app connects to an ASP.NET Core Web API and is used to manage employee information.

## Features

- View all employees
- Add a new employee
- Edit employee information
- Delete an employee
- Show basic error messages if an API request fails

## Technologies Used

- Angular 18
- TypeScript
- Bootstrap
- ASP.NET Core backend API
- Entity Framework Core in-memory database

## Backend API

The frontend connects to:

```text
https://localhost:7147/api/employee
```

The backend project is located in:

```text
../EmployeeManagement
```

To run the backend:

```bash
cd ../EmployeeManagement
dotnet run
```

In development, the backend also has Swagger available at:

```text
https://localhost:7147
```

## Run The Frontend

Install dependencies:

```bash
pnpm install
```

Start the Angular development server:

```bash
pnpm start
```

Open the app in the browser:

```text
http://localhost:4200
```

## Notes

- The employee backend uses an in-memory database.
- Employee data is reset when the backend is restarted.
- The backend must be running before the frontend can load or save employee data.
