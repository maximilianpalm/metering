# Zählerstände

`index.html` zeigt die Verbräuche aus `zaehlerstaende.csv`.

## CSV

Semikolon als Trennzeichen, Dezimalkomma, UTF-8 mit BOM. Die Datei öffnet sich so direkt im deutschen Excel. Beim Speichern in Excel das Format „CSV UTF-8 (durch Trennzeichen getrennt)“ wählen.

- Eine Zeile pro Ablesung. Nicht abgelesene Zähler bleiben leer.
- `Öl Stand (Skala)` ist der Wert der Tankanzeige. Ein Skalenteil entspricht 6 Litern.
- `Öl Lieferung (Liter)` ist die Menge, die seit der vorherigen Ölablesung getankt wurde.
- Sinkt ein Zählerstand oder steigt der Ölstand ohne Lieferung, lässt die Seite diesen Zeitraum aus und zeigt einen Hinweis.

## Regel

Keine persönlichen Daten: keine Namen, Adressen, Zählernummern, Fotos, Versorger, Tarife oder Preise. Preise gibt man auf der Seite ein, sie bleiben im eigenen Browser.
