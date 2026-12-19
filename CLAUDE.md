# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Harbour Jam is a Rush Hour-style sliding puzzle for the web. The whole game (CSS, SVG art, levels, solver, UI) is in `index.html`, with no dependencies or build step. The only external resource is a Google Fonts stylesheet.

## Commands

Play it: `open index.html`

There is no test suite or linter. After changing levels, `parse`, `range` or `solve`, check that every level is solvable in exactly its stated number of moves. Node is not installed on the original development machine, so this uses macOS's built-in JavaScript:

```sh
{ sed -n '/<script>{/,/^}}<\/script>/p' index.html | sed -e 's/^.*<script>{/{/' -e 's/<\/script>.*$//'
  echo ';T.LEVELS.map((l,i)=>{const p=T.parse(l.b),s=T.solve(p,p.map(q=>q.pos));return (i+1)+":"+(s&&s.length===l.par?"ok":"BAD "+(s&&s.length))}).join(" ")'
} | osascript -l JavaScript -
```

To check one level, replace `T.LEVELS.map` with `T.LEVELS.slice(4,5).map` (here, level 5; it prints as `1:`).

## Saving work to Git and GitHub

Commit and push regularly while working, so that no work is ever lost and any earlier version can be restored. This is standing permission: do not ask before each commit or push.

- Commit each working change as soon as it is finished, and push to `origin main` straight after. Do not save up several changes for the end of a session.
- For larger work, commit and push at each step that leaves the game playable.
- Keep each commit to one change, with a short message that says what it does, such as `Add level timer` or `Fix undo after a win`.
- Before ending a session, run `git status -sb` and make sure nothing is uncommitted or unpushed.
- If a push fails, say so and fix it. Work that is only on the laptop is not backed up.
- To go back to an earlier version, use `git revert` so the history is kept. Ask before force-pushing or discarding uncommitted work.

## Architecture

The script at the end of `index.html` has two halves, split by the `typeof document==='undefined'` line:

- **Pure logic** (`LEVELS`, `parse`, `fill`, `range`, `solve`) must not touch the DOM. Outside a browser it is exposed as `globalThis.T`, which the check above relies on.
- **Browser UI**: everything in the `else` block.

**Levels.** Each line of `LEVELS` is the fewest possible moves, then a 36-character row-by-row 6x6 grid. `.` is water and each letter is one boat. `A` is always the red tug: horizontal, length 2, in the third row. A level is won when the tug's position is 4, at the exit on the right. Best scores are stored by level index, so append new levels rather than reordering existing ones, or players' saved scores will attach to the wrong level.

**State.** `ps` holds each boat's fixed properties (`v` vertical, `len`, `line`), and `pos` holds its current position along its line. Boat 0 is the tug. `hist` is the undo stack of `[boat, from, to]`, and its length is the move count.

**Moves.** A slide of any distance is one move, in both the solver and the UI. `commit` merges consecutive moves of the same boat and drops them if the boat returns to where it started. Drag and keyboard input both go through `commit`; keep it that way so the move count stays comparable with the solver's.

**Drawing.** The SVG uses 100 units per cell. `art` draws every boat horizontally with its bow to the right, and `load` rotates it into place. Shadows are drawn separately in `load` so they always fall the same way. A boat's type and colour come from its index and length, and `name` must match what `art` draws because hints refer to boats by that name.

**Saving.** `localStorage` key `harbour-jam` holds the current level and best scores. `window.claude.hot` keeps a game in progress when the hosted copy reloads, and is absent when the file is opened locally.

## Hosted copies

The repository is public, and GitHub Pages serves `main` at https://meghabwn23-cpu.github.io/harbour-jam/. Every push to `main` goes live there, so only push a working game.

The game is also hosted as a private claude.ai artifact: https://claude.ai/artifact/CsSLmHwLmVYQCXxkhMrQsc. Pushing to GitHub does not update the artifact, so republish `index.html` to that same artifact after changing the game. Artifacts run in a sandbox: `alert`/`confirm`/`prompt` and requests to other hosts do not work there. Keep the `claude:search` meta description accurate when features change.
