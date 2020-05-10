## Implementation Overview

The flight recorder database is implemented in C# and uses Entity Framework Core.

The FlightRecorder.Entities, FlightRecorder.BusinessLogic and FlightRecorder.Data namespaces includes the entities, interface definitions and business logic for reading and writing drone flight data. The business logic includes a "factory" class that is the sole entry point for applications wishing to use the business logic, exposing and co-ordinating the other business logic classes that are only visible internally.

## Business Logic

Internally, the logic for accessing the flight recorder data is implemented in a number of classes in the FlightRecorder.BusinessLogic.Logic namespace.

These classes are marked as internal and for consuming applications the business logic is accessed using an instance of the FlightRecorderFactory class in the FlightRecorder.BsuinessLogic.Factory namespace.

The factory class exposes the following properties:

| Property | Type | Comments |
| --- | --- | --- |
| Context | FlightRecorderDbContext | Database context passed to the factory  on instantiation |
| Airlines | IAirlineManager | Exposes methods for reading and creating airlines |
| Flights | IFlightManager | Exposes methods for reading and creating flights |
| Manufacturers | IManufacturerManager | Exposes methods for reading and creating manufacturers |
| Models | IModelManager | Exposes methods for reading and creating aircraft models |
| Aircraft | IAircraftManager | Exposes methods for reading and creating aircraft |
| Locations | ILocationManager | Exposes methods for reading and creating locations |
| Sightings | ISightingManager | Exposes methods for reading and creating records of aircraft sightings |
| Users | IUserManager | Exposes methods for authenticating and managing registered users of the application |

## Creating a Flight Recorder Business Logic Factory

* Reference the FlightRecorder.Entities library
* Reference the FlightRecorder.BusinessLogic library
* Reference the FlightRecorder.Data library
* Create a database context
* Create a Drone Flight Log Factory

The following are the using statements:

```csharp
using FlightRecorder.BusinessLogic.Factory;
using FlightRecorder.Data;
using FlightRecorder.Entities.Db;
```

The following code snippet creates the factory:

```csharp
FlightRecorderDbContext context = new FlightRecorderDbContextFactory().CreateInMemoryDbContext();
FlightRecorderFactory factory = new FlightRecorderFactory(context);
```

Depending on your application, the context may be injected rather than being created using the context factory.

## Reading Data

By way of example, the following reads and displays a list of the second page of manufacturers from the database using a page size of 10:

```csharp
IEnumerable<Manufacturer> entities = _factory.Manufacturers.List(null, 2, 10);
foreach (var manufacturer in manufacturers)
{
    Console.WriteLine(manufacturer.Name);
}
```

## Writing Data

Again, by  way of example, the following adds a new manufacturer to the database:

```csharp
Manufacturer manufacturer = factory.Manufacturers.Add("Airbus");
```

## Exceptions

The following custom exceptions may be thrown if an error condition is  encountered while using the business logic:

| Type | Meaning  |
| --- | --- |
| InvalidRecordFormatException | A malformed CSV record has been found while attempting to import data using the data importer |
| UserExistsException | An attempt has been made to create a user using a name that already exists |
| UserNotFoundException | An attempt has been made to retrieve the record for a user that does not exist |
