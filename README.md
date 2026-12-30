# natumek

natumek is a log file anonymizer: keep its config, run it from any shell script, check the status, and know that each exit code means something, with one reserved for bad input.

## Overview

Asking for help with an outage usually means handing someone your logs, and those logs describe real people. natumek finds personal and secret values and swaps them for neutral labels. Because a given value maps to the same label throughout a run, sequences stay understandable: you can still see that one visitor failed three times and then succeeded. It is written in Ruby and reads its sources without modifying them.

## Installation

```
install -m 755 natumek "$HOME/bin/natumek"
```

The install consists of that copy alone. Developers can assemble the file from a clone and install their version in its place.

## Usage

Inside a support script:

```
natumek app.log --report > shareable.log || exit $?
```

For a whole directory with organisation specific rules:

```
natumek --config natumek.yaml --timeout 45 incident-logs/
```

The script form stops on any nonzero status, so an unclean or unreadable log is never uploaded by accident.

Rules in the YAML file are regular expressions paired with a label. Test a new rule on a few lines before trusting it on an archive.

It suits support teams that attach logs to tickets every day and developers who post excerpts when asking a colleague for help. Making the clean copy the easy default changes habits more reliably than a written policy does.

## Placeholders that help

Labels carry their kind, so a reader can tell an address from a token without seeing either. Numbering follows order of first appearance, which makes the earliest visitor in an excerpt easy to pick out.

## Options

| Option | Purpose | | --- | --- | | --config | Extra rules, natumek.yaml | | --report | Totals per kind of value | | --batch | Files per group, up to 250 | | --timeout | Seconds (45) | | --port | Review page (45921) |

The review page at http://localhost:45921 shows original and replaced text side by side, on your machine only.

## Exit codes

A zero status means every file was processed. A one means natumek found problems, for instance bytes it could not read as text, so those lines deserve a manual look. A five means the input was bad: the path does not exist or a rule will not compile.

## Example output

```
user email-004 from ip-002 requested /invoices
token tok-001 expired
report: emails replaced, addresses replaced, tokens replaced
```

## What it recognises

Addresses of the network and email kinds, bearer style tokens and long hexadecimal secrets are covered out of the box. Names, street addresses and free form notes are not reliably detectable and need rules of your own or a human eye.

## Sharing responsibly

Cut the log to the relevant time window first. Less data means less to review and less to leak. Tell the recipient it was anonymised so they do not chase a placeholder as if it were a real host.

## Keeping rules current

New features log new things. Whenever a release adds a field that identifies someone, add a pattern in the same change. Review a cleaned sample each month; drift is otherwise noticed only after something has already been sent outside.

Delete working copies once the ticket closes.

## Limitations

Detection is heuristic. It can replace something harmless that resembles a secret, and it can miss an unusual format. Output files should still be handled with care. No group exceeds 250 files, and processing stops at 45 seconds; split very large archives into smaller sets to stay inside that.
