# ERD Designer User Manual

<!-- https://docs.github.com/ja/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts -->
> [!NOTE]
> This manual is currently under development and may contain errors or incomplete information.

#### Manual Table of Contents

- [1. Introduction](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%901.-Introduction)
- [2. Quick Start Guide](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%902.-Quick-Start)
- [3. Basic Operations and Interface](https://github.com/kajitiluna/erd-designer/wiki/EN%E2%80%903.-Manual)


## 2. Quick Start Guide

### 2.1 Creating a New Diagram

This section explains how to create a new ER diagram in ERD Designer.

1. **Access the Tool**: Open your web browser and access [kajitiluna.github.io/erd-designer](https://kajitiluna.github.io/erd-designer).

    ![start page](images/2-01_start.png)

    > [!NOTE]
    > ERD Designer uses the browser's IndexedDB to save documents locally, so you may see a notification about allowing IndexedDB usage.


2. **Start Creating**: Click the "**Create New ER Diagram**" button displayed on the start screen.

3. **Project Settings**: Configure the following items in the displayed dialog:
  - **Diagram name**: Enter an easily identifiable name, such as a project name or system name (e.g., "E-commerce_User_Management")
  - **Database**: Select the target database management system (PostgreSQL, MySQL, MS SQL Server)

4. **Complete Creation**: Click the "**Start design ER Diagram.**" button to display a new ER diagram canvas and begin design work.

    <img width="800" height="600" alt="canvas" src="images/2-02_canvas.png" />


### 2.2 Creating Your First ER Diagram (5 Minutes)

Let's learn the basic operations by actually creating a sample ER diagram. This section uses a simple blog system database design as an example.

**Step 1: Create User Table (1 Minute)**

1. Select "**TABLE**" from the left operation menu.
2. Click on an empty space on the canvas.
3. Enter "user" in the table name input field.

    <img width="800" height="600" alt="add-table" src="images/2-03_add-table.png" />

4. Click "**OK**" to confirm table creation. Alternatively, you can press Enter while the text field is focused.


**Step 2: Define User Table Columns (2 Minutes)**

1. Select "**SELECT**" from the left operation menu, or press the ESC key.
2. Double-click the created "user" table to open the table editing dialog.
3. Click the "**Add Column**" button to add the following columns sequentially:

    ```
    user_id: Data type INTEGER, Primary Key, NOT NULL
    username: Data type VARCHAR(50), NOT NULL, UNIQUE
    email: Data type VARCHAR(255), NOT NULL, UNIQUE
    password_hash: Data type TEXT, NOT NULL
    created_at: Data type TIMESTAMP, NOT NULL, DEFAULT CURRENT_TIMESTAMP
    updated_at: Data type TIMESTAMP, NOT NULL, DEFAULT CURRENT_TIMESTAMP
    ```

    <img width="800" height="600" alt="add-columns" src="images/2-04_add-columns.png" />

4. After configuring each column, click the "**OK**" button to save the changes.

**Step 3: Create Post Table and Set Relationship (2 Minutes)**

1. **Create Related Table**: Select "**TABLE**" from the left operation menu.
2. Click on an empty space on the canvas again.
3. Enter "post" in the table name input field.
4. Add the following columns to the post table:

    ```
    post_id: Data type INTEGER, Primary Key, NOT NULL
    user_id: Data type INTEGER, NOT NULL (for foreign key)
    title: Data type VARCHAR(200), NOT NULL
    content: Data type TEXT
    published: Data type BOOLEAN, NOT NULL, DEFAULT FALSE
    created_at: Data type TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
    updated_at: Data type TIMESTAMP, DEFAULT CURRENT_TIMESTAMP
    ```

    Note that user_id has the same definition as the user_id column defined when creating the user table, so you can reuse the previous definition.

    - Click the "**Add Column**" button to display the Edit table column dialog, then click the search button located to the right of the "Create new column model." text.
      <img width="800" height="600" alt="click-search" src="images/2-05_click-search.png" />
    - In the Search column model dialog, click to select the user_id you want to reuse, then click the "**OK**" button.
      <img width="800" height="600" alt="select-existed-column" src="images/2-06_select-existed-column.png" />
    - The user_id content is reflected in the Edit table column dialog. Note that Primary Key, Not Null, and Unique settings are not reused and are managed per table, so define them individually as needed.
      <img width="800" height="600" alt="reuse-column" src="images/2-07_reuse-column.png" />

      > [!NOTE]
      > The reused column definition references the same definition as the source. In other words, if you change the user_id column definition on the post table side, the same changes will be reflected in the user_id of the user table.

5. **Create Relationship**: Select "**RELATION**" from the left operation menu.
6. Press the mouse button on the user table and drag (while holding the mouse button) to the post table. Alternatively, click the user table and then click the post table.

    <img width="800" height="600" alt="add-relation" src="images/2-08_add-relation.gif" />

7. The relation settings dialog will appear, so confirm the association between "user.user_id" and "post.user_id" and click "**OK**".

    <img width="800" height="600" alt="edit-relation" src="images/2-09_edit-relation.png" />


### 2.3 Overview of Edit Modes

ERD Designer has five edit modes for different purposes. You can switch modes using the panel on the left side of the screen.

- **SELECT Mode**: Used to select, move, and edit tables and relations (the most frequently used mode)
- **GRAB Mode**: Mode for freely moving the entire canvas (panning only)
- **TABLE Mode**: Mode for adding new tables. Clicking on the canvas creates a table
- **RELATION Mode**: Mode for creating relations (foreign key relationships) between tables. Create by dragging from parent table to child table
- **MEMO Mode**: Mode for placing memos (sticky notes) on the ER diagram. Useful for design annotations and grouping

> [!TIP]
> You can work efficiently by switching modes according to your workflow. For example, when creating multiple tables consecutively, stay in TABLE mode, and switch to SELECT mode when editing or moving.

### 2.4 Basic Operations Overview

**Canvas Operations**

- **Moving Tables**: Click and drag anywhere on a table to freely change its position
- **Zoom Function**: Adjust using the zoom controls at the bottom right of the screen
- **Pan (Screen Movement)**: Press and hold right-click while dragging to move the viewing area

**Detailed Table Operations**

- **Adding Tables**: Click on the canvas while in Table creation mode
- **Selecting Tables**: Click on a table to select it, displaying operation icons at the bottom right of the table
- **Editing Tables**: Double-click on a table to open the editing dialog for table name and column definitions
- **Deleting Tables**: Select the table to delete (click) and then press the Delete key. Related relationships are automatically deleted

**Detailed Relationship Operations**

- **Creating Relationships**: In relation creation mode, drag from the parent table (referenced side) to the child table (referencing side) to create
- **Selecting Relationships**: Click on the line representing the relationship to select it, displaying operation icons near the mouse cursor
- **Editing Relationships**: Double-click on the relationship line to change cardinality and referential integrity settings
- **Deleting Relationships**: Select the relationship line and press the Delete key to delete it

### 2.5 Generating and Exporting SQL Scripts

This section explains how to generate SQL scripts for building actual databases from designed ER diagrams.

**Basic DDL Generation Procedure**

1. **Access Export Function**: Select "**Export DDL**" from the "**Export**" menu in the menu bar.

2. **Configure DDL Generation Options**: Select the following options in the displayed dialog:
  - **Tables**: Include CREATE TABLE statements (usually ON)
  - **Indexes**: Include index creation statements (recommended for performance improvement: ON)
  - **Foreign Keys**: Include ALTER TABLE statements to add foreign key constraints (recommended: ON)
  - **Comments**: Include comment statements for tables and columns (recommended for documentation: ON)
  - **Schemas**: Include schema names (valid only for PostgreSQL and MS SQL Server)

3. **Set File Name**: Specify the name of the SQL file to be output (e.g., `database_schema.sql`)

4. **Execute DDL Generation**: Click the "**EXPORT DDL**" button to generate SQL scripts according to the settings, and file download will begin.

> [!TIP]
> Generated DDL files can be executed with command-line tools such as `psql`, `mysql`, `sqlcmd`, or database management tools to build actual databases.

### 2.6 Saving and Loading ERD Files

You can save designed ER diagrams as files and load them later. This is convenient for backup or migration to other environments.

**Exporting (Saving) ERD Files**

1. Select "**Save to ERD File**" from the "**Export**" menu in the menu bar.
2. Specify a file name, and it will be downloaded as an `.erd` file.
3. This file contains all design information including table definitions, relations, and placement information.

**Importing (Loading) ERD Files**

> [!IMPORTANT]
> ERD file import is only supported in the online tool.

1. On the online tool top screen, select "**Import from .erd file**".
2. Select the saved `.erd` file.
3. The ER diagram will be restored, and you can continue editing.

### 2.7 Importing from DDL (Experimental)

You can import DDL generated from existing databases to automatically create ER diagrams.

**Basic Usage**

1. Select "**Import from DDL**" from the "**Import**" menu in the menu bar.
2. Paste the DDL text.
3. Set "**Comment Separator**" if needed (when extracting logical names from column comments).
4. Click the "**IMPORT**" button to parse the DDL and generate an ER diagram.

> [!NOTE]
> The DDL import feature is experimental. It may not support complex DDL syntax or some advanced features. After importing, check the generated ER diagram and manually adjust as necessary.
