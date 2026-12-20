# Changelog

Every released version of the FEB CFD app, newest first. Tags are
`cfd-vX.Y.Z`; the bare `vX.Y.Z` series in the root `CHANGELOG.md` belongs to
the composites app. Same rubric for the numbers: Major when the team has to
relearn navigation, Minor for a new capability, Patch for fixes and copy.

---

## cfd-v0.8.0 — 2026-12-20

Correct the numbers from the Viewer, and Summary for one report.

- **Correct from the Viewer.** Each Pages column header shows the report's
  whole-car downforce and drag; click it to correct them, as on the
  Dashboard card. A corrected number is gold with ✎.
- **Summary works with one report.** It no longer waits for a second
  report. It opens with a Results table (downforce, drag, L/D, Cl, Cd,
  half or full car, corrections included), where downforce and drag can
  be corrected too, then the mesh, solver and run tables. With two or more
  reports it compares them as before.

---

## cfd-v0.7.0 — 2026-12-20

Numbers the PDF read wrong can be corrected by hand.

- **Correct the numbers.** Click a card's downforce or drag, or ⋯ →
  Correct the numbers…, and type the whole-car value (a new report read
  275 N of downforce where the car makes 650 N). Cl, Cd and L/D follow the
  corrected force; the tiles and trend charts use it. The card marks a
  corrected number ✎ and its tooltip and the stat tile give what the PDF
  read. Stored as `meta.override`, shared, and kept when the report is
  re-read. **Use the PDF's numbers** removes it.

---

## cfd-v0.6.0 — 2026-12-08

The Dashboard plots Cl/Cd across runs.

- **Cl/Cd trend chart.** A third chart beside downforce and drag shows
  whole-car Cl/Cd for each design point, the same value as the L/D tile.
  The charts share one row on a wide screen and stack on a narrow one.

---

## cfd-v0.5.0 — 2026-12-03

Reports with different amounts of text line up in Pages.

- **Sync keeps an alignment.** One report with a longer Report Definitions
  block pushed every plot below it down (narrow_ut_version vs fwing
  separation fix: 497 pt, about a page), and Synced kept them that far
  out. Now: switch to Free, scroll each report until the plots match,
  switch back to Synced, and they scroll together at that offset.
- **Option/Alt + scroll** over one report slides just that one while
  synced.
- **Jumping to a plot** (search, `j`/`k`, Panels) lines every report up at
  that plot, and scrolling on keeps them lined up.
- The shifted report's header shows the offset; click it to clear it.
  **Re-sync** clears all of them. Links and saved views carry the
  alignment.

## cfd-v0.4.1 — 2026-12-01

Downforce and drag are now for the whole car.

- **Half-car runs are doubled.** The team's Fluent runs model half the car
  on a symmetry plane, so the printed forces were half the car's. The
  Dashboard's tiles, charts and cards now double downforce, drag, Cl and
  Cd (Cl and Cd are on a fixed 1 m² reference, so they double too). L/D
  and centre of pressure are ratios and do not change. Each card says
  "½ car ×2".
- **A full-car run can be marked as one.** ⋯ → Mark as full-car run shows
  that report's numbers as printed. Stored as `meta.fullCar`; reopening a
  report keeps it.

## cfd-v0.4.0 — 2026-09-24

Faster everywhere, and no more browser dialogs. Same layout.

- **Zoom is smooth and ends sharp.** A pinch or ⌘/Ctrl-scroll scales the
  page on the graphics card while your fingers move and redraws once they
  stop. Pages no longer stay blurry after a zoom. `+`, `−` and `0` zoom too.
- **A report you have opened before opens instantly.** This browser keeps
  it, so reopening it, a saved view or a link downloads nothing. Two
  reports load side by side instead of one after the other, with a
  percentage while they download and read.
- **Compare from the Dashboard.** Tick two cards, press Compare. A filter
  box over the cards, and `/` to reach it.
- **The ⋯ menu is a menu.** Rename, note and delete in a small popover
  instead of typing a word into a dialog. Delete can be undone for a few
  seconds.
- **Uploading does not stop you.** The upload starts while the report is
  being read, the note is asked on its row in the Open list, and a second
  file does not wait for the first one's note.
- Overlay: dragging the swipe divider and the amplify slider no longer
  stutter. `?` shows every keyboard shortcut.

Measured with `npm run perf` (median of 3, 800 ms simulated download,
retina):

| | 0.3.1 | 0.4.0 |
|---|---|---|
| Pinch over two reports | 5 fps, 12.4 s blocked | 60 fps, 0.15 s blocked |
| First page, one report | 2.5 s | 2.1 s |
| First page, two reports | 4.9 s | 2.7 s |
| Reopening a report | 2.5 s | 0.5 s |
| Difference slider, 30 moves | 431 ms blocked | 0 ms |

---

## cfd-v0.3.1 — 2026-09-03

- The splash waits for Continue once its lamps are lit, as in the composites
  app. A tap anywhere, Enter, Space or Escape also work.

## cfd-v0.3.0 — 2026-09-03

- A boot splash like the composites app's: the mark draws in while pdf.js
  and the library arrive, three lamps for three real milestones. It leaves
  on its own once they light, and becomes a gate only when the connection
  is slow or fails.
- Works on a phone. Under 768 px the rail is a bottom bar, the Dashboard
  stacks, and the Viewer opens one report at a time: no side panel, no
  Overlay or Summary, a select in the toolbar to pick from the library or
  open a PDF from the phone. A two-report link opens its first report.

## cfd-v0.2.1 — 2026-09-03

- The sidebar is always the icon rail and the app is always dark; both
  toggles are gone (Simon's call after seeing 0.2.0).
- The Dashboard fills the full width beside the rail.

## cfd-v0.2.0 — 2026-09-03

A Dashboard, saved views, and the composites app's shell.

- The app now opens on a Dashboard: the latest design point's downforce,
  drag and L/D as tiles, two trend charts by design point, the saved views,
  and a card for every report in the library with a thumbnail of its
  `stat-car-0` contour, its date, analyst and mesh size, a note, and its
  numbers. Clicking a card opens the report in the viewer.
- Every upload reads the force numbers out of the report's own Report
  Definitions page and renders the thumbnail from the open PDF. Reports
  uploaded before this catch up the first time anyone opens them.
- Save view: what is open, with the tab, the plot and the overlay, becomes a
  named view on the Dashboard that anyone can open.
- The same sidebar, topbar, cards and light/dark toggle as the composites
  app, with the CFD mark in the sidebar. The viewer's page canvas stays dark
  in both themes.
- A note asked after upload, editable later, shown on the card.

## cfd-v0.1.0 — 2026-09-02

The desktop CFD viewer, hosted. Everything `07 CFD PDF Viewer` did (Pages,
Panels, Overlay blend/swipe/difference, Summary, Search) now runs at
https://feb-cfd.web.app with a shared report library.

- Reports opened here are uploaded to a library the whole team sees; the
  next person opens them from the list instead of hunting for the PDF.
- The address bar carries what is open, the tab and the plot, so a link is a
  comparison.
- The same PDF uploaded twice is recognised by its hash and not stored twice.
- Swipe works on a touch screen.
- No sign-in for anything, by decision. The bucket accepts only PDFs under
  60 MB.
