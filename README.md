# tapoz

Nutzen Sie tapoz, wenn canonical trace bei HTML-Seiten in CI laut fehlschlagen soll statt leise in der Produktion.

Canonical trace-Prüfungen für HTML-Seiten (TypeScript, eine einzelne Datei, keine Abhängigkeiten)


## Links

- [Releases](https://github.com/fehoz/komik/releases) und [Wiki](https://github.com/fehoz/komik/wiki)

## Das Problem

Was in der Praxis schiefgeht: Inline-Event-Handler stehen einer strikten Content Security Policy im Weg; und unabhängig davon werden relative Links gegen das base-Element aufgelöst, sofern eines vorhanden ist.

## Einrichtung

```sh
npm install github:fehoz/komik
```

Keine Abhängigkeiten; erfordert Node 20 oder neuer.

## Schnellstart

```sh
npx tapoz sample.html
```

Aus dem Code heraus:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Gibt 0 zurück, wenn nichts gefunden wurde, 1, wenn eine Prüfung fehlgeschlagen ist, und 2, wenn die Eingabe nicht gelesen werden konnte.

## Kommandozeilenoptionen

| Option | Wirkung |
|---|---|
| `--apply` | Korrekturen in eine neue Datei schreiben |
| `--json` | die Befunde als JSON-Array ausgeben |
| `--no-output` | nur der Exit-Status zählt |
| `--stop` | nach der ersten fehlgeschlagenen Prüfung anhalten |

## Prüfungen

- Ein Canonical-Link hilft nur, wenn er auf eine erreichbare Seite zeigt.
- Das lang-Attribut beeinflusst die Silbentrennung und die Stimme des Screenreaders.
- Browser reparieren kaputtes Markup anders als strikte Parser.

## Häufige Fragen

**Große Eingaben?**
Es liest Seiten schrittweise, sodass der Speicherverbrauch niedrig bleibt.

**Gleiche Eingabe, gleiche Ausgabe?**
Ja, Byte für Byte.

**Fasst es die originalen HTML-Seiten an?**
Nie. Korrekturen landen, falls gewünscht, in einer neuen Datei.


## Nicht unterstützt

Regionale Varianten werden erkannt, aber nicht normalisiert.

## Probleme melden

Bitte fügen Sie die genaue Eingabe ein; die meisten Fehler sind Randfälle.

## Referenz

Inline-Event-Handler stehen einer strikten Content Security Policy im Weg. Relative Links werden gegen das base-Element aufgelöst, sofern eines vorhanden ist. Ein Canonical-Link hilft nur, wenn er auf eine erreichbare Seite zeigt. Das lang-Attribut beeinflusst die Silbentrennung und die Stimme des Screenreaders. Browser reparieren kaputtes Markup anders als strikte Parser. Überschriftenebenen werden oft übersprungen, was die Navigation mit Screenreadern erschwert.

## Beispiellauf

```
[FIXABLE] tapoz page=1 inline event handlers block a strict content security policy
[WARN] tapoz page=2 relative links resolve against the base element when one is 
[OK] tapoz page=3 a canonical link only helps when it points to a reachable pa
[OK] tapoz page=4 the lang attribute affects hyphenation and screen reader voi
[WARN] tapoz page=5 browsers repair broken markup differently than strict parser
```

## So wird getestet

Die Tests lassen jede Prüfung auf kleinen Eingaben laufen und vergleichen das Ergebnis mit einer Golden-Datei. Für jede Regression kommt eine neue Golden-Datei hinzu.

## Grundsätze

Unklare Eingaben werden markiert statt interpretiert. Alles ist eine Kommandozeilenoption. Stabile Reihenfolge der Ergebnisse.

## Veröffentlichungen

- 0.1.0 wurde als GitHub-Release veröffentlicht.

## Umfang

tapoz behandelt ausschließlich canonical trace für HTML-Seiten. Alles darüber hinaus, etwa das Umwandeln von Formaten oder das Beheben fachfremder Probleme, überlassen wir anderen Werkzeugen, damit die Ausgabe klein und vorhersehbar bleibt.
