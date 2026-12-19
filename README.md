# Soma — symptom log

Soma is a self-contained, single-file symptom log that can be hosted on GitHub Pages. Entries and custom symptoms are stored in the browser as JSON. There is no backend, no account, no analytics, and no network request after the page loads.

Open `index.html` to use it.

## Features

- **About section:** the first time the log is opened in a browser, an **About this log** panel appears at the top. It explains what the tool records, where data is stored, how exports work, and that it is not medical advice. After that first visit the panel stays hidden and can be shown or hidden with the **About** button in the header. The seen state is stored in `localStorage` under `soma.about.seen.v1`, with a `sessionStorage` fallback if `localStorage` is unavailable.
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
  - 22 locations across front and back views (19 regions per view): Head, Neck, Chest, Abdomen, Pelvis, Upper back, Lower back, Buttocks, Left/Right upper arm, Left/Right lower arm, Left/Right hand, Left/Right thigh, Left/Right knee, Left/Right lower leg, Left/Right foot.
  - The arms are split into upper arm and lower arm, with the hand as a separate region. The figure is a plain, featureless silhouette with no gender cues. Left and right match the viewer's perspective and are marked with `L` / `R`.
  - Regions are keyboard reachable and toggleable with `Enter` or `Space`.
  - Saved entries show every selected location as a chip.
  - Older saved entries that used the former single `Left arm` / `Right arm` locations still load, display, export, and group correctly; those two legacy IDs are no longer offered for new selections.
- **Intensity:** 1–10 slider with a color scale (green for Mild, deep blue for Moderate, red for Severe) and labels.
- **Notes:** optional, up to 1,000 characters.
- **History:** entries grouped by local day, with count, average intensity, most-logged location (counting each entry once per location it includes), number of distinct locations logged when no location repeats, and latest entry time.
- **Entry actions:** delete with an 8-second Undo option; Clear all requires confirmation. Clearing entries does not remove saved custom symptoms.
- **Export DOCX for a doctor visit:** downloads a formatted Word document (`.docx`) of all entries. The **Organize by** selector chooses **Chronological** (oldest first, grouped by day) or **By location** (alphabetical location sections, oldest first within each section). Each entry is a two-column table with time or date & time, symptom, all locations, intensity with its Mild/Moderate/Severe label, and notes. See [Word (.docx) export](#word-docx-export).
- **Export / import JSON:** download a backup or merge an existing file. Imports accept the current `locations` array, the older single `location` field, or a raw array of location IDs/objects. Entries are validated and de-duplicated by entry ID; custom symptom names are restored from the file and from imported entry names. Files are limited to 2 MB.
- **Storage handling:** storage writes are checked; if storage is blocked or full, the UI reports it. A blocked browser shows a notice and keeps entries for the current session only.
- **Multi-tab sync:** open tabs refresh from the `storage` event.
- **Keyboard:** skip link, `Ctrl`/`⌘ + Enter` saves the entry, `Enter` adds a typed symptom, and all chips, map regions, selects, dialogs, and toast actions are reachable without a pointer.

## Mobile, performance, and accessibility

- One file: CSS, JavaScript, SVG icons, and the body map are inline. No dependencies, build step, web fonts, external images, or third-party scripts.
- About 144 KB uncompressed, roughly 30 KB gzipped, excluding browser-stored data.
- Responsive layout from 320 px phones through wide desktops, including phone landscape widths.
- On phone-width layouts, form fields use 16 px text so iOS Safari does not zoom the page when a field receives focus. Export controls wrap into a full-width organization row followed by a 2 × 2 button grid, custom symptom chips place their delete button beside the chip, and touch targets are enlarged.
- The wordmark, body map, chips, and controls use system fonts and SVG; nothing depends on hover to be usable on touch devices.
- Accessibility implementation includes semantic landmarks, a skip link, labelled native form controls, grouped toggle buttons with `aria-pressed`, `aria-expanded` / `aria-controls` on the About toggle, `aria-describedby` hints and errors, `aria-invalid` validation, live regions for status and map readouts, native `<dialog>` focus handling, visible focus styles, reduced-motion support, and accessible names on every icon-only remove/delete button.
- Automated `axe-core` scans of first-visit, populated, error, dialog, multi-location, and phone-width states return zero violations. Automated checks are not a substitute for testing with real assistive technology; VoiceOver, TalkBack, NVDA, and keyboard-only spot checks are recommended before publishing.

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

### Entries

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
- `timestamp.iso` is the exact UTC instant used for sorting.
- `timestamp.hour` (0–23), `day` (1–31), `month` (1–12), and `year` are the local calendar fields when the entry was saved. Dates and times are displayed in the visitor's locale.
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

Preset symptoms are defined in the app and are not written to storage. Deleting a custom symptom updates this list; Undo restores it at its previous position.

### Word (.docx) export

**Export DOCX** downloads `soma-symptom-log-YYYY-MM-DD.docx`. The **Organize by** selector controls its layout:

- **Chronological** (default): entries are ordered oldest first and grouped under day headings.
- **By location**: entries are grouped under alphabetical location headings, each with an entry count, and ordered oldest first within each group. A symptom entry with several locations appears in every matching location section, and its `Locations` row always lists all selected locations for that entry.

Each entry is rendered as a two-column table: labels sit in a pale blue-green column and values in the main column. Rows are `Time` or `Date & time`, `Symptom`, `Locations`, `Intensity` (for example `8/10 (Severe)`), and `Notes` when notes exist. Line breaks within notes are preserved as separate paragraphs in the same cell.

The document starts with `Symptom Log`, the preparation time, entry count, date range, average intensity, most-logged location or number of locations logged, and the selected organization mode. It ends with the entry count and this disclaimer: “Generated from entries stored in the user's browser. This is a personal record, not a medical assessment.” Date and time formatting follows the browser's locale, matching the on-screen history.

The `.docx` is assembled in the browser as a ZIP container with WordprocessingML parts: `[Content_Types].xml`, package relationships, `word/document.xml`, `word/styles.xml`, `word/settings.xml`, document relationships, and core/app properties. It uses a US Letter page size with 0.75-inch margins and Calibri text, and opens in Microsoft Word, LibreOffice Writer, Google Docs, Pages, and other `.docx`-compatible editors.

### JSON export files

**Export JSON** downloads `soma-symptom-log-YYYY-MM-DD.json`:

```json
{
  "app": "Soma",
  "format": "soma-symptom-log",
  "version": 1,
  "exportedAt": "2026-12-18T22:35:00.000Z",
  "customSymptoms": ["Migraine"],
  "entries": []
}
```

Import accepts this format or a plain array of entry objects. Entries with an existing ID are skipped. Timestamps with only `hour`, `day`, `month`, and `year` are accepted and interpreted as the start of that local hour. If an imported entry has a valid ISO timestamp and calendar fields, the fields are recalculated from the instant in the current local timezone so they match what is displayed.

### Backups

Browser storage belongs to one browser profile on one device. Clearing site data, switching browsers, or using private browsing can remove or hide it. Use **Export JSON** before clearing browser data.

## Browser support

Current Chrome, Edge, Firefox, and Safari, including iOS Safari and Android Chrome. Uses native form controls, inline SVG, `localStorage`, `TextEncoder`, and `<dialog>` (with a basic confirm fallback).

## Note

Soma is a personal logging tool, not a medical device; it does not diagnose or treat anything.
