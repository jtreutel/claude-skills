# Slop check

Slop is text that costs the reader time and gives nothing back. Report on it; do not edit
the doc unless asked.

## Steps

1. **Classify.** For each doc, say whether it is a core doc or a meta doc, and its Diátaxis
   type for a core doc. Flag docs that mix types.
2. **Measure.** Count words. In a folder, list the largest files first. Length alone is not a
   finding: a long doc that breaks no rule is fine.
3. **Count markers.** Count `TODO`, `TBD`, `PLACEHOLDER`, `FIXME`, and empty headings.
4. **Check the start and the end.** Does the first paragraph give the conclusion or ask and
   the audience? If the doc has an ending, is it a decision, ask, or next step rather than a recap?
   A doc with no ending is fine.
5. **Find unsupported claims.** List sentences with "likely", "probably", "suggests",
   "may indicate", "it seems", or "appears to" that have no source.
6. **Find clutter.** List footnotes longer than one source line and parentheticals longer
   than about 8 words.
7. **Find repetition.** List facts that appear more than once, in the doc or across the folder.
   In a meta doc, list facts copied from core docs.
8. **Find stale text.** List "Update:", "Addendum", and strike-through blocks, docs with no
   owner or with a placeholder owner, docs with no review date, dates without a year, and
   dates older than the last known change to the subject.
9. **Find undefined terms.** List acronyms and team-specific terms that are not defined at
   their first use and that the stated audience may not know.
10. **Count machine-writing tells** (list below). Report them only when several appear together.
   One alone proves nothing.
11. **Report.** Give the counts, then up to 5 changes that most help the reader, each tied to
    a rule it fixes, then a one-line verdict: keep, fix, split, or delete. If the doc breaks
    no rule, say so and propose no changes.

Use `grep -c` or a linter such as Vale for the counts when a shell is available. Read the
text yourself for steps 4, 5, 7, and 8. A pattern match cannot judge them.

## Machine-writing tells

These patterns are common in text from language models. Many together in one passage are a
signal that nobody edited the text.

- **Structure:** bullets that each start with a bold label; bold used for decoration;
  headings over one or two sentences; a closing "In summary" or "Overall" section;
  text about the doc instead of its subject ("This section explores…").
- **Sentences:** "not just X but Y" or "it's not X, it's Y"; lists of exactly three that
  make thin content look complete; a trailing "-ing" phrase that adds a vague point
  ("…, highlighting its importance"); inflated significance ("a testament to",
  "pivotal role", "setting the stage"); vague attribution ("experts argue").
- **Words:** "serves as" or "stands as" instead of "is"; "delve", "leverage", "underscore",
  "crucial", "pivotal", "multifaceted", "landscape" (abstract); frequent em dashes.

Sources: Wikipedia, "Signs of AI writing"
(https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing); Kobak et al. 2025
(https://arxiv.org/abs/2406.07016).
