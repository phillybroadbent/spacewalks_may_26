# Plan: dashboard of NASA EVA visualisations and statistical summaries

## Context

The goal is a dashboard of visualisations and statistical summaries of NASA's
extravehicular activity (EVA) datasets. This is a review of that goal as a plan.
It lists what is missing, unclear, or not supported by the data. It does not
propose a replacement design: the group decides what to change. No code is
written at this stage.

## Verdict

**Worth doing, but it is a goal, not yet a plan.** The data can support a
modest dashboard: counts, durations, crew sizes and trends from 1965 to 2013,
for the USA and Russia. The goal leaves open who the dashboard is for, which
questions it answers, which statistics count as "summaries", and how to handle
known gaps in the data. Without those decisions, three people with agents will
each build a different dashboard.

## What the data actually contains

`data/eva-data.json`: one file, 375 records. Fields are `eva`, `country`,
`crew`, `vehicle`, `date`, `duration` (`H:MM`) and `purpose`.

| Fact | Consequence |
|---|---|
| One dataset, not "datasets" | The goal's plural isn't supported. Say which datasets, or change the wording. |
| Countries: USA 236, Russia 139 | It is not only NASA's EVAs. Soviet-era and Russian EVAs are about 37%. |
| Dates 1965-06-03 to 2013-08-22 | Nothing after 2013. A dashboard can't present this as current. |
| 44 records (12%) have no `date`: 26 Russian, 18 USA | The current code drops them, which removes Russian EVAs disproportionately and biases any USA–Russia comparison or timeline. |
| 1 record has no `duration`, 4 have no `eva` number | Some fields are incomplete; the code doesn't handle all of these. |
| 6 records have a duration of `0:00` (cancelled or aborted EVAs) | They count as EVAs and pull duration averages down. Decide whether they count. |
| Includes Apollo lunar-surface EVAs and Skylab internal "EVAs" | "Spacewalk" isn't defined consistently; the statistics mix different kinds of activity. |
| `vehicle` text is messy (e.g. `Soyuz TM-26      Mir 24`, `Soyuz TM-12      Mir `) | Grouping by vehicle or station needs cleaning rules first. |
| `crew` is free text separated by `;`; crew sizes: 1 (17), 2 (356), 3 (2) | Crew size barely varies, so a "crew size statistics" panel shows very little. Names aren't standardised, so per-astronaut statistics aren't reliable. |
| No source, version or licence for the data is recorded in the repo | A public dashboard needs to cite its source; currently it can't. |

## Steps that are missing

1. **Audience and purpose.** Who uses the dashboard (the group, other researchers,
   the public)? Which 3–5 questions should it answer? Everything else follows from this.
2. **The list of panels.** Name each chart and statistic. The only one that exists
   now is cumulative EVA hours over time (`plot_cumulative_time_in_space`
   in `eva_data_analysis.py`).
3. **Data-cleaning decisions**, written down before charts are built. For example:
   - records with no date
   - `0:00` durations
   - lunar-surface and internal EVAs
   - vehicle names
   - whether "Russia" means USSR plus Russia
4. **Dashboard form.** Static report or interactive app? Where is it hosted? Who
   maintains it? The repo already builds an MkDocs site, which could be a host,
   but that is a choice for you to make.
5. **Where it lives in the repo, under CONTRIBUTING.md.** Outputs go in `results/`.
   Agents can't touch `data/` or `tests/`, so a person has to write the tests
   for any new statistics.
6. **Validation.** How will you check that the numbers are right? The tests cover
   only `text_to_duration` and `calculate_crew_size`.
7. **Data provenance.** Find and record the source, retrieval date and licence of
   `eva-data.json`.
8. **Splitting the work.** Break the goal into small pull requests, one panel or
   cleaning step each, so three people and their agents don't collide in
   `eva_data_analysis.py`.

## Things that are unclear

- **"Statistical summaries"**: descriptive statistics (counts, medians,
  totals), or inferential ones (trends, comparisons with uncertainty)? With 375
  records and the missing dates, inference needs care.
- **"Visualisations of NASA's EVA datasets"**: whether Russian EVAs are in scope.
- **"Dashboard"**: one page or several, updated or fixed.

## Existing problems a dashboard would inherit

These aren't changes to the plan, but they affect what it shows:

- `results/eva-data.csv` is stale: it has no `crew_size` column.
- `plt.show()` in `plot_cumulative_time_in_space` waits for a window to close, which doesn't suit running unattended.
- `eva-data.json` at the repository root duplicates `data/eva-data.json`.
- `README.md` describes crew-size summary statistics that the code doesn't produce.

