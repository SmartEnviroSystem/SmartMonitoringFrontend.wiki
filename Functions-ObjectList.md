In der ObservedObject Liste sollen alle erstellten Objekte und ihre Hierarchie angezeigt werden. Von hier aus kann man auf die Objekt-Seite und den Objekt-Status zugreifen.

## Funktion 1: Anzeige der Liste vorhandener Anlagen / Geräte

Vorbedingungen:
* Backend und Frontend sind verfügbar
* Es wurde eine Anlage / ein Gerät angelegt
* Es wurde eine Anlage / ein Gerät mit einem Kindgerät angelegt

Vorgehen:
1. Anzeigen der Liste
  * Über "Anlagen / Geräte" / "Liste" wird die Seite aufgerufen
  * Es werden alle Anlagen und Geräte die angelegt wurden aufgelistet
  * Geräte die anderen untergeordnet sind werden entsprechend eingerückt dargestellt (beliebige Verschachtelungstiefe)
  * Es wird die ID des Geräts mit angezeigt

Außnahmen:
1. Es sind keine Geräte vorhanden
  * Es erscheint eine entsprechende Hinweismeldung