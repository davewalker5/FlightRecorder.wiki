## Namespace

The package, library and namespace for a SQLite database is:

```csharp
FlightRecorder.Data
```

## Prerequisites

### Creating the SQLite Database

Prior to recording data in a SQLite database, you must ensure:

* The database file has been created
* The Entity Framework Core migrations have been run to set up the database tables required by the capture

The easiest way to do this is to use a console application to run the migrations:

- Create a console application that references the FlightRecorder.Data library
- Add an appsettings.json file with the following content:

```json
{
  "ConnectionStrings": {
    "FlightRecorderDB": "Data Source=<path>/flightrecorder.db"
  }
}
```

- Where _path_ is the path to the folder where you wish the database to be written
- Set the build action on the "appsettings.json" file to Content
- Set the "copy to output" property on the "appsettings.json" file to "Always"
- Add the following using statements to the Program.cs file of the application:

```csharp
using System;
using FlightRecorder.Data;
using Microsoft.EntityFrameworkCore;
```

- Add the following to the Main() method:

```csharp
FlightRecorderDbContext context = new FlightRecorderDbContextFactory().CreateDbContext(null);
context.Database.Migrate();
```

- Compile and run the application to create the SQLite database at the specified _path_

### Configuring Your Application Settings File

Any application that wishes to use the database should have an appsettings.json file configured as described above with the "FlightRecorderDB" connection string pointing to a copy of the database created above.

## Writing to the Database

Please see the information in the [Using the Database Business Logic](https://github.com/davewalker5/FlightRecorderDb/wiki/Using-the-Business-Logic) page.

## Querying the Data

Please see the information in the [Using the Database Business Logic](https://github.com/davewalker5/FlightRecorderDb/wiki/Using-the-Business-Logic) page.