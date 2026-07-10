# Book List App

This is the Angular frontend for the book list school project.
The app gets book data from an ASP.NET Core Web API and shows the books in a list.

## Features

- Shows a list of books
- Gets data from the backend API
- Uses Angular standalone components

## Technologies Used

- Angular 18
- TypeScript
- ASP.NET Core backend API

## Backend API

The frontend reads books from:

```text
https://localhost:7065/api/books
```

The backend project is located in:

```text
../BookApi
```

To run the backend:

```bash
cd ../BookApi
dotnet run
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

- The backend currently returns sample book data.
- The backend must be running before the frontend can load the book list.
