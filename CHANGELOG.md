# Changelog

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.1 - In Progress

- Fixed JSX syntax error: `}}>` changed to `}>` in MinutesPanel.tsx onClick handler
- Ensured `capitalizeStatus()` function provides consistent capitalization across MinutesPanel and ItemEditor
- Filter dropdown and status badges now show properly capitalized labels (e.g., 'In Progress' instead of 'in progress')

# Changelog

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

# Changelog

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## [1.1.0] - 2026-10-16

## 1.1.0

- Add action status filter in the Minutes Panel to focus follow-through review on open, in-progress, blocked, done or cancelled actions.
- Decisions and questions are always shown; the filter only affects action items.
- Filter state resets when switching meetings for a clean context.
- Add action status counts in the filter dropdown showing the number of actions per status (e.g., "Open (3)", "In progress (1)").
- Counts only include action items, not decisions or questions.

## [1.0.0] - 2026-10-09

## 1.0.0

- Replace the CLI-only baseline with an authenticated full-stack meeting-record workspace.
- Add exact source citations, conservative deadline rules and human-corrected action/decision/question records.
- Add independent approval, immutable approved snapshots, transactional revisions and action status audit trails.
- Add safe Markdown, JSON, CSV, Slack text and calendar exports, bounded persistence and optional grounded model suggestions.
- Preserve the CLI commands with offline extraction and add backend, OIDC and frontend workflow tests plus a reproducible extraction diagnostic.

## [1.2.0] - 2026-11-04

## 1.2.0

- Filter bar in Minutes Panel now only appears when the meeting has action items to filter.
- Status labels in badges and transition buttons use consistent capitalization (e.g., "In Progress", "Blocked", "Done") matching filter dropdown options.
- Added `useMemo` for action status counts to avoid recomputation on render.

## [1.3.0] - 2026-11-07

## 1.3.0

- Fix status label capitalization consistency: filter dropdown in Minutes Panel and status selector in Item Editor now use "In Progress", "Blocked", "Done" format matching badge display.
- Added `capitalizeStatus` utility to Item Editor for consistent status display across all components.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
