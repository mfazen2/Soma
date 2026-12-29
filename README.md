# Soma — health log

Soma is a self-contained, single-file health log for symptoms, period episodes, food/reactions, and medications. It can be hosted on GitHub Pages. Everything you record is stored in the browser as JSON. There is no backend, no account, no analytics, and no network request after the page loads.

Open `index.html` to use it. The app uses hash routes: `#symptoms` (default), `#cycle`, `#food`, `#medications`, `#calendar`, and `#export` (`#medication` and `#meds` also open Medications).

## Features

- **Sections and navigation:** the header links switch between Symptoms, Cycle, Food, Medications, Calendar, and Export & backup. Each section has its own title, browser-history entry, and deep link. Back/forward and reloading a section URL work as expected.
- **About section:** the first time the log is opened in a browser, an **About this log** panel appears at the top. It explains what the tool records, where data is stored, how exports work, and that it is not medical advice. After that first visit the panel stays hidden and can be shown or hidden with the **About** button in the header. The seen state is stored in `localStorage` under `soma.about.seen.v1`, with a `sessionStorage` fallback if `localStorage` is unavailable.

### Symptoms

- **Symptom picker** with 12 preset choices: Aching, Soreness, Twinging, Throbbing, Sharp pain, Burning, Nausea, Dizziness, Fatigue, Cramps, Stiffness, and Tingling.
  - Click a chip to select it; click it again to clear the selection.
  - Add your own symptom with the **Add** button or by pressing `Enter` in the symptom input. New symptoms appear under **Your symptoms** and are saved for next time.
  - Each custom symptom chip has a small **×** delete button. Deleting removes only the shortcut from your list; existing entries that use that symptom are unchanged. Deletion shows an 8-second **Undo** action and persists across reloads. Preset symptoms cannot be deleted.
  - Typing a name that already exists selects the existing symptom instead of creating a duplicate. Matching is case-insensitive.
  - A symptom typed but not yet added is also accepted when you save the entry; it is added to your list at that point.
  - Custom symptom names are limited to 80 characters and capped at 60 saved symptoms per browser.
- **Multiple locations:**
  - Select one or more locations from the dropdown; each choice is added as a removable chip and the dropdown resets so another can be added. The same location cannot be added twice.
  - Tap or click regions on the body map to toggle them on and off. Selected regions turn red; the map panel readout shows the count or the single selected location, and its clear button removes all selected locations.
  - Selections can span the front and back views. Switching views keeps every selection, and adding a back-only location from the dropdown switches to the back view automatically.
  - 22 body-map regions across front and back views (19 regions per view): Head, Neck, Chest, Abdomen, Pelvis, Upper back, Lower back, Buttocks, Left/Right upper arm, Left/Right lower arm, Left/Right hand, Left/Right thigh, Left/Right knee, Left/Right lower leg, Left/Right foot.
  - Additional side-panel locations available from the **Locations** selector: **Eyes**, **Nose**, **Throat**, and **Ears** under Head & neck; **Uterus** under Torso; and a **Joints** group with **Joints**, **Left/Right shoulder**, **Left/Right elbow**, **Left/Right wrist**, **Left/Right hip**, and **Left/Right ankle**. These have no body-map hotspot and stay selected across Front/Back view changes.
  - The arms are split into upper arm and lower arm, with the hand as a separate region. The figure is a plain, featureless silhouette with no gender cues. Left and right match the viewer's perspective and are marked with `L` / `R`.
  - Regions are keyboard reachable and toggleable with `Enter` or `Space`.
  - Saved entries show every selected location as a chip.
  - Older saved entries that used the former single `Left arm` / `Right arm` locations still load, display, export, and group correctly; those two legacy IDs are no longer offered for new selections.
- **Intensity:** 1–10 slider with a color scale (green for Mild, deep blue for Moderate, red for Severe) and labels.
- **Notes:** optional, up to 1,000 characters.
- **Backdating:** a **When** row contains date and time inputs. They default to the current time and update until you edit them; an untouched default uses the actual save time. **Set to now** resets both fields. Future dates and times are rejected with an inline error. The saved timestamp uses the local calendar date and time you chose.
- **History:** entries grouped by local day, with count, average intensity, most-logged location (counting each entry once per location it includes), number of distinct locations logged when no location repeats, and latest entry time.
- **Entry actions:** delete with an 8-second Undo option; Clear all requires confirmation. Clearing entries does not remove saved custom symptoms.

### Cycle

- **Period episodes:** log a start date, optional end date (leave blank for an ongoing period), flow (Spotting, Light, Medium, Heavy), cramps (None, Mild, Moderate, Severe), and optional notes (up to 1,000 characters). Start and end dates default to date pickers with a maximum of today; future dates, an end date before the start, and episodes that overlap another episode (ongoing episodes extend to today) are rejected.
- **Edit and delete:** episodes can be edited or deleted from Cycle history or from the Calendar day panel; deletion offers Undo. Editing an episode keeps its original identity and updates its `updatedAt` value.
- **Overview:** shows the latest period start, the average cycle length, and the estimated next start. Cycle length is measured start-to-start between episodes. Intervals shorter than 15 days or longer than 60 days are ignored, and the average uses the most recent up to six plausible intervals. With fewer than two plausible intervals, no estimate is shown.
- **Estimates are clearly labelled:** the estimated next start uses only the dates you enter and is not displayed as a logged period. Cycle history shows each episode's duration in inclusive days (ongoing periods count through today), flow, cramps, notes, and interval from the previous start when available.
- **Undo:** deleting an episode is reversible during the toast window.

### Food

- **Food library:** add foods by typing a name and pressing `Add` or `Enter`. Names are trimmed, whitespace-collapsed, capitalised on the first letter, matched case-insensitively, and capped at 80 characters; up to 100 saved foods are kept per browser. Tap a saved food chip to include or exclude it for the current entry (up to 30 foods). Each chip has a **×** button that removes it from your saved list; removal offers Undo, and existing food entries keep their recorded food names. A food typed but not yet added is also accepted when you save the entry.
- **Entry fields:** optional meal (Breakfast, Lunch, Dinner, Snack, Drink, Other), date and time with backdating controls (**Now** resets to the current time; future date/time is rejected), reactions, optional reaction intensity, optional onset, optional linked symptom entries, and optional notes (up to 1,000 characters).
- **Reactions:** choose from the 12 preset symptom names plus your custom symptoms. Adding a new reaction also adds it to **Your symptoms** in the Symptom picker, so the two lists stay shared. Up to 30 reactions can be selected per entry. **Reaction intensity** (1–10) is enabled only when at least one reaction is selected and is saved only in that case. Onset choices range from Under 30 minutes through Over 24 hours, plus Not sure.
- **Optional symptom links:** choose symptom entries from the same local day or the adjacent days (±1 day). The candidate list follows the food entry's date and prunes links that no longer fit when the date changes. Deleting a linked symptom entry removes that reference from food entries. If no symptom entries are nearby, the link list explains that.
- **History:** newest first, with time, foods, meal, reactions and intensity, onset, linked symptoms (time, name, intensity), and notes. A summary reports the entry count and most-logged reaction. Deleting a food entry offers Undo.

### Medications

- **Medication:** required name (up to 80 characters, whitespace-collapsed, first letter capitalised).
- **Time taken:** date and time pickers defaulting to the current time, with **Now** to reset. Backdating works the same way as symptoms and food; future dates/times and empty dates/times are rejected.
- **Expected duration:** optional free-text description such as `4 hours`, `2 days`, or `Until finished` (up to 80 characters).
- **Milligrams:** optional numeric dose in mg (positive numbers, decimals allowed). A non-positive or invalid dose is rejected with an inline error; the field displays a `mg` suffix.
- **History:** entries are grouped by local day and listed newest first, showing time, medication, dose badge (when set), and expected duration. A summary reports the entry count and most-logged medication. Deleting an entry offers Undo.
- **Calendar integration:** medication entries appear on the Calendar with an `M` marker (plus `M2`, etc. when more than one entry occurred on that day), in the selected-day panel, and via **+ Medication**, which opens Medications with that date prefilled.

### Calendar

- **Month view:** shows the current month with weekday headings in the browser's locale and week start. **Previous**, **Next**, and **Today** move between months. Today is marked with `aria-current="date"` and a distinct highlight.
- **Markers:** each day shows small letter badges, not color alone — `S` (with a count when more than one) for symptom entries, `P` for logged period days, `F` (with a count when more than one) for food entries, `M` (with a count when more than one) for medication entries, and `est.` for the estimated next period start. The estimated marker is shown only when that day is not already part of a logged period. Days also have full accessible names describing the date and counts.
- **Selected day panel:** shows logged period details (including day number within the episode, flow, cramps, and notes), symptom entries with time, location, intensity, and notes, food entries with time, foods, reactions, intensity, onset, links, and notes, and medication entries with time, medication, milligrams, and expected duration. From here you can delete a symptom, food, or medication entry (with Undo), edit a period (opens Cycle in edit mode), or use **+ Symptom**, **+ Period**, **+ Food**, and **+ Medication** to open that section with the selected date prefilled (at 09:00 for symptom/food/medication forms on earlier days). Return to Calendar and the previously selected day stays selected.
- **Keyboard:** arrow keys move between days (crossing month boundaries when needed), `Home`/`End` jump to the start/end of the week, `Page Up`/`Page Down` change month while preserving the day where possible, and roving `tabindex` keeps a single tab stop in the grid.

### Export and backup

- **Doctor report (DOCX):** choose any combination of **Symptoms** (checked by default), **Cycle**, **Food**, and **Medications** after logging data. Each option shows its current count; **Export DOCX** is disabled when no selected section contains data. Only selected sections with data are included. **Organize symptoms by** selects Chronological (oldest first, grouped by day) or Location (alphabetical body-location sections); the Cycle, Food, and Medications sections are always listed oldest first. See [Word (.docx) export](#word-docx-export).
- **Backup (JSON):** **Export JSON** downloads a complete version 2 backup containing every section, custom symptom list, and saved food list. **Import JSON** merges a backup into the current browser. Imports accept version 2 backups, older version 1 symptom-only exports, partial objects containing any of the section arrays, and raw arrays of symptom entries. Entries are validated and de-duplicated by ID across symptom entries, period episodes, food entries, and medication entries; custom symptoms, custom foods, and reactions are merged into their shared lists. Links on imported food entries to symptom entries not present after the merge are dropped. Import writes all storage keys atomically: if a write fails, earlier writes are rolled back. Files are limited to 2 MB.
- **Storage handling:** storage writes are checked; if storage is blocked or full, the UI reports it. A blocked browser shows a notice and keeps data for the current session only.
- **Multi-tab sync:** open tabs refresh from the `storage` event for symptoms, periods, food entries, medications, and custom lists.
- **Keyboard:** skip link, `Ctrl`/`⌘ + Enter` saves symptom, food, and medication entries, `Enter` adds a typed symptom, food, or reaction, and all chips, map regions, selects, dialogs, calendar days, and toast actions are reachable without a pointer.

## Mobile, performance, and accessibility

- One file: CSS, JavaScript, SVG icons, and the body map are inline. No dependencies, build step, web fonts, external images, or third-party scripts. The only extra assets are the Home Screen / web app icons (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`) and `manifest.webmanifest`.
- About 317 KB uncompressed, roughly 58 KB gzipped, excluding browser-stored data.
- Responsive layout from 320 px phones through wide desktops, including phone landscape widths. The section navigation wraps on narrow screens; calendar cells, day panels, mode/date/time fields, and export controls reflow without horizontal overflow.
- On phone-width layouts, form fields use 16 px text so iOS Safari does not zoom the page when a field receives focus. Date and time selectors stack vertically on phones, calendar day bubbles share row heights, and compact markers stay inside their bubbles. Touch targets are enlarged, custom chips place their delete button beside the chip, and the export controls wrap into full-width rows.
- The wordmark, body map, chips, and controls use system fonts and SVG; nothing depends on hover to be usable on touch devices.
- Accessibility implementation includes semantic landmarks, a skip link, labelled native form controls, grouped toggle buttons with `aria-pressed`, `aria-expanded` / `aria-controls` on the About toggle, `aria-describedby` hints and errors, `aria-invalid` validation, live regions for status and map readouts, native `<dialog>` focus handling, visible focus styles, reduced-motion support, accessible names on icon-only remove/delete buttons and calendar days, and text markers in addition to color.
- Automated `axe-core` scans of first-visit, populated, empty, error, dialog, edit, toast, calendar, export, phone-width, and landscape states return zero violations. Automated checks are not a substitute for testing with real assistive technology; VoiceOver, TalkBack, NVDA, and keyboard-only spot checks are recommended before publishing.

## Run locally

Open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Deploy to GitHub Pages

1. Push this folder to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select your branch (for example `main`) and the `/ (root)` folder, then save.
5. GitHub publishes the site at `https://<your-user>.github.io/<your-repo>/`.

No Jekyll configuration, environment variables, or build command are needed.

## Stored data

All keys are optional. Existing browser data from earlier versions loads without migration; missing keys are treated as empty lists.

### Symptom entries

Saved under `soma.entries.v1`:

```json
{
  "version": 1,
  "entries": [
    {
      "id": "a3f1c2d4-...",
      "symptom": "Tension headache",
      "locations": [
        { "id": "head", "label": "Head", "group": "Head & neck" },
        { "id": "neck", "label": "Neck", "group": "Head & neck" }
      ],
      "intensity": 8,
      "notes": "Started after lunch. Bright light made it worse.",
      "timestamp": {
        "iso": "2026-12-18T22:30:00.000Z",
        "hour": 22,
        "day": 18,
        "month": 12,
        "year": 2026
      }
    }
  ]
}
```

- `locations` is an array of one or more selected locations in the order they were chosen. Each item has a catalog `id`, display `label`, and body-area `group`.
- `timestamp.iso` is the exact UTC instant used for sorting. For a backdated entry it reflects the chosen local date and time.
- `timestamp.hour` (0–23), `day` (1–31), `month` (1–12), and `year` are the local calendar fields when the entry was saved or backdated. Dates and times are displayed in the visitor's locale.
- Entries are stored newest first.
- **Legacy format:** entries saved by earlier versions used a single `location` object or string (and possibly `arm-left` / `arm-right`). On load and import they are converted to `locations` arrays; `arm-left` and `arm-right` are kept as `Left arm` and `Right arm` for existing data only. Entries with no valid location are ignored.

### Custom symptoms

Saved under `soma.symptoms.v1`:

```json
{
  "version": 1,
  "custom": ["Migraine", "Sore throat"]
}
```

Preset symptoms are defined in the app and are not written to storage. Deleting a custom symptom updates this list; Undo restores it at its previous position. Custom symptoms are shared by the Symptom picker and the Food reaction picker, so adding a reaction can add a custom symptom here.

### Period episodes

Saved under `soma.periods.v1`:

```json
{
  "version": 1,
  "episodes": [
    {
      "id": "p7c1d2e3-...",
      "startDate": "2026-11-28",
      "endDate": "2026-12-02",
      "flow": "medium",
      "cramps": "mild",
      "notes": "",
      "createdAt": "2026-11-28T12:00:00.000Z",
      "updatedAt": "2026-11-28T12:00:00.000Z"
    }
  ]
}
```

- `startDate` and `endDate` are local calendar dates in `YYYY-MM-DD` form; `endDate` is `null` while a period is ongoing.
- `flow` is one of `spotting`, `light`, `medium`, `heavy`; `cramps` is one of `none`, `mild`, `moderate`, `severe`.
- Episodes are stored newest-first by start date. An ongoing episode is treated as ending today for overlap checks, calendar markers, history duration, and display.

### Food entries

Saved under `soma.food.v1`:

```json
{
  "version": 1,
  "entries": [
    {
      "id": "f4b2c6d8-...",
      "foods": ["Ice cream"],
      "meal": "snack",
      "timestamp": {
        "iso": "2026-12-18T23:30:00.000Z",
        "hour": 18,
        "day": 18,
        "month": 12,
        "year": 2026
      },
      "reactions": ["Nausea"],
      "reactionIntensity": 7,
      "onset": "1-3h",
      "linkedSymptomIds": ["a3f1c2d4-..."],
      "notes": "Symptoms started about an hour later.",
      "createdAt": "2026-12-18T23:35:00.000Z"
    }
  ]
}
```

- `foods` is a non-empty de-duplicated list of up to 30 food names.
- `meal` is `breakfast`, `lunch`, `dinner`, `snack`, `drink`, `other`, or `null`.
- `timestamp` has the same shape and local calendar semantics as symptom entries.
- `reactions` holds selected symptom/reaction names. `reactionIntensity` is an integer 1–10 and is `null` when no reactions are selected or no intensity was saved. `onset` is one of `under30`, `30-60`, `1-3h`, `3-6h`, `6-24h`, `over24h`, `unsure`, or `null`.
- `linkedSymptomIds` contains IDs of symptom entries in `soma.entries.v1`; references to missing/deleted entries are ignored/removed.
- Entries are stored newest-first by timestamp.

### Saved foods

Saved under `soma.foods.v1`:

```json
{
  "version": 1,
  "custom": ["Ice cream", "Pasta", "Toast"]
}
```

Up to 100 saved foods are stored. Deleting a food updates this list; Undo restores it at its previous position.

### Medication entries

Saved under `soma.medications.v1`:

```json
{
  "version": 1,
  "entries": [
    {
      "id": "m5e2a1c3-...",
      "medication": "Ibuprofen",
      "timestamp": {
        "iso": "2026-12-18T23:15:00.000Z",
        "hour": 18,
        "day": 18,
        "month": 12,
        "year": 2026
      },
      "expectedDuration": "6 hours",
      "milligrams": 400,
      "createdAt": "2026-12-18T23:16:00.000Z"
    }
  ]
}
```

- `medication` is the required name, trimmed, whitespace-collapsed, and limited to 80 characters.
- `timestamp` has the same shape and local calendar semantics as symptom entries and supports backdating.
- `expectedDuration` is an optional string up to 80 characters (`""` when omitted).
- `milligrams` is a positive number (decimals allowed) or `null` when omitted.
- Entries are stored newest-first by timestamp. Records missing a medication name or valid timestamp are ignored on load and import.

### Word (.docx) export

**Export DOCX** downloads `soma-symptom-log-YYYY-MM-DD.docx`.

- **Symptoms only** (the default selection, or any selection where only Symptoms contains data): the document keeps the original symptom-log layout. It starts with `Symptom Log`, the preparation time, entry count, date range, average intensity, most-logged location or number of locations logged, and the selected organization mode. **Chronological** orders entries oldest first under day headings; **Location** groups entries under alphabetical body-location headings with counts, repeating a multi-location entry under each matching location. Each entry is a two-column table with `Time` or `Date & time`, `Symptom`, `Locations`, `Intensity`, and `Notes` (when present). It ends with the entry count and the disclaimer.
- **Multiple sections:** when two or more sections are selected (and contain data), the title is `Health Log`, followed by a `Sections:` summary line. The document contains the selected sections in order — `Symptoms`, `Cycle`, `Food`, `Medications` — each with its own heading and summary. Cycle episodes are listed oldest first with `Start date`, `End date` (or ongoing), `Duration`, `Flow`, `Cramps`, a `Cycle interval` row when there is a previous episode, and `Notes`. Food entries are listed oldest first with `Date & time`, `Meal` when set, `Foods`, `Reactions` when present, `Reaction intensity` when set, `Onset` when set, `Linked symptoms` when present, and `Notes`. Medication entries are listed oldest first with `Date & time`, `Medication`, `Expected duration` when set, and `Milligrams` when set. The footer reports counts for each included section. If Symptoms are included, the selected Chronological or Location organizer is applied and named in the document; Cycle, Food, and Medications are always oldest first.

Tables use a pale blue-green label column and a main value column. Line breaks in notes are preserved as separate paragraphs in the same cell. Date and time formatting follows the browser's locale, matching on-screen history. The document ends with the disclaimer: “Generated from entries stored in the user's browser. This is a personal record, not a medical assessment.”

The `.docx` is assembled in the browser as a ZIP container with WordprocessingML parts: `[Content_Types].xml`, package relationships, `word/document.xml`, `word/styles.xml`, `word/settings.xml`, document relationships, and core/app properties. It uses a US Letter page size with 0.75-inch margins and Calibri text, and opens in Microsoft Word, LibreOffice Writer, Google Docs, Pages, and other `.docx`-compatible editors.

### JSON export files

**Export JSON** downloads `soma-symptom-log-YYYY-MM-DD.json`:

```json
{
  "app": "Soma",
  "format": "soma-symptom-log",
  "version": 2,
  "exportedAt": "2026-12-18T22:35:00.000Z",
  "customSymptoms": ["Migraine"],
  "customFoods": ["Ice cream"],
  "entries": [],
  "periodEpisodes": [],
  "foodEntries": [],
  "medicationEntries": []
}
```

Exports include every stored section and custom list even when empty. Imports accept this version 2 format, older version 1 exports (symptom entries and custom symptoms only), partial objects containing at least one of `entries`, `periodEpisodes`, `foodEntries`, or `medicationEntries`, and plain arrays of symptom entry objects. Entries with an existing ID are skipped, per section. Timestamps with only `hour`, `day`, `month`, and `year` are accepted and interpreted as the start of that local hour. If an imported entry has a valid ISO timestamp and calendar fields, the fields are recalculated from the instant in the current local timezone so they match what is displayed. Invalid records are skipped and reported. Importing older files leaves missing sections unchanged, so a version 1 import does not erase current cycle, food, or medication data, and a fresh browser initialises those sections as empty.

### Backups

Browser storage belongs to one browser profile on one device. Clearing site data, switching browsers, or using private browsing can remove or hide it. Use **Export JSON** before clearing browser data.

## Browser support

Current Chrome, Edge, Firefox, and Safari, including iOS Safari and Android Chrome. Uses native form controls, inline SVG, `localStorage`, `TextEncoder`, `Blob`, `Intl.Locale` with a fallback for week start, and `<dialog>` (with a basic confirm fallback).

## Note

Soma is a personal logging tool, not a medical device; it does not diagnose or treat anything. Cycle estimates, food/reaction links, and medication records are based only on the dates and entries you record and are not medical advice or a prescription/dosing recommendation.
