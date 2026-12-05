# 7. Relationships

> Previous: [[6. Constraints and Indexes|EN‐6.-Constraints-and-Indexes]] /
> Next: [[8. Column Share and Group|EN‐8.-Column-Share-and-Group]]

In ERD Designer, foreign keys are created by drawing a relation. There is no foreign key checkbox in the column edit dialog.

## 7.1 Creating a relationship

1. Select **Relation** from the edit mode panel on the left.
2. Drag from the **parent table (referenced side)** to the **child table (referencing side)**.
   - Clicking the parent and then the child also works.
3. The relation edit dialog opens. Map each primary key of the parent table to a column of the child table.

  ![add-relation](images/2-08_add-relation.gif)

**Automatic child column creation**

If the child table has no matching column, a new column referencing the parent's column model is added automatically.

- The data type and precision match the parent column
- **Not Null**: The child-side cardinality decides it, but only for columns this relation creates for the first time — `1` / `1..N` make the new column NOT NULL, `0..1` / `0..N` leave it nullable. Existing child columns keep their NOT NULL setting, and editing the relation later (cardinality, name, referential actions) never rewrites it
- **Primary Key**: If the child table has no primary key and every parent key column is created as a new child column, the new columns become the child table's primary key (and NOT NULL, whatever the cardinality), which makes it an identifying relationship. If the child table already has a primary key, or the relation reuses an existing child column, the new columns are not primary keys
- **Unique** is not carried over — set it on the child table as needed

After you confirm the dialog of a new relation, the edit mode returns to **Select**.

## 7.2 The relation edit dialog

Double-click a relation line, or select it and click the edit icon on its toolbar.

| Field | Contents |
|---|---|
| **Relation Name** | The relation name. Displayed as a canvas label while "Show Relation Names" is ON |
| **Foreign column** | The child table column matching each primary key of the parent table |
| **Cardinality** | The multiplicity of the parent and child sides: `1` / `0..1` / `0..N` / `1..N` |
| **ON UPDATE** / **ON DELETE** | The referential action: `RESTRICT` / `SET NULL` / `CASCADE` / `NO ACTION` / `SET DEFAULT` (default `RESTRICT`) |

  ![edit-relation](images/7-01_relation-edit.png)

> [!NOTE]
> Clearing the Relation Name also clears the label displayed on the canvas.

## 7.3 Relationship types

### 1:1 (one-to-one)

- **Characteristics**: One record in the parent relates to at most one record in the child
- **Implementation**: Add a UNIQUE constraint on the child's foreign key
- **Example cardinality**: parent `1`, child `0..1`
- **Use cases**: User ↔ user profile, product ↔ product detail
- **Design considerations**: Whether the split is really needed (normalization), differing access frequency, separation driven by security requirements

### 1:N (one-to-many)

- **Characteristics**: One record in the parent relates to many records in the child
- **Implementation**: Add the parent's primary key to the child table as a foreign key
- **Example cardinality**: parent `1`, child `0..N`
- **Use cases**: Customer ← orders, category ← products, department ← employees

### N:M (many-to-many)

ERD Designer cannot draw a many-to-many relationship directly. Create an intermediate (join) table and decompose it into two 1:N relationships.

- **Naming**: Combine the two table names (e.g. `student_courses`, `product_tags`)
- **Primary key**: A composite primary key of the two foreign keys, or an independent surrogate key
- **Extra attributes**: The relationship itself can carry attributes (registration timestamp, expiry date, …)
- **Use cases**: Students ↔ courses, products ↔ tags, users ↔ roles

## 7.4 Self-referencing relationships

Use these for hierarchies within a single table (employee → manager, category → parent category).

1. **Create the child column first**: Add the referencing column (e.g. `parent_category_id`) to the table.
2. In Relation mode, start from that table and target the same table.
3. In the relation edit dialog, map the parent's primary key to the column you added in step 1.

> [!NOTE]
> When you create a self-referencing relation, the dialog shows the notice
> "To create a self-referencing relation, add the child column to this table first, then link it here."
> Add the column first if you have not already.

> [!IMPORTANT]
> A self-referencing relation line cannot be straight. Only the orthogonal line style is available.

## 7.5 Adjusting relation lines

Selecting a relation line shows a toolbar near the line.

| Icon | Function |
|---|---|
| Color selector | Changes the line color |
| **Edit style** | Switches line width (three levels) and straight / orthogonal routing |
| **Edit relation** | Opens the relation edit dialog |
| **Reset label** | Resets the label back to the relation name (shown only while "Show Relation Names" is ON) |
| **Delete relation** | Deletes the relation |

**Orthogonal waypoints**

With the orthogonal style, drag the bend points to reroute the line. Corners are rounded, which keeps overlapping lines easy to follow.

**Deleting a line**

Selecting a relation line and pressing `Delete` / `Backspace` also deletes it.

## 7.6 Relation summary card

Selecting a relation line shows a summary card above its control panel. It lists:

- The relation name
- The parent and child tables
- The paired columns (parent column and child column)
- The cardinality on each side
- The ON UPDATE / ON DELETE actions

  ![relation-summary-card](images/7-02_relation-summary-card.png)

## 7.7 Relation name labels

Turn on the settings button (⚙️) → **Display Style** → **Show Relation Names** to draw relation names as labels on the canvas.

- Labels can be dragged anywhere
- Selecting a label shows a formatting toolbar for color, font size, bold, italic, and strikethrough
- To undo position and formatting changes, use **Reset label** on the relation's toolbar
- Labels are filtered by perspective — only labels for relations in the active perspective are drawn

> [!TIP]
> Relations can only be included in canvas search (`Ctrl+F`) while "Show Relation Names" is ON.

## 7.8 Relationship with column models

Columns joined by a foreign key reference the same column model as the parent column, which imposes the following restrictions.

- Columns used by a relation cannot have their data type changed
- When switching column models, only models with a type compatible with the referenced column can be selected
- Precision, scale, and the unsigned attribute must also match

See [[8. Column Share and Group|EN‐8.-Column-Share-and-Group]] for details.

## 7.9 DDL output

Enabling **Foreign Keys** on DDL export generates `ALTER TABLE ... ADD CONSTRAINT ... FOREIGN KEY` statements, including the `ON UPDATE` / `ON DELETE` settings.

> [!NOTE]
> On SQLite, foreign keys are emitted as guidance comments inside `CREATE TABLE`.

---

> Next: [[8. Column Share and Group|EN‐8.-Column-Share-and-Group]]
