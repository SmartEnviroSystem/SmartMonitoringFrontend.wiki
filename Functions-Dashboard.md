Auf dem Dashboard wird dem Nutzer eine Willkommensnachricht angezeigt und das Logo der Anwendung.

## Dashboard Karten

Auf dem Dashboard können Dashboard Karten verwendet werden. Diese zeigen Informationen oder bestimmte Daten aus der Datenbank.

### Installation
Die Dashboard Karten werden über die Administration > Funktionen unter "Dashboard Karten" installiert und aktiviert werden.

### Konfiguration
Neue Karten können derzeit nur über die Datenbank angelegt werden. Zur Definition erforderliche Felder und mögliche Werte entnehmen Sie bitte der SWAC Dokumentation "Dashboard Komponente"

Nach erstmaliger Konfiguration können die Karten über das Dashboard verwaltet werden.

## Anwendungsbeispiele

Im folgenden werden einige Konfigurationsbeispiele für das Dashboard beschrieben.

### Favouriten und Historie

Über Administration / Funktionen kann die Funktionalität "Favouriten und Historie" angeschaltet werden.
Mit dem folgenden Eintrag in der dashboard_cards können die Favouriten dann auf dem Dashboard angezeigt werden:

```
INSERT INTO smartmonitoring.dashboard_cards
(avail, "desc", title, card_visible_default, data_comp)
VALUES(true, 'object_dashboard_favs_desc', 'object_dashboard_favs', true, 'Favourites');
```
