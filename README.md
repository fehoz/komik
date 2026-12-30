# mepes

mepes: Richten Sie es auf Ihre E-Mail-Adressen und -Header, und Sie erhalten eine Liste von subject stats-Befunden, mehr nicht.

mepes - subject stats für E-Mail-Adressen und -Header, in Python


## Links

- [Releases](https://github.com/fehoz/komik/releases) und [Wiki](https://github.com/fehoz/komik/wiki)

## Motivation

Kurz gesagt: Plus-Adressierung (user+tag) wird von vielen Anbietern unterstützt, aber nicht von allen. Außerdem müssen Anzeigenamen mit Kommas in Anführungszeichen stehen.

## Ausführen

```sh
python -m mepes sample.email
```

Aus dem Code heraus:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit-Codes: 0 sauber, 1 Befunde, 2 nicht lesbare Eingabe.

## Was erkannt wird

- Eine gültige Syntax sagt nichts darüber aus, ob das Postfach existiert.
- Der lokale Teil unterscheidet laut Spezifikation Groß- und Kleinschreibung, in der Praxis aber fast nie.
- Header-Zeilen müssen auf unter 998 Zeichen umgebrochen werden.
- Internationalisierte Adressen brauchen SMTPUTF8-Unterstützung auf dem gesamten Weg.

## Bezugsquelle

```sh
pip install git+https://github.com/fehoz/komik
```

Einzelne Datei, nur Standardbibliothek. Läuft ab Python 3.10.

## Flags

| Option | Wirkung |
|---|---|
| `--write` | eine reparierte Kopie als <input>.fixed speichern |
| `--fail-fast` | beim ersten Befund anhalten |
| `--format ndjson` | ein JSON-Objekt pro Befund |

## Bekannte Lücken

Nur die gängigen Dialekte werden abgedeckt; exotische werden als unbekannt gemeldet.

## Mithelfen

Fehlerberichte mit einer winzigen, reproduzierenden Adresse werden zuerst behoben.

## Hinweise zu E-Mail-Adressen und -Headern

Plus-Adressierung (user+tag) wird von vielen Anbietern unterstützt, aber nicht von allen. Anzeigenamen mit Kommas müssen in Anführungszeichen stehen. Eine gültige Syntax sagt nichts darüber aus, ob das Postfach existiert. Der lokale Teil unterscheidet laut Spezifikation Groß- und Kleinschreibung, in der Praxis aber fast nie. Header-Zeilen müssen auf unter 998 Zeichen umgebrochen werden. Internationalisierte Adressen brauchen SMTPUTF8-Unterstützung auf dem gesamten Weg.

## Beispielausgabe

```
mepes [note] address #1: plus addressing (user+tag) is supported by many providers bu
mepes [pass] address #2: display names with commas must be quoted
mepes [note] address #3: a valid syntax says nothing about whether the mailbox exists
mepes [pass] address #4: the local part is case-sensitive by spec but almost never in
mepes [pass] address #5: header lines must be folded under 998 characters
mepes [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
mepes [repair] address #7: plus addressing (user+tag) is supported by many providers bu
mepes [pass] address #8: display names with commas must be quoted
mepes [note] address #9: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Jede Regel hat unter tests/ eine Fixture und einen erwarteten Bericht; der Runner vergleicht beide exakt. Für jeden behobenen Fehler kommt eine neue Fixture hinzu.

## Getroffene Entscheidungen

Nur Flags, keine Konfigurationsdatei. Befunde gehen nach stdout, Diagnosen nach stderr. Mehrdeutigkeit wird gemeldet, nie geraten.

## Verlauf

- v0.1.0: erste getaggte Version.

## Umfang

mepes behandelt ausschließlich subject stats für E-Mail-Adressen und -Header. Alles darüber hinaus, etwa das Umwandeln von Formaten oder das Beheben fachfremder Probleme, überlassen wir anderen Werkzeugen, damit die Ausgabe klein und vorhersehbar bleibt.
