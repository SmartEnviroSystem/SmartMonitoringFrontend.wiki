Um eine Kopie der Datenbank eines SmartMonitoring für lokale Entwicklungszwecke anzulegen, gehen Sie wie folgt vor:

1. Öffnen Sie das Tool DBeaver
2. Gehen Sie zur Datenbank, die kopiert werden soll (z.B. smartmonitoring_gewaesser)
3. Klicken Sie rechts auf den Datenbanknamen und wählen Sie "Werkzeuge / Global Backup"
4. Legen Sie lokal einen Benutzer an, der den Namen der Datenbank hat (z.B. smartmonitoring_gewaesser)
5. Legen Sie lokal die neue Datenbank mit demselben Namen an, wie er auf dem Server exisitert (z.B. smartmonitoring_gewaesser) (Datenbankvorlage: template0, Kodierung: UTF8)
6. Legen Sie das Schema "smartmonitoring" an
7. Öffnen Sie einen SQL-Editor (Rechtsklick auf das Schema "public" / "SQL-Editor" / "Neues SQL-Skript" 
8. Führen Sie das SQL Skript CREATE EXTENSION postgis; aus.