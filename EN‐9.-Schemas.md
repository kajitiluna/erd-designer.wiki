# 9. Schemas

> Previous: [[8. Column Share and Group|EN‐8.-Column-Share-and-Group]] /
> Next: [[10. Organizing the Diagram|EN‐10.-Organizing-Diagram]]

This page covers schemas — namespaces that group tables inside a database — and how they are created, assigned to tables, and reflected in the DDL output.

The schema list can be operated with the keyboard like the other lists in dialogs. See [[4. Keyboard Shortcuts|EN‐4.-Keyboard-Shortcuts]].

---

## 9.1 What is a schema?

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

## 9.2 Creating, editing, and deleting schemas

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

## 9.3 Assigning a schema to a table

1. Double-click the target table to open the table edit dialog.
2. Choose the schema in the **Schema** field.
3. Click **OK**.

> [!IMPORTANT]
> If no schema has been created, the Schema field does not appear in the table edit dialog. Create a schema first.

## 9.4 Schemas in the DDL output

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

> Next: [[10. Organizing the Diagram|EN‐10.-Organizing-Diagram]]
