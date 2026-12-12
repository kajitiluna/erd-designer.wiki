# 2. Quick Start

> Previous: [[1. Introduction|EN‐1.-Introduction]] /
> Next: [[3. Screen Guide|EN‐3.-Screen-Guide]]

## 2.1 Try the sample first

If you want to see the editor in action before drawing anything, click **Open sample diagram** on the start screen. A ready-made e-commerce schema opens immediately, so you can move tables, edit columns, and export DDL right away.

## 2.2 Creating a new diagram

1. **Access the tool**: Open [kajitiluna.github.io/erd-designer](https://kajitiluna.github.io/erd-designer) in your browser.

   ![start page](images/2-01_start.png)

   > [!NOTE]
   > ERD Designer uses the browser's IndexedDB to store documents locally, so you may see a notification about allowing IndexedDB usage.

2. **Start creating**: Click the **+ Create New ER Diagram** button on the start screen.

3. **Project settings**: Configure the following in the dialog:
   - **Diagram name**: An easily identifiable name such as a project or system name
   - **Database**: The target database (PostgreSQL / MySQL / MariaDB / MS SQL Server / SQLite / BigQuery / Snowflake)

   ![create-dialog](images/2-01b_create-dialog.png)

   > [!IMPORTANT]
   > The database type determines the available data types, index types, and whether schemas exist.
   > Changing it later is not supported, so choose correctly up front.

   > [!NOTE]
   > The rest of this walkthrough uses `sample-db` as the diagram name and **PostgreSQL** as the database.
   > The names of the available data types differ from one database to another.

4. **Finish**: Click **Start design ER Diagram.** to open a new canvas.

   ![canvas](images/2-02_canvas.png)

> [!TIP]
> In the VSCode extension, create an empty file with the `.erd` extension and open it to get the same dialog.
> In the Google Drive app, create a new ERD file from Google Drive. See
> [[13. Editions|EN‐13.-Editions]] for details.

## 2.3 Your first ER diagram (5 minutes)

We'll use a simple blog system as the example.

### Step 1: Create the user table (1 minute)

1. Select **Table** from the edit mode panel (or press `T`).
2. Click an empty spot on the canvas.
3. Enter `user` in the table name field.

   ![add-table](images/2-03_add-table.png)

4. Click **OK** to confirm. You can also press `Enter` while a text field has focus, or `Ctrl+Enter` (`Cmd+Enter`) from anywhere in the dialog.
   The edit mode then returns to Select.

### Step 2: Define the user table columns (2 minutes)

1. Select **Select** from the edit mode panel (or press `Esc`).
2. Double-click the `user` table to open the table edit dialog.
3. Click **Add Column** and add the following columns in order:

   | Physical Name | Column Type | Precision | Constraints |
   |---|---|---|---|
   | `user_id` | `integer` | — | Primary Key |
   | `username` | `varchar (n)` | 50 | Not Null, Unique |
   | `email` | `varchar (n)` | 255 | Not Null, Unique |
   | `password_hash` | `text` | — | Not Null |
   | `created_at` | `timestamp with time zone` | — | Not Null, Default Value = `CURRENT_TIMESTAMP` |
   | `updated_at` | `timestamp with time zone` | — | Not Null, Default Value = `CURRENT_TIMESTAMP` |

   > [!TIP]
   > Picking a type whose name ends in `(n)` — such as `varchar (n)` — enables the **Precision** field.
   > Plain `varchar` carries no length, so its Precision field stays disabled.

   ![add-columns](images/2-04_add-columns.png)

   > [!NOTE]
   > Checking "Primary Key" turns "Not Null" on automatically and locks it.

4. Click **OK** after configuring each column.

### Step 3: Create the post table and a relationship (2 minutes)

1. Select **Table** again (or press `T`) and click an empty spot on the canvas.
2. Enter `post` as the table name.
3. Add the following columns:

   | Physical Name | Column Type | Precision | Constraints |
   |---|---|---|---|
   | `post_id` | `integer` | — | Primary Key |
   | `user_id` | `integer` | — | Not Null (the foreign key — reused in the next step) |
   | `title` | `varchar (n)` | 200 | Not Null |
   | `content` | `text` | — | — |
   | `published` | `boolean` | — | Not Null, Default Value = `FALSE` |
   | `created_at` | `timestamp with time zone` | — | Default Value = `CURRENT_TIMESTAMP` |
   | `updated_at` | `timestamp with time zone` | — | Default Value = `CURRENT_TIMESTAMP` |

   `user_id` has the same definition as the `user_id` you defined on the user table, so you can reuse the existing **column model**.

   - Click **Add Column** to open the dialog, then click the search icon to the right of "Create new column :".
     ![click-search](images/2-05_click-search.png)
   - In the "Search column model" dialog, type a keyword to filter, select the `user_id` you want to reuse, and click **OK**.
     ![select-existed-column](images/2-06_select-existed-column.png)
   - The `user_id` definition is applied. Primary Key, Not Null, and Unique are managed per table and are not reused — set them individually as needed.
     ![reuse-column](images/2-07_reuse-column.png)

     > [!NOTE]
     > A reused column references the same definition. If you change the `user_id` type on the post table, the same change applies to `user_id` on the user table.

4. **Create the relationship**: Select **Relation** from the edit mode panel (or press `R`).
5. Press the mouse button on the user table and drag to the post table (clicking user and then post also works).

   ![add-relation](images/2-08_add-relation.gif)

6. In the relation dialog, choose `post.user_id` as the **Foreign column** for `user.user_id` (**OK** stays disabled until a foreign column is chosen), then click **OK**.

   ![edit-relation](images/2-09_edit-relation.png)

## 2.4 Edit modes at a glance

ERD Designer has five edit modes, switched from the edit mode panel (on the left by default) or with a key.

| Mode | Key | Purpose |
|---|---|---|
| **Select** | `Esc` | The default mode for selecting, moving, and editing tables, relations, and memos |
| **Grab** | `G` | Pan the whole canvas by dragging |
| **Table** | `T` | Click on the canvas to create a new table |
| **Relation** | `R` | Drag from the parent table to the child table to create a relation |
| **Memo** | `M` | Click on the canvas to place a memo (sticky note) |

> [!TIP]
> `Esc` returns to Select mode from any mode. After you confirm the dialog of a new table or relation, the mode returns to Select too,
> so press `T` or `R` again to create the next one. The keys are ignored with a modifier key held and while a text field has focus.
> See [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]] for every shortcut.

> [!TIP]
> The panel on the left can be made smaller to leave more room for the canvas. Double-click the handle at the top of the panel
> to switch to the compact layout, shown horizontally at the bottom left of the screen (double-click again to switch back).
> Drag the handle to move the panel anywhere. The chosen layout is remembered for the next session.
> See "3.11 Control panel" in [[3. Screen Guide|EN‐3.-Screen-Guide]] for details.
>
> ![control-panel-compact](images/3-08_control-panel-compact.png)

## 2.5 Basic canvas operations

| Action | How |
|---|---|
| Scroll (pan) | Mouse wheel, or right-click / middle-click drag |
| Scroll horizontally | `Shift` + wheel (on every OS) |
| Zoom | `Ctrl` + wheel (`Cmd` + wheel on macOS), or the scale selector at the bottom right |
| Move a table | Drag it in Select mode |
| Multi-select | Rubber-band drag from empty space, or `Ctrl` (`Cmd`) + click |
| Edit an element | Double-click, or the edit icon on the toolbar that appears when selected |
| Delete an element | Select and press `Delete` / `Backspace`, or use the delete icon |
| Search | `Ctrl+F` (`Cmd+F`), or the search icon at the top right |

The canvas is boundless, so there is no limit to where tables can be placed.

## 2.6 Generating and exporting DDL

1. Select **Export** → **Export DDL** from the panel on the left.
2. Choose what to generate:
   - **Tables**: `CREATE TABLE` statements (usually ON)
   - **Indexes**: `CREATE INDEX` statements (recommended: ON)
   - **Foreign Keys**: `ALTER TABLE` statements adding foreign key constraints (recommended: ON)
   - **Schemas**: Include schema names (schema-capable databases only)
   - **Table templates**: Extra queries for each matching table (see [[11. Export|EN‐11.-Export]])
   - **Comments**: Table and column comments. When ON, you can also pick a **Comment Style**
     - **Logical Name**: Use the logical name only (default)
     - **Logical Name + Description**: Join the logical name and the description with a separator
3. Set the output file name in **DDL File Name** (e.g. `database_schema.sql`).
4. Click **EXPORT DDL** to download the SQL file.

> [!TIP]
> The generated DDL can be executed with command-line tools such as `psql`, `mysql`, or `sqlcmd`, or with a GUI database tool.

## 2.7 Exporting images and specifications

- **Export** → **Export image as** → **PNG** / **interactive HTML** / **interactive SVG**
  - **interactive HTML** is a single file you can open in a browser to pan, zoom, and switch perspectives, with no dependencies.
- **Export** → **Export specification**: Produces a table specification document (Excel or Google Spreadsheet).

See [[11. Export|EN‐11.-Export]] for details.

## 2.8 Saving and loading ERD files

**Saving (browser edition)**

1. Select **Export** → **Save to ERD file**.
2. The `.erd` file is downloaded. It contains all table definitions, relations, and layout information.

**Loading (browser edition)**

1. Select **Import from .erd / .erm file** on the start screen.
2. Choose the saved `.erd` file to restore the diagram. An ERMaster `.erm` file is converted into a new diagram.

> [!NOTE]
> The VSCode extension and the Google Drive app open and edit `.erd` files directly, so these steps are not needed there.

## 2.9 Importing from DDL (Experimental)

You can import DDL generated from an existing database to create an ER diagram automatically.

1. Select the settings button (⚙️) in the title panel → **Import from DDL**.
2. Paste the DDL text.
3. Set **Comment separator** if needed (to split logical names and descriptions out of column comments).
4. Click **Check DDL** to parse, then **Import** if there are no problems.

> [!NOTE]
> DDL import is experimental. Review the generated diagram afterwards and adjust manually as needed.
> See [[12. Import|EN‐12.-Import]] for details and limitations.

---

> Next: [[3. Screen Guide|EN‐3.-Screen-Guide]]
