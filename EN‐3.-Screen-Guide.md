# 3. Screen Guide

> Previous: [2. Quick Start](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%902.-Quick-Start) /
> Next: [4. Tables and Columns](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%904.-Tables-and-Columns)

This page is a reference for the panels and menus on screen. Use it to find where something lives.

## 3.1 Start screen

The browser edition's start screen has three buttons.

- **+ Create New ER Diagram**: Create a diagram by specifying a name and a database.
- **Import from .erd file**: Load a saved `.erd` file.
- **Open sample diagram**: Open a ready-made e-commerce sample diagram.

The start screen also lists recently edited documents; click one to resume.

> [!NOTE]
> Browser documents are stored in IndexedDB and saved automatically whenever a table or relation changes.
> The Google Drive app saves to the file on Google Drive, and the VSCode extension saves to the local `.erd` file.

## 3.2 Title panel

  ![title-panel](images/3-01_title-panel.png)

Located at the top left. It contains:

- **Database logo**: Indicates the database type of the file being edited. Hover to see the database name.
- **Diagram name field**: Displays and edits the diagram name. It is saved when the field loses focus.
- **Sync indicator** (Google Drive app, only while "Sync Google Drive" is ON): An arc showing the time until the next sync. Click it to sync immediately.
- **Settings button (⚙️)**: Opens the menu below.

| Menu | Contents |
|---|---|
| **Display Style** ▸ | Display style submenu (see [3.5](#35-display-style)) |
| **Sync Google Drive** | Pull in file changes made outside the app (Google Drive app only, OFF by default) |
| **Perspective** | Opens the Perspective management screen |
| **Column Group** | Opens the Column Group management screen |
| **DB Schema** | Opens the schema management screen (shown only for PostgreSQL / MS SQL Server / BigQuery / Snowflake) |
| **Import from DDL** | Import an ER diagram from a DDL script (Experimental) |

## 3.3 Edit mode panel

  ![action-panel](images/3-02_action-panel.png)

Located on the left side, with five modes. `Esc` returns to **Select** from any mode.

### Select mode
- **Purpose**: The default mode for selecting and manipulating existing elements
- **Usage**:
  - Click to select a single element (a toolbar appears at the bottom right of a table, or near a relation)
  - Drag to move the selected elements
  - Double-click to open the edit dialog
  - Rubber-band drag from empty space, or `Ctrl` (`Cmd`) + click, to select multiple elements

### Grab mode
- **Purpose**: Pan the canvas
- **Note**: You can also pan in Select mode with a right-click or middle-click drag

### Table mode
- **Purpose**: Create a new table
- **Usage**: Click the canvas to open the table creation dialog

### Relation mode
- **Purpose**: Create a relationship between tables
- **Usage**: Drag from the parent table to the child table (clicking parent then child also works)
- **Note**: Clicking the same table creates a self-referencing relation

### Memo mode
- **Purpose**: Add text notes to the diagram; also usable as a grouping frame
- **Usage**: Click the canvas to place a memo
- **Z-order**: Memos can be switched between **Foreground** and **Background**

## 3.4 Action panel

Located below the edit mode panel.

### Default color
Sets the background color used for newly created tables and memos.

### Perspective selector
Switches the canvas to a saved perspective. **(Default)** shows every element. While a non-default perspective is active, the selector is highlighted in yellow.

### Show half-bounded line
A switch that is enabled only while a perspective is active. When ON, relation lines with only one endpoint inside the perspective are also drawn.

### Undo / Redo
Undoes or reapplies the last action. The buttons are disabled when there is nothing to undo or redo.

### Export menu

| Menu | Contents |
|---|---|
| **Export DDL** | Generate a SQL DDL script |
| **Export image as** ▸ **PNG** | Export the current canvas as PNG (split into **PNG (Current canvas)** and **PNG (All perspectives)** when perspectives exist) |
| **Export image as** ▸ **interactive HTML** | Export a single HTML file with pan, zoom, and perspective switching |
| **Export image as** ▸ **interactive SVG** | Export an SVG file |
| **Export specification** | Export a table specification document (Excel / Google Spreadsheet) |
| **Save to ERD file** | Export a `.erd` file (browser edition only) |

> [!IMPORTANT]
> Export is available only in the default perspective (**(Default)**). While a perspective is selected the Export button is
> disabled and shows the tooltip "Export is only available in the default perspective."
> To get one image per perspective, use **PNG (All perspectives)**.

## 3.5 Display Style

A submenu opened from the settings button (⚙️) → **Display Style**. It stays open while you adjust several settings in a row, and closes once you dismiss it. The settings are saved in the `.erd` file, so they persist next time you open it.

### Name Style
Chooses how table and column names are displayed.

| Value | Display |
|---|---|
| **Physical** | Physical name only |
| **Logical** | Logical name only |
| **Both** | `logical name / physical name` |

### Show Columns
Limits which columns appear on the canvas — useful for an overview of a large schema.

| Value | Columns shown |
|---|---|
| **All Columns** | All (default) |
| **Only PK Columns** | Primary keys only |
| **PK or FK Columns** | Primary keys, or columns that are on the child side of a relation |
| **No Columns** | None (table name only) |

This setting applies to the canvas, SVG export, and the canvas search panel.

> [!TIP]
> Even while columns are hidden, selecting a table and hovering over it shows the full column list in a popup.
> It does not appear while you drag the table, or when "Show Columns" is set to "All Columns".

### Show Relation Names
Draws relation names as labels on the canvas. When ON, labels can be dragged to reposition, and their color, font size, bold, italic, and strikethrough can be changed.

  ![display-style](images/3-05_display-style.png)

## 3.6 Information shown on the canvas

- **Key icons**: Shown on primary key and foreign key columns
- **Data types**: Type information such as `INT` or `VARCHAR(50)`
- **Constraints**: `NOT NULL`, `UNIQUE`, and so on
- **Composite unique constraints**: A `+` is shown on member columns
- **Indexes**: A `*` is shown on indexed columns
- **Descriptions**: Hovering a table or column that has a description shows it as a tooltip

  ![column-constraint](images/3-03_column-constraint.png)

## 3.7 Canvas search

Press `Ctrl+F` (`Cmd+F` on macOS), or click the search icon at the top right, to open the search panel.

  ![search-panel](images/3-04_search-panel.png)

- Matching elements are highlighted on the canvas as you type
- `Enter` moves to the next match and `Shift+Enter` to the previous one (the arrow buttons do the same)
- `Esc` closes the panel
- Checkboxes narrow the search targets
  - **Table** / **Column**: ON by default
  - **Memo**: OFF by default
  - **Relation**: OFF by default, and unavailable while "Show Relation Names" is OFF
- BigQuery STRUCT columns are searchable down to individual nested fields

> [!NOTE]
> Canvas shortcuts (such as `Delete` and the arrow keys) are suppressed while a text input has focus, so they do not interfere with editing the search term.

## 3.8 Display scale

Choose a zoom level from the scale panel at the bottom right. Zooming with `Ctrl` (`Cmd`) + wheel is reflected here in real time. Toolbars are always drawn at a consistent size regardless of the current zoom level.

## 3.9 Keyboard shortcuts

| Action | Windows / Linux | macOS |
|---|---|---|
| Undo | `Ctrl+Z` | `Cmd+Z` |
| Redo | `Ctrl+Y` / `Ctrl+Shift+Z` | `Cmd+Y` / `Cmd+Shift+Z` |
| Delete selection | `Delete` / `Backspace` | `Delete` / `Backspace` |
| Return to Select mode | `Esc` | `Esc` |
| Open canvas search | `Ctrl+F` | `Cmd+F` |
| Search: next / previous match | `Enter` / `Shift+Enter` | `Enter` / `Shift+Enter` |
| Close search | `Esc` | `Esc` |
| Zoom | `Ctrl` + wheel | `Cmd` + wheel |
| Pan | Wheel, right-click / middle-click drag | Wheel, right-click / middle-click drag |
| Multi-select | `Ctrl` + click, rubber-band drag | `Cmd` + click, rubber-band drag |
| Confirm a dialog | `Enter` (while a text field has focus) | `Enter` |

---

> Next: [4. Tables and Columns](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%904.-Tables-and-Columns)
