# 9. Export

> Previous: [8. Organizing the Diagram](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%908.-Organizing-Diagram) /
> Next: [10. Import](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%9010.-Import)

Exports are triggered from the **Export** button on the action panel on the left.

| Menu | Output |
|---|---|
| **Export DDL** | `.sql` |
| **Export image as** ▸ **PNG** | `.png` |
| **Export image as** ▸ **interactive HTML** | `.html` |
| **Export image as** ▸ **interactive SVG** | `.svg` |
| **Export specification** | `.xlsx` or a Google Spreadsheet |
| **Save to ERD file** | `.erd` (browser edition only) |

> [!IMPORTANT]
> Export is available only in the default perspective (**(Default)**).
> While a perspective is selected the Export button is disabled and shows the tooltip
> "Export is only available in the default perspective."

## 9.1 DDL export

Select **Export** → **Export DDL**.

### Output options

| Option | Contents |
|---|---|
| **Tables** | Generates `CREATE TABLE` statements |
| **Indexes** | Generates `CREATE INDEX` statements |
| **Foreign Keys** | Generates `ALTER TABLE` statements adding foreign key constraints |
| **Schemas** | Emits `CREATE SCHEMA` statements and qualifies table names (shown only for schema-capable databases) |
| **Comments** | Generates table and column comments |

### Comment Style

Enabling **Comments** lets you choose how comments are generated.

| Value | Contents |
|---|---|
| **Logical Name** | Uses only the logical name as the comment (default) |
| **Logical Name + Description** | Joins the logical name and the description into a single comment with the configured separator |

The separator can be customized freely (the default is ` : `). The Comment Style selector and the separator input are enabled only when "Comments" is checked.

> [!TIP]
> This separator pairs with "Comment separator" in
> [DDL import](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%9010.-Import).
> Use the same separator when importing DDL that ERD Designer exported.

### File name and execution

Set the output file name in **DDL File Name** (e.g. `database_schema.sql`) and click **EXPORT DDL** to start the download.

### Database-specific output

| Database | Characteristics |
|---|---|
| **PostgreSQL** | Schemas, array types, GIN / GiST / BRIN indexes, `COMMENT ON` statements |
| **MySQL** | `CHARACTER SET` / `COLLATE`, FULLTEXT / SPATIAL indexes, `AUTO_INCREMENT`, inline comments |
| **MariaDB** | MySQL-compatible DDL, UUID / INET4 / INET6 types, `AUTO_INCREMENT` |
| **MS SQL Server** | Schemas, CLUSTERED indexes, IDENTITY columns |
| **SQLite** | Type affinity based column types, rowid-based auto numbering (table-level `PRIMARY KEY`), comments as `--` lines, foreign keys emitted as guidance comments |
| **BigQuery** | Datasets (schemas), `ARRAY<T>` / `STRUCT` types, `NOT ENFORCED` primary / foreign keys, `OPTIONS(description=...)` comments |
| **Snowflake** | Schemas, inline `COMMENT` syntax, `AUTOINCREMENT`, semi-structured types (VARIANT / OBJECT / ARRAY) |

> [!TIP]
> The generated DDL can be executed directly with command-line tools such as `psql`, `mysql`, or `sqlcmd`, or with a GUI database tool.

## 9.2 Image export

Hover **Export** → **Export image as** to open the submenu.

### PNG

Saves the current canvas as a PNG image.

When at least one perspective is defined, the menu splits into two entries.

- **PNG (Current canvas)**: Exports what is currently displayed as a single file
- **PNG (All perspectives)**: Steps through each perspective in turn and exports one file per perspective. File names are `diagram name - perspective name.png`

**Uses**: Embedding into documents (Word, Markdown, …), sharing in design reviews, uploading to project management tools

### interactive HTML

Produces a standalone HTML file with no dependencies. Opening it in a browser gives you:

- Panning by dragging, and zooming with the mouse wheel or the `+` / `−` buttons
- A **Fit** button to fit the whole diagram on screen
- A **Perspective** selector for switching views
- A **Search tables...** box that highlights tables whose name matches what you type

  ![interactive-html](images/9-01_interactive-html.png)

**Viewer shortcuts**

| Key | Action |
|---|---|
| `/` | Focus the search box |
| `Esc` | Clear the search box and remove focus |
| `↑` / `↓` | Pan the view up and down |

Well suited to sharing with teammates or attaching to an internal wiki.

### interactive SVG

Exports in SVG format. Being vector-based, text stays crisp at any zoom level.

> [!NOTE]
> The SVG export honors the "Show Columns" setting under "Display Style". Columns hidden on the canvas are not included in the SVG.

## 9.3 Specification export

Select **Export** → **Export specification** to produce a table specification document.

**Output format**

- **Browser edition / VSCode extension**: Downloads an Excel file (`.xlsx`)
- **Google Drive app**: Creates a Google Spreadsheet in your home directory

**Sheets**

| Sheet | Contents |
|---|---|
| **Contents** | An index of the other sheets |
| **ER Diagram** | An image of the ER diagram |
| **Tables** | A list of every table (physical name, logical name, description) |
| **Attributes** | A list of every column |
| One sheet per table | That table's column definitions, composite unique constraints, and indexes |

**Column fields on a table sheet**

`Type` / `Precision` / `Scale` / `Unsigned` / `PK` / `NotNull` / `Unique` / auto-numbering / `Default` / `Foreign Key` / `Description`

The auto-numbering column header follows the naming of the selected database (Identity, Auto Increment, …).

## 9.4 ERD file export

Select **Export** → **Save to ERD file** to save in ERD Designer's native format (`.erd`).

> [!IMPORTANT]
> This menu appears only in the browser edition.
> In the VSCode extension and the Google Drive app, the `.erd` file you have open is already the destination.

**Uses**

- Regular backups
- Migrating to another environment (another browser, another machine)
- Version control with Git and similar systems
- Sharing files with teammates

`.erd` is indented JSON, so schema changes read as a plain diff in a pull request.

---

> Next: [10. Import](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%9010.-Import)
