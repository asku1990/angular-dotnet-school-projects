# Book API

This is the ASP.NET Core backend API for the Book List App.
It returns sample book data that the Angular frontend displays in a list.

## Features

- Provides a books API endpoint
- Returns sample book data
- Allows requests from the Angular frontend at `http://localhost:4200`

## Technologies Used

- ASP.NET Core
- C#
- .NET 8

## API Endpoint

```text
GET https://localhost:7065/api/books
```

## Run The API

From this folder, run:

```bash
dotnet run
```

The API uses the HTTPS profile at:

```text
https://localhost:7065
```

## Notes

- The book data is stored as sample data in the controller.
- There is no database in this project.
- Start this API before running the Angular frontend.
