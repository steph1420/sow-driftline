# Driftline: Features and how they connect

This sheet is the single reference for what Driftline does. It lists every user-facing feature, its rules, the data it touches, and how the parts depend on each other. It feeds three things:
1. **Help file.** Read the "What you see" and "How to use it" lines.
2. **Feature tour.** The tour order is at the end.
3. **New features and debugging.** Use the "Rules", "Data" and "Mock" lines.

**App:** Driftline Beta **v0.10.0-beta.1** (branch `feat/rds2`, 11 Nov 2026). Not on Stable yet. The live sheet is never used.

Status tags:
- **LIVE on Beta v0.10.0-beta.1** — shipped on Beta now (the “since” note is when it first landed).
- **Dormant** — built in the app, waiting for a step on the test copy (for example migrating to the op log).
- **Locked not built** — agreed, not in this release.
- **Deferred** — agreed, parked.

Mock paths for earlier (v0.6–v0.8 / G5d) stills point to `docs/mockups/` in this repo; the source folders are `/workspace/sow-mockups/` on the build box. Locked RDs2 mocks live in agent-common, not in this repo: https://github.com/steph1420/agent-common/tree/main/handovers/lfps-sow/assets/locked-rds2-20261110/ (full GitHub URLs on the matching **Mock** lines). All mocks use made-up names only.

House rules that apply to every feature:
- Driftline works with the **test copy** sheet only. The live sheet is refused in code.
- No tokens are ever in the build or the repo. The pairing token stays on the device.
- Demo data uses made-up names only. Adding `?demo` to the address forces demo data.

---

## 1. Shell and navigation

The current look is the RDs2 checklist chrome (since v0.9.0-beta.3). The older G5d bar, column tabs, controls row, two-line class pill, ⋮ menu and sync dot in the bar are gone.

### F-SH-01 Class chip
- **Status:** LIVE on Beta v0.10.0-beta.1 (RDs2 since v0.9.0-beta.3).
- **What you see:** A class chip at the left of the bar: “≡ KG-A · English HW ⌄”.
- **How to use it:**
  - Tap: the Classes panel. A CLASSES strip (All · Fav · each class · LISTS) can collapse; the right side lists subjects with done/total and a favourite star. A loop toggle sits at the top right.
  - Hold about 160 ms: toggle favourites.
  - Swipe sideways: next or previous subject in the current scope (stops at the ends unless loop is on).
- **Rules:** Favourites, scope and loop are remembered on this device. LISTS shows only a disabled “+ New list” (see Locked not built).
- **Data:** favourites and scope on this device; class and subject lists come from the sheet (or demo).
- **Mock:** RDs2 class chip / top bar: [top-bar-v7.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/v7/top-bar-v7.png), GO composite [v6-1col.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/page-v6/v6-1col.png), [v6-2col.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/page-v6/v6-2col.png). Classes panel: [frame-1.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/v7/frame-1.png), [frame-2.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/v7/frame-2.png), [frame-3.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/v7/frame-3.png). Earlier G5d bar: `docs/mockups/v08/G5d-slim.png`.

### F-SH-02 Dock
- **Status:** LIVE on Beta v0.10.0-beta.1 (since the first betas). The dock is Overview · Checklist · Settings (Settings replaced More in v0.8.0-beta.3).
- **What you see:** A floating dock with Overview, Checklist and Settings.
- **How to use it:** Tap a tab. The highlight pill slides to it; motion is reduced if the device asks for less motion.

### F-SH-03 Night / Day / Auto look
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** A dark Night look and a light Day look; Auto follows the device.
- **How to use it:** Settings › Appearance › Theme.
- **Rules:** Remembered on this device. Day uses calmer glows; text stays readable on the page and on cards.
- **Data:** `prefs` on this device.
- **Mock:** Day/Night pairs under `docs/mockups/` (every `*-day.png` and `*-night.png`).

### F-SH-04 Footer line
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** “Driftline · Beta · v… · test copy”. Save state is not written as text in the footer (the Sync row’s status dot covers that).

### F-SH-05 PWA install and auto-update
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:** The app has its own install scope and cache, so it never touches the old SoW (/sow/) caches. See also F-SH-06.

### F-SH-06 Update ready, never reload mid-work
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.8.0-beta.3).
- **Rules:** A new version found before the first tap applies at once. After you have started work, it only lights the Settings › Updates dot and waits for “Restart to update”. Coming back to the app checks for updates.
- **Data:** update state on this device.

### F-SH-07 Undo control (RDs2)
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.9.0-beta.3).
- **How to use it:** Tap = Undo. Press and slide down = Redo (the icon flips; a quick flick down also redo). Slide left = Cancel. A solid label over the chip says what releasing will do (“Nothing to redo” when there is none).
- **Rules:** A one-time hint after the first undo: “Hold or swipe down to redo.” See F-SY-04 for what can be undone.
- **Mock:** RDs2 Undo way 2: [board.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/undo-v2/board.png), [frame-1.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/undo-v2/frame-1.png), [frame-2.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/undo-v2/frame-2.png), [frame-3.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/undo-v2/frame-3.png), [frame-4.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/undo-v2/frame-4.png).

### F-SH-08 Shortcuts ＋
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.9.0-beta.3).
- **How to use it:** Tap ＋ to open Pending · 1/2 · Search straight down; tap outside or ✕ to close. Hold about 100 ms, slide and release to pick one.
- **Mock:** RDs2 shortcuts ＋ (plus rotates to ✕): [board.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/shortcut-icons/board.png).

### F-SH-09 Phone Back
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.9.0-beta.11).
- **Rules:** The phone’s Back button goes back one step in the app. Every sheet, hold menu, panel, shortcuts row, template menu, Settings page and pushed screen holds one history entry. Back closes the top one.

---

## 2. Overview (your class list)

### F-OV-01 Class cards
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.8.0-beta.2).
- **What you see:** “Overview” with today’s date, then one card per class + subject + type:
  - title such as “KG-A · English HW”, with an amber dot when an older date still has copies to come in;
  - a big “14/24” for today (a dash when the date is still ahead);
  - the topic (“Next: …” when ahead);
  - date tabs: today and this week’s dates ahead (max 3; otherwise the first one ahead), the first underlined; ＋; All ›.
- **Rules:** Cards with a date today come first; the order is otherwise stable. Weekday names are always generated from the date, never typed by hand.
- **Data:** read-only from the current sheet (or demo) state.
- **Mock:** `docs/mockups/v08/O2g-overview.png`

### F-OV-02 Tap a card or a date to open its checklist
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** Tapping the card opens Checklist on its current date; tapping a date tab opens that exact date.
- **Rules:** The open action carries both the class and the session.

### F-OV-03 Filter chips
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** All · each class · a divider · each type (CW, HW, Test). One class and one type can be on together; tapping an on chip turns it off; All clears both.
- **Rules:** Chips come from the sheet; nothing is hard-coded. Not remembered between visits.

### F-OV-04 All dates
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.8.0-beta.2).
- **What you see:** “KG-A · English HW”, “All dates · newest first”, ＋ Add date and (in the hold menu) Share; dates grouped by month and week (“This week · 2–8 Nov”) on a timeline. Today is blue with a Today tag, older dates with copies still to come in are amber, dates ahead are hollow with a dash, finished ones read “24 ✓”.
- **How to use it:** All › on a card or All dates in the hold menu; tap a row to open that date; ‹ goes back to Overview. Hold a row (since v0.9.0-beta.12) for the date menu: Share, Open, Reschedule. The row itself has no share icon; a tap still opens the date.
- **Mock:** `docs/mockups/v08/O2e-alldates.png`

### F-OV-05 + New date
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** ＋ on each Overview card, Add date in the hold menu and on All dates, and “＋ New” in the date sheet strip. New date is already set to the class’s next class day.
- **Rules:** It never makes two sessions with the same label (CW/HW/Test) on the same day; it shows the collision note instead (F-DT-05). Classes come from the sheet. When connected, a new date reaches the sheet even before its first tick (since v0.9.0-beta.16).
- **Mock:** `docs/mockups/v07b/add-phone-night.png`, `docs/mockups/v07b/dup-phone-night.png`, `docs/mockups/v07b/dates-phone-night.png`

### F-OV-06 Press and hold a card
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** Hold a card (about half a second) or right-click it: the card lifts, the page blurs, and a menu shows Share, All dates, Add date, Reschedule.
- **Rules:** Moving the finger cancels the hold (scrolling stays free); the tap that ends a hold does not also open the card; Esc or a tap outside closes. Share and Reschedule act on the card’s current date. You can also share any date from Overview (since v0.9.0-beta.9).
- **Mock:** `docs/mockups/v08/O2g-hold.png`

---

## 3. Checklist

### F-CL-01 Ticking grid (RDs2 table)
- **Status:** LIVE on Beta v0.10.0-beta.1 (RDs2 table since v0.9.0-beta.3).
- **What you see:** A table of # · Names · date columns. Date columns are 56 px, flush right, with the date over the count or the topic (Settings › Column dates). Dates run oldest → newest, so the selected (primary) date is always the rightmost column. Ticks are a filled rounded box with a check stroke: blue when done, amber when late, green in the second date.
- **How to use it:** Tap a box to tick or untick it.
- **Rules:**
  - A tick is one cell, identified by session and roll.
  - When two changes meet on the old save path, the newer time wins. On the op log (F-SY-09), Set wins for ticks and the sheet wins for Left.
  - Future dates show soft empty boxes.
  - The row flash after a jump fades once and clears itself (since v0.9.0-beta.11).
- **Data:** ticks written through the one write path (F-SY-01).
- **Mock:** `docs/mockups/v07d/late-blue-phone-night.png`, `docs/mockups/v07d/checklist-desktop-night.png`

### F-CL-02 Date headers
- **Status:** LIVE on Beta v0.10.0-beta.1 (RDs2; the older glass column tabs are gone).
- **How to use it:** Tap a date header to open the date sheet (F-DT-01). The count or topic under the date is a setting (F-ST-12).
- **Mock:** RDs2 A5 table header: [A5-rest.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/header-v3/A5-rest.png), [A5-col2.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/header-v3/A5-col2.png); later locked header tint to the left edge: [360-night-1b-header-crop.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/newer-locked/header-tint-rail-beta.6/360-night-1b-header-crop.png). Earlier glass column tabs: `docs/mockups/v08/G5d-slim.png`.

### F-CL-03 Second date on the phone
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.9.0-beta.3).
- **What you see:** A drawer to the left of the primary date. Its ticks are green.
- **How to use it:** Open it with the 1/2 shortcut, a swipe left on a date header, or the right-edge grip. Swipe right or the grip closes it. 1/2 is remembered on this device (default 1).

### F-CL-04 Swipe to tick
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **How to use it:** Press a box and swipe sideways along that name’s row; with two dates showing, every box you cross takes the first box’s new value. Up and down scrolls. The whole swipe is one Undo step. A small wobble still counts as a tap.
- **Rules:** It engages after a short travel. Once engaged, the swipe still counts when the finger ends off the box; past either end of the row the end box counts. Developer option: Swipe to tick.

### F-CL-05 A–Z rail
- **Status:** LIVE on Beta v0.10.0-beta.1 (RDs2: left side, all letters).
- **What you see:** A letter strip on the left, ending above the dock. Letters that have no names are dimmed; the current letter is blue. On a short landscape screen, every other letter is shown. The old “move the rail to the other side” setting is gone.
- **How to use it:** Tap or scrub a letter to jump to the first name with that letter. Settings › Appearance › Hide unavailable letters can hide empty letters.
- **Data:** rail preference on this device.
- **Mock:** RDs2 left A–Z rail (also in the A5 header mocks on F-CL-02): [360-night-1-checklist.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/newer-locked/header-tint-rail-beta.6/360-night-1-checklist.png), [360-night-1c-rail-scrub.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/newer-locked/header-tint-rail-beta.6/360-night-1c-rail-scrub.png).

### F-CL-06 Find a name (search in place)
- **Status:** LIVE on Beta v0.10.0-beta.1 (RDs2: in the Names header, not a separate bar row).
- **How to use it:** Tap Names 🔍, use the Search shortcut, press `/`, or (on desktop) start typing. The header shows “n of 24” and ✕. Esc or Enter closes. Phone Back also closes name search (since v0.9.0-beta.11).
- **Rules:** Matches are ranked: roll number, first name, other word, several words, initials, part of a name, letters in order, one typo. It ranks names but never hides any. A single letter jumps like the A–Z rail. The found name is centred and flashes.

### F-CL-07 Name toast and twins
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **How to use it:** Tap a shortened name to see it in full.
- **Rules:** Pupils with the same name are told apart by roll number: a small #roll shows, and the toast includes it.

### F-CL-08 Keyboard
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Keys:** Arrows, Home, End, PgUp and PgDn move between boxes. Space or Enter ticks. Ctrl/Cmd+Z undoes; Ctrl+Y or Ctrl/Cmd+Shift+Z redoes. `/` opens search. ⇧O opens the quick overview.

### F-CL-09 Weeks view
- **Status:** LIVE on Beta v0.10.0-beta.1 (off by default).
- **Rules:** Turn it on in Settings › Appearance › Week groups. It works on desktop or a phone held sideways, showing up to 9 dates with a thin line where each week starts. Remembered on this device.

### F-CL-10 Quick overview cards
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **How to use it:** Open it by swiping up on the Checklist dock tab (the sheet follows the finger, opens past a short drag or on a quick flick, else snaps back; a tap stays a tab tap), the strip above the dock, or ⇧O. Close it by swiping down, Esc, ✕ or a tap outside.
- **What you see:** One card per visible date (two side by side with 1|2 = 2): the day pill (amber when past), done/total, “+N since …” and Share.
- **Rules:** A developer-only style picker (D4 · E1 · E2 · E3 · E4) lives in Settings › Developer options › QO card style, or hold the Quick overview title to step through them.
- **Mock:** RDs2 QO cards (D4 default, E1–E4 as a dev toggle): [qo-card-v1/D4.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/qo-card-v1/D4.png), [qo-card-v2/D4.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/qo-card-v2/D4.png), [E1.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/qo-card-v2/E1.png), [E2.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/qo-card-v2/E2.png), [E3.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/qo-card-v2/E3.png), [E4.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/qo-card-v2/E4.png). Later locked fill (matches beta.5): [night-d4-card0.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/newer-locked/qo-fill-beta.7/night-d4-card0.png), [night-e1-card0.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/newer-locked/qo-fill-beta.7/night-e1-card0.png).

### F-CL-11 “+N since” cycle and Share sheet
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:**
  - “+N since 10:40” counts ticks since the app opened; tap to cycle to “this hour” (since the top of the IST hour) and “today” (since IST midnight). Three dots show which one.
  - Share opens a sheet: an editable message (Reset brings the list back), Copy, and WhatsApp · SMS · More where the device has them. (The Keep target was removed in v0.9.0-beta.10.) Date pills and template chips sit in one block and scroll sideways.
- **Rules:** Ticks with no time are never counted. Over about 1500 characters it warns that WhatsApp may cut it off. Share buttons are off while the message is empty. Templates: F-TP-01.
- **Mock:** `docs/mockups/v08/Q2e-share.png`, `docs/mockups/v08/Q3-since-cycle.png`

### F-CL-12 One-time gesture hints
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:** Each hint shows once per device and is dismissible (swipe to tick, quick overview, hold on Overview cards, hold-to-redo, and any others the app still tracks). There is no permanent help text.
- **Data:** hints on this device.
- **Mock:** `docs/mockups/v061/hint-phone-night.png`

### F-CL-13 Sort names
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.9.0-beta.13).
- **How to use it:** Settings › Sort names, or hold menu A on the # / Names header. A–Z, Roll, or Pending, each with its own ↑ / ↓. The header shows the active sort.
- **Rules:** Remembered on this device. Pending counts are frozen for the current sort and dates, so rows don’t jump mid-tap.
- **Data:** sort preference on this device.

### F-CL-14 Pending filter
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **How to use it:** The Pending shortcut (F-SH-08) shows names still to come in on the visible dates.

---

## 4. Late submissions and back-date

### F-LT-01 Late rule
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.7.0-beta.1).
- **Rules:**
  - A copy is **late** if it is marked after **midnight IST at the end of the session’s scheduled day**.
  - This is re-checked whenever dates, ticks or sync change, because a scheduled date can move.
  - Ticks with no known marked time are never guessed to be late.

### F-LT-02 Mode pill: “Marking late submissions” / “Marking on back-date”
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** A small pill above the dock. It appears **only** when the open session’s due time has passed.
- **How to use it:** Tap the pill to switch between “Marking late submissions” (the default) and “Marking on back-date”.
- **Rules:** The pill goes back to late mode when you open another date, except when you only quickly switch dates and return within a short window.
- **Mock:** `docs/mockups/v07d/late-blue-phone-night.png`, `docs/mockups/v07d/back-blue-phone-night.png`, `docs/mockups/v07d/quick-blue-phone-night.png`

### F-LT-03 Late Submission toast
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** A “Late Submission” toast that can be swiped away whenever you tick in late mode.

### F-LT-04 Amber notch on late ticks
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** A small amber corner notch on a blue tick that was marked late.
- **Rules:** The notch appears only on ticks, never on Overview cards.

### F-LT-05 Mark on back-date
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:** In back-date mode, a tick is recorded as marked on the scheduled day, so it is **not late**. Use it when the copy was handed in on time but you didn’t mark it before the due date.
- **Data:** a per-tick marked day, kept separately from the “when it was last edited” time so sync rules stay fair. Late and back-date marks sync between phones once the test copy’s bridge includes the Marks tab (bridge 0.51.0-dl.2). On an older bridge they stay on each phone, with no error.

---

## 5. Dates

### F-DT-01 Reschedule sheet
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.8.0-beta.1).
- **What you see:** A short sheet with the existing-date chip strip (tap one to open that date until something has changed); “＋ New” is the last chip. A quiet line such as “14 ticks · Letters M & N ✎”. Three wheels in the order **Month | Date | Day**, the year “2026 ⌄” centred above the headings, and Cancel next to the action button. The warning sits in a fixed slot so the sheet doesn’t jump (since v0.9.0-beta.11). The pill strip never shrinks and scrolls sideways (since v0.9.0-beta.12).
- **Rules:**
  - The button stays dim until something changes. Then it reads “Move to Fri 6 Nov” or “Save topic”.
  - Tapping outside the sheet cancels it.
  - Ticks move with the date, and a toast appears after saving.
  - When connected, Reschedule, + New date, topic edits, and Undo/Redo of them reach the sheet with the next save (since v0.9.0-beta.16).
  - If the sheet refuses a move (another phone already has that day), a bottom message says so and the date stays where it was, with its ticks (since v0.9.0-beta.17).
  - Restoring a snapshot taken before a date move restores the ticks on the date’s new day and no longer brings the old date back (since v0.9.0-beta.17).
- **Mock:** `docs/mockups/v08/G5d-datepanel-dial3.png`. Older: `docs/mockups/v07g/untouched-phone-night.png`, `docs/mockups/v07g/untouched-phone-day.png`, `docs/mockups/v07g/edited-phone-night.png`, `docs/mockups/v07g/edited-phone-day.png`, `docs/mockups/v07g/topic-editing-phone-night.png`, `docs/mockups/v07g/cross-year-phone-night.png`, `docs/mockups/v07g/collision-phone-night.png`; `docs/mockups/v07f/changed-phone-day.png`, `docs/mockups/v07f/changed-phone-night.png`, `docs/mockups/v07f/default-phone-day.png`, `docs/mockups/v07f/default-phone-night.png`, `docs/mockups/v07f/year-expanded-phone-night.png`.

### F-DT-02 Wheels: Month | Date | Day
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:** Every wheel spins. Spinning the **Day** wheel moves to that weekday in the same week (Monday to Sunday). Tapping a value that isn’t centred snaps it to the centre. The Date wheel is clamped to the length of the month.

### F-DT-03 Year pill
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:** The pill is quiet for the current year and accented for any other year. Tap it to change the year.

### F-DT-04 Existing-date chips
- **What you see:** A strip of chips for the class’s existing dates, ending with a New chip.
- **How to use it:** Tap a chip to open that date (until you have started an edit).

### F-DT-05 Collision note
- **Rules:** Moving or adding a session onto a day that already has the same label shows a gentle note, and the button is disabled. Two different labels on the same day are allowed.

### F-DT-06 Edit topic
- **How to use it:** Tap the topic line to edit it in place. Saving it is a separate action from moving the date.

### F-DT-07 Old-date look
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:** Opening a past date uses a clearly different look (amber is locked for old dates), so it’s obvious this is old data.

---

## 6. Saving, sync and safety

### F-SY-01 One write path and auto-save
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:**
  - When connected to the test copy, ticks go to the engine: an offline queue, one writer across tabs, and a broadcast so every tab hears every tick.
  - Saving starts after a 3-second grace period and retries every 15 seconds. A request to the bridge times out after 60 seconds (since v0.9.0-beta.14).
  - Waiting ticks are sent when the app is hidden or comes back online.
  - In demo mode, ticks stay on the device.
  - After “Back to demo” or re-pair, the old sync loop is stopped so it can’t keep saving or retrying.
- **Data:** outbox and ticks on the device; then the test copy when connected.

### F-SY-02 Status
- **Status:** LIVE on Beta v0.10.0-beta.1 (the old dot on the class pill was removed with RDs2).
- **What you see:** A small status dot on Settings › Sync: saved, saving, offline or not-saved. Its label says which, for screen readers. A toast appears after some actions (for example a refused date move, or “Setup file saved”).

### F-SY-03 Quick sync
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:** The app pulls every 4 seconds while visible, and right away on focus or when coming back online. On the old save path, merging is per box, newest wins, and ticks still waiting to save are never overwritten. On the op log, see F-SY-09.

### F-SY-04 Undo / Redo
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:** Kept on the device across restarts, up to **60** steps (ticks and date edits together; since v0.9.0-beta.15). A swipe counts as one step. Date moves, new dates and topic edits are undo steps too; Redo brings them back in order with ticks. Any new action clears Redo. If the phone storage is full, the oldest steps go first and the tap still saves. On the op log, Undo and Redo become new changes so every device follows them.

### F-SY-05 Snapshots and Restore
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **Rules:**
  - A snapshot is taken on open and every 10 minutes while saved; 12 are kept, inside a storage budget so a term of data can’t fill the phone and lose taps.
  - Settings › Backups › Snapshots lists them; **Back up now** takes one immediately (this is an in-app snapshot, not a file download).
  - Restore (and Admin › Load a snapshot) saves a “Before restore” / “Before you loaded a snapshot” snapshot first.
- **Data:** snapshots on this device (`snapshots-demo` or `snapshots-copy`).
- See also F-AD-02, which is the Admin path for loading a snapshot and can undo it from the Admin pop-up.

### F-SY-06 Connect to the test copy
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **How to use it:**
  - Type a 6-digit pairing code from a device already on SoW Beta: Settings › Pair a device.
  - Or open a setup file. The old SoW setup file is accepted too. A newer file version says “update the app first”. Exported files include a version stamp and the sheet address, never a live-sheet hook-up.
  - Settings › Export setup file (since v0.9.0-beta.13) is available once you are connected (disabled in demo, with “Connect with Sync first”). It asks you to confirm the sheet, then Save file or Share.
- **Rules:** The connection is accepted only if the bridge’s ping reports the **test copy**. The token stays on the device. The live sheet is never touched. `?demo` forces demo data.
- **Data:** token and bridge address on this device only.

### F-SY-07 Devices list
- **Status:** LIVE on Beta v0.10.0-beta.1 (needs a devices-capable bridge on the test copy; otherwise the page explains that the list isn’t available yet).
- **What you see:** Settings › Pair a device shows this device’s name and, when supported, each device’s name and when it was last seen, with Remove.

### F-SY-08 Save/Load backup file
- **Status:** Deferred (parked: “save saving for later”). **Back up now** in Settings is not this: it takes an in-app snapshot (F-SY-05).

### F-SY-09 Op-log sync
- **Status:** **Dormant** on Beta v0.10.0-beta.1 (built in v0.9.0-beta.18). The app uses the op log only when the test copy has been migrated and the bridge’s ping says the op log is on. Until then the old save path (`push`) stays, and nothing about everyday ticking changes.
- **What it will do, once on:** every change is an op (taps, marks, Reschedule, + New date, Undo/Redo and Restore). Ops are merged by order, not by the phones’ clocks: **Set wins** for ticks, **the sheet wins** for Left, later receipt otherwise. Nothing is lost; clashes are kept for Sync › Review (F-RV-01). Waiting changes on the old path are converted once.
- **Rules:** The matching bridge (0.60.0-ol.1) is in the repo and **has not been deployed**. Migrating the test copy is a separate, asked-for step (backup first). This features sheet does not include those steps.
- **Data:** a local op log in IndexedDB on this device, plus the test copy’s hidden Ops / Base / Conflicts tabs after migration.

---

## 7. Settings

### F-ST-01 Settings home
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.8.0-beta.3; rows added through v0.10).
- **What you see:** Quiet grouped rows, each opening a full page with ‹ back:
  - **Appearance:** Theme Night | Day | Auto; Contrast; Display size; Column dates; Week groups; Hide unavailable letters; Animations; Haptics (Off · Light · Normal · Strong).
  - **Sync & pairing:** Sync (status dot; code, setup file, demo note; Clashes › Review when there are any); Pair a device; Export setup file.
  - **Session & names:** Session (only with the Past sessions developer flag); Sort names; Share templates. The shorthands row is Locked not built.
  - **Backups:** Snapshots; Back up now.
  - **Admin:** Load a snapshot, Rewind to a time, Start new year, Past years (F-AD-*).
  - **App:** Updates; Developer options (Swipe to tick, Letter bubble, Past sessions (preview), QO card style, Release channel, and related toggles); About (version · Beta).
- **Mock:** `docs/mockups/v08/S1-settings.png`, `docs/mockups/v08/S1-settings-day.png`

### F-ST-11 Display size
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.8.0-beta.5). Default is today’s look (all 100%).
- **What you see:** Settings › Appearance › Display size (Standard / Compact / Custom), with Fine-tune sliders for Overall, Text, Row spacing, Tickboxes, Date headers and Navigation. Reset to default. Changes apply live.
- **Rules:** Saved on this device only (not synced). Text never goes under a readable size; tickboxes and navigation keep a comfortable tap target.
- **Mock:** RDs2 chip breathing room at every Display size: [beta5-night-standard.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/newer-locked/breathing-room-beta.5/beta5-night-standard.png), [beta5-day-standard.png](https://github.com/steph1420/agent-common/blob/main/handovers/lfps-sow/assets/locked-rds2-20261110/newer-locked/breathing-room-beta.5/beta5-day-standard.png).

### F-ST-12 Column dates and haptics
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.9.0-beta.3).
- **What you see:** Date format 10/11 · Tue 10 · 10 Nov; under the date, Count or Topic. Haptics: Off · Light · Normal · Strong. Remembered on this device.

### F-ST-13 Animations
- **Status:** LIVE on Beta v0.10.0-beta.1 (since v0.9.0-beta.9).
- **What you see:** Settings › Appearance › Animations, with a scale and Motion details for individual moments (toasts, sheets, and so on). You can turn moments off one by one. Remembered on this device.

### F-TP-01 Share templates
- **Status:** LIVE on Beta v0.10.0-beta.1 on the app side (since v0.8.0-beta.3). Syncing templates between devices needs the prefs actions on the test copy’s bridge; until then templates stay on the device.
- **What you see:** Settings › Share templates: template pills, the template text with highlighted variables, “Tap to add” chips, a live preview, and Rename · Duplicate · Set default · Move · Delete · Restore default templates. A cloud when synced.
- **Rules:** Seeds include Pending (default), Submitted, Completed, Not submitted. Templates are saved under their own key so the old app’s keys are never overwritten. Newer wins when they do sync; never on the live sheet.
- **Mock:** `docs/mockups/v08/S2-share-template.png`

### F-SH-10 Session switch (developer preview)
- **Status:** LIVE on Beta v0.10.0-beta.1 behind Developer options › Past sessions (preview), off by default. Demo data only until the sheet has past years. The official Past years tool is F-AD-05.
- **What you see:** Overview header opens a Session sheet (this year, earlier years, “Past years are view-only”). A past year is amber and read-only, with a “Viewing … | Back to now” pill above the dock.
- **Rules:** School years run April–March. Nothing can be written in a past year; sync updates are ignored and Back to now pulls again. Turning the flag off goes back to now.
- **Mock:** `docs/mockups/v08/O3-session.png`, `docs/mockups/v08/O3-session-open.png`, `docs/mockups/v08/O3-session-past2.png`, `docs/mockups/v08/G5d-past.png`

---

## 8. Settings › Admin (v0.10.0-beta.1)

These are the tools added for recovery and the school-year turn. Each one says what it will do first, then asks. A pop-up **Undo** appears at the top right of Admin only while there is something to undo.

### F-AD-01 Admin home
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** A note “These change every device · you can always undo”, then four cards: Load a snapshot, Rewind to a time, Start new year, Past years.
- **Rules:** On the old save path (demo, or the test copy before the op log), some steps only cover this phone’s changes, and Start new year waits (see below). The pop-up Undo is separate from the checklist Undo (F-SH-07).

### F-AD-02 Load a snapshot
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** The snapshot list (automatic, when the app opened, you backed up, before you loaded a snapshot). Pick one, then a confirm sheet with a plain-English preview (“it will …”). If nothing would change, the Load button stays off.
- **Rules:** Brings ticks, dates and topics back to that moment. A date that had already moved keeps its new day. Undoable from the Admin pop-up. A “Before you loaded a snapshot” snapshot is saved first.

### F-AD-03 Rewind to a time
- **Status:** LIVE on Beta v0.10.0-beta.1.
- **What you see:** Quick picks (just before each burst of changes) or Other time…. A preview such as “This will remove 3 ticks made after 10:07 PM IST”.
- **Rules:**
  - Works out the state at that time from the change history and saves the **difference as new changes** (nothing is deleted).
  - You can’t go before 1 April of this school year, or the last Start new year.
  - On the op log it covers every device; on the old save path (demo, or the test copy today) it covers this phone’s changes, and the page says so.
- **Data:** change history (op log, or this phone’s journal on the old path).

### F-AD-04 Start new year
- **Status:** LIVE on Beta v0.10.0-beta.1, with a wait on the test copy until the op log is on.
- **What you see:** A summary: this year is put aside, every class starts fresh, admission numbers are kept as they are, the old year opens in Past years. Then Start new year, or Not now.
- **Rules:** One step, every class at once. A second tap does nothing. You can undo it. **On the test copy before the op log, the button is disabled** and the page says it is waiting, so no rows are removed there.

### F-AD-05 Past years and Pull into this year
- **Status:** LIVE on Beta v0.10.0-beta.1. Pulling a class list or named children is **Locked not built** until the SOW Register is connected (the page says so and those ticks are off except in demo).
- **What you see:** A list of past years; a look-only year (classes, recent dates with counts — ticks and names can’t be changed here); then **Pull into this year**: add to a class, optional class list, chosen children, dates and topics (same weekday this year).
- **Rules:** Always added next to this year’s work, never in place of it. A name or day already there is skipped. Undoable. The Register is not called from this release (`registerHooks` is in place, unused).

---

## 9. Sync › Review (v0.10.0-beta.1)

### F-RV-01 Clashes and Review
- **Status:** LIVE on Beta v0.10.0-beta.1. The list fills when the op log has settled clashes (F-SY-09). On the old save path the Clashes row stays hidden when there are none. Everyday sync does not stop for a clash.
- **What you see:** On Settings › Sync, a Clashes row with the count when there are any (“N sorted out by the rules · nothing lost”). Review lists each clash by day: Kept / Other, the rule (for example Set wins, Sheet wins), and Change. A pop-up Undo at the top right (Review only, while there is something to undo) puts the kept answer back.
- **Rules:** The list itself changes nothing. Change asks first, then saves the other answer as a **new change**, so every phone and the sheet follow it. Undo on this page is the Review pop-up, not the checklist Undo.

---

## 10. How features connect

```mermaid
flowchart TD
  classes[Classes and subjects] --> dates[Dates and topics]
  dates --> marks[Ticks and late marks]
  marks --> overview[Overview cards]
  marks --> checklist[Checklist]
  overview --> checklist
  settings[Settings] --> display[Appearance and size]
  settings --> sync[Sync and pairing]
  settings --> backups[Snapshots]
  settings --> admin[Admin]
  sync --> sheet[Test copy sheet / bridge]
  sync --> review[Review clashes]
  checklist --> sync
  dates --> sync
  backups --> admin
  admin --> recover[Load snapshot / Rewind]
  admin --> year[Start new year / Past years]
  year --> classes
  recover --> marks
  recover --> dates
```

In plain English:
- **Classes and subjects** come from the test copy (or the demo). They own **dates**, and dates own **ticks**. Overview is a read of that tree; Checklist is where you change ticks.
- **Sync** is the only door to the sheet. Pairing (a code or a setup file) stores a token on the device, then auto-save and Quick sync keep ticks, dates and topics in step. The live sheet is never that door.
- **Undo** on the checklist walks back recent taps and date edits on this phone. **Admin Undo** and **Review Undo** walk back the big recovery and clash decisions.
- **Snapshots** sit under Settings › Backups and also feed Admin › Load a snapshot. They are how you recover a moment; Rewind uses the change history instead.
- **Start new year** puts the current tree aside in **Past years**. Pull into this year can add names or dates beside the new year’s work (names need the Register, not connected yet).
- **Settings › Appearance** only changes how the same data is shown (theme, size, column dates, weeks, haptics, motion). It does not change ticks.
- **Share** reads the current ticks and templates; it never writes the sheet by itself.
- The **op log**, once the test copy is migrated, is the shared change history that Review, Rewind-across-devices, and “changes every device” Admin steps depend on. Until then, the old save path still ticks, saves and syncs as today.

---

## 11. Data the app keeps

On the device:
- Sheet state: subjects, roster, sessions (id `subjectKey|YYYY-MM-DD`) and ticks (id `sessionId|roll`).
- Preferences, view (including 1/2 dates and weeks), device name, hints, favourites, sort, display size, animations and haptics.
- Pairing token and bridge address (this device only).
- Outbox (waiting saves), undo/redo, snapshots, Admin undo stack.
- Demo ticks when not connected.
- Local op log in IndexedDB, used only when the sheet is on the op log.

The app may call the test-copy bridge for: `ping`, `pull`, `push`, pairing and devices, and — once migrated — `opsPush` / `opsPull`. It never calls the live sheet.

---

## 12. Locked not built, or waiting

- **Smart lists** (LISTS › + New list): Locked not built.
- **Name shorthands** in Settings: Locked not built.
- **Save/Load backup file** (F-SY-08): Deferred. In-app snapshots are live.
- **SOW Register** (class list and children when pulling a past year): Locked not built. Demo can still try those ticks.
- **Op-log migration and the 0.60.0-ol.1 bridge:** Dormant; waiting for a separate, approved deploy and migrate on the test copy. Not done in this release.
- **Start new year on the test copy** waits until the op log is on, so no rows are removed there.
- **Template sync between devices** and the **devices list** need the matching actions on the test copy’s bridge; the app is ready.
- **Late/back-date marks between phones** need the Marks-tab bridge on the test copy; until then they stay on each phone.

---

## 13. Feature tour order

1. F-OV-01 Your classes
2. F-OV-02 Tap to open
3. F-OV-06 Hold a card / F-OV-04 All dates
4. F-CL-01 Tap to tick
5. F-CL-04 Swipe to tick
6. F-CL-14 Pending / F-CL-03 Second date
7. F-CL-05 A–Z and F-CL-06 Find a name
8. F-LT-02 Late pill
9. F-DT-01 Reschedule
10. F-CL-10 Quick overview
11. F-SY-02 Status / F-SY-06 Connect
12. F-SY-05 Snapshots and F-AD-01 Admin
13. F-RV-01 Review (once the op log has clashes)
