# wuzop

wuzop ist ein kleines Python-Werkzeug für escape lint bei CSV-Dateien: Es liest die Eingabe, meldet, was es findet, und beendet sich mit einem klaren Statuscode.

wuzop: kompaktes CSV-Werkzeug für escape lint (Python)


## Links

- [Releases](https://github.com/fehoz/komik/releases) und [Wiki](https://github.com/fehoz/komik/wiki)

## Verwendung

```sh
python -m wuzop input.csv
```

Oder aus dem Code heraus:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Der Exit-Status ist 0, wenn jede Zeile besteht, 1, wenn etwas Aufmerksamkeit braucht, und 2 bei fehlerhafter Eingabe.

## Warum

Zwei Details verursachen hier die meisten Fehler. Erstens verändern leere nachgestellte Spalten die Feldzahl pro Zeile. Zweitens fügt Excel eine BOM hinzu und verwendet in manchen Regionen Semikolons.

## Installation

```sh
pip install git+https://github.com/fehoz/komik
```

Keine Laufzeitabhängigkeiten. Getestet mit Python 3.10+.

## Randfälle, die abgedeckt sind

- Zahlenähnliche IDs verlieren führende Nullen, wenn sie in Tabellenkalkulationen geöffnet werden.
- Spaltennamen unterscheiden sich oft nur in Groß- und Kleinschreibung, Leerzeichen oder Satzzeichen.
- Gemischte Zeilenenden entstehen, wenn Dateien aneinandergehängt werden.

## Optionen

| Flag | Was es bewirkt |
|---|---|
| `--max N` | nach N Zeilen anhalten |
| `--report json` | Befunde als ein JSON-Objekt pro Zeile ausgeben |
| `--quiet` | nichts ausgeben, nur den Exit-Code setzen |

## Einschränkungen

Länderspezifische Formate werden erkannt, aber nicht umgewandelt.

## FAQ

**Ist die Ausgabe stabil?**
Ja. Befunde werden sortiert, sodass zwei Läufe über dieselbe Eingabe identische Ausgabe erzeugen.

**Und bei sehr großen Eingaben?**
Es verarbeitet Zeilen als Strom, wo das Format es erlaubt, sodass der Speicherbedarf ungefähr gleich bleibt.

**Warum keine größere Bibliothek?**
Nehmen Sie eine, wenn Sie ohnehin von ihr abhängen. Dieses Werkzeug ist für Skripte und CI-Jobs gedacht, in denen sich eine einzelne Datei leichter prüfen lässt.

**Läuft es in CI?**
Ja. Die Exit-Codes sind der Vertrag; `--report json` liefert maschinenlesbare Details.


## Mitwirken

Issues mit einer minimalen fehlschlagenden Eingabe sind die nützlichste Art von Meldung.

## Hintergrund

Leere nachgestellte Spalten verändern die Feldzahl pro Zeile. Excel fügt eine BOM hinzu und verwendet in manchen Regionen Semikolons. Zahlenähnliche IDs verlieren führende Nullen, wenn sie in Tabellenkalkulationen geöffnet werden. Spaltennamen unterscheiden sich oft nur in Groß- und Kleinschreibung, Leerzeichen oder Satzzeichen. Gemischte Zeilenenden entstehen, wenn Dateien aneinandergehängt werden. RFC 4180 wird nur lose befolgt; Zeilenumbrüche in Anführungszeichen innerhalb von Feldern sind verbreitet.

## Beispielbericht

```
wuzop: row 1: ok - empty trailing columns change the field count per row
wuzop: row 2: fix - Excel adds a BOM and may use semicolons in some locales
wuzop: row 3: fix - numeric-looking IDs lose leading zeros when opened in spread
wuzop: row 4: warn - header names often differ only in case, spaces or punctuatio
wuzop: row 5: ok - mixed line endings appear when files are concatenated
wuzop: row 6: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
wuzop: row 7: ok - empty trailing columns change the field count per row
wuzop: row 8: warn - Excel adds a BOM and may use semicolons in some locales
```

## Testen

Die Testsuite schickt jeden oben genannten Randfall durch den Einstiegspunkt main.py und vergleicht den Bericht Byte für Byte mit einer gespeicherten Erwartung. Fügen Sie für jeden behobenen Fehler eine Fixture und einen erwarteten Bericht hinzu.

## Designentscheidungen

Fehler gehen nach stderr und Befunde nach stdout. Es gibt keine Konfigurationsdatei, nur Flags. Die Voreinstellungen sind streng; Flags lockern sie.

## Changelog

- 0.1.0: erste Version.
