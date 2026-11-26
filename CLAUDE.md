# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

The repository holds one self-contained page, `tic-tac-toe.html`: a "Noughts & Crosses" game (vs computer or 2 players). It has no build step, package manager, linter or test suite. To run it, open the file in a browser (`Start-Process .\tic-tac-toe.html`).

The file is written as a **Claude Artifact page fragment**. It has no `<!doctype>`, `<html>`, `<head>` or `<body>` tags, because the Artifact publisher adds the document skeleton. Keep it in that form, and republish it with the Artifact tool after you edit it. It also uses two artifact-runtime hooks:
- `<meta name="claude:viewport-fit-sides" content="cover">`, paired with the `env(safe-area-inset-*)` body padding.
- `window.claude.hot.data` / `window.claude.hot.snapshot(...)`, which keep game state across hot reloads. The code checks that these exist before calling them, so the page also works as a plain file.

## Architecture (all inside one IIFE in the `<script>` block)

- **State:** one `state` object holds `mode` ('cpu' | '2p'), `diff` ('easy' | 'hard'), `size` (3 | 4 | 5), `board` (`size²` entries, row-major, each `'X'`/`'O'`/`null`), `turn`, `starter`, `over` and `score {X, O, D}`. The order of precedence when the page starts is: defaults, then `localStorage['nc-prefs']` (which stores only mode, diff, size and score), then hot-reload data (used only if its `board` length matches its `size`).
- **Board sizes and win lines:** `SIZES` maps a board size to the run needed to win (3→3, 4→4, 5→4). `makeLines(n, k)` generates every horizontal, vertical and diagonal run of `k` cells into `LINES` (8, 10 and 28 lines respectively). Don't hard-code lines. On a size change, `LINES` is regenerated, `buildCells()` rebuilds the cells and the grid lines (the original hand-drawn paths for 3×3, generated wobbly ones otherwise), `--n` on `.board-wrap` sets the CSS grid, and the score is reset the same way a mode change resets it.
- **Render flow:** `place(i)` changes the state and then calls `render(newIdx)`, which redraws the cells, the winning strike line, the status, the scores and the controls. Only the newly placed cell, or a cell that is marked but empty in the DOM, gets its SVG rebuilt, so the draw animation runs once per mark. Add new UI updates inside `render()`; don't change the DOM from other places.
- **CPU:** the human is always X and the computer is always O. `scheduleCpu()` waits 450 ms and then calls `place(cpuPick())`. The hard level uses alpha-beta `search()`. A win scores ±(1e6 − depth); at the depth limit, `heuristic()` gives ±10^count for each line that only one player has marks in. `DEPTH` sets the limit per size: unlimited on 3×3, which is perfect play labelled "Unbeatable", and limited on 4×4 and 5×5, labelled "Hard", where it also tries centre cells first and takes an immediate win or block before searching. On an empty board it opens on a random corner or the centre on 3×3, and in the centre on bigger boards. "Easy" plays a random move 60% of the time. Every path that resets the board must call `clearTimeout(cpuTimer)`.
- **Rounds:** `newRound()` switches `starter` between rounds. Changing mode resets the score and sets `starter = 'O'` before `newRound()`, so X opens the first game after a mode change.
- **Visuals:** the X and O marks, the board lines, the win strike and the tally marks (five-bar gates, at most 3 groups shown, then a number) are inline SVG paths in a 100×100 or 300×300 viewBox. Colours come only from the CSS custom properties in `:root`. Dark mode works through `prefers-color-scheme` and can be overridden with `data-theme="light|dark"` on `<html>`, so any new colour needs a value in all three theme blocks.
- **Input:** on 3×3 only, keys `1`–`9` map directly to board index `key-1`, row-major from the top left (the hint text calls this "phone keypad" order). On larger boards players use Tab and Enter on the cell buttons, and the hint text changes to say so. `N` starts a new round.
