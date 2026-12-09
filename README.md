# YemenSchoolsV2

A school management platform built with **ASP.NET Core 8**, **Angular 18**, **Entity Framework Core**, and **SQL Server**.

YemenSchoolsV2 brings school records, academic workflows, parent-facing student information, and school communication into a single web application. The repository includes a layered .NET solution and an Angular client.

## Architecture

| Project | Responsibility |
| --- | --- |
| `YemenSchoolsV1.API` | ASP.NET Core Web API, controllers, authentication setup, Swagger, localization, and SignalR hubs |
| `YemenSchoolsV1.Application` | MediatR requests/handlers, validation, DTOs, and application services |
| `YemenSchoolsV1.Domain` | Domain entities and enums |
| `YemenSchoolsV1.Persistence` | EF Core SQL Server context, entity configurations, repositories, migrations, identity, and data seeding |
| `YemenSchoolsV1.Clint` | Angular 18 client (directory name is retained as it appears in the repository) |

The application layer uses MediatR with FluentValidation and AutoMapper. The API uses ASP.NET Core Identity, cookie settings, Swagger/OpenAPI, and request localization for `en-US` and `ar-YE`. Authenticated SignalR hubs provide messaging and presence. At startup, the API applies EF Core migrations and invokes configured seed routines.

## Implemented areas

- School, region, and city records
- Students, parents, and teachers
- Academic years, terms, stages, grades, sections, and subjects
- Attendance and marks
- School news, reviews, and daily logs
- Dashboards and student/school report endpoints
- Account registration, sign-in, sign-out, user information, and password changes
- SignalR messaging and online presence

The Angular client includes public school browsing, administration screens, account flows, parent dashboards, attendance/marks/homework views, and messaging-related screens.

## Technology

- **Backend:** C#, ASP.NET Core 8, MediatR, FluentValidation, AutoMapper
- **Data:** Entity Framework Core 8, SQL Server
- **Identity and realtime:** ASP.NET Core Identity, cookie authentication, SignalR
- **Frontend:** Angular 18, TypeScript, Angular Material, Bootstrap
- **Other client libraries:** Chart.js, Swiper, AOS, html2pdf.js
- **API docs:** Swagger / OpenAPI

## Run locally

### Prerequisites

- .NET 8 SDK
- Node.js and npm
- SQL Server
- A local HTTPS development certificate for the Angular dev server

### Configure secrets locally

Provide the `ConnectionStrings:dbcontext` and `TokenKey` settings through your local environment or a user-secrets store. Do not commit their values. The token signing key must be at least 64 characters, as required by `TokenService`. Use a new key; a previous value was present in repository history and should be considered compromised.

For example, use ASP.NET Core user secrets from the API project, or define the equivalent environment variables for your shell and deployment environment.

### Start the API

From the repository root:

```bash
dotnet restore YemenSchoolsV1.sln
dotnet build YemenSchoolsV1.sln
dotnet run --project YemenSchoolsV1.API/YemenSchoolsV1.API.csproj
```

The API applies database migrations and runs its configured seed routines at startup. Ensure the SQL Server database and required local settings are available before launch. Swagger UI is enabled in Development.

### Start the Angular client

In a second terminal:

```bash
cd YemenSchoolsV1.Clint
npm install
npm start
```

The Angular development server uses HTTPS and the certificate paths configured in `angular.json`.

## Repository notes

- No public live demo is listed for this repository.
- The current repository contains build and migration output text files; they are not runtime services.
- The source configuration leaves connection and signing-key values blank. Configure them locally before using authentication or connecting to SQL Server.
