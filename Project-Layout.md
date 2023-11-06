## Components of the Flight Recorder Database

The core database is distributed as a set of repos and associated NuGet packages, as follows:

| Repo                                                                 | NuGet Package                                                                                | Purpose                                     |
| -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | [FlightRecorder.BusinessLogic](https://www.nuget.org/packages/FlightRecorder.BusinessLogic/) | Business logic                              |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | [FlightRecorder.Data](https://www.nuget.org/packages/FlightRecorder.Data/)                   | Database contexts                           |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | [FlightRecorder.DataExchange](https://www.nuget.org/packages/FlightRecorder.DataExchange/)   | Data exchange (CSV import and export) logic |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | [FlightRecorder.Entities](https://www.nuget.org/packages/FlightRecorder.Entities/)           | Entity and interface declarations           |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | FlightRecorder.Manager                                                                       | Command line data management tool           |
| [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb/) | FlightRecorder.Tests                                                                         | Command line data management tool           |

It has the following ancillary repos:

| Repo                                                                     | Purpose                                                                                       |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| [FlightRecorder.Api](https://github.com/davewalker5/FlightRecorder.Api/) | ASP.NET Core Web API service for accessing a flight recorder database                         |
| [FlightRecorder.Mvc](https://github.com/davewalker5/FlightRecorder.Mvc/) | ASP.NET Core MVC user interface for accessing a flight recorder database via the REST service |
