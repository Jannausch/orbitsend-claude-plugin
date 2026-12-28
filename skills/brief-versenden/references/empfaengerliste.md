# Eine Empfängerliste verwenden

Die Liste geht als Zeilen in den Aufruf, nicht als Datei. Jede Zeile hat eine Anschrift (`recipient`) und die Werte für den Brief (`letter.values`).

## Spalten zuordnen

| Feld           | Pflicht | Hinweis                                                    |
| -------------- | ------- | ---------------------------------------------------------- |
| `name`         | ja      | Vor- und Nachname zusammen, bei Firmen der Ansprechpartner |
| `company`      | nein    | die Firma                                                  |
| `street`       | ja      | Straße mit Hausnummer in einem Feld                        |
| `addressExtra` | nein    | c/o, Gebäude, Abteilung                                    |
| `postalCode`   | ja      | fünf Ziffern, als Text                                     |
| `city`         | ja      | der Ort                                                    |

- **Eine Postleitzahl mit vier Ziffern nicht selbst auffüllen.** Entweder hat Excel die führende Null gestrichen (`1067` statt `01067`), oder die Anschrift liegt im Ausland, etwa in Österreich. Die Zeilen nennen, die Vermutung dazusagen und die Null erst ergänzen, wenn der Nutzer zustimmt.
- Hat eine Zeile nur eine Firma und keinen Namen, nicht raten und keinen Ansprechpartner erfinden. Den Nutzer fragen, was in `name` stehen soll.
- Anschriften außerhalb Deutschlands gehen nicht. Diese Zeilen nennen und weglassen, wenn der Nutzer einverstanden ist.
- Nur die Spalten übertragen, die der Brief braucht. Telefonnummern, Geburtsdaten oder Notizen aus der Liste bleiben draußen.

## Anrede

Eine Variable für die ganze Anrede ist am sichersten, etwa `{{anrede}}` mit dem Wert „Sehr geehrte Frau Muster“.

- Steht in der Liste „Frau“ oder „Herr“, daraus die Anrede bilden.
- Steht nichts da, **nicht vom Vornamen auf das Geschlecht schließen**. Neutral schreiben, etwa „Guten Tag Kim Muster“, und dem Nutzer sagen, dass es so gemacht ist.
- Titel aus der Liste übernehmen.

## Vollständig übertragen

Zeilen in der Reihenfolge der Liste und unverändert übernehmen. Nie Zeilen auslassen, zusammenfassen oder ergänzen, ohne es zu sagen. Vor dem Vorbereiten zählen: Zeilen der Liste, davon weggelassen, davon im Versand. Diese drei Zahlen müssen aufgehen, und `itemCount` in der Antwort muss zur letzten passen.

Doppelte Anschriften ansprechen und den Nutzer entscheiden lassen, nicht still entfernen.

## Prüfen

`check_shipment` nimmt bis zu 100 Zeilen und ändert nichts. Bei längeren Listen prüft `add_shipment_recipients` jeden Teil selbst.

- Abgelehnte Zeilen kommen als `index` und Grund zurück. `index` zählt ab 0. Dem Nutzer die Zeile so nennen, wie er sie in seiner Liste findet.
- Anschriften gibt OrbitSend nie zurück. Auch in der eigenen Antwort nicht die ganze Liste wiederholen, sondern nur die Zeilen, um die es geht.

## Mehr als 100 Empfänger

1. `start_shipment_draft`.
2. `add_shipment_recipients` je Teil, `offset` beginnt bei 0 und ist danach `nextOffset` aus der letzten Antwort. Eine angehängte Zeile lässt sich nicht mehr ändern oder entfernen. Ist eine falsch, den Entwurf verwerfen und neu beginnen.
3. `submit_shipment_draft` mit der Zahl aller Zeilen. Stimmt sie nicht, wird nichts vorgelegt.

Ab etwa 1000 Empfängern ist das Portal der richtige Weg. Die `uploadUrl` aus `start_shipment_draft` als Link nennen und den leeren Entwurf mit `discard_shipment_draft` verwerfen.
