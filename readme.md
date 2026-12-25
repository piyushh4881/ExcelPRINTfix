# Sheet Press — Excel Print Studio

**Sheet Press** is a fast, single-file, browser-based Excel print preview and layout studio. Open any `.xlsx` or `.xlsm` file, tweak print settings with single-click buttons, preview every page in real time, and print or save to PDF—without ever uploading your file to a server.

---

## Features

### 100% Private & Client-Side
- **No uploads, no backend:** Files are unzipped and parsed directly inside your browser using native `DecompressionStream` and `DOMParser` APIs.
- **Formatting preserved:** Supports cell colors, borders, merged cells, number formats, formulas (cached results), row heights, column widths, and hidden rows/columns.

### One-Click Print Presets
Instead of digging through nested Excel/browser print dialogs, switch layouts in one click:
- **Table Report** — All gridlines, fit columns to width, repeat row 1 on every page, normal margins, page numbers.
- **Fit 1 Page** — Scales the entire sheet onto a single page with narrow margins.
- **Wide Sheet** — Landscape orientation, fit to width, narrow margins, all borders, repeat row 1.
- **Actual Size** — 100% scale with row 1 repeated across pages.

### Single-Click Print Controls
- **Orientation:** Auto, Portrait, Landscape
- **Paper Size:** A4, A3, Letter, Legal
- **Scaling:** Fit Width, Fit All Rows, Fit 1 Page, 100% Actual, or Custom % (`−` / `+` stepper)
- **Margins:** Normal (`10mm`), Narrow (`5mm`), Wide (`20mm`)
- **Borders / Gridlines:** All Gridlines, Excel Only, None
- **Text Alignment:** Excel Default, Left, Center, Right
- **Repeat Top Rows:** Quick buttons for `0`, `1`, `2`, `3` rows, or enter a custom count (up to `20`)
- **Toggle Chips:**
  - Black & White
  - Wrap Text
  - Center Horizontally / Vertically
  - Page Numbers
  - Row/Column Headings (`A, B, C` / `1, 2, 3`)
  - Entire Workbook (print all visible sheets)
  - Draft Quality (ink-saving mode)

### Real-Time Print Preview Toolbar
- **Live status badge:** Displays total pages, paper size, orientation, effective scale %, and margin setting.
- **Page navigation:** Previous / Next buttons and direct page jump input.
- **View modes:** `All` (vertical scroll), `Single` (one page at a time), and `Grid` (multi-page overview).
- **Zoom controls:** Smooth slider (`35%`–`180%`), `Fit`, and `100%` buttons.
- **Drag & Drop:** Drop an `.xlsx` or `.xlsm` file anywhere on the window to open it immediately.

### Multi-Language UI (`EN` / `ગુજરાતી` / `हिन्दी`)
Switch instantly between **English**, **Gujarati (ગુજરાતી)**, and **Hindi (हिन्दी)** from the top of the sidebar. All labels, presets, status messages, help tips, and page footers translate live without reloading your spreadsheet.

### Advanced Options
Expand **Advanced & Print Help** in the sidebar to set:
- **Custom Print Area:** From/To row and From/To column (e.g., `A` to `H`).
- **Page Heading:** Custom title centered at the top of every page.
- **Custom Footer:** Custom text shown at the bottom left of every page.

---

## How to Use

1. Open `index.html` in any modern browser (Chrome, Edge, Safari, or Firefox).
2. Click **Open .xlsx / .xlsm** or drag and drop your Excel file onto the page.
3. Choose the **Active Sheet** (or toggle **Entire Workbook**).
4. Pick a **One-Click Preset** or customize orientation, scaling, margins, and borders.
5. Inspect the live preview in `All`, `Single`, or `Grid` view.
6. Click **Print / PDF** (or press `Ctrl+P` / `⌘P`).

### Keyboard Shortcuts
- `Ctrl + O` / `⌘ + O` — Open an Excel file
- `Ctrl + P` / `⌘ + P` — Open Print / Save as PDF dialog

### Recommended Browser Print Settings
- **Chrome / Edge:** Set **Scale** to `100%`, match the **Orientation** shown in the preview badge, and enable **Background graphics**.
- **Safari:** Enable **Print backgrounds** and disable **Print headers and footers**.

---

## Technical Details

- **Single-file architecture:** Everything (HTML, CSS, JS, and i18n translations) lives in `index.html`.
- **Dependencies (via CDN):**
  - `xlsx` (`0.18.5`) — used solely for `XLSX.SSF.format` number/date formatting.
  - Google Fonts (`Inter`, `Noto Sans Gujarati`, `Noto Sans Devanagari`) for crisp multilingual rendering.
- **Browser requirements:** Requires a modern browser supporting `DecompressionStream` (`deflate-raw`), ES2020, and CSS `@page` print rules.

---

## Limitations

- Password-protected or legacy `.xls` files are not supported—save them in Excel as an unencrypted `.xlsx` file first.
- Embedded charts, images, and conditional formatting rules are not rendered in the print preview.