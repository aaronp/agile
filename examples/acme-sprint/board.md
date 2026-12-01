---
version: 1
theme: ballpit
effects.complete: random
---
# Acme · Sprint 14

## Backlog

### Export board as a .md file
- id: t-01
- owner: Aaron
- tags: feature
- history:
  - Backlog @ 2026-10-19T09:12:00Z by Aaron

```md
Download the current markdown, named after the **board title**.
```

### Keyboard moves between columns
- id: t-02
- tags: a11y, feature
- history:
  - Backlog @ 2026-10-20T14:30:00Z

```md
`Alt` + arrow keys move the focused card one column *left* or *right*.
```

## To Do

### Remember theme per board
- id: t-03
- owner: Priya
- tags: themes
- history:
  - Backlog @ 2026-10-19T09:40:00Z
  - To Do @ 2026-10-22T11:05:00Z by Priya

### Line numbers in parse errors
- id: t-04
- owner: Sam
- tags: markdown, bug
- history:
  - To Do @ 2026-10-23T16:20:00Z by Sam

## Doing <!-- warn: 1, max: 4 -->

### Tune ocean wake strength
- id: t-05
- owner: Aaron
- tags: themes, webgl
- history:
  - Backlog @ 2026-10-19T10:00:00Z
  - To Do @ 2026-10-21T09:00:00Z by Priya
  - Doing @ 2026-10-26T13:45:00Z by Aaron

```md
Small cards barely disturb the water.

- [x] Push water while dragging
- [x] Splash on drop
- [ ] Scale the push by **card area**
```

### Tag pill colours
- id: t-06
- owner: Priya
- tags: design
- history:
  - To Do @ 2026-10-22T11:10:00Z by Priya
  - Doing @ 2026-10-24T10:30:00Z by Priya

## Done

### Markdown round-trip
- id: t-07
- owner: Sam
- tags: markdown
- history:
  - Backlog @ 2026-10-15T08:00:00Z
  - To Do @ 2026-10-16T09:30:00Z by Sam
  - Doing @ 2026-10-17T10:00:00Z by Sam
  - Done @ 2026-10-21T17:15:00Z by Sam

```md
Board → markdown → board gives back the *same* board.

> Descriptions live in a fenced block, so headings and lists in them never clash with the board's own headings.
```

## Archive <!-- archive -->

### Board title in the browser tab
- id: t-08
- owner: Sam
- tags: feature
- history:
  - To Do @ 2026-10-14T09:00:00Z by Priya
  - Doing @ 2026-10-15T10:20:00Z by Priya
  - Doing @ 2026-10-16T08:05:00Z by Sam
  - Done @ 2026-10-16T15:40:00Z by Sam
  - Archive @ 2026-10-18T09:00:00Z by Sam
