# tkview — AGENTS.md

A design document for an R package that provides a **native, fast, no-browser, pop-up data viewer** using Tcl/Tk. The goal is a viewer that looks good (supports dark mode), feels responsive on moderately large frames, and ships with practical features: filtering, sorting, column operations, copy/export, and keyboard shortcuts.

---

## 1) Goals and Non‑Goals

**Goals**
- Pop-up window from terminal R (no RStudio, no web browser).
- Works out of the box anywhere `tcltk` works (Linux, macOS, Windows).
- Clean, modern look with **light/dark themes**.
- **Global and per-column filters**; **multi-column sort**.
- **Keyboard-centric** operations; good mouse support.
- **Responsive on large tables** via **virtualized rendering**.
- Zero hard dependencies beyond base R + `tcltk`. Optional speed-ups remain optional.

**Non-goals (v1)**
- Full spreadsheet editing. (Readonly viewer first; editing may land later.)
- Rich cell widgets (checkboxes, combo boxes). Keep it lean.
- Perfect parity with browser tables (DT/rhandsontable). Prioritize native UX.

---

## 2) High-Level Architecture (“Agents”)

```
+--------------------+            +-------------------+
|    Data Agent      | <------->  |   Render Agent    |
|  (filters/sorts)   |  slices    |  (Tk treeview)    |
+--------------------+            +-------------------+
          ^                                 ^
          |                                 |
   +------+-------+                 +-------+-------+
   |  Theme Agent |                 |  Input Agent  |
   | (styles,tokens)               | (keys, mouse) |
   +--------------+                 +---------------+
                 \                 /
                  \               /
                +-------------------+
                |   Export Agent    |
                | (clipboard, CSV)  |
                +-------------------+
```

- **Data Agent**: R-side model of the dataset and “view” state (filters, sorting, column order/hide). Minimal copies; formatting on demand.
- **Render Agent**: Bridges R data to Tk’s `ttk::treeview`. Implements **virtual rows** (only render visible rows), incremental updates, and keeps UI responsive under scroll.
- **Theme Agent**: Centralized tokens (colors, fonts, spacing) applied to Tk `ttk` styles. Supports `theme = "light" | "dark" | "auto" | custom`.
- **Input Agent**: Keyboard/mouse bindings, focus management, help overlay, accessibility.
- **Export Agent**: Copy to clipboard, quick CSV export with current filtering/sorting.
- **Backend Selector**: Chooses `treeview` backend by default; may use **Tktable** if available (opt-in). Must degrade gracefully if extensions are missing.

---

## 3) User-Facing Behavior

- `tv_view(df)` opens a **single top-level window** titled `tkview: <name>`.
- **Layout**:
  - **Toolbar**: dataset name, row/column counts, light/dark toggle, export, help.
  - **Filter bar**: global regex box; optional per-column filter row (toggleable).
  - **Table**: `ttk::treeview` with column headers, resizable columns, horizontal/vertical scrollbars.
  - **Status bar**: selection count, copy feedback, performance hints.
- **Sorting**:
  - Click header toggles asc/desc.
  - **Shift+click** adds to multi-column sort priority.
- **Filtering**:
  - Global fast substring by default; regex when `(?r)` prefix or toggle.
  - Column filters accept simple expressions (e.g., `> 10`, `== "x"`, `%in% c("a","b")`, `between(5, 12)`).
- **Selection & Copy**:
  - Row selection (shift/ctrl), **Ctrl+C** copies selection as tab-delimited text.
  - Copy respects current column order/visibility and formatting.
- **Column Operations**:
  - Resize via drag; auto-fit from context menu.
  - Hide/show columns; reset layout.
  - Optional “freeze left N columns” (implemented as linked treeviews) if feasible.
- **Performance**:
  - Virtualized rendering: render only visible slice + buffer.
  - Chunked insertion with `tclAfter` to keep UI responsive.
  - Never coerce entire frame to character; **format on demand**.
- **Theming**:
  - Default **auto** theme; explicit `tv_theme_set("dark")` or `("light")`.
  - High-contrast palettes; monospaced table font by default; configurable.
- **Failure Modes**:
  - If Tk is unavailable: informative error with hints.
  - If fonts/themes unsupported: fall back to a safe `ttk` theme (e.g., `clam`).
- **Override (optional)**:
  - `tv_enable_view_override()` masks `utils::View()` in the session to call `tv_view()`.

---

## 4) Public API Surface (Exported)

```r
#' Open a tkview window for a data-like object
#' @export
tv_view <- function(
  x,
  title = NULL,
  columns = NULL,
  theme = getOption("tkview.theme", "auto"),
  filters = TRUE,
  column_filters = FALSE,
  editable = FALSE,
  max_rows_render = Inf,
  na_string = "NA",
  formatters = NULL,
  ...
)
```

- **x**: data.frame, tibble, matrix, data.table, Arrow Table, etc. Coerced lazily.
- **columns**: optional subset/reorder vector of column names.
- **theme**: `"auto" | "light" | "dark" | list(...)`.
- **filters**: show global filter bar; **column_filters**: show per-column filter row.
- **editable**: reserved (no-op in v1; error if TRUE unless experimental flag).
- **formatters**: named list of functions or specs per column (see below).

```r
#' Set or query the theme
#' @export
tv_theme_set <- function(theme = c("auto","light","dark"), tokens = list())
#' @export
tv_theme_get <- function()
#' @export
tv_theme_list <- function()
```

```r
#' Configure global options
#' @export
tv_options <- function(..., .reset = FALSE)
# options include:
#   tkview.theme = "auto"|"light"|"dark"
#   tkview.font_family = "DejaVu Sans Mono"
#   tkview.font_size = 10
#   tkview.max_rows_warn = 5e6
#   tkview.backend = "treeview"|"tktable"|"auto"
#   tkview.format.na = "NA"
#   tkview.clip.headers = TRUE
```

```r
#' Register or override a column formatter (class -> function)
#' @export
tv_register_formatter <- function(class, fun)
# fun signature:
# function(x, na = "NA", width = NULL) -> character
```

```r
#' Programmatic control of an open viewer
#' @export
tv_handle  <- function(x)                  # returns handle to last/a given window
#' @export
tv_refresh <- function(handle, data = NULL) # replace data or force re-render
#' @export
tv_close   <- function(handle = NULL)       # close one or all tkview windows
```

```r
#' Convenience: override utils::View() in current session (reversible)
#' @export
tv_enable_view_override <- function()
#' @export
tv_disable_view_override <- function()
```

```r
#' Export currently visible data (filters/sorts/columns applied)
#' @export
tv_export <- function(handle = NULL, file = tempfile(fileext = ".csv"))
```

**Return values**
- `tv_view()` returns an **invisible handle** (environment/R6) with fields: `$id`, `$window`, `$data_model`, `$state` (filters, sorts, columns), `$destroy()`.

---

## 5) Internal Modules (Not Exported)

- **`tv_data_model.R`**
  - Coercion adapters (`as_data_model.data.frame`, `.matrix`, `.datatable`, …).
  - Column metadata: classes, formatters, NA policy, width hints.
  - **Filter engine**:
    - Global fast path: case-insensitive substring (regex via toggle).
    - Column filters: parse mini-DSL (`>`, `<`, `==`, `%in%`, `between()`).
    - Safety: expressions evaluated in a restricted environment; errors surface as badges.
  - **Sort engine**:
    - Stable `order()` with `method = "radix"`; optional `data.table::setorder` if available.
    - Multi-key with per-key ASC/DESC.
  - Row mapping: maintains `idx_visible` and provides `slice(start, n)` API.

- **`tv_renderer_treeview.R`**
  - Creates Tk top-level; sets `ttk` styles from Theme Agent.
  - Measures viewport; renders only visible rows + buffer via `insert`/`delete`.
  - Links scrollbars; intercepts `<<TreeviewSelect>>`, header clicks.
  - Batching via `tclAfter` to avoid UI freezes on large updates.
  - Clipboard integration: collect selected rows → tab-delimited; optional headers.

- **`tv_renderer_tktable.R`** (optional backend)
  - Uses `Tktable` if present. Feature parity where possible; off by default.

- **`tv_theme.R`**
  - Token set:
    - `bg`, `fg`, `muted_fg`, `accent`, `selection_bg`, `selection_fg`,
      `header_bg`, `header_fg`, `grid`, `status_bg`, `status_fg`.
    - Fonts: `font_family`, `font_size`, `font_family_mono`.
    - Metrics: `row_height`, `cell_padding`, `radius`.
  - Built-ins: `light`, `dark`, `auto` (uses option/env hint).
  - Applies tokens to `ttk::style` names: `"Tv.Treeview"`, `"Tv.Treeview.Heading"`, etc.

- **`tv_bindings.R`**
  - Keyboard:
    - `Ctrl+F` focus global filter; `Esc` clear filter; `Enter` apply.
    - `Ctrl+C` copy selection; `Ctrl+S` export CSV dialog.
    - `Tab`/`Shift+Tab` cycle focus (filter → table → status).
    - `Shift+Click` multi-sort; `Ctrl+Click` add/remove selection.
    - `?` open in-window cheat-sheet.
  - Mouse:
    - Header click toggles sort (ASC/DESC).
    - Header right-click: column menu (hide/show, auto-fit, move left/right).
    - Drag column borders to resize.

- **`tv_formats.R`**
  - Defaults: numeric (trim trailing zeros), integer, date, POSIXct (ISO), factor (label), logical, list (JSON one-line).
  - `tv_register_formatter()` hooks additional class → formatter.

- **`tv_util.R`**
  - Safe coercion, Unicode width calc, NA handling, dataset size summaries.
  - Feature detection: `has_tktable()`, OS quirks (Wayland/X11 notes).

---

## 6) Theming & Dark Mode

- **Auto theme**:
  - Honors `options(tkview.theme)` or environment hints (`TKVIEW_THEME`), else defaults to `light`.
- **Implementation**:
  - Use `ttk::style theme use clam` as baseline; override element styles with token colors.
  - Treeview row striping via style maps (subtle contrast).
  - Header states (`active`, `pressed`) mapped to accent variants.
  - Fonts: prefer monospaced family for table cells (configurable).
- **User controls**:
  - `tv_theme_set("dark")` at runtime rethemes all open windows.
  - `tv_theme_list()` exposes built-ins and token names for custom themes.

---

## 7) Performance Model

- **Virtualization**:
  - Keep a rolling window of rows in the widget; render only what’s visible (+ buffer).
  - Detect viewport changes from scrollbar `yview` callbacks; fetch slices from Data Agent.
- **Formatting on demand**:
  - Format values only for rows/columns being rendered.
  - Cache formatted strings for a small LRU window (fast redraw on scroll).
- **Filtering**:
  - Default substring (fast), optional regex; short-circuit empty filters.
  - Column filters compiled once; apply to raw vectors (no character coercion).
- **Sorting**:
  - Use `order(..., method = "radix")` (fast, stable) in base; fall back gracefully if types mixed.
  - For very large frames, allow **sampling preview** first with a progress indicator; then finalize.
- **Big-data guardrails**:
  - If `nrow(x) > getOption("tkview.max_rows_warn")`, prompt to confirm.
  - Offer “preview mode” (first N rows, + live filter) with one-click “Compute full”.

---

## 8) Extensibility

- **Backends**: `treeview` default; `tktable` optional via backend selector.
- **Formatters**: add custom class renderers via `tv_register_formatter()`.
- **Plugins** (future):
  - Frozen columns backend (dual treeviews).
  - Summary side panel (column stats).
  - Minimal edit mode with validation hooks.

---

## 9) Error Handling & Diagnostics

- Clear messages when Tcl/Tk unavailable or misconfigured.
- `tv_view(..., .debug = TRUE)` toggles a small console showing timing, rows rendered, filter times.
- Crash-resistant updates: long operations chunked with `tclAfter`; UI stays responsive.

---

## 10) Example Usage

```r
library(tkview)

# Set global theme
tv_theme_set("dark")

# Quick view
tv_view(mtcars)

# With per-column filters and selected columns
tv_view(
  iris,
  column_filters = TRUE,
  columns = c("Species","Sepal.Length","Sepal.Width")
)

# Register a formatter for POSIXct
tv_register_formatter("POSIXct", function(x, na = "NA", width = NULL) {
  ifelse(is.na(x), na, format(x, "%Y-%m-%d %H:%M:%S"))
})

# Override base View() in this session
tv_enable_view_override()
View(airquality)  # actually opens tkview
tv_disable_view_override()
```

---

## 11) Packaging & Dependencies

- **Depends**: `R (>= 4.2.0)`, `tcltk` (base).
- **Suggests**: `data.table`, `stringi`, `jsonlite`.
- **License**: MIT.
- **CI**: run headless tests for non-GUI parts; skip UI tests on CRAN, run them locally/GitHub Actions with xvfb.

---

## 12) Roadmap

- **v0.1**: Treeview backend; light/dark themes; global filter; single-column sort; copy/export; column hide/show; basic virtualization.
- **v0.2**: Multi-column sort; per-column filters; LRU format cache; help overlay.
- **v0.3**: Frozen columns (dual treeviews); “preview mode” for huge frames; backend abstraction clean-up.
- **v0.4**: Optional Tktable backend; experimental edit mode behind a flag.

---

## 13) Open Questions

- Frozen columns: acceptable complexity vs. payoff? Likely opt-in.
- Expression syntax for column filters: keep mini-DSL or allow full R `dplyr` filter semantics (risky for safety)?
- Dark-mode detection: environment variable vs. manual toggle (Tk has limited system-theme detection).

---

**Summary**  
`tkview` provides a polished, terminal-friendly, native pop-up viewer for R data. It avoids a browser dependency, offers modern comfort features, and focuses on responsiveness via virtualization and on-demand formatting. The API is small, composable, and deliberately opinionated to keep the experience fast and clean.
