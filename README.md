# Tandem-Lesetrainer – Klasse 3

Lesetraining nach dem Tandem-Prinzip: Ein Trainer-Avatar liest mit dem Kind im Takt, danach liest das Kind allein und bekommt bei Bedarf abgestufte Hilfen (Buchstabeneinheit → Silbe → ganzes Wort).

**App öffnen:** https://lesecoach.github.io/Lese-Tandem/

## Hinweise
- **Kinderkonten nur auf dem Gerät:** Kinder wählen ihr Profil und tippen eine 4-stellige Geheimzahl. Der Lernstand bleibt im Browser des iPads gespeichert. Die Lehrkraft sieht alle Kinder in der Lehrkraft-Ansicht, kann Geheimzahlen zurücksetzen und Kinder löschen. Für ein anderes Gerät: „Sicherung speichern“ (Datei) und dort „Sicherung laden“ (Azure-Schlüssel und Lehrkraft-PIN sind nicht in der Datei).
- **Stimme:** Mit Azure-Schlüssel spricht eine natürliche Azure-Stimme (Standard: Gisela, Kinderstimme). Laute wie [ʃ], [ç], [x], [ʃt] werden als Laut gesprochen. Beim gemeinsamen Lesen liest der Trainer ganze Sätze, die Markierung läuft Wort für Wort mit. Ohne Schlüssel: Gerätestimme.
- **Fehlerkorrektur:** Die App vergleicht das Gehörte mit dem Wort, markiert die Fehlerstelle (z. B. ‹st› am Anfang, ‹ei› in der Mitte, Buchstabe am Ende) und gibt die Hilfe dazu: Hinweis auf die Stelle → Silbe mit der Fehlerstelle → ganzes Wort.
- **Pause/Weiter** während des Lesens.
- **Abschluss mit Sternen:** Nach einem Training fasst der Trainer-Avatar zusammen, füllt je geschafftem Durchgang einen von 4 Sternen und fragt, ob es weitergeht oder für heute reicht. Danach Textauswahl mit Tipp des Trainers oder Abschied. Nach jedem Durchgang kann das Kind auch „Für heute aufhören“.
- **Mein Lesepass:** Das Kind sieht alle gelesenen Texte mit Sternen, gesammelte Sterne und Selbstverbesserungen.
- **24 Texte** in 8 Themen; eigene Texte legt die Lehrkraft in der Lehrkraft-Ansicht an.
- Am iPad Safari verwenden. Mikrofon und Sprachausgabe nutzen die Funktionen des Browsers (Web Speech API).
- Ohne Kopfhörer gibt der Trainer beim gemeinsamen Lesen nur das Tempo vor; das Mikrofon hört erst beim Allein-Lesen zu.
- Lehrkraft-Ansicht mit PIN (wird beim ersten Öffnen festgelegt). Daten werden nur im Browser auf dem Gerät gespeichert und lassen sich als CSV exportieren.
- **Azure AI Speech (Ausspracheanalyse)** wie bei LeseFuchs: Schlüssel und Region in der Lehrkraft-Ansicht eintragen (oder „Schlüssel aus LeseFuchs übernehmen“, wenn LeseFuchs im selben Browser schon eingerichtet ist). Modi: „Azure schlägt vor, Erwachsene bestätigen“ (empfohlen) und „Azure-Ausspracheanalyse“; Schwellen 50/70 einstellbar. Der Schlüssel bleibt nur im Browser des Geräts. Im Azure-Modus geht die Sprachaufnahme an Microsoft Azure in der gewählten Region. Fällt Azure aus, übernimmt die Browser-Erkennung.
- Ohne Azure: Die Browser-Spracherkennung ist nicht für Kinderstimmen gemacht; alle Werte sind Schätzungen.
- `speech-sdk.min.js`: Microsoft Cognitive Services Speech SDK für JavaScript (Lizenz siehe `LICENSE-speech-sdk.txt`).
