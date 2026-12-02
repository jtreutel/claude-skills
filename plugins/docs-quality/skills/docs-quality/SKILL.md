---
name: docs-quality
description: Write and review documentation that people can read and agents can use. Splits docs into core docs (written for humans first, read by agents too) and meta docs (CLAUDE.md, skills, agent rules that point to core docs). Covers structure for human attention, Simplified Technical English (ASD-STE100) for technical explanations and procedures, facts without speculation, doc ownership and review, and a slop check. Use when you write, edit, review, or reorganize docs, READMEs, runbooks, design docs, reports, notes, CLAUDE.md files, or skills, or when asked to "slop check" or "cut this down".
---

# Docs quality

Every doc costs the reader attention. A good doc gives the reader what they need, in the
order they need it, and nothing else.

The goal is intelligibility, not brevity. A longer, explicit sentence is better than a short
one that the reader must decode. Cut only text that gives the reader nothing: repetition,
filler, unsupported claims, and clutter.

## Two kinds of docs

- **Core docs** hold the facts, decisions, and procedures: READMEs, runbooks, design docs,
  reports, how-tos, reference pages. Write them for a human reader first. Agents read them too.
- **Meta docs** tell agents how to work: CLAUDE.md, AGENTS.md, skills, agent rules.
  Build them around the core docs.

Decide which kind you are writing before you start. If a doc does both jobs, split it.

## Core docs

### Plan

- Give each doc one purpose and one primary audience. Diátaxis gives four types: tutorial,
  how-to, reference, explanation. A doc that mixes them makes every reader skip parts.
- Check whether the information already exists. Keep each topic in one place and link to it,
  so that two copies cannot drift apart.

### Structure for human attention

Readers pay most attention to the start and the end of a doc, and least to the middle.
Language models show the same pattern on long inputs.

- Start with the conclusion, the answer, or the ask.
- In the first paragraph, state who the doc is for and what it does not cover.
- An ending is optional. If the doc has a decision, an ask, or a next step for the end, put
  it there. Do not add an ending only to have one, and never end with a recap: the reader
  has just read it.
- Where a section makes an argument, use a heading that states its point, so that a reader
  can scan the headings alone and get the argument. A plain label is fine for a reference
  section, such as "Edge cases" or "Glossary".
- Keep the hierarchy shallow: two or three heading levels. Give each section enough content
  to earn its heading.
- Put detail that only some readers need (raw data, full source lists, logs) in an appendix
  or a linked page, after everything else. Decide what matters in the body; an appendix is
  not a place to avoid that choice.
- For a design doc, include **Non-goals** (things that could be goals but are not) and
  **Alternatives considered** (with the trade-off that ruled each one out). If there are
  no real alternatives, write the code instead of the doc.

### Facts

- State facts that a source supports, and cite the source. Cut a claim that has no source.
- Report what the source says. When a judgment is necessary, label it as a judgment.
- Never invent a status, a process, or an owner.
- Show the arithmetic for a number you derive. A number quoted from a source needs only the citation.
- Use a superlative only when you checked it against the full range. Keep a neutral point of view.
- Quantify instead of characterize: "120 open bugs, 40% older than 90 days", not "a large backlog".
- Keep each footnote to a source. Put any aside that matters in its own sentence in the body.
- Write absolute dates with the year (2026-11-16, not "Nov 16" or "last week").
- Write each fact once. A short reason that repeats across rows of a table is fine.

### Sentences: Simplified Technical English (ASD-STE100)

Apply these rules to technical explanations, procedures, and reference text. They make
text easier to read for non-native speakers and for translation tools.

- Use the active voice. Name who or what does the action.
- Write one instruction per sentence and one topic per sentence.
- Keep sentences short: about 20 words for an instruction, 25 for a description.
- Use the imperative for procedures ("Run the migration").
- Use simple tenses. Prefer a simple verb form to an -ing form.
- Use one word for one meaning. Pick one term per concept and use it everywhere.
- Prefer common words: "use", not "utilize"; "help", not "facilitate".
- Break up noun clusters longer than three words.
- Keep the articles "the" and "a". Do not write in telegraph style.
- In a warning, state the risk before the action.

Technical names (service names, commands, error strings, product terms) stay as they are.

Define each acronym and team-specific term at its first use, unless the doc's stated
audience already knows it: "KTLO (Keep The Lights On)".

Reference: https://www.asd-europe.org/standards-specifications/simplified-technical-english

### Keep docs alive

- Give each doc an owner and a last-reviewed date. A doc without an owner goes stale.
  When you revise someone else's doc and the owner is missing or a placeholder, flag it.
  Do not fill it in: only the author knows the owner.
- Update a doc in the same change as the code or process it describes.
- When a fact changes, rewrite the text so it states only the current fact. Version control
  holds the history, so the doc does not need "Update:" notes, addenda, or strike-throughs.
- Delete a doc that nobody needs. A dead doc costs more than a missing one, because readers trust it.
- Ship finished text. Write the content of a `TODO` or placeholder section, or delete the section.

## Meta docs

Meta docs are a map for agents, not a second copy of the docs.

- Point to core docs. Do not restate their facts: a copied fact drifts, and the agent may trust the wrong copy.
- Add only what an agent needs and a human does not: where things are, what to read first,
  constraints, commands, and checks.
- Keep each meta doc small. Load detail on demand from linked files.
- Write rules as what to do, with the reason. A reason lets the agent handle cases the rule
  does not name. One short example of good output steers better than a list of things to avoid.
- When an agent makes a mistake, fix the rule or the check that allowed it.

## Example

Before (speculation, filler, an aside in parentheses):
> It's worth noting that the deployment process, which has historically been somewhat
> manual in nature (see note below), may potentially be causing delays, highlighting the
> importance of automation going forward.

After (the fact and its source):
> Deploys are manual. Each release waits 3 days for regression testing on STAGE (source: Release Planning page).

## Rewrite only what breaks a rule

When you revise a doc to these rules, change only text that breaks a rule. Keep the
author's wording everywhere else. A doc that already follows the rules comes back almost
unchanged, and a second pass over your own rewrite changes almost nothing. If a pass
changes a lot of text that broke no rule, it is restyling, not fixing.

Machine-writing tells are not rule breaks. Report them in a slop check; do not rewrite text
only to remove them.

## Slop check

When asked to check a doc or a folder, follow [references/slop-check.md](references/slop-check.md).
