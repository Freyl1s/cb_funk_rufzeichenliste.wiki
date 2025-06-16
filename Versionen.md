# Datenbankfelder
Hier werden die benötigten Datenbankfelder hinterlegt
## app_db
- aktueller_login = Wann hat sich der User angemeldet
- letzter_login = Wann war der letzte Login des User
- darkmode_activ = wurde in den Einstellungen der Darkmode aktiviert (ab V2.0)
- app_version = Version der App

## cb_daten_header_db
- letzte_aenderung = Wann hat der CB User seine Daten das lezte mal aktualisiert
- letzter_import = Wann hat die App den letzen import erstellt / Zeitstempel falls es vom User ein Eintrag ist
- letzter_aktueller_Stand = Von wann sind die Daten auf der Internetseite (separates Feld)

## cb_daten_item_db = Das CB Rufzeichen
- afu_rufzeichen = Das Amateurfunk Rufzeichen
- padetradio_vara = ?
- cb_vorname = Vorname
- eintrag_manuell = boolean Feld = true wenn es sich um einen eigenen Eintrag handelt (ab V2.0) 


# Layout
An dieser Stelle wird das Layout gezeigt und welche Funktionen in welchen Versionen vorhanden sind
## V1.0
App Oberfläche
![CB_funk_Rufzzeichen_V1](https://github.com/Freyl1s/cb_funk_rufzeichenliste/assets/15275741/8df1dd33-66d9-4da8-bcfa-2ae5de31b0cd)
### Funktionen
Folgende Funktionen sollen in dieser Version vorhanden sein:
- Beim Starten der App werden die Daten Synchronisiert
- Kein Login nötig
- Volltext Suchfeld wird angezeigt
- Ein Scrollbalken soll vorhanden sein für eine einfachere Bedienung

## V1.1
- Stand der Daten sind ersichtlich
- Hilfe-Button bei dem ein Feedback hinterlegt werden kann (Emailversand?)

## V2.0
Login
![CB_funk_Rufzzeichen_V2_login](https://github.com/Freyl1s/cb_funk_rufzeichenliste/assets/15275741/486747b8-8780-467e-9aa2-77220f51bdd1)
App Oberfläche
![CB_funk_Rufzzeichen_V2](https://github.com/Freyl1s/cb_funk_rufzeichenliste/assets/15275741/8cc9b33e-0a81-484a-a494-6fae7e032995)
### Funktionen
Folgende Funktionen sollen in dieser Version vorhanden sein:
- Login beim Start der App / Authentifizierung
- Volltextsuche über separates Feld
- Scrollbalken
- Sprung auf Datensatz via Buchstaben-Button
- Aktualisierung der Daten per Button
- Eigene Einträge hinzufügen
- Einstellungen
> * Spalten bearbeiten = Spalten in der App ein und Ausblenden
> * Dark Mode = Oberfläche Hell oder Dunkel anzeigen
> * Eigene Einträge Löschen = Löscht alle eigenen Einträge
> * Login löschen = Löscht den Login
> * Bug melden = Funktion um Fehler zu melden

## V3.0
- Biometrischer Login
- Vielleicht Einbau eines EasterEgg (z.B an Weinachten Schneeflocken im UI, oder am Samichlaustag eine Zipfelmüzte)

