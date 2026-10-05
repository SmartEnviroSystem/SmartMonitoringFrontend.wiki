Auf dieser Seite wird beschrieben, wie die REST-Schnittstellen des Backends aus dem Frontend heraus angesprochen werden.

## High-Level-API

SmartMonitoringFrontent kann das SWAC nutzen und damit die dortigen Komponenten, welche den Datenzugriff bereits realisieren. Wie dieser konfiguriert wird, entnehmen Sie bitte der SWAC Dokumentation.
Bei der Verwendung von SWAC-Komponenten muss kein Datenzugriff implementiert werden.

## Low-Level-API

Für Fälle, in denen der Datenabruf über eine SWAC-Komponente nicht ausreicht, gibt es die Low-Level-API. Seit Version 3.0.0 wird hier auch die Low-Level-API die in SWAC Implementiert ist, genutzt. Schauen Sie für die Nutzung der Low-Level-API daher bitte ebenfalls in die SWAC-Dokumentation.

## fetch-API

Die fetch-API sollte im SmartMonitoringFrontend nicht mehr direkt genutzt werden. Es gibt im derzeitigen Entwicklungsstand noch einige Nutzungen der fetch-API, die nach und nach ersetzt werden.
