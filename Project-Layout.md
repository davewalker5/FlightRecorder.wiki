## Components of the Flight Recorder Database

The core database is distributed as a set of repos and associated NuGet packages, as follows:

| Repo | NuGet Package | Purpose |
| --- | --- | --- |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | [FlightRecorder.Entities](https://www.nuget.org/packages/FlightRecorder.Entities/) | Entity and interface declarations |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | [FlightRecorder.BusinessLogic](https://www.nuget.org/packages/FlightRecorder.BusinessLogic/) | Business logic |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | [FlightRecorder.Data](https://www.nuget.org/packages/FlightRecorder.Data/) | Database contexts |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | [FlightRecorder.DataExchange](https://www.nuget.org/packages/FlightRecorder.DataExchange/) | Data exchange (CSV import and export) logic |

It has the following ancillary repos: 

| Repo | Purpose |
| --- | --- |
| [FlightRecorder.Api](https://github.com/davewalker5/FlightRecorder.Api/) | ASP.NET Core Web API service for accessing a flight recorder database |
| [FlightRecorder.Mvc](https://github.com/davewalker5/FlightRecorder.Mvc/) | ASP.NET Core MVC user interface for accessing a flight recorder database via the REST service |

## FlightRecorderDb Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| FlightRecorder.Entities | Class library | .NET Standard 2.1 | Entities |
| FlightRecorder.BusinessLogic | Class library | .NET Standard 2.1 | Business logic |
| FlightRecorder.Data | Class library | .NET Standard 2.1 | Database contexts |
| FlightRecorder.DataExchange | Class library | .NET Standard 2.1 | CSV import/export logic |
| FlightRecorder.Migrations | Class library | .NET Standard 2.1 | Example application for creating the database using EF migrations |
| FlightRecorder.Tests | MS Test | .NET Core 3.1 | Unit Tests |
| FlightRecorder.Users | Console | .NET Core 3.1 | User management tool |

## FlightRecorder.Api Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| FlightRecorder.Api | ASP.NET Core Web API | .NET Core 3.1 | Service implementation |

## FlightRecorder.Mvc Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| FlightRecorder.Mvc | ASP.NET Core MVC | .NET Core 3.1 | UI implementation |
