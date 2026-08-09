# 1. Introduction

> Next: [2. Quick Start](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%902.-Quick-Start)

## 1.1 What is ERD Designer?

ERD Designer (Entity Relationship Diagram Designer) is a tool for designing database entity relationship diagrams. It lets you design table structures and the relationships between them through a graphical interface.

It is inspired by [ERMaster](https://ermaster.sourceforge.net/index.html), the ER modeling tool widely used as an Eclipse plugin. Its main purpose is to make database design efficient and accurate during the early stages of an application development project.

Designs are stored as `.erd` files — plain JSON — so they can be reviewed in Git and edited by AI coding agents.

## 1.2 Key features

### Graphical design environment

Place tables with the mouse and create relationships by drag and drop. The canvas is boundless: pan with a right-click or middle-click drag, and zoom with `Ctrl` (`Cmd`) + mouse wheel.

### Multiple output formats

| Format | Contents |
|---|---|
| DDL | `CREATE TABLE` and related statements for the selected database. Tables, indexes, foreign keys, comments, and schemas can be selected individually |
| Image | PNG, plus **interactive HTML** with pan/zoom and perspective switching, and **interactive SVG** |
| Specification document | Excel (`.xlsx`) in the browser app and the VSCode extension; Google Spreadsheet in the Google Drive app |
| `.erd` file | ERD Designer's native format. Being JSON, schema changes show up as a readable diff |

### Column definition reuse

- **Column Share Model**: A column's definition (physical name, logical name, type, description) is registered automatically as a column model and can be reused across tables. Changing the type propagates to every column that uses it.
- **Column Group**: Bundle boilerplate column sets such as `created_at` / `updated_at` and add them to a table in one action.

### Organizing large diagrams

- **Perspective**: Group tables and memos by feature or phase and switch between the resulting views.
- **Memo**: Sticky notes that can be placed in the foreground or background. Background memos work well as grouping frames around a set of tables.
- **Schema**: Manage schemas (datasets) for PostgreSQL / MS SQL Server / BigQuery / Snowflake and reflect them in the DDL.
- **Canvas search**: Press `Ctrl+F` (`Cmd+F`) to search tables, columns, relations, and memos, and jump to each match.

### AI agent integration (Experimental)

- **Agent plugin (CLI + skill)**: Lets Claude Code and GitHub Copilot CLI edit `.erd` files directly. No running app or MCP server is required.
- **MCP Server**: A [Model Context Protocol](https://modelcontextprotocol.io/) server built into the VSCode extension lets AI assistants read and modify the diagram you have open.

See [12. AI Agent Integration](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%9012.-AI-Agent-Integration) for details.

> [!NOTE]
> The agent plugin and the MCP server are experimental. Their tool surface may change between releases. The visual editing features are stable.

### DDL import (Experimental)

Import DDL generated from an existing database to build an ER diagram automatically — useful for reverse engineering and for visualizing an existing schema.

> [!NOTE]
> DDL import is experimental. Complex DDL syntax such as views, triggers, and partitions is not supported.

## 1.3 Editions

ERD Designer is available in three forms. They differ in where the design is stored and in a few input/output details.

| | Browser (online tool) | VSCode extension | Google Drive app |
|---|:---|:---|:---|
| Entry point | [kajitiluna.github.io/erd-designer](https://kajitiluna.github.io/erd-designer) | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=kajitiluna.erd-designer) | [Google Workspace Marketplace](https://workspace.google.com/marketplace/app/erd_designer/952307856491) |
| Storage | Browser IndexedDB | Local file (`.erd`) | Google Drive |
| Spec export | Excel | Excel | Google Spreadsheet |
| `.erd` in/out | Export / Import | Open the file directly | Open the file on Drive directly |
| Team sharing | — | Git version control | Via Drive |
| Agent plugin (CLI) | — | Supported | Supported (with "Sync Google Drive") |
| MCP Server | — | Supported | — |

See [11. Editions](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%9011.-Editions) for the details and limitations of each.

> [!IMPORTANT]
> In every edition, multiple users cannot edit the same file simultaneously.

## 1.4 Where your data lives

- **Browser (online tool)**: Diagrams are stored entirely in the browser's IndexedDB. Nothing is sent to an online server.
- **VSCode extension**: Stored in `.erd` files on your local file system.
- **Google Drive app**: Only the designated file on Google Drive is updated. No data is sent to any server other than Google Drive.

> [!CAUTION]
> The browser edition stores data in local storage, so **clearing your browser's cache (site data) deletes your diagrams.**
> Export important designs to a `.erd` file and keep them somewhere else.

> [!IMPORTANT]
> Browser data is not shared between different browsers or machines. Export a `.erd` file and import it in the other environment.

## 1.5 Supported databases and feature differences

DDL export and import support the databases below. The data types and input fields available change according to the database chosen when the diagram was created.

| Database | Schema | Index types | Index options | Auto-numbering label | Array | STRUCT |
|---|:---:|---|---|---|:---:|:---:|
| PostgreSQL | yes | BTREE / HASH / GIST / SPGIST / GIN / BRIN | UNIQUE | Generated Always As Identity | yes | — |
| MySQL | — | BTREE / HASH | UNIQUE / FULLTEXT / SPATIAL | Auto Increment | — | — |
| MariaDB | — | BTREE / HASH | UNIQUE / FULLTEXT / SPATIAL | Auto Increment | — | — |
| MS SQL Server | yes | (no type selection; CLUSTERED available) | UNIQUE | Identity | — | — |
| SQLite | — | (no type selection) | UNIQUE | — (rowid based) | — | — |
| BigQuery | yes (dataset) | Indexes not supported | — | — | yes | yes |
| Snowflake | yes | Indexes not supported | — | Autoincrement | — | — |

Other differences:

- **Per-column CHARACTER SET / COLLATE**: MySQL / MariaDB
- **Column sort order (ASC / DESC) in unique constraints**: MySQL / MariaDB / MS SQL Server / SQLite
- **Unique constraints at all**: not supported on BigQuery
- **NULLS FIRST / LAST**: PostgreSQL

See [9. Export](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%909.-Export) for database-specific DDL details.

> [!TIP]
> PostgreSQL/MySQL-compatible databases such as Amazon Aurora, CockroachDB, and TiDB can generally be modeled using the corresponding dialect.

## 1.6 Prerequisites and target users

- **Technical prerequisites**
  - A modern web browser (Chrome, Firefox, etc.)
  - JavaScript enabled
  - IndexedDB support (browser edition)
  - Access to Google Drive (Google Drive app)
  - Visual Studio Code 1.105.0 or later (VSCode extension)
- **Knowledge prerequisites**: Basic database design knowledge (tables, columns, primary keys, foreign keys, normalization, relationships)
- **Typical use**: The database design phase of new application development, and visualization of existing databases

---

> Next: [2. Quick Start](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%902.-Quick-Start)
