Auf dieser Seite wird eine Überischt über die möglichen Konfigurationseinstellungen des SmartMonitoringFrontends gegeben.

### Datenquellen einstellen

Öffnen Sie die configuration.js im root-Verzeichnis des SmartMonitoringFrontend. Konfigurieren Sie dort die Datenquellen, die Sie unter "datasources" finden. Weitere Informationen zu den Einstellmöglichkeiten finden Sie in der Dokumentation des SWAC-Frameworks.

### Erscheinungsbild anpassen

Im Ordner /content befinden sich alle Logos für das SmartMonitoringFrontend. Tauschen Sie 
hier die Logos gegen ihre eigenen aus.

#### Object-Icons

Die Icons für Objekttypen, welche in der Objektliste (sites/object/list.html) angezeigt werden, müssen unter /content/object/icons abgelegt werden.
Der Name des Icons wird in der tbl_observedobject_type in der Spalte "icon" notiert. Hier ist nur der Dateiname anzugeben, ohne Pfad und Dateiendung.

### Texte und Sprache anpassen

Im Ordner /data/languages befinden sich die Sprachdateien. Für jede Sprache eine Datei mit jeweils allen Einträgen. Hier können Sie beliebig Änderungen an den Texten und Bezeichnungen vornehmen, um eine Sprache ihrem Anwendungsfall entsprechend zu erstellen.

#### Spracheinträge für das Seitenmenü

Die Spracheinträge für das Seitenmenü werden auch über die Sprachdatei übersetzt. Ihre Einträge beginnen mit menu_ und folgen in der Bezeichnung der Seitenbezeichnung.

### Einfärbungen für Daten anpassen

Die Einfärbungen und Hervorhebungen von Daten mit bestimmten Werten, werden über die /customisations/data/datadesc.js konfiguriert. Die Konfiguration hier wird genutzt für das Einfärben der Kartendarstellung, später für weitere Bereiche.

### Bezeichnungen für die Einheit von Werten anpassen

Die Bezeichnung der Einheit von Werten wird in der Datei /customisations/global.css festgelegt.

Beispiel:
```
[swac_attrname="yield"]:after {
    content: " W";
}
```

### Funktionen aktivieren und deaktivieren

Einige Funktionen sind optional aktivierbar. Diese können über den Administrationsbereich unter "Funktionen" aktiviert werden. Die verfügbaren Funktionen sind im Wiki jeweils bei der entsprechenden Funktionsbeschreibung zu finden.