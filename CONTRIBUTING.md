# Contributing to Spacewalks

There are three of us and each of us uses a coding agent, so we get more branches,
commits and diff lines than a project this size normally would. These rules keep
`main` clean and every pull request reviewable.

**Coding agents: read this file before you start work, and follow it.**

Rules marked **[agreed]** are ones the group has decided.
Rules marked **[proposed]** were added to fill gaps. Accept them or delete them.

## 1. Branches

- **[agreed]** Nobody commits or pushes to `main` directly. All changes reach `main` through a pull request.
- **[proposed]** Name branches `<github-username>/<short-topic>`, e.g. `jsmith/crew-size-summary`.
- **[proposed]** One branch per task. Delete the branch once it is merged.
- **[proposed]** Before you open a pull request, update your branch with the latest `main` (merge or rebase) and fix any conflicts yourself.

## 2. Pull requests

- **[agreed]** Every pull request is approved by one person other than its author before it is merged. Your agent's approval doesn't count; a human must review it.
- **[proposed]** Keep pull requests small: one purpose each, and about **300 changed lines or fewer** (generated files in `results/` don't count). If an agent produces more than that, split the work into several pull requests.
- **[proposed]** The description says what changed, why, and how you checked it (e.g. "tests pass", "regenerated plot looks right"). It also says which parts an agent wrote.
- **[proposed]** The author merges once the pull request is approved and CI passes, using **squash merge**, so `main` gets one commit per pull request.
- **[proposed]** Don't mix refactoring or reformatting with changes in behaviour. Each goes in its own pull request.

## 3. Commit messages

- **[proposed]** Start with a short imperative summary of 72 characters or fewer, e.g. `Add crew size summary table`. Add a blank line and a body if you need to explain *why*.
- **[proposed]** If an agent wrote most of a commit, the commit says so: a `Co-Authored-By:` line or a note in the body.

## 4. Avoiding two agents editing the same file

Most of the analysis currently lives in one file, `eva_data_analysis.py`, so collisions are likely.

- **[proposed]** **Claim before you start.** Open a draft pull request (or a GitHub issue assigned to you) that lists the files you expect to change. Before you start, check the open pull requests and issues for anything that touches the same files.
- **[proposed]** If someone has already claimed a file, coordinate with them first: wait, build on their branch, or agree to split the work.
- **[proposed]** Tell your agent which files it may edit. If it needs to change a file outside that list, it stops and asks you.
- **[proposed]** New analysis goes in a new module rather than making `eva_data_analysis.py` longer, so pull requests touch fewer shared lines.

## 5. Protected folders: `data/` and `tests/`

- **[agreed]** Coding agents must not create, modify or delete anything inside `data/` or `tests/`.
- **[proposed]** People may change these folders by hand. Put those changes in their own pull request and say so in its title (e.g. `[data] ...`, `[tests] ...`).
- **[proposed]** If a change needs a new or updated test, the agent proposes the test in the pull request description and a person adds it to `tests/`.
- **[proposed]** Never fix a failing test by changing the test so it passes. Fix the code, or raise it with the group.

## 6. Where files go

| What | Where |
|---|---|
| Input datasets (read-only for agents) | `data/` |
| Generated outputs: CSVs, plots, tables **[agreed]** | `results/` |
| Tests (read-only for agents) | `tests/` |
| Analysis code **[proposed]** | the repository root, beside `eva_data_analysis.py`, one module per topic |
| Documentation source **[proposed]** | `docs/` (Markdown, built with MkDocs) |

- **[agreed]** Scripts write their outputs to `results/` and nowhere else.
- **[proposed]** Don't commit generated or local files such as `site/`, `__pycache__/`, `.coverage` or virtual environments. Add them to `.gitignore` instead.
- **[proposed]** Regenerated results go in the same pull request as the code change that caused them, so reviewers can see the effect.

## 7. Before you ask for review

- [ ] Tests pass locally (`python3 -m pytest`) and CI is green.
- [ ] Nothing in `data/` or `tests/` was changed by an agent.
- [ ] New outputs are in `results/`.
- [ ] The pull request is small and has a single purpose, and its description is filled in.
