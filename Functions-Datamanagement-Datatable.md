Auf der Seite Datenliste werden Daten einer Datenbanktabelle in tabellarischer Form dargestellt. Es werden alle verfügbaren Attribute angezeigt.

## Funktionalitäten
Die folgenden Funktionalitäten werden durch diese Seite immer bereitgestellt:

1. Darstellung der Datensätze inkl. aller verfügbarer Attribute in Tabellenform
2. Generierung eines Links über den auf die Daten per REST-API zugegriffen werden kann

## Funktionalitäten für spezielle Daten

### Geodaten
Werden die anzuzeigenden Daten als Geodaten erkannt stehen folgende Funktionen zusätzlich zur Verfügung:

1. Automatische Umwandlung einer geoposition (Spaltentyp: POSTGIS GEOMETRY oder POINT) in die besser lesbaren Spalten "latitude" und "longitude"
2. Link zur Datenkarte mit Auswahl des Datensatzes, über dessen Link auf die Karte zugegriffen wird
3. Link zur Anzeige der zum Cluster des Datensatzes gehörenden Datensätze auf der Karte

Für Funktionalität 2. und 3. muss in der Administration die Funktionalität "Datenkarte" aktiviert sein.

## Zusätzlich aktivierbare Funktionen

### Datensatz-Labeling
In der Tabelle werden Steuerelemente für das Setzen / Entfernen von Labeln zu einem Datensatz angezeigt.

Diese Funktionalität muss in der Administration aktiviert werden.


