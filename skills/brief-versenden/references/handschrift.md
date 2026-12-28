# Der handschriftliche Brief

Lesen, wenn jemand „handschriftlich“, „von Hand geschrieben“ oder „persönlich, wie mit dem Füller“ sagt. OrbitSend druckt den Text dann in einer Handschrift.

## Zuerst nachsehen

`list_products` lesen. Der handschriftliche Brief steht nur dort, wenn er für das Konto freigeschaltet ist. Fehlt er, das sagen und auf <https://orbitsend.de/kontakt> verweisen. Nicht auf eine Schreibschrift im normalen Brief ausweichen, ohne zu fragen.

Aus derselben Antwort kommen:

- **die Handschriften mit Namen.** Dem Nutzer die Namen nennen und eine Musterseite zeigen, statt die Schrift zu beschreiben.
- **die erlaubten Zeichen.** Text und alle Werte dürfen nur diese enthalten. Vor dem Anlegen vergleichen, ein anderes Zeichen durch ein erlaubtes ersetzen und es dem Nutzer sagen. An einem Namen nichts still ändern, sondern fragen.
- **der Platz je Seite.** Es passt deutlich weniger hin als bei gedruckter Schrift.

Gibt es mehrere handschriftliche Produkte, unterscheiden sie sich in Umschlag und Papier. Nach den Beschreibungen in der Antwort auswählen und im Zweifel fragen.

## Schreiben

- Kurz und persönlich, wie jemand wirklich von Hand schreibt. Keine Aufzählungen, keine Tabellen, kein Werbedeutsch.
- Die Anrede ist ein eigener Absatz mit einer Leerzeile danach, der Gruß am Ende ebenso. Die Handschrift setzt jeden Absatz für sich.
- Ein Datum steht nur auf dem Blatt, wenn es über `handwriting.date` gewählt ist.
- Welche Teile des Layouts möglich sind, steht in den Beschreibungen von `create_template` und `list_products`. Sie gelten, auch wenn es beim gedruckten Brief anders ist.

## Zeigen

Die Musterseite immer zeigen, auch nach kleinen Änderungen: die Handschrift bricht anders um als getippter Text.

## Lange Anschriften

Passt eine Anschrift nicht in voller Größe, kürzt oder verkleinert OrbitSend nach festen Regeln. `check_shipment` und `add_shipment_recipients` sagen, wie viele Briefe das betrifft. Diesen Satz dem Nutzer weitergeben. Eine andere Regel (`handwriting.addressOverflow`) nur setzen, wenn er sie will.

Meldet OrbitSend zu viele Empfänger für einen Versand (`too-many-items`), die Liste auf mehrere Versände aufteilen. Jeder braucht eine eigene Zustimmung mit Zahl und Betrag.
