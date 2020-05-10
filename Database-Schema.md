## Database Diagram

![Flight Recorder Database Diagram](https://raw.githubusercontent.com/davewalker5/FlightRecorderDb/master/images/database-diagram.png)

Conceptually, the schema is broken down into the following sections:

| Section | Contents
| --- | --- |
| Aircraft Information | The aircraft and associated models and manufacturers held in the log |
| Flight Information | Flight start and end points and operating airlines |
| Locations | Named locations where sightings are made |
| Sightings | Records of specific aircraft on specific flights at specific locations |
| Security Implementation | Registered users for use in authentication via the [associated REST API](https://github.com/davewalker5/FlightRecorderDb/wiki/REST-API) |

## Aircraft Information

Each aircraft is associated with with a named model that, in turn, is associated with a named manufacturer. Multiple aircraft may be associated with a single model and multiple models may be associated with a single manufacturer:

|  Table | Description |
| --- | --- |
| Manufacturer | Named manufacturer details |
| Model | Named models, each associated with a manufacturer |
| Aircraft | Aircraft registration details, each associated with a model |

## Location Information

Sightings are made at named locations. Multiple sightings may be associated with a single location:

|  Table | Description |
| --- | --- |
| Location | Named location details |


## Flight Details

Each flight has a number and route and is operated by a named airline:

|  Table | Description |
| --- | --- |
| Flight | Flight numbers, points of embarkation and destination airports |
| Airline | Named airlines |

## Sighting Details

Each sighting is associated with a location, an aircraft and a flight and has additional details such as the aircraft altitude at the time of the sighting and the date:

|  Table | Description |
| --- | --- |
| Sighting | The sighting records |

## Security Implementation

The registered users for the application are held in the User table. The contents of the table are used to authenticate users via the [associated REST API](https://github.com/davewalker5/FlightRecorderDb/wiki/REST-API).