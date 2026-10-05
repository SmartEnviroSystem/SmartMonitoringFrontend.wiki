Mit der Administrationsseite zur Verwaltung der Objekt-Typen können die durch jeden Nutzer verwendbaren Typen von Objekten (z.B. Anlage, Temperatur-Sensor, PV-Modul, ...) verwaltet werden. Es können die zum Objekt-Type gehörigen erfassbaren Messwerte festgelegt und Einheiten benannt werden. Auch kann festgelegt werden, welche Metadaten zu einem Objekt dieses Typs erfasst werden können.

## Funktion 1: Messwertyp anlegen

Vorbedingungen:
* Backend und Frontend sind verfügbar
* Es sind ggf. Messwerttypen aus einer Template-Installation vorhanden

Vorgehen:
1. Anlegen eines Messerttyps
  * Über den "Hinzufügen"-Button öffnet sich ein Dialog
  * Angaben von Name, Beschreibung, Datentyp und Basiseinheit
  * Nach dem Speichern wird der Messwertyp in der Datenbank angelegt
  * Nach dem Speichern wird der Messwerttyp in die Liste der Messwerttypen hinzugefügt
2. Anzeige der Messwerttypen
  * Nach dem Laden der Seite werden alle verfügbaren Messwerttypen zur Auswahl angezeigt
3. Bearbeitung eines Messwerttyps
  * Name, Beschreibung und Basiseinheit eines Messwerttypes können angepasst werden

## Funktion 2: Objekttyp verwalten

Vorbedingungen:
* Backend und Frontend sind verfügbar
* Es wurden Messwerttypen angelegt
* Es sind ggf. Objekttypen aus einer Template-Installation vorhanden

Vorgehen:
1. Anlegen eines Objekttyps
  * Über den "Hinzufügen"-Button öffnet sich ein Dialog
  * Angaben von Name, Beschreibung
  * Nach dem Speichern wird der Objekttyp in der Datenbank angelegt
  * Nach dem Speichern wird der Objekttyp in die Liste der Objekttypen hinzugefügt
2. Anzeige der Objekttypen
  * Nach dem Laden der Seite werden alle verfügbaren Objekttypen zur Auswahl angezeigt
3. Bearbeitung eines Objekttyps
  * Name und Beschreibung können angepasst werden


## Funktion 3: Metadatentyp verwalten

Vorbedingungen:
* Backend und Frontend sind verfügbar
* Es wurden Messwerttypen angelegt
* Es wurde ein Objekttyp angelegt

Vorgehen:
1. Anlegen eines Metadatentyps
  * Über Klick auf den Namen eines Objekttyps den Editor aufrufen
  * Unter Metadatentyp hinzufügen erscheinen Eingabefelder für Name und Beschreibung
  * Nach dem Speichern wird der Metadatentyp in der Datenbank angelegt
  * Nach dem Speichern wird der Metadatentyp in die Liste der Metadatentypen hinzugefügt (nur bei einem Objekt)
2. Anzeige der Metadatentyp
  * Nach dem Laden der Seite werden alle verfügbaren Metadatentyp im Objekttyp angezeigt
3. Bearbeitung eines Objekttyps
  * Name und Beschreibung können angepasst werden