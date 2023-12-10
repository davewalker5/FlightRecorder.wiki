## External API Configuration

- The command line tool and web service include integration with the AeroDataBox public API for flight, airport and aircraft details lookup:

[AeroDataBox](https://aerodatabox.com/)

- To use the integration, a RapidAPI subscription is needed, as this includes an API key needed to acces the APIs
- A subscription to the AeroDataBox API hosted on RapidAPI is also needed
- The integration is configured via the following keys in the configuration file:

| Section             | Sub-Section    | Purpose                                                                                     |
| ------------------- | -------------- | ------------------------------------------------------------------------------------------- |
| ApplicationSettings | ApiEndpoints   | A list of endpoint definitions, each containing the endpoint type, service and endpoint URL |
| ApplicationSettings | ApiServiceKeys | A list of entries mapping each service to the API key needed to access that service         |

### ApiEndpoint Definitions

- An example API endpoint definition is shown below:

```json
{
  "EndpointType": "Flight",
  "Service": "AeroDataBox",
  "Url": "https://aerodatabox.p.rapidapi.com/flights/number/"
}
```

- Possible values for the endpoint type are:

| Type     | Description                                                                                             |
| -------- | ------------------------------------------------------------------------------------------------------- |
| Flight   | Endpoint used to retrieve flight details given a flight number and, optionally, a date                  |
| Airport  | Endpoint used to retrieve airport details given an airport IATA code                                    |
| Aircraft | Endpoint used to retrieve aircraft details given an aircraft registration number or 24-bit ICAO address |

- Currently, only the AeroDataBox APIs are supported

### ApiServiceKey Definitions

- An example key definition for a service is shown below:

```json
{
  "Service": "AeroDataBox",
  "Key": "put-your-RapidPI-key-here"
}
```

- The "Key" can also specify an external text file in an alternative location containing a single line holding the API key
- This approach is used in the Docker image of the API, where the key file is mounted from the host, avoiding baking the API key into the image
