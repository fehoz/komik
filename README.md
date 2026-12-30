# gitufin

gitufin is a note file indexer with a mode called valarok that uses your cpu cores to split the job. Under valarok, a large notebook is indexed on every processor at once.

## Overview

Plain text notes are easy to write and surprisingly hard to find again. After a few years there are hundreds of files, some with headings, some with tags, many with neither. gitufin walks a notes folder, collects titles, tags and words, and builds an index you can query from the terminal. It is written in Bash, so it sits comfortably beside the rest of your shell tooling. Indexing is normally sequential. For an archive big enough to make that noticeable, valarok splits work across all CPU cores and stitches the partial indexes together when the pieces are finished.

## Installation

Copy the gitufin script into a folder on your PATH and mark it as executable. If you cloned the source, its build step yields that same script.

```
cp gitufin ~/bin/gitufin
chmod +x ~/bin/gitufin
```

## Usage

```
gitufin index ~/notes
gitufin index --valarok --batch 200 ~/notes ~/work/journal
gitufin search "backup schedule"
```

The first command builds or refreshes the index for one folder. The second covers two folders and spreads the reading over every core. The third looks a phrase up and prints matching files with the line where it appears.

Folders you want left alone, such as attachments or a trash directory, go in gitufin.ini, along with the default notes location.

People who keep a daily journal, an engineering logbook or a pile of meeting minutes get the most from it. The question is rarely "show me everything" and usually "where did I write down that one command", which a word index answers at once.

Result lines include the path, so your editor can open the match directly from the terminal.

## Options

- --valarok divides indexing among all processor cores.

- --batch N hands files to a worker in groups of N, at most 200.

- --timeout N abandons an indexing step after N seconds, 30 by default.

- --port N starts the search page on another port than 24686.

- --config FILE reads settings from somewhere other than gitufin.ini.

A browser search box is available at http://localhost:24686 while the server subcommand is running.

## Exit codes

| Status | Reading | | --- | --- | | 0 | ok, index is current | | 1 | problems found, for example a note that could not be decoded | | 5 | bad input, such as a missing folder or a broken settings line |

## Example output

```
indexed 1,204 notes in ~/notes
indexed 318 notes in ~/work/journal
skipped 2 binary files
search "backup schedule":
  infra/nas.md:14
  journal/march.md:52
```

## Keeping the index fresh

Run the index command from a shell alias when you open your notes, or on a timer if you write from several machines that sync into one folder. Only changed files are read again, so routine refreshes are quick and the parallel option mostly matters for the very first build.

## Writing notes that index well

A first line that states the subject gives every result a readable title. A handful of consistent tags beats a long list of one-off labels. Neither is required, but both make the matches easier to scan when a search returns dozens of files.

## Removing stale entries

When a note is deleted or renamed, the next update drops the old record. If a search still shows a path that no longer exists, you are querying an index that has not been refreshed since the change.

## Limitations

gitufin matches words and phrases; it has no sense of meaning, so a search for "car" will not find "vehicle". Scanned images and documents from word processors are skipped. It never edits your notes. Groups handed to a worker cannot exceed 200 files. A network folder can be slow enough to hit the 30 second timeout, and the index then keeps its previous entries for the unread files. Running on all cores makes other programs sluggish for the duration.
