## Overview

The "Live Tracker" menu option in the Flight Recorder UI opens a live aircraft tracking page that connects to the SignalR hub exposed by the [ADS-B-BaseStationReader](https://github.com/davewalker5/ADS-B-BaseStationReader) Tracker Hub. It shows live updates for the aircraft being tracked by the tracker:

![Live Aircraft Tracking](https://github.com/davewalker5/FlightRecorder/blob/main/diagrams/tracker-hub.png)

## Configuration

For the page to work, the following conditions must be met:

- If the Flight Recorder UI is being run in a Docker container:
  - The Hub must be running on the host machine
  - The "environment" section for the "flight-ui" service should map the ADSB_TRACKER_HUB_URL environment variable into the container (see the section on Docker and Docker Compose)
- Otherwise, the Tracker Hub must be running on the machine where the Flight Recorder UI is running
- The environment variable ADSB_TRACKER_HUB_URL must be set to the URL for the SignalR hub
- For example, if the tracker is configured to expose the hub on port 8089, this would be:

```
https://localhost:8089/hubs/aircraft
```
