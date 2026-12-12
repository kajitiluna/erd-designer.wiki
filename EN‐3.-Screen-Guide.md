# 3. Screen Guide

> Previous: [[2. Quick Start|EN‐2.-Quick-Start]] /
> Next: [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]]

This page is a reference for the panels and menus on screen. Use it to find where something lives.

## 3.1 Start screen

The browser edition's start screen has three buttons.

- **+ Create New ER Diagram**: Create a diagram by specifying a name and a database.
- **Import from .erd / .erm file**: Load a saved `.erd` file, or convert an ERMaster `.erm` file into a new diagram (see [[12. Import|EN‐12.-Import]]).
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
| **Display Style** | Display style submenu (see [3.5](#35-display-style)) |
| **Sync Google Drive** | Pull in file changes made outside the app (Google Drive app only, OFF by default) |
| **Perspective** | Opens the Perspective management screen |
| **Column Group** | Opens the Column Group management screen |
| **DB Schema** | Opens the schema management screen (shown only for PostgreSQL / MS SQL Server / BigQuery / Snowflake) |
| **DDL Templates** | Opens the DDL template management screen (see [[11. Export|EN‐11.-Export]]) |
| **Import from DDL** | Import an ER diagram from a DDL script (Experimental) |

## 3.3 Edit mode panel

  ![action-panel](images/3-02_action-panel.png)

Located on the left side by default, with five modes. The panel can be moved and switched to a compact layout (see [3.11](#311-control-panel)).
Keys switch the mode: `Esc` returns to **Select** from any mode, `G` is Grab, `T` is Table, `R` is Relation, and `M` is Memo.
After you confirm the dialog of a new table or relation, the mode returns to **Select**.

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

Part of the same control panel, below the edit mode panel.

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

> [!NOTE]
> While Name Style is **Physical**, the logical name field is hidden in the table, column, struct-column, and Column Group edit dialogs, and the logical name column is hidden in search results.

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
> It does not appear when "Show Columns" is set to "All Columns", except when the canvas is zoomed out below 50%.

> [!NOTE]
> When the zoom is below 50%, selecting a table always shows the popup, whatever "Show Columns" is set to.
> It starts with the table name in the table's header color, so you can identify a table whose text is too small to read.
>
> ![zoomed-out-tooltip](images/3-09_zoomed-out-tooltip.png)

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
- **Relation summary**: Selecting a relation line shows a summary card above its control panel (see [[7. Relationships|EN‐7.-Relationships]])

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

The full list is in [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]]. The most useful keys:

| Action | Key (`Cmd` on macOS) |
|---|---|
| Switch edit mode | `Esc` (Select) / `G` (Grab) / `T` (Table) / `R` (Relation) / `M` (Memo) |
| Undo / Redo | `Ctrl+Z` / `Ctrl+Y` |
| Duplicate selected tables | `Ctrl+D` |
| Open canvas search | `Ctrl+F` |
| Confirm a dialog | `Ctrl+Enter` |
| Show the shortcut list | `/` |

## 3.10 Theme

The theme button at the top right, next to the search icon, switches the color theme. Click it to open the options.

![theme-menu](images/3-06_theme-menu.png)

| Option | Behavior |
|---|---|
| **Light** | Light theme (the initial theme) |
| **Dark** | Dark theme |
| **Default** | Follows the OS color setting in the browser, and the color theme in VS Code |

![dark-canvas](images/3-07_dark-canvas.png)

- The choice is saved and shared across browser tabs and VS Code panels.
- Table, memo, and relation colors are adjusted automatically for dark backgrounds. The colors saved in the `.erd` file do not change.
- PNG and specification exports are always rendered in light. HTML and SVG exports have their own theme selector; see [[11. Export|EN‐11.-Export]].

## 3.11 Control panel

The edit mode panel (3.3) and the action panel (3.4) together form the control panel. It is not fixed to the left edge.

- **Move**: Drag the handle at the top of the panel to place it anywhere on the screen.
- **Compact layout**: Double-click the handle to switch between the normal layout and a compact, horizontal layout at the bottom left of the screen. Switching returns the panel to that layout's initial position.
- **Remembered layout**: The chosen layout (normal or compact) is remembered for the next session. The dragged position is not.
- **Help button**: The help icon (the **Shortcuts** button in the normal layout) opens the shortcut help panel; see [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]].

![control-panel-compact](images/3-08_control-panel-compact.png)

## 3.12 Dialogs

The table, column, struct-column, relation, Column Group, Perspective, DB Schema, and search dialogs share the same behavior.

- **Move**: Drag the dialog header.
- **Resize**: Drag any edge or corner.
- **Remembered size and position**: Some dialogs remember their last position and size for the session.
- **Focus**: When a dialog opens, its first field has focus, so you can type immediately.

Confirm and close dialogs from the keyboard with `Ctrl/Cmd+Enter` and `Esc`; see [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]].

---

> Next: [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]]
