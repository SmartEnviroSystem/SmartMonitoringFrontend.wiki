## Funktion 1: Aufruf der Hochladen-Seite

Vorbedingungen:
* Backend und Frontend sind verfügbar

Vorgehen:
1. Anzeigen der Liste
   * Über "Daten" / "Daten-Upload" wird die Seite aufgerufen
   * Es werden alle Anlagen und Geräte die angelegt wurden in der Auswahlbox angezeigt
   * Nach der Auswahl eines Objekts kann über den Button hinter der Auswahlbox zur Übersichtsseite des Objekts gesprungen werden.

Ausnahmen:
1. Es sind keine Geräte vorhanden
   * Es erscheint eine entsprechende Hinweismeldung
2. Es wurde kein Objekt ausgewählt, wenn der Button zum Springen zur Objektseite geklickt wird
   * Es erscheint eine entsprechende Hinweismeldung

## Funktion 2: Datei Upload: Einfache, nicht importierbare Datei - Auswahl

Nicht importierbare Dateien sind z.B. die sui-Datein die sich im Projekt SCL_Importer/tests/files befinden.

Vorbedingungen:
* Funktion 1 ist verfügbar

Vorgehen:
1. Upload
   * Mit Klick auf den blau hinterlegten Link im Drag&Drop-Bereich unter der Auswahlliste kann eine einzelne Datei ausgewählt werden.
   * Nach der Auswahl wird die Datei zum Server übertragen
   * Es erscheint ein Status-Eintrag in der Tabelle unter den Drag&Drop-Bereich
   * Nach erfolgreicher Übertragung wird mit grünen Symbolen angezeigt, das die Datei hochgeladen und gespeichert wurde.
   * Die Datei wird nach dem Upload auf der Objekt-Seite unter "Dateien" angezeigt

## Funktion 3: Datei Upload: Einfache, nicht importierbare Datei - Drag & Drop

Nicht importierbare Dateien sind z.B. die sui-Datein die sich im Projekt SCL_Importer/tests/files befinden.

Vorbedingungen:
* Funktion 1 ist verfügbar

Vorgehen:
1. Upload
   * Es kann eine einfache, nicht importierbare Datei per Drag & Drop auf den Bereich unter dem Auswahlfeld gezogen werden
   * Anschließend wird die Datei zum Server übertragen
   * Es erscheint ein Status-Eintrag in der Tabelle unter den Drag&Drop-Bereich
   * Nach erfolgreicher Übertragung wird mit grünen Symbolen angezeigt, das die Datei hochgeladen und gespeichert wurde.
   * Die Datei wird nach dem Upload auf der Objekt-Seite unter "Dateien" angezeigt

## Funktion 4: Datei Upload: Mehrere Dateien

Vorbedingungen:
* Funktionen 1-3 sind korrekt

Vorgehen:
1. Upload: Mehrere Dateien
   * Es können mehrere Dateien auf das Drag&Drop Feld gezogen werden
   * Anschließend werden die Dateien zum Server übertragen
   * Es erscheint für jede Datei ein Status-Eintrag in der Tabelle unter den Drag&Drop-Bereich
   * Nach erfolgreicher Übertragung wird mit grünen Symbolen angezeigt, das die Datei hochgeladen wurde.
   * Die Dateien werden nach dem Upload auf der Objekt-Seite unter "Dateien" aufgelistet

## Funktion 5: Datei Upload: ZIP-Dateien / GZIP-Dateien mit nicht importierbaren Dateien

Vorbedingungen:
* Funktion 1 ist verfügbar

Vorgehen:
1. Upload - Einzeldatei in ZIP-Datei
   * Es kann eine ZIP-Datei die eine einzelne nicht importierbare Datei enthält hochgeladen werden
   * Anschließend wird die Datei zum Server übertragen
   * Es erscheint ein Status-Eintrag in der Tabelle unter den Drag&Drop-Bereich
   * Nach erfolgreicher Übertragung wird mit grünen Symbolen angezeigt, das die Datei hochgeladen und entpackt wurde.
   * Für die im Archiv enthaltene Datei wird ein Eintrag in der Statustabelle angelegt
   * Für die im Archiv enthaltene Datei wird angezeigt, das sie abgespeichert wurde, die ZIP-Datei wird nicht gespeichert.