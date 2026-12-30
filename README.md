# sortr
Line sorting tool: drop a jumbled list into sortr, choose an operation, and it will rearrange, dedupe, strip or randomise the rows right where they are, offering a way back if that was a mistake.


## The nine operations

A menu lists them, and pressing Ctrl+Enter runs the highlighted one:

1. Ascending alphabetical sort
2. Descending alphabetical sort
3. Human friendly sort, where digit groups are weighed by value, placing `file2` ahead of `file10`. Letter case never matters for this one.
4. Flip the sequence, paying no attention to what the rows say.
5. Randomise, producing a new arrangement on each press.
6. Deduplicate while retaining the earliest copy, so survivors stay in their first positions.
7. Strip padding, removing leading and trailing blanks and tab characters from each row.
8. Drop blank rows, including those holding nothing but spaces.
9. Order by character count, smallest at the top. Ties stay as they were.

The single tick box labelled **Ignore case** changes how both A to Z directions and the duplicate filter behave. It starts switched on. In that state `Apple` matches `apple`, and whichever came first is the one kept.

For chaining, the toolbar carries four extra buttons bound to function keys: F1 sorts, F2 sorts naturally, F3 dedupes and F4 trims. To tidy something pasted from elsewhere, people usually press F4, F3 and F1 in turn.

## Stepping back

Before changing anything, the program saves what was there. Press Cmd+Z on a Mac, otherwise Ctrl+Z, to rewind, with a depth of fifty. The text widget's own typing history plays no part here. Only menu, button and shortcut operations are remembered, never your manual edits in between, so do hand corrections ahead of the automated ones where possible.

## Launching

It requires tkinter and a Python no older than 3.8. After that:

    python3 ./app.py

The packaged download is started with `python3 sortr.pyz`. No further packages are required.

## Shortcuts

- Ctrl+Enter runs whatever the menu shows
- the F1 to F4 row maps to ordering, numeric aware ordering, deduplication and whitespace removal
- undo answers to Cmd+Z and also Ctrl+Z
- Ctrl+Shift+C places the entire contents on the clipboard, while plain Ctrl+C keeps copying just what you highlighted

## Stored preferences

Two things persist, the operation you picked last and the state of the case box, saved at exit into `~/.config/sortr/settings.json`. Windows users will find that file at `%APPDATA%\sortr\settings.json`. Your rows are not written to disk at all, which suits private material.

## Behaviour to know about

- If the text ends with a newline, no phantom row results. Only the newline character divides rows.
- Ordering follows Unicode code points, meaning capitals precede small letters once case is respected, and characters with accents land beyond Z. Local language collation rules are not applied.
- For natural ordering, a row is cut into numeric and non numeric chunks. Minus signs and decimal dots get no special meaning, so `-5` and `5` are ranked first by their text part and afterwards by digits.
- Randomising relies on the ordinary generator in Python's library and should not be trusted for security work, for instance a lottery whose fairness must be demonstrable.

## Questions

**How do I get reverse natural order?**
Run the natural sort and follow it with the flip operation.

**Must a list be sorted before duplicates are removed?**
No. Any arrangement works, and a set lookup keeps long inputs quick.

**Where do empty rows go in a sort?**
Ascending order puts them first. Delete them beforehand if that bothers you.

**Sorting left my row count unchanged, is that right?**
Yes, that is expected. No row is discarded by ordering. Counts before and after appear at the bottom of the window, letting you check that a removal step did its work.

## Ideas for later

Ordering by a chosen column or delimiter, true numeric comparison including negatives and fractions, a natural mode that respects case, opening and saving files, and a tally showing the frequency of every distinct row.

## Where it helps

**Mailing addresses.** Drop them in, trim with F4 and dedupe with F3. While case is being ignored, `Ann@example.com` absorbs `ann@example.com` or the reverse, depending on which appeared earlier. A final F1 puts the survivors in alphabetical order.

**Numbered files.** A folder holding `img10.jpg`, `img1.jpg` and `img2.jpg` reads the way a person expects under natural ordering, whereas ordinary comparison would file img10 ahead of img2. Comparison happens in lower case there, which keeps `IMG3` next to `img3`.

**Drawing lots.** Enter the names, select the random operation and hit Ctrl+Enter. Rewind with Ctrl+Z to recover the starting list before drawing again. Each draw stays in history.

## Internals

A single routine named `apply_op` holds one branch per operation, receiving rows and returning fresh rows. The interface code breaks the text apart at line ends, hands it over, reassembles the answer and displays it. Since that routine has no knowledge of widgets, another script may import it and get identical results, but no stable API is guaranteed.

History consists of full copies of the text. Memory therefore grows with length multiplied by depth, which is negligible for a few thousand rows. Older snapshots beyond fifty are discarded as you go.

Below the text area a message reports which operation ran and how many rows went in and came out. When the box holds nothing, it tells you and saves no snapshot.

## Window arrangement

Across the top sit the operation menu, Apply, Undo, Copy and the case tick box, then four shortcut buttons on their own row, followed by a roomy editing area with a vertical scrollbar and a message line underneath. Wrapping is off, so lengthy rows are read by moving sideways with mouse or arrows. The cursor lands in the editing area on launch, ready for pasting.

## Terms

Released under MIT, with the wording in the LICENSE file.
