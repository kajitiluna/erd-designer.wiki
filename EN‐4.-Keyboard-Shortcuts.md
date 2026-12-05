# 4. Keyboard Shortcuts

> Previous: [[3. Screen Guide|EN‐3.-Screen-Guide]] /
> Next: [[5. Tables and Columns|EN‐5.-Tables-and-Columns]]

This page lists every keyboard operation. On macOS, read `Ctrl` as `Cmd` unless a table says otherwise.

> [!NOTE]
> Keys that switch modes or run commands (`G`, `T`, `R`, `M`, `/` and so on) are ignored when a modifier key is held,
> while a key is auto-repeating, and during IME composition. They are also suppressed while a text field has focus
> or a dialog is open, so they never interfere with typing.

## 4.1 Canvas

| Action | Windows / Linux | macOS |
|---|---|---|
| Switch to Select mode | `Esc` | `Esc` |
| Switch to Grab mode | `G` | `G` |
| Switch to Table mode | `T` | `T` |
| Switch to Relation mode | `R` | `R` |
| Switch to Memo mode | `M` | `M` |
| Move focus to the next / previous table (and select it) | `Tab` / `Shift+Tab` | `Tab` / `Shift+Tab` |
| Duplicate the selected tables | `Ctrl+D` | `Cmd+D` |
| Delete selection | `Delete` / `Backspace` | `Delete` / `Backspace` |
| Undo | `Ctrl+Z` | `Cmd+Z` |
| Redo | `Ctrl+Y` / `Ctrl+Shift+Z` | `Cmd+Y` / `Cmd+Shift+Z` |
| Open canvas search | `Ctrl+F` | `Cmd+F` |
| Search: next / previous match | `Enter` / `Shift+Enter` | `Enter` / `Shift+Enter` |
| Close search | `Esc` | `Esc` |
| Show / hide the shortcut help | `/` | `/` |
| Zoom | `Ctrl` + wheel | `Cmd` + wheel |
| Scroll vertically | Wheel | Wheel |
| Scroll horizontally | `Shift` + wheel | `Shift` + wheel |
| Pan | Right-click / middle-click drag | Right-click / middle-click drag |
| Multi-select | `Ctrl` + click, rubber-band drag | `Cmd` + click, rubber-band drag |

- `Shift` + wheel scrolls horizontally on every OS.
- After you confirm the dialog of a new table or relation, the edit mode returns to Select, so press `T` or `R` again to create the next one.
- Mode keys work only without modifiers: `Shift+T` or `Ctrl+R` is not a mode shortcut, which leaves the browser's own shortcuts (such as reload) untouched.
- `Tab` selects the focused table and pans the canvas when the table is out of view.
  From a selected table, `Tab` moves into its control panel (the buttons that appear around the table) and then on to the next table; `Shift+Tab` goes back the same way.
  Tables hidden by the current perspective are skipped.
- `Ctrl+D` duplicates tables. See [[5. Tables and Columns|EN‐5.-Tables-and-Columns]] for what is copied.

## 4.2 Dialogs

| Action | Key |
|---|---|
| Confirm (run the **OK** action) | `Ctrl+Enter` / `Cmd+Enter`, wherever the focus is |
| Confirm from a single-line field | `Enter` |
| Close without saving | `Esc` |
| Open the color picker | `Enter` or `Space` on the color button |
| Choose a color swatch | Arrow keys, `Home` / `End` |

- **Ctrl/Cmd+Enter** confirms the table, column, struct-column, relation, index, unique key, Column Group, Perspective, and DB Schema dialogs, plus the Column Group picker, Export DDL, Import from DDL, and the search dialogs.
  It works whichever element has focus (a button or a list row included), except in an open dropdown. Nothing happens while the confirm button is disabled.
  Import from DDL takes it twice: first to run **Check DDL**, then to **Import**.
- Plain **Enter** does the same only in a single-line text field. It is not treated as confirmation in
  - multi-line text,
  - an open dropdown (where it picks the highlighted candidate),
  - a button or a list row (where it acts on that element),
  - IME composition.
- Delete and unlink confirmation dialogs focus their confirm button, so `Enter` confirms them.
- When a dialog opens, its first field is focused automatically, so you can start typing right away.
- In the column list of a table edit dialog, `Delete` / `Backspace` removes the focused column, except columns the **Remove** button cannot remove (child columns of a relation).
- Holding `Enter` does not repeat the confirmation.

## 4.3 Lists in dialogs

The column list of the table edit dialog, the index and unique key column picker, grid views, the Perspective and DB Schema lists, the Column Group picker, and the search results share the same keyboard operations.

| Action | Key |
|---|---|
| Move to the previous / next row | `↑` / `↓` (`←` / `→` in horizontal lists) |
| Select the focused row | `Space` |
| Edit / confirm the focused row | `Enter` |
| Remove the focused row | `Delete` / `Backspace` |
| Reorder the focused row | `Ctrl/Cmd` + arrow along the list |
| Add the focused column to the index (picker) | `Ctrl/Cmd+→` |
| Remove the focused column from the index (picker) | `Ctrl/Cmd+←` |
| Jump from the search box to the results | `↓` |

- Plain arrow keys only move the cursor and never change data. Only the `Ctrl/Cmd` + arrow combinations change data.
- In the index and unique key column picker, plain `←` / `→` move the cursor to the other list.
  The moved column is selected in its new list, and its neighbour stays selected in the old one, so you can keep going.
- The four arrow buttons between and beside the picker's lists are skipped by `Tab`; move and reorder columns with the keys above or the mouse.
- Each list is a single Tab stop: `Tab` enters the list once, and the arrow keys move inside it.
- `Delete` / `Backspace` removes a row without a confirmation, and holding the key does not repeat it.
- When the Column Group picker opens, the current group is preselected and focused. OK stays disabled until you choose a different group.
  In the picker, `Space` selects and `Enter` (or a double click) selects and confirms.
- On macOS, `Ctrl+arrow` is taken by the OS (Mission Control), so use `Cmd+arrow`.

## 4.4 Browser shortcuts ignored

While the diagram is shown, the browser shortcuts below are cancelled so that a stray key press does not leave the page.

| Shortcut | Meaning |
|---|---|
| `Cmd+←` / `Cmd+→`, `Ctrl+←` / `Ctrl+→` | Back / forward |
| `Cmd+[` / `Cmd+]` | Back / forward (macOS) |
| `Alt+←` / `Alt+→` | Back / forward (Windows / Linux) |
| `Cmd+D` / `Ctrl+D` | Add a bookmark (the canvas uses it to duplicate tables) |

- They work as usual inside text fields, and during IME composition.
- Shortcuts the browser reserves, such as `Cmd+T`, `Cmd+N` and `Cmd+W`, cannot be cancelled by a page and are left alone.

## 4.5 Shortcut help panel

Press `/` or click the **Shortcuts** button on the control panel (the help icon in the compact layout) to show the shortcut list at the bottom left of the screen.
Press `/` again, `Esc`, or the close button to hide it.

![shortcut-help](images/4-01_shortcut-help.png)

The panel lists the edit mode keys, selection and `Tab` movement, search, zoom and scroll, Undo / Redo, duplicate and delete.
It writes modifiers as `Ctrl/⌘` and does not detect your OS. `/` is not accepted while a text field has focus or a dialog is open.

---

> Previous: [[3. Screen Guide|EN‐3.-Screen-Guide]] /
> Next: [[5. Tables and Columns|EN‐5.-Tables-and-Columns]]
