# 8. Organizing the Diagram (Memo / Perspective / Schema)

> Previous: [7. Column Share and Group](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%907.-Column-Share-and-Group) /
> Next: [9. Export](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%909.-Export)

---

# Memo

## 8.1 Creating a memo

Memos place free-form text notes on the diagram — useful for design annotations, future expansion plans, and important constraints.

1. Select **Memo** from the edit mode panel on the left.
2. Click where you want to place the memo.
3. Enter the memo text in the dialog.
4. Click **OK**.

**Editing, moving, deleting**

- **Edit**: Double-click the memo to edit it in place. Clicking outside the memo saves it
- **Move**: Drag it in Select mode
- **Resize**: Drag the memo's edge to adjust width and height
- **Delete**: Select it and click the delete icon on the toolbar, or press `Delete` / `Backspace`

## 8.2 Memo styling

Selecting a memo shows a toolbar at its bottom right.

| Icon | Function |
|---|---|
| Color selector | Changes the background color |
| Font size | Selects the text size |
| **Set align** | Sets text alignment (left, center, right, …) |
| **Perspective** | Chooses which perspectives include this memo (shown only when at least one perspective exists) |
| **To back** | Moves the memo to the background |
| **To front** | Moves the memo to the foreground |
| **Delete** | Deletes the memo |

## 8.3 Foreground / Background

**Foreground**

The memo is drawn on top of tables and relation lines.

- Important warnings or alerts
- Comments about a specific table or relation
- TODOs and open issues

**Background**

The memo is drawn behind tables and relation lines.

- Grouping related tables (marking out an area)
- Section headings and classification
- Visual organization by functional module

> [!TIP]
> Stretching a background memo around a group of tables and labeling it with the module name makes even a large diagram easy to read.

---

# Perspective

## 8.4 What is a Perspective?

A Perspective groups tables and memos logically — by feature, by purpose — and switches the canvas between the resulting views. On a large diagram, showing only what you need improves both readability and speed.

**Benefits**

- **Organization**: Classify a large diagram by feature or module
- **Focus**: Show only the part you are working on
- **Phase management**: Switch between the table sets needed in each development phase
- **Presentation**: Show only what you want to explain

> [!NOTE]
> A Perspective only changes what is displayed. It does not affect the definitions of tables or relationships.

## 8.5 Creating a Perspective

1. **Open the management screen**: Settings button (⚙️) in the title panel → **Perspective**.
2. **Add**: Click **Add perspective** (the + icon).
3. **Enter the information**:
   - **Name**: The perspective name (e.g. User Management, Product Management, Phase 1)
   - **Description**: What it is for (optional)
4. **Select tables and memos**:
   - Every table and memo in the diagram is listed in the left column
   - Use the checkboxes in each perspective's column to include elements
   - A table can belong to several perspectives
5. **Save**: Click **OK**.

**How the management screen looks**

Several perspectives can be compared side by side.

```
Table/Memo      | User Mgmt | Product Mgmt | Order Mgmt
----------------|-----------|--------------|------------
users           |     v     |              |     v
products        |           |      v       |     v
orders          |           |              |     v
```

> [!TIP]
> You can also assign an individual table or memo to perspectives from the **Perspective** icon on its toolbar —
> handy when sorting elements one by one without opening the management screen.

## 8.6 Editing, reordering, and deleting

**Editing**

1. Settings button (⚙️) → **Perspective**.
2. Click the column of the perspective you want to edit.
3. Click **Edit perspective** (the pencil icon).
4. Change the name, description, or the checked tables and memos.
5. Click **OK**.

**Reordering**

Use **Move forward** / **Move backward** to change the display order.

**Deleting**

1. Select the perspective to delete.
2. Click **Remove perspective** (the trash icon).

> [!IMPORTANT]
> Deleting a perspective does not delete any table or memo. Only the display setting is removed.

## 8.7 Switching perspectives

Use the **Perspective** selector on the action panel to choose which perspective to display.

- Only the tables and memos in the selected perspective are drawn on the canvas
- **(Default)** shows every table and memo
- While a non-default perspective is active, the selector is highlighted in yellow

**Show half-bounded line**

A switch that is enabled only while a perspective is active.

- **ON**: Relation lines between a table inside the perspective and one outside it are also drawn
- **OFF**: Only relation lines between tables inside the perspective are drawn

Turn it on when you want to see how the current module connects to the rest of the schema.

> [!IMPORTANT]
> The Export menu is disabled while a perspective is selected.
> To export one image per perspective, return to the default perspective and use
> **Export image as** → **PNG (All perspectives)**.
> The interactive HTML export has perspective switching built in, so a single file covers every perspective.

## 8.8 Perspective examples

**By feature**

```
Perspective 1: User Management    - users, roles, permissions, user_roles
Perspective 2: Product Management - products, categories, product_images, inventory
Perspective 3: Order Management   - orders, order_items, payments, shipments
```

**By development phase**

```
Perspective 1: Phase 1 (MVP)      - users, products, orders
Perspective 2: Phase 2 (extended) - Phase 1 + reviews, wishlists
Perspective 3: Phase 3 (complete) - every table
```

**By data category**

```
Perspective 1: Master data      - categories, brands, users, stores
Perspective 2: Transaction data - orders, order_items, payments, shipments
Perspective 3: Analytics data   - sales_summary, user_analytics, product_metrics
```

**For review and presentation**

```
Perspective: User flow walkthrough
- Only the tables involved from sign-up through purchase
- users, authentication, cart, orders, payments
```

---

# Schema management

## 8.9 What is a schema?

A namespace that groups tables and other objects logically inside a database.

**Typical uses**

- **Separation by feature**: Separate schemas for user management, product management, order management
- **Separation by environment**: Keep development, test, and production apart within one database
- **Permission management**: Control access rights per schema
- **Avoiding name collisions**: The same table name can be used in different schemas

**Supported databases**

| Database | Supported | Notes |
|---|:---:|---|
| PostgreSQL | yes | Default is the `public` schema |
| MS SQL Server | yes | Default is the `dbo` schema |
| BigQuery | yes | Treated as datasets |
| Snowflake | yes | |
| MySQL / MariaDB | — | Schemas and databases are synonyms, so this is not offered |
| SQLite | — | No concept of schemas |

> [!NOTE]
> The "DB Schema" menu is hidden when an unsupported database is selected.

## 8.10 Creating, editing, and deleting schemas

**Creating**

1. Settings button (⚙️) → **DB Schema**.
2. Click **Add schema** and enter a **Schema Name** and **Description**.
3. Click **OK**.

**Editing**

Select the schema in the list and click **Edit schema**.

**Reordering**

Use **Move forward** / **Move backward**.

**Deleting**

Select the schema in the list and click **Remove schema**.

> [!IMPORTANT]
> Deleting a schema does not delete the tables assigned to it. Their schema setting simply becomes empty.

**Default schema**

The **Default** column in the schema list marks the default schema. On DDL export, tables with no schema set use this default.

## 8.11 Assigning a schema to a table

1. Double-click the target table to open the table edit dialog.
2. Choose the schema in the **Schema** field.
3. Click **OK**.

> [!IMPORTANT]
> If no schema has been created, the Schema field does not appear in the table edit dialog. Create a schema first.

## 8.12 Schemas in the DDL output

Enabling the **Schemas** option on DDL export produces DDL that includes the schema names.

**PostgreSQL**

```sql
CREATE SCHEMA IF NOT EXISTS user_management;

CREATE TABLE user_management.users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    ...
);
```

**MS SQL Server**

```sql
CREATE SCHEMA user_management;

CREATE TABLE user_management.users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    ...
);
```

**BigQuery**

Schemas are treated as datasets and emitted as `dataset_name.table_name`.

---

> Next: [9. Export](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%909.-Export)
