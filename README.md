# AbiRLP – Fächerwahl-Checker

Eine einfache, clientseitige Web-App, die Schülerinnen, Schülern und Eltern hilft, die
Fächerwahl (Leistungsfächer/Grundfächer) in der **Mainzer Studienstufe (MSS)** der
gymnasialen Oberstufe in **Rheinland-Pfalz** zu verstehen und zu prüfen.

🔗 **Live:** https://ibn-salem.github.io/AbiRLP/

## Funktionen

- Mehrsprachig: Deutsch, Englisch, Türkisch (automatische Erkennung der Browsersprache,
  manuell umschaltbar, Auswahl wird gespeichert)
- Auswahl von 3 Leistungsfächern (LK) und mindestens 7 Grundfächern (GK)
- Automatische Prüfung der Pflichtbindungen aus der Oberstufenverordnung (GymOStV):
  Deutsch, Mathematik, Sport, Fremdsprache(n), Naturwissenschaft(en),
  Gesellschaftswissenschaften, Religion/Ethik, künstlerisches Fach
- Berücksichtigung von Sonderbedingungen für Leistungsfächer (2. Fremdsprache,
  Informatik, Philosophie)
- Noten-/Punkte-Eingabe (0–15 Punkte) je Fach mit Eignungs-Einschätzung für die
  gewählten Leistungsfächer, inkl. Hinweisen zur Abiturprüfungsordnung (AbiPrO,
  Block I/II)
- Keine Anmeldung, kein Server, keine Datenübertragung – alle Eingaben bleiben
  lokal im Browser (`localStorage`)

## Wichtiger Hinweis

Dieses Tool ersetzt **keine verbindliche Beratung** durch die MSS-Koordination der
jeweiligen Schule. Es bildet die allgemeinen Regeln nach bestem Wissen ab; einzelne
Schulen können zusätzliche organisatorische Einschränkungen haben.

## Entwicklung

Die App besteht aus einer einzigen statischen HTML-Datei (`site/index.html`,
HTML/CSS/Vanilla-JS, keine Build-Tools nötig). Lokal testen:

```bash
cd site
python3 -m http.server 8080
# dann im Browser: http://localhost:8080/index.html
```

## Deployment

Das Deployment erfolgt automatisch über GitHub Actions
(`.github/workflows/deploy-pages.yml`) nach GitHub Pages bei jedem Push auf `main`.
