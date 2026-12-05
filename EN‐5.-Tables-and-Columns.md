# 5. Tables and Columns

> Previous: [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]] /
> Next: [[6. Constraints and Indexes|EN‐6.-Constraints-and-Indexes]]

## 5.1 Creating and placing tables

1. **Select the mode**: Choose **Table** from the edit mode panel on the left.
2. **Choose the position**: Move the cursor to where you want the table and click.
3. **Enter the table name**:
   - **Physical name**: The actual table name in the database (e.g. `user_accounts`, `product_categories`)
   - **Logical name**: The name used in design documents (e.g. User Accounts, Product Categories)
4. **Confirm**: Click **OK**, or press `Enter` while a text field has focus.

After you confirm the dialog, the edit mode returns to **Select**. To place another table, choose **Table** again.

**Placement tips**

- Place tables of related features near each other (user management, product management, order management, …)
- Put parents above children so dependencies are easy to read
- Place core tables that many others reference near the center of the diagram
- Leave enough space between tables so relation lines stay readable

**Moving several tables at once**

Select multiple tables with a rubber-band drag or `Ctrl` (`Cmd`) + click, then drag them together.

## 5.2 The table edit dialog

Double-click a table, or select it and click the edit icon on its toolbar, to open the table edit dialog. It has the following tabs.

| Tab | Contents |
|---|---|
| **COLUMN** | Add, edit, and reorder columns |
| **UNIQUE CONSTRAINT (n)** | Composite unique constraints. Selectable once the table has at least two columns (hidden on BigQuery) |
| **INDEX (n)** | Indexes. Selectable once the table has at least one column (hidden on BigQuery / Snowflake) |
| **CHECK** | Table-level CHECK constraint expression |
| **OTHER OPTION** | CHARACTER SET / COLLATE / definition expression / table option expression |

> [!NOTE]
> The number in parentheses on **UNIQUE CONSTRAINT** and **INDEX** is how many are defined.
> **CHECK** and **OTHER OPTION** get a `(+)` suffix when they contain something, so you can see at a glance what has been configured.

### Basic properties

- **Physical Name**: Adopt a consistent naming convention across the project (`snake_case`, etc.) and avoid database reserved words
- **Logical Name**: Set a readable name to ease communication with non-technical stakeholders. When the display name style is set to Physical, the logical name fields are hidden in the table, column, struct column, and Column Group edit dialogs (the canvas already hides logical names under this style)
- **Description**: Describe what the table manages and any special constraints or business rules. Hovering the table on the canvas shows it as a tooltip

### Schema

On PostgreSQL / MS SQL Server / BigQuery / Snowflake you can assign a schema (a dataset on BigQuery) to a table.

> [!IMPORTANT]
> A schema must be created before it can be assigned. If none exists, the schema field does not appear in the table edit dialog.
> See [[9. Schemas|EN‐9.-Schemas]].

> [!NOTE]
> MySQL and MariaDB treat schemas and databases as synonyms, so ERD Designer does not offer a schema setting for them. The same applies to SQLite.

### Check tab (table-level CHECK constraint)

Enter a CHECK expression that applies to the whole table. Reference a column's physical name with the `${column_physical_name}` placeholder.

```
${start_date} <= ${end_date}
```

- Placeholders are resolved to the actual column names at DDL export time
- Renaming a column's physical name updates the placeholders automatically

### Other Option tab

The available fields depend on the database.

- **CHARACTER SET** / **COLLATE**: Character set and collation (table-level COLLATE is for MySQL / MariaDB)
- **Definition Expression**: An expression inserted into the `CREATE TABLE` definition
- **Table Option Expression**: An option expression appended to the end of the table definition

These are reflected in the DDL export, and are parsed on DDL import.

## 5.3 Deleting a table

1. Click the table to select it.
2. Click the delete icon on the toolbar and confirm in the dialog.

Pressing `Delete` / `Backspace` with a table selected deletes it without a confirmation dialog (`Ctrl+Z` undoes it).

**Automatic cleanup**

- Every relation connected to the deleted table is also removed
- Column models that are no longer referenced by any table are deleted automatically

## 5.4 Duplicating tables

Select one or more tables and press `Ctrl` (`Cmd`) + `D` on the canvas, or click the **Duplicate** button on a table's control panel.

![duplicate-button](images/5-02_duplicate-button.png)

- Several selected tables are duplicated at once
- The copies are placed slightly below and to the right of the originals and become the selection
- Table, index, and unique key names get a `_copy` suffix (`_copy2`, `_copy3`, … when the name is already taken). Column names stay the same
- Shared column definitions (column models) and Column Groups are referenced as they are — the copies share them with the originals
- Relations are not copied
- Each copy joins every perspective that contains its original (see [[10. Organizing the Diagram|EN‐10.-Organizing-Diagram]])
- A duplication is undone in one step with `Ctrl+Z`

## 5.5 Table colors

Select a table and use the color selector on its toolbar to change the background color.

- **By feature**: Blue for user management, green for product management, and so on
- **By importance**: Darker colors for core tables, lighter ones for supporting tables

You can preset the default color for new tables with the color selector in the left panel.

## 5.6 Adding and editing columns

### Adding

1. Double-click a table to open the table edit dialog.
2. Click **Add Column**.
3. Fill in the column edit dialog:
   - **Physical Name**: The database column name (e.g. `user_id`, `created_at`)
   - **Logical Name**: The name used in design documents (e.g. User ID, Created At)
   - **Column Type**, **Precision**, **Scale**, and other type information
   - **Description**: What the column means in business terms
4. Click **OK**.

### Editing an existing column

Double-click the column in the column list to open the column edit dialog.

### Reordering columns

Drag and drop within the column list. While you drag, a line between rows shows where the column will be inserted: dropping on the upper half of a row inserts above it, and on the lower half inserts below it.
Ordering as primary key → foreign keys → business columns → system columns (timestamps, etc.) generally reads best.

**Keyboard**

- Arrow keys move between rows
- `Ctrl` (`Cmd`) + arrow reorders the focused row
- `Delete` / `Backspace` removes the focused column — except the child columns of a relation, which the **Remove** button cannot remove either

See [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]] for the complete keyboard operations in dialogs.

### Column dialog tabs

| Tab | Contents |
|---|---|
| **BASE** | Name, type, description |
| **CHECK** | Column-level CHECK constraint expression |
| **OTHER OPTION** | CHARACTER SET / COLLATE / column option expression |

**CHECK** and **OTHER OPTION** are disabled until a type is selected, and get a `(+)` suffix once they contain something.

## 5.7 Data types

Pick a type in **Column Type** and set the attributes below as needed.

| Field | Description |
|---|---|
| **Precision** | Length or precision (the 50 in `VARCHAR(50)`, the 10 in `DECIMAL(10,2)`) |
| **Scale** | Digits after the decimal point (the 2 in `DECIMAL(10,2)`) |
| **unsigned** | Unsigned integer (for types that support it) |
| **isArray** | Treat as an array type (PostgreSQL / BigQuery only) |

The list of available types changes with the database chosen when the diagram was created.

> [!IMPORTANT]
> Columns used by a relation cannot have their data type changed, to preserve referential integrity.
> See [[8. Column Share and Group|EN‐8.-Column-Share-and-Group]] for details.

## 5.8 Constraints and default values

Per-table constraints are set at the top of the column edit dialog.

| Field | Description |
|---|---|
| **Primary Key** | Primary key. Checking it on several columns creates a composite primary key |
| **Not Null** | NOT NULL constraint |
| **Unique** | Single-column UNIQUE constraint |
| Auto-numbering | The label varies by database (PostgreSQL: Generated Always As Identity, MySQL / MariaDB: Auto Increment, MS SQL Server: Identity, Snowflake: Autoincrement). Shown only for types that support it |
| **Default Value** | Initial value. Choose from type-appropriate candidates (such as `CURRENT_TIMESTAMP`) or type your own |

> [!NOTE]
> Checking "Primary Key" turns "Not Null" ON and locks it, and turns "Unique" OFF and locks it.

> [!NOTE]
> These constraints are per-table settings and are not part of the column model (shared definition). Reusing the same column model on another table does not carry the constraints over.

**About foreign keys**

Foreign keys are created by drawing a relation, not from the column edit dialog. See
[[7. Relationships|EN‐7.-Relationships]].

### Check tab (column-level CHECK constraint)

Use the `${this}` placeholder to refer to the column itself.

```
${this} > 0
```

It is emitted as a `CHECK (...)` clause on DDL export. On DDL import, column-level `CHECK (...)` constraints are recognized and populated here.

### Other Option tab

For text-type columns you can specify:

- **CHARACTER SET** / **COLLATE**: Available on MySQL / MariaDB
- **Column Option Expression**: An arbitrary expression appended to the column definition

## 5.9 STRUCT columns (BigQuery)

When BigQuery is selected, a column can be defined as a `STRUCT` type with nested fields.

- The table edit dialog can add either a regular column (single column) or a STRUCT column
- STRUCT columns are edited in a dedicated **Edit struct column** dialog, where each nested field has a physical name, logical name, type, Not Null, isArray, and description
- **Add struct column** inside that dialog nests a field further (up to 10 levels)

  ![struct-column](images/5-01_struct-column.png)

- STRUCT columns and their nested members are rendered hierarchically on the canvas
- They are included in DDL export/import and in specification exports
- Canvas search (`Ctrl+F`) can find individual nested fields

STRUCT definitions can be reused as shared models just like ordinary columns. See
[[8. Column Share and Group|EN‐8.-Column-Share-and-Group]].

---

> Next: [[6. Constraints and Indexes|EN‐6.-Constraints-and-Indexes]]
