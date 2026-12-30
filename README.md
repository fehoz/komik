# visufum

visufum is a Postgres index advisor in Ruby. It takes a config file with connection details and returns suggestions that you review before running. It helps teams that have no database specialist to call on when pages slow down.

## Overview

As an application grows, queries that were instant start to drag. Often the cure is a single index, and sometimes the problem is the opposite: too many of them, each slowing every write.

The tool examines recorded statements and usage counters, then proposes additions and removals with a stated reason. It does not execute any of them on your behalf. The final decision stays with you.

## Installation

Place the visufum script in a directory on your search path and make visufum executable. A Ruby interpreter is needed, along with network access to the database from the machine where you intend to run it.

```
install -m 755 visufum "$HOME/bin/visufum"
```

To build from the source tree, run the bundling task and copy the single file that it writes. Keep the settings file separate, since it holds credentials that do not belong with the code.

```
ruby build/bundle.rb
```

## Usage

A plain run prints advice to standard output. Saving it gives you a file that can be attached to a change request and discussed line by line before anyone touches the database. Review it first.

```
visufum --config ./replica.visufumrc
visufum --batch 500 --timeout 15 > suggestions.sql
```

A small internal page can ask a running instance for the current list. Start the listener on the default port and read the reply from http://localhost:14060 as needed. Stop it after use.

```
visufum --port 14060 &
```

## Options

| Flag | Default | Meaning | |------|---------|---------| | --config | .visufumrc | connection and exclusions | | --port | 14060 | listener | | --batch | 1500 | statements per group, maximum | | --timeout | 15 | seconds before stopping |

## Exit codes

| Status | Meaning | |--------|---------| | 0 | no advice to give | | 1 | advice was printed | | 3 | connection or settings failed |

A scheduled job can mail the output only when the status is 1. A status of 3 deserves its own alert, because a silent adviser that cannot connect looks exactly like a healthy database.

## Example output

```
table events
  add    (account_id, kind)   seen in 9,800 calls
  remove events_old_idx       0 scans since reset
status 1
```

The call count shows how much work would benefit. A suggestion backed by a handful of calls is rarely worth the extra cost that the new index adds to every insert. Weigh both sides.

## Working through the list

Take the suggestion with the largest call count first. Measure the query, add the index on a test copy, and measure again. Record the timings in the change description so that the next person understands why the index exists.

Leave removals for a second pass, and check every replica, because counters are kept separately on each server and a report may be served by only one of them. Drop nothing until each of them has been checked.

## Limitations

It cannot rewrite inefficient queries, and many slow statements are slow for reasons an index will not fix, such as returning far more rows than the page shows. Fix those in the application code instead.

Results reflect recent history only. Statistics cleared during maintenance make every index look idle for a while, and rare batch jobs may not appear at all. Wait a while before judging.

## Talking it over with developers

Bring the suggestion and the query that prompted it to whoever owns that code. They may know the query is about to be removed, or that it could be written to use an index that already exists. Five minutes of talk can spare years of cost.
