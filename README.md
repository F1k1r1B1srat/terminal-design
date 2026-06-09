# Paceflow Terminal Design

Interactive HTML prototype for the `paceflow tui` dashboard — the terminal UI for [AI Engineering Analytics](https://github.com/PaceFlow/ai-engineering-analytics).

This repo holds the design reference, not the production binary. The live TUI is implemented in Rust (`paceflow tui` in the main repo) and mirrors the palette, layout, and interaction patterns defined here.

## Quick Start

Open `index.html` in a browser. No build step or server is required.

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

Click the terminal frame or press any shortcut key to focus the prototype.

## Screens

Four tabs map to the core Paceflow report views:

| Tab | Key | Purpose |
| --- | --- | --- |
| Verdict | `1` | Roll-up statement, compact stat strip, and cross-metric comparison table |
| Sessions | `2` | Session productivity KPIs (prompts, first change, loop/error rates) |
| Delivery | `3` | Commit reach — PR sync, PR reach, mainline reach, merge rate |
| Quality | `4` | Post-merge quality — churn, bug rate, revert rate |

Each tab supports the same grouping and time-window controls. Delivery and Quality include a dashed **you · no-AI** baseline row so AI outcomes can be compared against non-AI work in the same period.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `1`–`4` | Switch tab |
| `g` | Cycle grouping: model → provider → task → branch |
| `w` | Cycle time window: 7d → 30d → 90d |
| `↑` / `↓` or `j` / `k` | Move row selection |
| `L` | Toggle tab-specific legend overlay |
| `Esc` / `q` | Close legend |
| Click | Tabs, rows, group/window pills, and legend all work with the mouse |

The footer shows a minimal shortcut reference on every screen.

## Design Principles

The prototype follows terminal-native conventions rather than web-dashboard patterns:

- **Tables first** — every data screen is a table with left-aligned labels and right-aligned numbers, like `ps`, `df`, or `htop`.
- **Color as signal** — green, amber, and red appear only on metric values that cross defined thresholds (accept rate, debug loop, bug rate, churn, and similar). Nothing is colored for decoration.
- **Selection, not cards** — the active row uses a faint cyan tint and a left border, matching tools like `htop` and `ranger`.
- **Help on demand** — metric definitions live in the `L` overlay, not in a persistent sidebar.
- **Trend as a glyph** — direction is shown with `↑`, `→`, or `↓` in table rows instead of sparkline widgets.

Mock data is internally consistent across tabs and windows: models that score poorly on Sessions also show up weak on Delivery and Quality, so the prototype reads like a believable analytics session.

## Relationship to `paceflow tui`

| This repo | Main repo |
| --- | --- |
| HTML/CSS/JS prototype with fixture data | Rust + ratatui binary backed by SQLite |
| Design exploration and stakeholder review | `cargo run -- tui` after `paceflow ingest` |
| Palette and layout source of truth | Implements the approved interaction model |

When changing the production TUI, update this prototype first (or in parallel) so design and implementation stay aligned.

## Files

| File | Description |
| --- | --- |
| `index.html` | Self-contained interactive prototype (styles, fixture data, and bindings) |

## Status

This is a **design prototype**. Data is hard-coded for review and user testing. Connecting live ingest output is a separate step in the main analytics repo.
