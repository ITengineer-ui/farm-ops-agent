[Русская версия](README.ru.md)

# farm-ops-agent — an AI assistant for the herd book that can't make up a number

Sits on top of the [farm-erp](https://github.com/ITengineer-ui/farm-erp) database and answers the
questions a farm manager actually asks — *where is mortality above normal, what's wrong in the book
this week, how many weaners at East Hill?* — and writes the morning report. Every figure it says
can be traced back to the data, and the database is opened read-only.

![Morning report and a question, live local model](docs/farm-ops-agent.png)

*A real run with a local model on a synthetic herd book: the code assembles the facts, the model
writes the note, every number in the note is checked against the facts before it is sent.*

## How it stays honest

**Code computes, the model writes.** The morning report's facts — yesterday, the last 7 days,
mortality as % of average headcount, spikes, book breaks — come from SQL. The model only turns them
into a readable note. If the note contains a number that isn't in the facts (or a sum/difference of
two that are), the note is **discarded** and the plain facts go out instead.

**Questions go through tools.** A small JSON-protocol loop (works with any chat model, no
tool-calling support needed) exposes `sites`, `headcount`, `mortality`, `breaks`, `spikes`. The answer
is checked the same way; unbacked figures are flagged.

**Spikes are statistical, not "1.5× higher".** A plain ratio fires on noise — with ~8 deaths a week
expected, 12 happens by chance. A week is flagged only if deaths beat the expected Poisson count by
3σ **and** the rate is ≥1.5× the site's own 4-week baseline. Measured on 20 random synthetic farms:
the planted spike was found **20/20**, with **1 false alarm in 480** site-category-weeks (a test
keeps it that way).

**Read-only by construction.** The SQLite connection is opened with `mode=ro`; a prompt-injected
"delete everything" has nothing to execute.

## Lessons from the live runs (all fixed, all tested)

The first live run *discarded* the model's note — rightly, but for three different reasons:

1. `"0,343"` (Russian decimal comma) was read as 343 — numbers are now checked in every plausible
   reading, and `0,…` is always a decimal;
2. `17.12.2026` in the note vs `2026-12-17` in the facts — unambiguous dates are no longer treated as
   measurements (`1.07` is not stripped: it could be a decimal or the 1st of July);
3. the model translated *weaners* as *calves* and *herd book* as *pedigree book* — numbers can't catch
   that, so Russian reports now get the category names in Russian in the facts themselves.

## Source code

🔒 The source code is closed. This page describes what the product does.
To see it at work, buy it or have it adapted to your business, [open an issue](https://github.com/ITengineer-ui/farm-ops-agent/issues/new).

(c) 2026 ITengineer-ui. All rights reserved.
