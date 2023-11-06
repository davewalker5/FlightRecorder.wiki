## Namespace

The package, library and namespace for a SQLite database is:

```csharp
FlightRecorder.Data
```

## Prerequisites

### Creating the SQLite Database

Prior to recording data in a SQLite database, you must ensure:

- The database file has been created
- The Entity Framework Core migrations have been run to set up the database tables required by the capture

The [FlightRecorderDb](https://github.com/davewalker5/FlightRecorderDb) repository includes a database management tool that includes an option that completes the above actions for you.

To use the tool, first edit the "appsettings.json" file in the "FlightRecorder.Manager" folder and set the location where you want the database to be created:

```json
{
  "ConnectionStrings": {
    "FlightRecorderDB": "Data Source=<path>/flightrecorder.db"
  }
}
```

Open a terminal window, change to your working copy of the FlightRecorder.Manager project and enter the following commands to build the project and show its "usage" message:

```
dotnet build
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

Create the database in the location specified in the appsettings.json file by running the following command:

```
dotnet run -- update
```

The output should be similar to the following:

```
Flight Recorder Database Management 1.5.0.0
Applied the latest database migrations
```

### Configuring Your Application Settings File

Any application that wishes to use the database should have an appsettings.json file configured as described above with the "FlightRecorderDB" connection string pointing to a copy of the database created above.

## Writing to the Database

Please see the information in the [Using the Database Business Logic](https://github.com/davewalker5/FlightRecorderDb/wiki/Using-the-Business-Logic) page.

## Querying the Data

Please see the information in the [Using the Database Business Logic](https://github.com/davewalker5/FlightRecorderDb/wiki/Using-the-Business-Logic) page.
