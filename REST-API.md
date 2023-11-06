## About the REST API

The REST API is implemented in C# using ASP.NET Web API. The source code is published in a separate GitHub repository, [here](https://github.com/davewalker5/FlightRecorder.Api).

## Getting Started With the API

Complete the following steps, in order, to run the Flight Recorder REST API:

1. [Create a SQLite database](https://github.com/davewalker5/FlightRecorderDb/wiki/Using-a-SQLite-Database)
2. Add a user to the database
3. Configure, build and run the service
4. View the API documentation
5. Authenticate with the service

Step 1 is described in separate pages on this Wiki. Steps 2-5 are described below.

## Add a User to the Database

To use the REST service, it's necessary to authenticate with it so there is a requirement for there to be at least one registered user in database.

The [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb) repository includes a database management tool that allows you to add users, change their passwords and remove users from the command line.

To use the tool, first edit the "appsettings.json" file in the "FlightRecorder.Manager" folder and set the location of the database to that used in step 1, above:

```json
{
  "ConnectionStrings": {
    "FlightRecorderDB": "Data Source=<path>/flightrecorder.db"
  }
}
```

Open a terminal window, change to your working copy of the FlightRecorder.Manager project and enter the following commands to build the project and show its "usage" message:

```bash
dotnet run
```

The output from the "run" command should look similar to the following:

```
Flight Recorder Database Management 1.5.0.0

Usage:

[1] FlightRecorder.Manager add username password
[2] FlightRecorder.Manager setpassword username password
[3] FlightRecorder.Manager delete username
[4] FlightRecorder.Manager import airports|sightings csv_file_path
[5] FlightRecorder.Manager export sightings|airports|airlines|locations|manufacturers|flights csv_file_path
[6] FlightRecorder.Manager update
[7] FlightRecorder.Manager lookup flight|airport|aircraft
```

Add a user to the database by running the following command, replacing the <username> and <password> as appropriate:

```bash
dotnet run -- add <username> <password>
```

The output should be similar to the following:

```
Flight Recorder Database Management 1.5.0.0
Added user <username>
```

## Configure, Build and Run the Service

Edit the "appsettings.json" file in the "FlightRecorder.Api" folder and set the location of the database in the "ConnectionStrings" section to that used in step 1, above:

```json
"ConnectionStrings": {
  "FlightRecorderDB": "Data Source=<path>/flightrecorder.db"
}
```

Make sure the API key for the external APIs has been configured, as per the details in the section on [External API Configuration](https://github.com/davewalker5/FlightRecorderDb/wiki/External-API-Configuration).

Open a terminal window, change to your working copy of the FlightRecorder.Api project, in the same folder as the \*.csproj file, and enter the following commands to build and run the service:

```bash
dotnet run
```

The output from the "run" command should be similar to the following:

```
info: FlightRecorder.Api.Services.BackgroundQueueProcessor[0]
      BackgroundQueueProcessor<SightingsExportWorkItem> starting
info: FlightRecorder.Api.Services.BackgroundQueueProcessor[0]
      BackgroundQueueProcessor<AirportsExportWorkItem> starting
info: FlightRecorder.Api.Services.BackgroundQueueProcessor[0]
      BackgroundQueueProcessor<ReportExportWorkItem> starting
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:5001
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5000
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: C:\FlightRecorder.Api\FlightRecorder.Api
```

## View the API Documentation

The API integrates [Swagger](https://swagger.io) using [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle.AspNetCore). With the service running, browse to the following URL on your local machine:

https://localhost:5001

The API documentation should be displayed.

## Authenticate with the Service

Any REST development tool, such as [Insomnia](https://insomnia.rest/) or [Postman](https://www.postman.com), can be used to send requests to the service and view the responses during development.

Set up a request with the following properties:

| Property | Value                                     |
| -------- | ----------------------------------------- |
| Verb     | POST                                      |
| URL      | https://localhost:5001/users/authenticate |

Set the Content-Type header to "application/json" and the body for the request to the following, substituting the username and password created above:

```json
{
  "username": "<username>",
  "password": "<password>"
}
```

Send the request. The response should be "200 OK" with the response body containing the JWT authentication token.

With Postman, the token can be sent with subsequent requests using the "Authorisation" tab, setting the type to "Bearer Token" and the "Token" to the JWT token returned by the service.

## Docker

The Flight Recorder API is also available as a Docker container image. Please see the following Docker Hub repository for more information:

- [flightrecorderapisqlite](https://hub.docker.com/r/davewalker5/flightrecorderapisqlite)
