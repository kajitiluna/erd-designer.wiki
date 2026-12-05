# 8. Column Share and Group

> Previous: [[7. Relationships|EN‐7.-Relationships]] /
> Next: [[9. Schemas|EN‐9.-Schemas]]

ERD Designer has two mechanisms for keeping column definitions consistent across a schema.

| Feature | Unit | Purpose |
|---|---|---|
| **Column model** | A single column | Keep columns with the same meaning — `user_id`, `created_at` — identical across tables |
| **Column Group** | A set of columns | Add boilerplate column sets (address fields, audit columns) to a table in bulk |

---

# Column model (Column Share Model)

## 8.1 What is a column model?

A mechanism that centralizes a column's definition (physical name, logical name, data type, precision, description). Creating a column registers it as a column model automatically, and the same definition can then be reused across tables.

**Benefits**

- **Design consistency**: Columns with the same meaning are defined identically everywhere
- **Efficiency**: Reuse a definition instead of retyping it
- **Bulk updates**: Updating a column model propagates to every table that uses it
- **Maintainability**: A data type change is made in one place and applies everywhere

## 8.2 Automatic registration

Creating a new column registers its definition as a column model automatically.

**What is registered**

- Physical Name
- Logical Name
- Column Type and its attributes (precision, scale, unsigned, isArray, …)
- Description
- CHECK expression, CHARACTER SET / COLLATE, column option expression

**When**

- When you click OK in the column edit dialog
- When you change a column definition (the existing column model is updated)

> [!NOTE]
> Primary Key, Not Null, Unique, auto-numbering, and Default Value are not part of the column model. They are managed per table.

## 8.3 Searching and reusing an existing column model

1. **Start adding a column**: Click **Add Column** in the table edit dialog.
2. **Open the search dialog**: Click the search icon to the right of "Create new column :".
3. **Search**: The "Search column model" dialog opens.
   - Typing in the **keywords** field searches physical name, logical name, type, and description at once
   - Multiple space-separated keywords match any entry containing one of them
4. **Select a model**: Click the column model you want to reuse.
5. **Apply**: Click **OK**, or double-click the column model.

> [!NOTE]
> When associating a BigQuery STRUCT column, the same dialog appears as "Search struct column model".

## 8.4 Checking, switching, and unlinking the association

**Checking the current state**

The top of the column edit dialog shows the association state.

- **New column model**: "Create new column :"
- **Associated with an existing model**: "Associated with :" plus a chip showing the model's logical name

**Switching to another column model**

Click the search icon and pick a different column model. The existing association is replaced.

**Unlinking**

1. Click the "×" on the column model chip.
2. Click **Unlink** in the "Unlink column model?" confirmation dialog.
3. The association is removed and the state returns to "Create new column :".

> [!IMPORTANT]
> Unlinking preserves the column's data type and names. The column simply becomes an independent new column model.

## 8.5 Bulk updates

Updating a column model propagates automatically to every column that references it.

**Steps**

1. Edit the column you want to update on any table.
2. Change the data type, precision, logical name, description, and so on.
3. Click **OK**.
4. Every other column using the same column model receives the change.

| Updated in bulk | Not updated (per table) |
|---|---|
| Physical / logical name | Primary Key |
| Data type / precision / scale | Not Null |
| unsigned / isArray | Unique |
| Description | Auto-numbering |
| CHECK expression / CHARACTER SET / COLLATE | Default Value |

> [!WARNING]
> Changing a data type can affect existing relationships. Take care to preserve referential integrity when changing the type of a column referenced by a foreign key.

## 8.6 Overriding the column name

Use this to reuse a column model while giving it a different name on one specific table.

1. With a column model associated, open the column edit dialog.
2. Enter a new name in Physical Name or Logical Name.
3. Click **OK**.

   ![orverride-column](images/8-01_orverride-column.png)

**Behavior**

- The name you entered is used as the column name on that table
- The column model itself is unchanged
- Other tables using the same column model are unaffected
- Clearing the field falls back to the column model's name

**Example**

Handy when a `user_id` column model should appear as `author_id` on an articles table.

> [!NOTE]
> An overridden physical name is also reflected in the `${column_physical_name}` placeholders of table-level CHECK expressions.

## 8.7 Foreign keys and column models

A column with a foreign key constraint must have the same data type as the referenced column.

- **Fixed data type**: Columns used by a relation cannot have their data type changed
- **Restricted switching**: When changing the association, only column models with a compatible type can be selected
- **Matching attributes**: Precision, scale, and the unsigned attribute must also match

When creating a relation adds a new column to the child table, the parent's column model is referenced automatically and the data type and precision match the parent column. Unique is not carried over. Not Null and Primary Key of the new column are decided by the relation, as described in "Automatic child column creation" in [[7. Relationships|EN‐7.-Relationships]]: the cardinality decides Not Null only for columns the relation creates, and when the child table has no primary key the new columns become its primary key.

## 8.8 Deleting column models

A column model is deleted automatically once no table column references it any more.

**When it happens**

- When a table is deleted
- When a column is deleted
- When an association is unlinked or switched to another model

> [!NOTE]
> Deletion is automatic, so there is no manual delete operation. Unused column models never accumulate.

## 8.9 Practical examples

**Unifying a shared ID column**

1. Create `user_id` as `INTEGER` on the `user` table
2. Reuse the same `user_id` as a foreign key on the `post` table
3. Reuse it again on the `comment` table
4. Later, changing `user_id` to `BIGINT` applies to every table

**Reusing timestamp columns**

Define `created_at` / `updated_at` once as `TIMESTAMP` and reuse the same column model on every table. If the type ever needs to change, one edit applies everywhere.

**Unifying money columns**

Define `price` as `DECIMAL(10, 2)` and reuse it for product prices, order totals, payment amounts, and so on.

---

# Column Group

## 8.10 What is a Column Group?

A Column Group bundles several columns into one unit that can be added to a table in a single action, which makes recurring boilerplate column sets easy to manage.

**Benefits**

- **Efficiency**: Add a frequently used column set at once, greatly reducing typing
- **Consistency**: Use the same column set uniformly across tables
- **Maintainability**: Updating the group definition propagates to every table that uses it
- **Standardization**: Standardize common column sets (audit columns, address fields) across the team

> [!NOTE]
> Each column inside a Column Group is still managed as an independent column model. The group only expresses the grouping.

## 8.11 Creating a Column Group

1. **Open the management screen**: Settings button (⚙️) in the title panel → **Column Group**.
2. **Add a group**: Click **Add**.
3. **Enter the group information**:
   - **GroupName**: The group name (e.g. Address, Audit Columns, Pricing)
   - **Description**: What the group is for (optional)
4. **Add columns**: Click **Add column** to add columns to the group.
   - To create a new column: define it in the column edit dialog
   - To reuse an existing column model: pick it from the search icon
5. **Reorder**: Adjust the order by drag and drop or with the arrow buttons.
6. **Save**: Click **OK**.

**Example: audit columns**

```
GroupName  : Audit Columns
Description: Column set tracking record creation and update information

Columns:
- created_at (TIMESTAMP): Created at
- created_by (INTEGER)  : Created by
- updated_at (TIMESTAMP): Last updated at
- updated_by (INTEGER)  : Updated by
```

## 8.12 Editing and deleting a Column Group

**Editing**

1. Settings button (⚙️) → **Column Group**.
2. Click the group you want to edit in the list on the left.
3. Double-click the group, or click **Edit**.
4. Change the name and description, or add, remove, and reorder columns.
5. Click **OK**.

> [!IMPORTANT]
> Changing a column model inside a group affects every table using that column model.

**Deleting**

1. Settings button (⚙️) → **Column Group**.
2. Click the group you want to delete.
3. Click **Delete** and confirm.

> [!IMPORTANT]
> Deleting a Column Group removes the corresponding definitions from the tables that used it.

## 8.13 Adding a Column Group to a table

1. **Open the table edit dialog**: Double-click the target table.
2. **Click the add button**: Click **Add group column** (the ≡+ icon) below the column list.
3. **Select the group**: Pick a group from the list on the left. Its columns are shown on the right.
   - Arrow keys move the focus, `Space` selects, and `Enter` (or a double-click) selects and confirms
4. **Confirm**: Click **OK** (or press `Ctrl` (`Cmd`) + `Enter`) to add every column in the group to the table at once. Nothing happens while OK is disabled.

**Changing a column's group**

When you change the group of a column that already belongs to one, the picker opens with the current group preselected and focused. **OK** stays disabled until you choose a different group; confirming the current group again just closes the picker.

**After adding**

- The added columns can be reordered by drag and drop like any other column
- Primary Key, Not Null, Unique, and so on come from the Column Group definition

## 8.14 Column Group examples

**Address**

```
GroupName: Address
- postal_code (VARCHAR(7))  : Postal code
- prefecture  (VARCHAR(50)) : State / prefecture
- city        (VARCHAR(100)): City
- address     (VARCHAR(200)): Street address
```

Lets customer, shipping address, and store tables manage address information uniformly.

**Audit columns**

```
GroupName: Audit Columns
- created_at (TIMESTAMP, Not Null, Default = CURRENT_TIMESTAMP): Created at
- created_by (INTEGER)  : Created by
- updated_at (TIMESTAMP): Updated at
- updated_by (INTEGER)  : Updated by
```

**Pricing**

```
GroupName: Pricing
- price         (DECIMAL(10, 2), Not Null)     : Price
- tax_rate      (DECIMAL(5, 2), Default = 0.10): Tax rate
- currency_code (VARCHAR(3), Default = 'USD')  : Currency code
```

**Validity period**

```
GroupName: Validity Period
- start_date (DATE, Not Null)       : Start date
- end_date   (DATE)                 : End date
- is_active  (BOOLEAN, Default=true): Active flag
```

---

> Next: [[9. Schemas|EN‐9.-Schemas]]
