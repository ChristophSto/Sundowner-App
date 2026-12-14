# Sundowner C23 – GitHub Pages-Version v1.0

Dies ist ein statischer PWA-Prototyp für die private Nutzung auf Android.

## Neuerungen in v1.0\n\n- Weight & Balance enthält jetzt das grafische Schwerpunktdiagramm aus der bereitgestellten Excel-Datei.\n- Start- und Landepunkt werden aus den eingegebenen Werten dargestellt.\n- Die Landeberechnung nutzt Flugzeit und einen editierbaren Verbrauchswert (Startwert 45 L/h; bitte anhand der gültigen Unterlagen bestätigen).\n- Die Anzeige ist ausdrücklich eine Rechen-/Visualisierungshilfe und keine Flugfreigabe.\n\n## Kostenlos veröffentlichen mit GitHub Pages

1. Auf https://github.com einloggen oder ein kostenloses Konto erstellen.
2. Ein neues Repository anlegen, z. B. `sundowner-c23`.
3. Das Repository **Public** einstellen (GitHub Pages ist für diesen kostenlosen Anwendungsfall bei öffentlichen Repositories verfügbar).
4. Alle Dateien und Ordner aus diesem Paket in das Repository hochladen – nicht den ZIP-Ordner selbst, sondern dessen Inhalt.
5. Im Repository auf **Settings → Pages** gehen.
6. Unter **Build and deployment** `Deploy from a branch` wählen.
7. Branch `main`, Ordner `/(root)` auswählen und **Save** klicken.
8. Warten, bis GitHub die Website veröffentlicht hat. Die URL wird in den Pages-Einstellungen angezeigt.

## Auf Android installieren

1. Die veröffentlichte Pages-URL in Chrome auf dem Samsung-Handy öffnen.
2. Chrome-Menü (⋮) öffnen.
3. **App installieren** oder **Zum Startbildschirm hinzufügen** auswählen.

## Datenschutz – bitte beachten

- Ein öffentliches GitHub-Repository und die veröffentlichte Website sind öffentlich einsehbar.
- Dieses Paket enthält die zwei vom Nutzer bereitgestellten Flugzeugfotos sowie den App-Code.
- Flughandbuch, W&B-PDF, Excel-Datei und Funkgerätehandbuch sind ausdrücklich NICHT enthalten.
- Flugzeugspezifische W&B-Stammdaten wurden aus dem öffentlichen HTML entfernt; Felder sind leer und müssen bei Bedarf lokal anhand der gültigen Unterlagen ausgefüllt werden.
- Checklisten, eigene Listen und Notizen werden über `localStorage` im Browser dieses Geräts gespeichert. Sie werden nicht automatisch an GitHub gesendet.
- Lokale Browserdaten sind nicht verschlüsselt und können beim Löschen der Browserdaten verloren gehen. Sie sind außerdem nicht automatisch zwischen Geräten synchronisiert.

## Änderungen in v0.9

- Deutlich hervorgehobener Notverfahren-Zugriff auf dem Startbildschirm.
- Roter, schwebender Ausrufezeichen-Button für den Zugriff auf die Notverfahren-Übersicht von allen App-Seiten.
- Separate Notverfahren-Seite mit klar gekennzeichneten Themenbereichen. Sie enthält bewusst noch keine Handlungsanweisungen, da das bereitgestellte POH keinen Abschnitt mit Notverfahren enthält.
- Eigene Einträge „Rollen vor dem Start“ und „Rollen nach der Landung“. Diese bleiben vorerst leer, weil der bereitgestellte POH-Scan keine eigenständigen Roll-Checklisten enthält.
- Bestehende lokale Checklisten und Notizen bleiben durch eine vorsichtige localStorage-Migration erhalten.

## Flugbetrieblicher Hinweis

Dies ist ein nicht zugelassener Prototyp. Er ersetzt weder AFM/POH, genehmigte Checklisten noch eine freigegebene W&B-Berechnung. Die dargestellten Normalverfahren sind ein nicht freigegebener Übertrag aus dem bereitgestellten Scan. Roll- und Notverfahren sind noch nicht befüllt; es gibt keine Notfall-Handlungsanweisungen und keine Grenzwertprüfung. Vor einer Nutzung im Flugbetrieb müssen Inhalte und Berechnungen unabhängig anhand der gültigen, zum konkreten Luftfahrzeug gehörenden Unterlagen verifiziert werden.


## Version 0.9 – Notverfahren
- Roter Notfall-Schnellzugriff bleibt von allen App-Seiten erreichbar.
- Notverfahren aus Kapitel II des bereitgestellten POH-Scans für D-EGYA ergänzt.
- „Motorstörungen im Flug“ als eigener Menüpunkt mit den Maßnahmen aus „Motorausfall nach dem Abheben“.
- „Anlassen im Flug“ und elektrische Trimmung ausgelassen.
- Service-Worker-Cache aktualisiert, damit die neue Version offline geladen wird.
- Vor betrieblicher Verwendung zwingend mit der aktuellen freigegebenen POH/AFM-Ausgabe abgleichen.


## App-Symbol (Update)
Das PWA-App-Symbol wurde aktualisiert. Die Titelgrafik (`images/sundowner-title.jpg`) und die Cockpitgrafik bleiben unverändert. Für die Veröffentlichung die Dateien `manifest.webmanifest`, `sw.js` sowie `images/app-icon-192.png` und `images/app-icon-512.png` mit den bestehenden Dateien im Repository ersetzen bzw. ergänzen.
