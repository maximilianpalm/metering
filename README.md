# Zählerstände

`index.html` zeigt die Verbräuche aus `zaehlerstaende.csv` und die Monatswerte aus `strom-monatswerte.csv`.

## CSV

Semikolon als Trennzeichen, Dezimalkomma, UTF-8 mit BOM. Die Datei öffnet sich so direkt im deutschen Excel. Beim Speichern in Excel das Format „CSV UTF-8 (durch Trennzeichen getrennt)“ wählen.

- Eine Zeile pro Ablesung. Nicht abgelesene Zähler bleiben leer.
- Datum `TT.MM.JJJJ` und Uhrzeit `HH:MM` auf die Minute genau, deutsche Ortszeit. Ist die Uhrzeit unbekannt, bleibt sie leer und nicht geschätzt. Die Seite zeigt dann „Uhrzeit fehlt“ und rechnet mit 12 Uhr.
- `Öl Gesamtstand (Liter)` ist der Inhalt aller Tanks zusammen: Ablesung an einem Tank mal 6.
- `Brenner Stufe 1 (h)` und `Brenner Stufe 2 (h)` sind die Gesamtstunden laut Anzeige der Heizung. Die Seite zeigt daraus Stunden pro Tag.
- `Öl Lieferung (Liter)` ist die Menge, die seit der vorherigen Ölablesung getankt wurde.
- Die Tankanzeige misst ungenau. Die Seite glättet den Ölverbrauch deshalb mit einem gleitenden Mittel über etwa vier Wochen, die Summe bleibt gleich.
- Sinkt ein Zählerstand oder steigt der Ölstand ohne Lieferung, lässt die Seite diesen Zeitraum aus und zeigt einen Hinweis.

## Monatswerte

`strom-monatswerte.csv` enthält je Monat PV-Ertrag, Bezug, Einspeisung und Hausverbrauch in kWh, im gleichen CSV-Format. Eine Zeile pro Monat, zum Beispiel `2026-11`. Beim laufenden Monat steht in `Stand bis` der letzte enthaltene Tag, sonst bleibt die Spalte leer. Fehlende Werte bleiben leer. Kosten rechnet die Seite ab Oktober 2026.

## Wochenwerte

`strom-wochenwerte.csv` enthält Netzbezug und Einspeisung je Zeitraum, `Von` und `Bis` jeweils einschließlich. Quelle: `Anlage` = Wert aus der PV-Anlage, `Ablesung` = aus zwei Zählerständen, `Differenz` = Ablesung abzüglich der Anlagenwerte, ungenauer. Die Seite zeigt diese Werte derzeit nicht.

## Heizölpreis

`heizoelpreis.csv` enthält je Aktualisierung einen bundesweiten Durchschnittspreis, brutto bei 3.000 Litern. Bei jeder Aktualisierung der Daten kommt unten eine Zeile dazu. Die Seite nimmt die letzte Zeile als Vorschlag.

## Außentemperatur

`aussentemperatur.csv` enthält die mittlere Außentemperatur je Zeitraum zwischen zwei Ölablesungen und je Kalendermonat, auf ganze Grad gerundet. `Von` und `Bis` müssen genau zu den Ablesungen und Monatsgrenzen passen. Keine Tageswerte, keine Angaben zu Ort oder Messstation.

## Regel

Keine persönlichen Daten: keine Namen, Adressen, Zählernummern, Fotos, Versorger oder Tarifnamen. Arbeitspreis und Grundpreis für Strom stehen in `index.html`. Preise für Öl und Wasser gibt man auf der Seite ein, sie bleiben im eigenen Browser.
