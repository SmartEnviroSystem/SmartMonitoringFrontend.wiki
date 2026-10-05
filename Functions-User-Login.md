Die Login-Funkionalität sichert den Zugriff zum SmartMonitoring ab.
Für die Login-Funktionalität werden folgende Bausteine genutzt:
- SWAC-Komponente: User
- SmartUser

## Funktion 1: Login über die Startseite

Vorbedingungen:
* Frontend ist erreichbar

Vorgehen:
1. Beim Aufruf der Startseite erscheint eine Loginmaske
  * Benutzername und Passwort sind eingebbar
  * Nach einem Klick auf den Anmelde-Button wird die Identifikation durchgeführt
  * Der Nutzer wird auf die Dashboard-Seite weitergeleitet

## Funktion 2: Login über eine beliebige Unterseite

Vorbedingungen:
* Frontend ist erreichbar
* Der Benutzer ist nicht eingeloggt

Vorgehen:
1. Beim Aufruf einer beliebigen Unterseite erscheint eine Loginmaske auf blauem Grund. Die Seite dahinter ist nicht sichtbar.
  * Benutzername und Passwort sind eingebbar
  * Nach einem Klick auf den Anmelde-Button wird die Identifikation durchgeführt
  * Der Eingabebereich verschwindet und die Seite wird angezeigt

## Funktion 3: Login über die Startseite (Touchscreen)

Vorbedingungen:
* Frontend ist erreichbar
* Es wird ein Touchscreen verwendet

Vorgehen:
1. Beim Aufruf der Startseite erscheint eine Loginmaske
  * Benutzername und Passwort sind über eine Bildschirmtastatur die eingeblendet wird eingebbar, sobald der Nutzer in das Eingabefeld klickt.
  * Nach einem Klick auf den Anmelde-Button wird die Identifikation durchgeführt
  * Der Nutzer wird auf die Dashboard-Seite weitergeleitet

## Funktion 4: Aktivierung und Deaktivierung der Benutzerverwaltung

Vorgehen:
1. Über das Administrationsmenü kann die Funktionsverwaltung aufgerufen werden
2. Mit einem Klick auf "Benutzerverwaltung aktivieren / deaktivieren" kann umgeschaltet werden