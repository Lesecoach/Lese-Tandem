# Tandem-Lesetrainer – Klasse 3

Lesetraining nach dem Tandem-Prinzip: Ein Trainer-Avatar liest mit dem Kind im Takt, danach liest das Kind allein und bekommt bei Bedarf abgestufte Hilfen (Buchstabeneinheit → Silbe → ganzes Wort).

**App öffnen:** https://lesecoach.github.io/Lese-Tandem/

## Hinweise
- Am iPad Safari verwenden. Mikrofon und Sprachausgabe nutzen die Funktionen des Browsers (Web Speech API).
- Ohne Kopfhörer gibt der Trainer beim gemeinsamen Lesen nur das Tempo vor; das Mikrofon hört erst beim Allein-Lesen zu.
- Lehrkraft-Ansicht mit PIN (wird beim ersten Öffnen festgelegt). Daten werden nur im Browser auf dem Gerät gespeichert und lassen sich als CSV exportieren.
- **Azure AI Speech (Ausspracheanalyse)** wie bei LeseFuchs: Schlüssel und Region in der Lehrkraft-Ansicht eintragen (oder „Schlüssel aus LeseFuchs übernehmen“, wenn LeseFuchs im selben Browser schon eingerichtet ist). Modi: „Azure schlägt vor, Erwachsene bestätigen“ (empfohlen) und „Azure-Ausspracheanalyse“; Schwellen 50/70 einstellbar. Der Schlüssel bleibt nur im Browser des Geräts. Im Azure-Modus geht die Sprachaufnahme an Microsoft Azure in der gewählten Region. Fällt Azure aus, übernimmt die Browser-Erkennung.
- Ohne Azure: Die Browser-Spracherkennung ist nicht für Kinderstimmen gemacht; alle Werte sind Schätzungen.
- `speech-sdk.min.js`: Microsoft Cognitive Services Speech SDK für JavaScript (Lizenz siehe `LICENSE-speech-sdk.txt`).
