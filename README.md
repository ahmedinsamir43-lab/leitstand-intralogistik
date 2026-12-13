# Leitstand Intralogistik

**[Live-Demo im Browser](https://ahmedinsamir43-lab.github.io/leitstand-intralogistik/)** (GitHub Pages, keine Installation nötig)

## Kurzbeschreibung

Web-App für den Leitstand eines Intralogistik-Bereichs: Anlagenlayout mit Ampelstatus und Engpass-Anzeige, ein Kennzahlensystem zur Auslastung der Förder- und Lagersysteme, Kennzahlen-Steckbriefe, ein Schichtbericht und eine Datenschnittstelle, über die sich Messwerte, Störungen und Stammdaten als JSON einspielen lassen.

> **Demonstrator mit simulierten Daten.** Solange keine externen Daten ankommen, erzeugt ein eingebauter Simulator alle Werte. Es besteht keine Verbindung zu einem realen Lagerverwaltungssystem, Materialflussrechner oder einer Anlagensteuerung.

## Ansichten

| Reiter | Inhalt |
| --- | --- |
| Leitstand | Vier Top-Kennzahlen, Anlagenlayout mit Ampelstatus je Bereich, Bereichsdetail, Störungsliste der letzten 24 Stunden, Schaltfläche „Störung simulieren“ |
| Kennzahlen | Auslastung der Förder- und Lagersysteme, Diagnosekennzahlen |
| Steckbriefe | Definition, Formel und Schwellwerte jeder Kennzahl |
| Schichtbericht | Zusammenfassung der laufenden bzw. letzten Schicht |
| Datenschnittstelle | Datenquelle, Nachricht einspielen (Einfügen, Datei, Abfrage einer URL), Schnittstellenvertrag, aktueller Zustand als JSON |

## Datenschnittstelle

Lagerverwaltungssystem, Materialflussrechner und Anlagensteuerung senden dasselbe JSON-Format:

| Endpunkt | Inhalt |
| --- | --- |
| `POST /api/v1/measurements` | Messwerte je Bereich (Durchsatz, Wartezeit, Verfügbarkeit) und Systemwerte (Auftragsrückstand, Cut-off-Prognose, Lagerfüllgrad, Rezirkulation, Picks je Station und Stunde, Durchlaufzeit) |
| `POST /api/v1/incidents` | Störung anlegen oder aktualisieren (Bereich, Priorität, Status, Text, Verantwortlicher, Beginn, Ende) |
| `PUT /api/v1/config` | Nennleistungen und Schwellwerte für Warnung und Alarm |
| `GET /api/v1/snapshot` | Aktueller Zustand: Bereiche, Kennzahlen, Störungen |

In der Browser-Version kommen Nachrichten per Einfügen, per Datei oder per Skript an:

```js
LeitstandAPI.ingest({ type: "incident", id: "ST-1", area: "...", priority: "hoch", status: "offen", text: "..." });
LeitstandAPI.snapshot();
```

Für den Dauerbetrieb würde ein Server dieselben Endpunkte per HTTP bereitstellen; das Nachrichtenformat bleibt gleich. Die vollständigen Feldlisten und Bereichskennungen stehen im Reiter „Datenschnittstelle“.

## Technik

- Eine einzige Datei `index.html` mit HTML, CSS und JavaScript, ohne Build-Schritt und ohne Abhängigkeiten (Schriften: Barlow über Google Fonts)
- Lokal starten: `index.html` im Browser öffnen oder `python3 -m http.server` im Ordner ausführen

## Autor

Samir Ahmedin, Wirtschaftsingenieur (B.Eng., Schwerpunkt Maschinenbau)
