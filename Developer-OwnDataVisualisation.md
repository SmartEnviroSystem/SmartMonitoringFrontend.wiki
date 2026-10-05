# Eigene Datendarstellungen

Sie können eigene, auf ihren Anwendungsfall angepasste Darstellungen der Daten integrieren.

Hinweis: Diese Darstellung wird derzeit nur in der Kartenansicht verwendet. Sie wird zu einem späteren Zeitpunkt an anderen Stellen integriert, so dass keine Änderungen an anderen Stellen, außer den hier dokumentierten vorgenommen werden müssen.

## Notwendige Anpassungen im SmartMonitoringFrontend

1. Kopieren Sie die Datei: sites/data/list_iframe.html
2. Benennen Sie die Datei um customlist_iframe.html
3. Öffnen Sie die Datei js/object/map.js
4. Passen Sie den Dateinamen im Eintrag "data_iframelink" an.

## Übergebene Parameter beim Aufruf

Die folgenden Parameter werden in der URL beim Aufruf übergeben:

| Name            | Beschreibung |
| --------------- | ------ |
| oo_id           | ID des beobachtbaren Objekts, dessen Daten angezeigt werden sollen. |
| data_collection | Name der konfigurierten Datentabelle, die zum Objekt gehört.        |

Beachten Sie, die Parameter werden nur übergeben, wenn sie im Objekt auch tatsächlich konfiguriert sind.