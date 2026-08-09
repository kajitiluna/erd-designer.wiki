# 5. Constraints and Indexes

> Previous: [4. Tables and Columns](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%904.-Tables-and-Columns) /
> Next: [6. Relationships](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%906.-Relationships)

Per-column constraints (Primary Key / Not Null / Unique / Default Value / CHECK) are covered in
[4. Tables and Columns](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%904.-Tables-and-Columns).
This page covers the table-level **composite unique constraints** and **indexes**.

## 5.1 Composite unique constraints

A constraint guaranteeing that a combination of columns is unique. Individual columns may repeat, but the specified combination may not.

**Typical uses**

- **Preventing duplicate favorites**: The same user cannot favorite the same product twice
- **Preventing overlapping reservations**: The same resource cannot be booked twice for the same slot
- **Composite natural keys**: When several columns together form a natural key

> [!NOTE]
> BigQuery does not support unique constraints, so this tab is not shown there.

### Creating one

1. **Open the table edit dialog**: Double-click the target table.

2. **Select the UNIQUE CONSTRAINT tab**: Click **UNIQUE CONSTRAINT (n)**. It is unavailable until the table has at least two columns.

    ![unique-constraint](images/5-01_unique-constraint-empty.png)

3. **Add a constraint**: Click the add button.

4. **Configure it**:
   - **Physical Name**: The constraint name (e.g. `uq_user_product`, `uq_room_datetime`)
   - **Description**: What the constraint is for (optional)
   - **Column selection**: Pick columns from the list on the left and move them to the right. Selecting several creates a composite constraint
   - **Column order**: Adjust with the arrow buttons
   - **Sort Order**: `(Default)` / `ASC` / `DESC` per column (MySQL / MariaDB / MS SQL Server / SQLite)

   ![edit-unique-constraint](images/5-02_edit-unique-constraint.png)

5. **Save**: Click **OK**.

### Editing and deleting

- **Edit**: Select the constraint on the Unique constraint tab and edit it
- **Delete**: Select the constraint and click the delete button

> [!WARNING]
> Deleting a composite unique constraint removes the uniqueness guarantee it provided. Check the impact before deleting.

### Design considerations

- **Naming**: Prefixing with `uq_` is recommended (e.g. `uq_email`, `uq_username_email`)
- **Minimal columns**: Use the fewest columns needed to guarantee uniqueness
- **NULL handling**: Behavior with NULL values differs between databases
- **Automatic indexes**: Most DBMSs create an index for a unique constraint automatically

### Examples

```
Table      : user_favorites
Constraint : uq_user_product
Columns    : user_id + product_id
Purpose    : Prevent the same user from favoriting the same product twice
```

```
Table      : room_reservations
Constraint : uq_room_datetime
Columns    : room_id + start_datetime
Purpose    : Prevent double booking of the same room for the same slot
```

```
Table      : product_prices
Constraint : uq_product_date
Columns    : product_id + effective_date
Purpose    : Prevent multiple price records for the same product on the same effective date
```

## 5.2 Indexes

### Creating one

1. **Open the table edit dialog**: Double-click the target table.
2. **Select the INDEX tab**: Click **INDEX (n)**. It is unavailable until the table has at least one column.
3. **Add an index**: Click the add button.
4. **Configure it**:
   - **Physical Name**: The index name (e.g. `idx_user_email`, `idx_order_date`)
   - **Description**: What it is for (optional)
   - **Index option**: `UNIQUE` / `FULLTEXT` / `SPATIAL` (the choices depend on the database)
   - **CLUSTERED**: MS SQL Server only
   - **Index Type**: `(Default)`, plus whichever types the database supports
   - **Columns**: Move columns from the left list to the right and order them with the arrow buttons
   - **Sort Order**: `(Default)` / `ASC` / `DESC` per column
   - **Nulls Order**: `(Default)` / `FIRST` / `LAST` per column (PostgreSQL only)
5. **Save**: Click **OK**.

### Support by database

| Database | Index Type choices | Options | CLUSTERED | Nulls Order |
|---|---|---|:---:|:---:|
| PostgreSQL | BTREE / HASH / GIST / SPGIST / GIN / BRIN | UNIQUE | — | yes |
| MySQL | BTREE / HASH | UNIQUE / FULLTEXT / SPATIAL | — | — |
| MariaDB | BTREE / HASH | UNIQUE / FULLTEXT / SPATIAL | — | — |
| MS SQL Server | (none) | UNIQUE | yes | — |
| SQLite | (none) | UNIQUE | — | — |
| BigQuery | Indexes not supported (tab hidden) | — | — | — |
| Snowflake | Indexes not supported (tab hidden) | — | — | — |

### Composite index design

- **Most selective column first**: Put the column that filters the most rows at the front
- **Consider search frequency**: Frequently searched columns belong earlier
- **Leftmost prefix matching**: Only a contiguous prefix of the index columns can be used

### Trade-offs

- Read performance improves at the cost of `INSERT` / `UPDATE` / `DELETE` performance
- Indexes consume storage; consider consolidating similar indexes
- Revisit indexes periodically as the application's read/write ratio and access patterns change

## 5.3 On the canvas

- Columns in a composite unique constraint are marked with `+`
- Indexed columns are marked with `*`

Constraint and index names are listed at the bottom of the table on the canvas; hover to see the physical name in a tooltip.

---

> Next: [6. Relationships](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%906.-Relationships)
