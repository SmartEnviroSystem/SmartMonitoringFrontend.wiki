# Eigene Mediendarstellungen

Sie können eigene, auf ihren Anwendungsfall angepasste Darstellungen der Mediendateien integrieren.

Hinweis: Diese Darstellung wird derzeit nur in der Kartenansicht verwendet. Sie wird zu einem späteren Zeitpunkt an anderen Stellen integriert, so dass keine Änderungen an anderen Stellen, außer den hier dokumentierten vorgenommen werden müssen.

## Notwendige Anpassungen im SmartMonitoringFrontend

1. Kopieren Sie die Datei: sites/media/uploax.html
2. Benennen Sie die Datei um custom_upload.html
3. Öffnen Sie die Datei js/object/map.js
4. Passen Sie den Dateinamen im Eintrag "media_iframelink" an.

## Übergebene Parameter beim Aufruf

Die folgenden Parameter werden in der URL beim Aufruf übergeben:

| Name             | Beschreibung |
| ---------------- | ------ |
| oo_id            | ID des beobachtbaren Objekts, dessen Daten angezeigt werden sollen. |
| media_collection | Name der konfigurierten Datentabelle, die zum Objekt gehört.        |

Beachten Sie, die Parameter werden nur übergeben, wenn sie im Objekt auch tatsächlich konfiguriert sind.