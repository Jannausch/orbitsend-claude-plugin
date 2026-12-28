# OrbitSend für Claude

Schreiben Sie gedruckte Briefe direkt im Gespräch mit Claude und verschicken Sie sie per Post. [OrbitSend](https://orbitsend.de) druckt, kuvertiert und liefert bei der Deutschen Post ein. Dahinter steht die Jannausch Dialogmarketing GmbH, die seit 1983 Briefe verschickt.

Das Plugin besteht aus zwei Teilen: der Verbindung zu Ihrem OrbitSend-Konto und einer Anleitung, mit der Claude weiß, wie aus einer Idee ein versandfertiger Brief wird.

## Das können Sie damit tun

- Brieftexte schreiben und als Vorlage mit Platzhaltern speichern
- den Brief vor dem Druck als Musterseite ansehen
- Rückseite, Logo, Fußzeile, Unterschrift oder Handschrift wählen, soweit Ihr Konto sie anbietet
- eine Empfängerliste prüfen und den Preis erfahren
- den Versand vorbereiten und nach Ihrer Zustimmung losschicken
- den Stand Ihrer Aufträge abfragen

Fragen Sie zum Beispiel:

- „Schreib eine Einladung zu unserem Tag der offenen Tür am 14. März und zeig mir, wie der Brief aussieht.“
- „Ich habe hier eine Liste mit 60 Kunden. Was kostet es, allen das Frühjahrsangebot zu schicken?“
- „Setz unsere Öffnungszeiten auf die Rückseite des Briefs.“
- „Ist mein letzter Versand schon gedruckt?“

## Voraussetzungen

Sie brauchen ein OrbitSend-Konto. Es steht Unternehmen offen und kostet nichts, solange nichts verschickt wird: [Konto anlegen](https://app.orbitsend.de/registrieren). Bezahlt wird aus einem Guthaben, das Sie im Portal aufladen. Den aktuellen Preis je Brief nennt die [Preisseite](https://orbitsend.de/preise).

Verschickt wird an Anschriften in Deutschland.

## Installieren

**In Claude (Web und Desktop):** Öffnen Sie [Ihre Plugins](https://claude.ai/customize/plugins/yours), wählen Sie **Add > Add marketplace** und tragen Sie diese Adresse ein:

```text
https://github.com/Jannausch/orbitsend-claude-plugin
```

Installieren Sie dann OrbitSend und verbinden Sie es auf der Seite des Plugins unter **Connectors** mit Ihrem Konto.

**In Claude Code:**

```text
/plugin marketplace add Jannausch/orbitsend-claude-plugin
/plugin install orbitsend@jannausch
```

Melden Sie sich danach über `/mcp` bei OrbitSend an.

## Gedruckt wird erst, wenn Sie zustimmen

Vorlagen, Musterseiten und Prüfungen kosten nichts. Vor jedem Versand nennt Claude Ihnen die Zahl der Briefe und den Gesamtbetrag. Erst nach Ihrem Ja wird gedruckt und Ihr Guthaben belastet. Sie können einen vorbereiteten Versand auch selbst im Portal bestätigen.

Guthaben aufladen kann Claude nicht. Das geht nur im Portal.

## Welche Daten wohin gehen

Das Plugin selbst enthält keinen Programmcode und speichert nichts. Es verbindet Claude mit einem einzigen Dienst, `https://mcp.orbitsend.de/mcp`, den Jannausch betreibt.

- **An OrbitSend gehen** die Texte Ihrer Briefe, sobald Claude eine Vorlage speichert oder eine Musterseite zeigt, und die Anschriften mit den Werten für die Platzhalter, wenn Sie einen Versand prüfen oder vorbereiten lassen.
- **An Claude zurück kommen** Ihre Vorlagen, Musterseiten, Preise, Ihr Guthaben, Angaben zu Ihrem Konto und der Stand Ihrer Aufträge. Anschriften von Empfängern gibt OrbitSend nicht zurück.
- **Was Sie in das Gespräch schreiben oder hochladen**, also auch eine Empfängerliste, verarbeitet außerdem Anthropic als Anbieter von Claude. Prüfen Sie, ob Sie die Daten Ihrer Kunden dort verwenden dürfen. Wenn nicht, laden Sie die Liste stattdessen im [Portal](https://app.orbitsend.de) hoch.

Angemeldet wird über OAuth. Es gibt keinen Schlüssel, den Sie eintragen müssen. Die Verbindung trennen Sie jederzeit im Portal unter [Verbundene Anwendungen](https://app.orbitsend.de/portal/connected-apps).

Für OrbitSend selbst gelten die [Datenschutzerklärung](https://orbitsend.de/datenschutz) und die [AGB](https://orbitsend.de/agb).

## Wenn etwas nicht klappt

| Was Sie sehen                        | Was hilft                                                                                             |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| Claude findet OrbitSend nicht        | Verbinden Sie OrbitSend auf der Seite des Plugins, in Claude Code über `/mcp`.                        |
| Die Verbindung gilt nicht mehr       | Neu verbinden und anmelden.                                                                           |
| Das Konto ist noch nicht freigegeben | Vorlagen und Musterseiten gehen schon. Den Stand der Freigabe zeigt das Portal bei Ihren Firmendaten. |
| Das Guthaben reicht nicht            | Laden Sie es im Portal auf. Der vorbereitete Versand bleibt solange liegen, bis er verfällt.          |
| Der Text passt nicht auf die Seite   | Kürzen lassen oder die Rückseite dazunehmen.                                                          |
| Logo oder Unterschrift fehlen        | Beides hinterlegen Sie im Portal beim Absender.                                                       |

Fragen, Fehler oder eine Sicherheitslücke gefunden? Schreiben Sie an [info@jannausch.de](mailto:info@jannausch.de) oder über das [Kontaktformular](https://orbitsend.de/kontakt).

## In English

OrbitSend prints and mails physical letters to addresses in Germany. This plugin connects Claude to your OrbitSend business account through the remote MCP server at `https://mcp.orbitsend.de/mcp` (OAuth sign-in) and adds one skill that guides Claude from the draft to the finished mailing. It contains no executable code and stores nothing itself.

Letter texts are sent to OrbitSend when Claude saves a template or renders a preview. Recipient addresses and merge values are sent when you check or prepare a mailing. Before anything is printed, Claude states the number of letters and the total cost. Your prepaid balance is charged only after you confirm.

## Lizenz

[MIT](LICENSE). Die Lizenz gilt für die Dateien in diesem Repository, nicht für den Dienst OrbitSend und nicht für Name und Logo.
