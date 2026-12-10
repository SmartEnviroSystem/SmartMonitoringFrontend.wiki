# Data sources

> Note: Check the Map URL again

This page provides information on the data sources supported by SmartMonitoring, or intended to be supported in future.

## openSenseMap
The openSenseMap is operated by a start-up from the University of Münster and collects a wide range of data from monitoring stations (openSenseBox). Devices from the `sensor.community` and HackAir projects can also send their data to this service.

Map URL: [openSenseMap](https://www.opensensemap.org/)

### Data

Measurements from citizen science monitoring stations for:
Air temperature, relative humidity, air pressure, PM10, PM2.5

### REST API

| Property | Value |
| --- | --- |
| URL | `https://api.opensensemap.org` |
| Output format | JSON, CSV (station data: GeoJSON) |
| Limitation | Maximum 1000 data records, 1 month |
| Documentation | [API documentation](https://github.com/opendata-stuttgart/meta/wiki/APIs) |

### Archive

| Property | Value |
| --- | --- |
| URL | `https://archive.opensensemap.org/` |
| Output format | CSV |
| Limitation | Stored by date and station name |

## sensor.community
A service similar to openSenseMap that collects data from self-built stations and makes it available centrally.

Map URL: [sensor.community maps](https://maps.sensor.community/#3/40.00/15.00)

### Data

Measurements from citizen science monitoring stations for:
Air temperature, relative humidity, air pressure, PM10, PM2.5

### REST API

| Property | Value |
| --- | --- |
| URL | `https://data.sensor.community/airrohr/v1/filter/box=52.1,13.0,53.5,13.5,` |
| URL 2 | `https://data.sensor.community/static/v2/...` |
| Output format | JSON |
| Limitation | Data from the last 5 minutes; last hour; last 24 hours |
| Documentation | [API documentation](https://github.com/opendata-stuttgart/meta/wiki/APIs) |

### Archive

| Property | Value |
| --- | --- |
| URL | `http://archive.sensor.community/` |
| Output format | CSV |
| Limitation | Stored by date and station name |
