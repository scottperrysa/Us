# Us

A shared board for a couple to run their household like a small project: tickets for chores, weekly sprints, effort points, recurring routines, a backlog of date ideas and a shared diary.

## What's here

| Path | What it is |
| --- | --- |
| `prototype/index.html` | The working prototype: one self-contained HTML page (markup, styles and script in one file, no build step) |
| `docs/product-plan.md` | Product plan: stages, relationship-style settings, data model, tech stack, calendar sync and route to release |

## Running the prototype

The prototype is hosted as a Claude artifact, and that is where it saves shared data. It uses the artifact runtime's `db` and `user` capabilities (`window.claude.use(...)`) for storage and for telling the two of you apart.

Opened anywhere else, such as straight from this repo in a browser, it falls back to in-memory sample data and saves nothing. That is useful for looking at the UI, not for real use.

## Data shapes

One document per item, in six collections: `members`, `items` (tickets), `routines`, `logs` (routine completions), `ideas` and `events`. Points are credited when work is done, and the weekly split is always calculated from tickets and logs, never stored.

## Status

Prototype, in a four-week trial by its two users. The plan for a native iPhone version is in `docs/product-plan.md`.
