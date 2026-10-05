Hier finden Sie Informationen zu den Datenquellen die vom SmartMonitoring unterstützt werden, oder in Zukunft unterstützt werden sollen.

## openSenseMap
Die openSenseMap wird von einem Startup der Universität Münster betrieben uns sammelt unterschiedlichste Daten von Messtationen (openSenseBox). Auch Geräte der Projekte sensor.community und HackAir können ihre Daten an diesen Serivce senden.

Karten-URL:		https://www.opensensemap.org/

### Daten

Messwerte aus Citizen Science Messstationen zu:
Lufttemperatur, Luftfeuchtigkeit, Luftdruck, PM10, PM2.5

### REST-API

| Eigenschaft   | Wert |
| ------------- | ---------------------------------------------------- |
| URL           | https://api.opensensemap.org                         |
| Ausgabeformat | json, csv (Stationsdaten: geojson)                   |
| Einschränkung | Maximal 1000 Datensätze, 1 Monat                     |
| Doku          | https://github.com/opendata-stuttgart/meta/wiki/APIs |


### Archiv

| Eigenschaft   | Wert |
| ------------- | ---------------------------------------------------- |
| URL           | https://archive.opensensemap.org/                    |
| Ausgabeformat | CSV |
| Einschränkung | Ablage nach Datum und Stationsname |

## sensor.community
Ein Dienst ähnlich wie openSenseMap der Daten von selbstgebauten Stationen sammelt und zentral zur Verfügung stellt.

Karten-URL:		https://maps.sensor.community/#3/40.00/15.00

### Daten

Messwerte aus Citizen Science Messstationen zu:
Lufttemperatur, Luftfeuchtigkeit, Luftdruck, PM10, PM2.5

### REST-API

| Eigenschaft   | Wert |
| ------------- | ---------------------------------------------------- |
| URL           | https://data.sensor.community/airrohr/v1/filter/box=52.1,13.0,53.5,13.5, |
| URL2          | https://data.sensor.community/static/v2/... |
| Ausgabeformat | JSON |
| Einschränkung | Daten der letzten 5 Minuten; letzten Stunde, letzten 24 Stunden |
| Doku 		| https://github.com/opendata-stuttgart/meta/wiki/APIs |

### Archiv

| Eigenschaft   | Wert |
| ------------- | ---------------------------------------------------- |
| URL           | http://archive.sensor.community/ |
| Ausgabeformat | CSV |
| Einschränkung | Ablage nach Datum und Stationsname |
