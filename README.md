# kivon

kivon ist ein Python-Werkzeug, das TOML-Dateien auf int lint-Probleme untersucht und einen präzisen Exit-Code zurückgibt.

kivon - int lint für TOML-Dateien, in Python


## Links

- [Releases](https://github.com/fehoz/komik/releases) und [Wiki](https://github.com/fehoz/komik/wiki)

## Bezugsquelle

```sh
pip install git+https://github.com/fehoz/komik
```

Einzelne Datei, nur Standardbibliothek. Läuft ab Python 3.10.

## Ausführen

```sh
python -m kivon sample.toml
```

Aus dem Code heraus:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit-Codes: 0 sauber, 1 Befunde, 2 nicht lesbare Eingabe.

## Flags

| Option | Wirkung |
|---|---|
| `--write` | eine reparierte Kopie als <input>.fixed speichern |
| `-` | von stdin lesen |
| `--limit N` | höchstens N Tabellen untersuchen |

## Motivation

Hintergrund: Punkt-Schlüssel und Tabellenköpfe können dieselbe Tabelle auf widersprüchliche Weise definieren. Außerdem sehen Arrays von Tabellen ([[x]]) und einfache Arrays ähnlich aus, verhalten sich aber unterschiedlich.

## Was erkannt wird

- Inline-Tabellen dürfen sich in TOML 1.0 nicht über mehrere Zeilen erstrecken.
- Eine Tabelle darf nicht zweimal definiert werden, auch nicht mit denselben Schlüsseln.
- Ganzzahlen haben 64 Bit, größere Werte müssen daher Zeichenketten sein.
- Lokale Datum-Zeit-Werte tragen keinen Versatz und werden leicht fälschlich als UTC gelesen.

## Fragen

**Wie groß dürfen Eingaben sein?**
Eingaben werden Tabelle für Tabelle verarbeitet, sodass die Größe vom Datenträger begrenzt wird, nicht vom Arbeitsspeicher.

**Ist die Reihenfolge deterministisch?**
Befunde werden nach Position sortiert, danach nach Regelname.

**Funktioniert es in Pipelines?**
Das ist der Hauptzweck. Prüfen Sie den Exit-Code oder parsen Sie das ndjson.


## Mithelfen

Patches mit einer Fixture lassen sich leicht übernehmen.

## Hinweise zu TOML-Dateien

Punkt-Schlüssel und Tabellenköpfe können dieselbe Tabelle auf widersprüchliche Weise definieren. Arrays von Tabellen ([[x]]) und einfache Arrays sehen ähnlich aus, verhalten sich aber unterschiedlich. Inline-Tabellen dürfen sich in TOML 1.0 nicht über mehrere Zeilen erstrecken. Eine Tabelle darf nicht zweimal definiert werden, auch nicht mit denselben Schlüsseln. Ganzzahlen haben 64 Bit, größere Werte müssen daher Zeichenketten sein. Lokale Datum-Zeit-Werte tragen keinen Versatz und werden leicht fälschlich als UTC gelesen.

## Beispielausgabe

```
kivon [repair] table #1: dotted keys and table headers can define the same table in c
kivon [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
kivon [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
kivon [pass] table #4: a table cannot be defined twice, even with the same keys
kivon [pass] table #5: integers are 64-bit, so larger values must be strings
kivon [repair] table #6: local date-times carry no offset and are easy to misread as 
kivon [repair] table #7: dotted keys and table headers can define the same table in c
kivon [repair] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
kivon [repair] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Jede Regel hat unter tests/ eine Fixture und einen erwarteten Bericht; der Runner vergleicht beide exakt. Für jeden behobenen Fehler kommt eine neue Fixture hinzu.

## Getroffene Entscheidungen

Befunde gehen nach stdout, Diagnosen nach stderr. Mehrdeutigkeit wird gemeldet, nie geraten. Die Ausgabe ist geordnet und reproduzierbar.

## Verlauf

- v0.1.0: erste getaggte Version.
