## About the User Interface

The UI is implemented in C# using ASP.NET MVC. The source code is published in a separate GitHub repository, [here](https://github.com/davewalker5/FlightRecorder.Mvc).

## Preparation

First, create a SQLite database and add a user, using the instruction in the section on [using a SQLite database](https://github.com/davewalker5/FlightRecorderDb/wiki/Using-A-SQLite-Database).

## Running the UI Manually

### Overview

The UI doesn't implement any business logic and, instead, uses the REST API as an intermediary to access the database and other business logic facilities. The API and UI therefore need to be run as a co-ordinated pair.

The easiest way to do this is to use the Docker images and this is described below. This section covers running them manually.

### Running the API

First, run the API using the instructions in the section on the [REST API](https://github.com/davewalker5/FlightRecorderDb/wiki/REST-API). By default, this results in the API listening on port 5001 (HTTPS).

### Configuring And Running the UI

Edit the "appsettings.json" file in the "FlightRecorder.Mvc" folder and make sure the "ApiUrl" key contains the correct URL for the API:

```json
"ApiUrl": "https://localhost:5001",
```

Then, run the following commands, selecting an appropriate free port for the UI to listen on:

```bash
dotnet run --urls=https://localhost:9000/
```

The output should look similar to the following:

```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:9000
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: C:\FlightRecorder.Mvc\FlightRecorder.Mvc
```

When browsing to the port the UI is listening on the login page should be displayed. Logging in as the user created, above, should show the site home page, which is the sightings addition page.

## Running the UI and API Using Docker Compose

A more convenient way to run the UI and API as a co-ordinated pair is to use the Docker images and Docker Compose.

The following is an example Docker Compose file for v1.7.0.0 of the API:

```yml
version: "3.7"

services:
  flight-ui:
    container_name: flightrecordermvc
    image: davewalker5/flightrecordermvc:latest
    restart: always
    ports:
      - "8083:80"
    networks:
      - flightrecorder-network
    depends_on:
      - flight-api

  flight-api:
    container_name: flightrecorderservice
    image: davewalker5/flightrecorderapisqlite:latest
    restart: always
    volumes:
      - C:\FlightRecorder\Data:/var/opt/flightrecorder.api-1.7.0.0/
      - C:\FlightRecorder\Data\rapidapi.key:/opt/flightrecorder.api-1.7.0.0/rapidapi.key
    networks:
      - flightrecorder-network

networks:
  flightrecorder-network:
    driver: bridge
```

The folder "C:\FlightRecorder\Data" should be replaced with the local folder that contains the Flight Recorder database, that must be called "flightrecorder.db".

The path "C:\FlightRecorder\Data\rapidapi.key" should be replaced with the path to a text file containing the RapidAPI key, as per the instructions in the section on [external API integration](https://github.com/davewalker5/FlightRecorderDb/wiki/External-API-Integration).

The local port, 8083, is the host port on which the UI will listen and should be replaced with a convenient free port number.
