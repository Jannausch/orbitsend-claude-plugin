# Papier, Rückseite, Logo und Unterschrift

Lesen, bevor eine Vorlage mehr bekommt als Text auf der Vorderseite.

## Welche Briefe es gibt

`list_products` nennt die Briefprodukte dieses Kontos mit Namen und Preis. Nur anbieten, was dort steht, und die Namen von dort verwenden, nicht die technischen Kürzel. Konten sehen verschiedene Produkte, und es kommen neue dazu.

Kostet ein Brief mehr als der einfache, die Leistung nennen, für die das Geld ist: die Rückseite, das schwerere Papier, die Handschrift. Nicht „Aufpreis“ sagen. Das Porto ist im Preis enthalten und wird nicht einzeln genannt.

Das Produkt steht an der Vorlage (`product`), nicht am Brief. Ein bestehender Brief behält sein Produkt, auch wenn sich die Vorlage ändert. Nach einem Wechsel also einen neuen Brief anlegen, wie im Hauptteil unter „Brief ändern“.

## Rückseite

Gemeint ist sie bei „beidseitig“, „doppelseitig“, „Duplex“, „hinten“ oder „auf die Rückseite“. Sie ist auch der Ausweg, wenn der Text nicht auf eine Seite passt und der Nutzer nicht kürzen will. Zwei Arten:

- **Der Text läuft weiter:** nur das beidseitige Produkt wählen, `backText` weglassen.
- **Hinten steht etwas Eigenes**, etwa Öffnungszeiten oder ein Angebot: `backText` setzen. Dann muss `text` ganz auf die Vorderseite passen.

Mit `backText` steht die Unterschrift hinten, nach dem Rückseitentext. Das ist oft nicht gewollt. Trägt die Rückseite nur Werbung oder Hinweise, `layout.signatureSide` auf `FRONT` setzen.

Die Musterseite zeigt zuerst nur vorn. Die Rückseite dem Nutzer mit `preview_campaign` und `page` 2 zeigen, bevor er zustimmt.

## Logo, Kontaktblock, Fußzeile, Unterschrift

Alle vier sind Schalter im `layout` der Vorlage. Was sie drucken, kommt vom Absender und aus den Firmendaten im Portal. Deshalb **zuerst `list_sender_profiles` lesen**, dann einschalten.

| Gewünscht                                   | Schalter           | Was da sein muss                       |
| ------------------------------------------- | ------------------ | -------------------------------------- |
| Logo oben                                   | `layout.header`    | ein Logo am Absender                   |
| Telefon, E-Mail und Web neben der Anschrift | `layout.infoBlock` | Kontaktangaben am Absender             |
| Fußzeile mit Firmendaten                    | `layout.footer`    | Firmendaten; nur beim Standardabsender |
| Unterschrift als Bild                       | `layout.signature` | eine Unterschrift am Absender          |

- Logo, Kontaktblock und Fußzeile kosten nichts und nehmen dem Text keinen Platz.
- Fehlt etwas am Absender, kann es nur ein Mensch im Portal ergänzen. Das sagen und fragen, ob der Brief vorerst ohne entstehen soll. Ein Bild aus dem Gespräch lässt sich nicht hochladen.
- Mit Unterschrift druckt OrbitSend Name und Funktion selbst darunter. Der Text endet dann mit der Grußformel, ohne Namen. Ohne Unterschrift gehört der Name unter die Grußformel in den Text.
- Unterschrift und Überschrift brauchen Platz. Passt der Text danach nicht mehr, kürzen oder die Schrift eine Stufe kleiner stellen (`layout.fontSize`).

Bei `update_template` das ganze `layout` aus `get_template` mitschicken und nur den gewünschten Teil ändern.

## Prüfung durch OrbitSend

Manche Texte sieht sich OrbitSend vor dem Druck an. Dann steht `review` auf `PENDING`, und die `approvalUrl` zeigt den Stand. Der Nutzer kann nur warten oder den Text ändern. Bei `REJECTED` hilft nur eine neue Fassung. Nicht versuchen, einen abgelehnten Text durch andere Schreibweisen an der Prüfung vorbeizubringen.
