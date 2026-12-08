# YemenSchools V2

A school management platform built with **ASP.NET Core 8**, **Entity Framework Core**, **SQL Server**, and **Angular 18**.

## Overview

YemenSchools V2 expands the earlier YemenSchools codebase with a broader set of school operations, identity management, real-time communication, and reporting capabilities.

## Architecture

The solution is organized into separate backend projects and an Angular client:

| Project | Responsibility |
|---|---|
| `YemenSchoolsV1.API` | ASP.NET Core Web API, HTTP pipeline, controllers, SignalR hubs and identity endpoints |
| `YemenSchoolsV1.Application` | Application services and use cases |
| `YemenSchoolsV1.Domain` | Domain entities and business rules |
| `YemenSchoolsV1.Persistence` | Entity Framework Core, SQL Server, identity and data seeding |
| `YemenSchoolsV1.Clint` | Angular client application |

## Technology stack

- **Backend:** C#, ASP.NET Core 8 Web API
- **Data:** Entity Framework Core 8, Microsoft SQL Server
- **Authentication:** ASP.NET Core Identity and cookie authentication
- **Real-time:** SignalR
- **API documentation:** Swagger / OpenAPI
- **Frontend:** Angular 18, TypeScript, Angular Material, Bootstrap
- **Other frontend libraries:** Chart.js, Swiper, AOS, html2pdf.js

## Main functional areas

The API currently contains controllers covering:

- Schools, regions and cities
- Students, parents and teachers
- Academic years, stages, grades, sections and subjects
- Attendance, marks and terms
- School news and reviews
- Daily logs, dashboards and reports
- Messaging

The API also maps SignalR hubs for presence and messaging.

## Getting started

### Prerequisites

- .NET 8 SDK
- Node.js and npm
- SQL Server
- Git

### 1. Configure the database

Configure the `dbcontext` connection string in the API configuration. Keep real credentials outside source control.

```json
{
  "ConnectionStrings": {
    "dbcontext": "YOUR_SQL_SERVER_CONNECTION_STRING"
  }
}
```

The API startup code applies Entity Framework Core migrations and runs the configured data-seeding routines. Ensure the database is reachable and the account has the required permissions before starting the API.

### 2. Run the backend

From the repository root:

```bash
dotnet restore YemenSchoolsV1.sln
dotnet build YemenSchoolsV1.sln
dotnet run --project YemenSchoolsV1.API/YemenSchoolsV1.API.csproj
```

Swagger is enabled in the Development environment.

### 3. Run the Angular client

```bash
cd YemenSchoolsV1.Clint
npm install
npm start
```

The Angular development server uses the Angular CLI default configuration unless changed locally.

## Localization

The API is configured for:

- English: `en-US`
- Arabic (Yemen): `ar-YE`

## Repository notes

- The client directory is currently named `YemenSchoolsV1.Clint` in the repository.
- Review local application settings before running the project.
- Do not commit database passwords, signing keys, or other secrets.

## Project status

This repository contains the V2 iteration of YemenSchools. Configuration and deployment details may vary by environment.
