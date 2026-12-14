# Data Browser

<details> <summary><strong>Document Metadata</strong></summary> <br>

<strong>Category</strong>: Data Management / Data Browser<br>
<strong>Audience</strong>: Administrators, Engineers, Developers, Support Team<br>
<strong>Difficulty</strong>: Intermediate<br>
<strong>Time Required</strong>: Approximately 30–60 minutes<br>
<strong>Prerequisites</strong>: Active ConnexCS Control Panel account, Hearth access (write access via the <code>api:write</code> scope to create, change, upload, back up to cloud storage or restore), and familiarity with SQL (ClickHouse dialect) for CDR queries<br>
<strong>Related Topics</strong>: <a href="https://docs.connexcs.com/hearth/">Hearth Documentation</a>, <a href="https://docs.connexcs.com/customer/cdr/">Call Detail Record</a><br>
<strong>Next Steps</strong>: <a href="#how-to-use-the-data-browser">How to Use the Data Browser</a>, <a href="#querying-cdrs-with-sql">Querying CDRs with SQL</a>, <a href="#hearth-databases-and-tables">Hearth Databases and Tables</a>, <a href="#backup-and-restore">Backup and Restore</a><br>

</details>

## Overview

The **Data Browser** brings your account's data together in one place so you can browse and query it without leaving the Control Panel. It covers three data sources:

+ **CDR**: your call detail records, queried with SQL.
+ **Key Value**: your account's key-value store.
+ **Hearth**: your account's Hearth databases and tables.

To open it, select **Data Browser** from the Control Panel menu.

!!! info "What's Hearth?"
    Hearth is ConnexCS's per-account database service. You create databases and tables, share them with people and integrations, and read or write them through a REST API. The **Data Browser** is a visual front end for Hearth.

    For Hearth's concepts, scopes, REST API and SDK, see the [**Hearth Documentation**](https://docs.connexcs.com/hearth/). The complete API reference is published as an OpenAPI document at [**hearth.connexcs.com/openapi.json**](https://hearth.connexcs.com/openapi.json).

<img src= "/misc/img/db1.png" style="border: 2px solid #4472C4; border-radius: 8px;">

## Key Features

+ **Multi-tab querying**: Run independent queries side by side, each with its own editor and results.
+ **CDR SQL**: Query call detail records with ClickHouse SQL, with server-side sorting and paging.
+ **Hearth queries**: Filter, sort and choose columns with Hearth's REST query parameters.
+ **Inline editing**: Edit Hearth rows directly in the results grid when you have edit access.
+ **Table designer**: Create and change Hearth databases, tables, indexes and foreign keys.
+ **CSV/TSV upload**: Import data into Hearth tables, with column detection and mapping.
+ **Sharing and permissions**: Control who can view or edit each Hearth database.
+ **Backup and restore**: Download backups or keep them in cloud storage, and restore them in one step.
+ **Translate, cURL and ScriptForge**: Turn a query into a Hearth query, SQL, a `curl` command or a ScriptForge script.
+ **Ask AI**: Have the AI agent write or fix a query for you.

## Layout

The page has two areas. Drag the divider between them to resize.

| Area | Description |
|---|---|
| **Sidebar** (left) | Your data sources (**CDR**, **Key Value** and **Hearth**) and the databases and tables in each. |
| **Workspace** (right) | Query tabs. Each tab has a toolbar, a query editor and a **Results** grid. Drag the divider between the editor and the results to resize them. |

!!! tip "Reset layout"
    When you resize anything, a **`Reset layout`** button appears in the toolbar. Click it to return the sidebar and the editor/results split to their default sizes.

## How to Use the Data Browser

This section walks you through the most common tasks from start to finish. Each task links to the detailed section further down the page.

```mermaid
graph LR
    A[Open Data Browser] --> B[Pick a source in the sidebar]
    B --> C[Write or edit the query]
    C --> D[Run]
    D --> E[Review, sort or edit results]
    E --> F[Export as cURL or ScriptForge]
    style A fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
    style B fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
    style C fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
    style D fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
    style E fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
    style F fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
```

### Step 1: Open the Data Browser

1. Log in to the ConnexCS Control Panel.
2. Select **Data Browser** from the Control Panel menu.
3. The sidebar on the left lists your data sources: **CDR**, **Key Value** and **Hearth**.
<img src= "/misc/img/db2.png" width="400" style="border: 2px solid #4472C4; border-radius: 8px;">

### Step 2: Query Your Call Detail Records

1. In the sidebar, expand **CDR** and click a CDR table. It opens in the current tab, labelled **CDR · SQL**.
2. Write or edit the SQL in the query editor. Use ClickHouse SQL, and always include:
    + A `WHERE` condition on `dt` to limit the date range.
    + An `ORDER BY` so rows stay in a stable order between pages.

    ``` sql
    SELECT
        *
    FROM `cdr`.`breakout`
    LIMIT 1000
    ```

3. Click **`Run`** or press **Ctrl + Enter**.
4. Scroll through the **Results** grid. Rows load 100 at a time, and clicking a column header sorts the full result set on the server.

See [Querying CDRs with SQL](#querying-cdrs-with-sql) for result paging, time limits and error messages.

<img src= "/misc/img/db3.png" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! note "Ask AI about this error"
    When a query fails, the **Results** panel shows the error details, with an **`Ask AI about this error`** button in its top-right corner. <br><img src= "/misc/img/db4.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

    Click **`Ask AI about this error`** to send the failed query and the table's structure to the AI agent. It explains the error and suggests a fix. <br><img src= "/misc/img/db5.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

    + **Your data stays private**: Only the query and the table structure are sent. Your rows are never sent.
    + **Server-side errors**: Some errors, such as a failed connection or an access-denied error from the underlying database, aren't caused by your query and can't be fixed by changing it. Click **`Copy full error`** and send the details to ConnexCS Support.

### Step 3: Browse and Filter a Hearth Table

1. In the sidebar, expand **Hearth**, expand a database, and click a table. Its rows appear in the **Results** grid.
2. Check the access badge in the toolbar: **Can edit**, **View only** or **No access**.
3. To narrow the results, enter Hearth query parameters in the editor, one per line:

    ```
    fields=id,name,status
    filter[status][eq]=open
    sort=-id
    ```

4. Click **`Run`**.

See [Querying Hearth Tables](#querying-hearth-tables) for every parameter and filter operator.

<img src= "/misc/img/db7.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Step 4: Edit a Row

If the badge shows **Can edit**:

1. Double-click the cell you want to change. <br><img src= "/misc/img/db9.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
2. Enter the new value and press **Enter**.<br><img src= "/misc/img/db10.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
3. Wait for **Saving** to clear. The change is now saved in Hearth.

See [Results and Editing Rows](#results-and-editing-rows) for cells that can't be edited.

### Step 5: Look Up a Key-Value Entry

1. Click **Key Value** in the sidebar.
2. Type in **Search keys** to find the key.
3. Click the key to show its value, then click **`Copy value`** if you need it elsewhere.
4. Close the panel to return to your query tab.

<img src= "/misc/img/db6.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Step 6: Create a Table and Load Data

!!! warning "Write access required"
    You need the `api:write` scope to create databases and tables or upload data.

1. Right-click **Hearth** and select `Create database`.<br><img src= "/misc/img/db8.png" width= "500" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
2. Enter a lowercase name that starts with a letter.<br><img src= "/misc/img/db11.png" width= "300" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
3. Right-click the new database and select `Create table`. In the table designer, add your columns, choose a **Primary key**, and add any indexes or foreign keys.<br><img src= "/misc/img/db12.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;"></br> <img src= "/misc/img/db13.png" style="border: 2px solid #4472C4; border-radius: 8px;">
4. Click :material-plus: **`Add column`** to add a row for each column. Click **X** at the end of a row to remove it.
      + **Name**: The column name, for example `id_1`.
      + **Type**: The kind of data the column holds. See [Column Types](#column-types). A column's type can't be changed after the table is created.
      + **Size**: The maximum length for `varchar` columns, for example `255`. For `numeric` columns, it sets the precision and scale. Types that don't take a size show **—**.
      + **Required**: When selected, every row must have a value in this column. Primary key columns are always required, so this box is selected and greyed out for them.
      + **Auto**: Auto-numbered. The database fills in the next number for each new row. Only available for integer types (`int2`, `int4`, `int8`). Auto-numbered columns can't be edited in the results grid.
      + **Key**: Makes the column part of the table's primary key, which identifies each row. Select **Key** on more than one column to create a composite key, where the combination of values must be unique. Primary key columns can't be edited in the results grid.
      + **Default**: The value used when a new row doesn't supply one.
        :material-menu-right: `No default`- The column is left empty (or must be supplied, if **Required**).<br>
        :material-menu-right: `Value`- Enter a fixed default value in the box that appears, for example `false`.

    !!! warning "Plan columns up front"
        Hearth can't rename columns, change a column's type, or remove a default once it's set. Make sure each column is right before you click **`Create table`**.

5. **Indexes**: Indexes make filtering and sorting on those columns faster. Click :material-plus: **`Add index`** to add one.

      + **Columns**: The column or columns the index covers. Select several columns to index them together, for example `id_1` and `id_2`.
      + **Index name**: The name of the index. A name is suggested from the table and columns, for example `phone_numbers_id_1_id_2_key`.
      + **Unique**: When selected, no two rows can have the same values in the indexed columns. Hearth refuses any insert or edit that would create a duplicate.
   + **X**: Removes the index.

6. **Foreign Keys**: Foreign keys link columns to another table in the same database, so a row can only point at a row that exists there. Click :material-plus: **`Add foreign key`** to add one, then choose what happens when the referenced row is deleted:

      + `Block delete`: The referenced row can't be deleted while rows still point to it.
      + `Clear the link`: The linking column is cleared in the rows that pointed to it.
      + `Delete these rows too`: The rows that pointed to it are deleted as well.

    !!! note "`Add foreign key` is only available when the database has another table to link to."

    Click **`Create table`** to create the table, or **`Cancel`** to close the dialog without saving.

7. **Column Types**

      + **`text`**: Text of any length. Example: `Customer notes`
      + **`varchar`**: Text with a maximum length, set in **Size**. Example: `+14155550123` (size `20`)
      + **`boolean`**: True or false. Example: `true`
      + **`int2`**: Small whole number, from -32,768 to 32,767. Example: `120`
      + **`int4`**: Whole number, from about -2.1 billion to 2.1 billion. Example: `250000`
      + **`int8`**: Large whole number, up to about ±9.2 quintillion. Use it for IDs and counters that can grow large. Example: `9876543210`
      + **`float4`**: Decimal number with about 6 digits of precision. Values are approximate. Example: `3.14159`
      + **`float8`**: Decimal number with about 15 digits of precision. Values are approximate. Example: `0.000123456789`
      + **`numeric`**: Exact decimal number. Set the precision (total digits) and scale (digits after the decimal point). Use it for money and rates. Example: `0.0125`
      + **`date`**: A calendar date, with no time. Example: `2026-12-09`
      + **`time`**: A time of day, with no date. Example: `14:30:00`
      + **`timestamp`**: A date and time, with no time zone. Example: `2026-12-09 14:30:00`
      + **`timestamptz`**: A date and time with a time zone, stored as an exact moment. Example: `2026-12-09 14:30:00+05:30`
      + **`uuid`**: A universally unique identifier. Example: `550e8400-e29b-41d4-a716-446655440000`
      + **`jsonb`**: JSON data, such as an object or array. Example: `{"country": "IN", "active": true}`
      + **`bytea`**: Raw binary data, such as files or encoded data.

    !!! tip "Choosing a type"
           + Use `numeric`, not `float4` or `float8`, for prices, rates and anything that must add up exactly.
           + Use `timestamptz` rather than `timestamp` when users or servers are in different time zones.
           + Use `int8` with **Auto** for an auto-numbered ID column.

      1. Open the table and click **`Upload`**.
      2. Choose a CSV or TSV file, check the column types, then map, review and upload the rows.
      3. Click the share button next to the database to give other people **Can view** or **Can edit** access. <br><img src= "/misc/img/db14.png" style="border: 2px solid #4472C4; border-radius: 8px;">

See [Hearth Databases and Tables](#hearth-databases-and-tables), [Uploading Data into a Hearth Table](#uploading-data-into-a-hearth-table) and [Sharing and Permissions](#sharing-and-permissions).

#### Database Right-click Menu

Right-click a Hearth database in the sidebar to open its menu.

| Option | Description |
|---|---|
| **Create table** | Opens the table designer, where you set the columns, indexes and foreign keys for a new table in this database. See [Create a Table](#create-a-table). |
| **Share** | Opens the sharing settings, where you choose who can access the database: **Private: specific people**, **Everyone in your organisation** or **All Hearth users**. You can also open this with the share button next to the database. See [Share a Database](#share-a-database). |
| **Permissions overview** | Opens **Hearth permissions**, which shows who can reach each database and each table, flags tables whose access doesn't match, and offers **`Re-apply sharing`**. See [Permissions Overview](#permissions-overview). |
| **Copy name** | Copies the database name to your clipboard. |
| **Download backup** | Downloads the database as `<database>.tar.gz`. Only the tables you can read are included. See [Download a Backup](#download-a-backup). |
| **Back up to cloud storage** | Saves a backup to the deployment's cloud storage (S3). It runs in the background and only you can see it. See [Back Up to Cloud Storage](#back-up-to-cloud-storage). |
| **Restore backup here…** | Restores a backup file or cloud backup into this database. The database must be empty. See [Restore a Backup](#restore-a-backup). |
| **Expand** | Expands the database in the sidebar to show its tables. |
| **Refresh tables** | Reloads the database's table list. |
| **Delete database** | Deletes the database and all its tables. You confirm by typing its name. This can't be undone. |

!!! note
    The number next to each database shows how many tables it holds. A database with **0** tables can't be expanded, and it can't hold edit access until you create a table in it.

!!! warning
    Options that change data, such as **Create table**, **Back up to cloud storage**, **Restore backup here** and **Delete database**, only appear if you have write access (the `api:write` scope). **Share** and **Permissions overview** only appear if you're allowed to manage sharing.

### Step 7: Back Up Before Making Changes

Before you change a table's structure or delete anything, right-click the database and select `Download backup` or `Back up to cloud storage`. See [Backup and Restore](#backup-and-restore).

### Step 8: Use the Query Toolbar

When a Hearth table is open, the toolbar shows the source (**Hearth**), the table name (for example **Hearth · test12_db.phone_numbers**) and your access badge (for example **Can edit**). Use the toolbar buttons to work with the query and take it further:

<img src= "/misc/img/db15.png" style="border: 2px solid #4472C4; border-radius: 8px;">

+ **Ask AI** (sparkle icon): Opens the AI agent. Ask it to write or fix the query, and it updates the editor. Press **Ctrl + Z** to bring your own query back. See [Ask AI](#ask-ai). [Click here](https://docs.connexcs.com/globalaiagent/) for more information.
+ **`Upload`**: Imports rows from a CSV or TSV file into the table. See [Uploading Data into a Hearth Table](#uploading-data-into-a-hearth-table).
+ **`Share`**: Opens the sharing settings, where you choose who can view or edit. See [Sharing and Permissions](#sharing-and-permissions).
+ **Query syntax**: Hover over it for a quick reminder of the Hearth query parameters (`fields`, `sort` and `filter`). See [Querying Hearth Tables](#querying-hearth-tables).
+ **`Translate`**: Converts simple SQL into a Hearth query, or a Hearth query into SQL.<img src= "/misc/img/db17.png" style="border: 2px solid #4472C4; border-radius: 8px;">
+ **`cURL`**: Previews and copies the query as a `curl` command for the Hearth REST API. <br><img src= "/misc/img/db18.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
+ **`ScriptForge`**: Previews and copies the query as a ScriptForge script that uses `cxRest`.<br><img src= "/misc/img/db19.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
+ **`Run`**: Runs the query. You can also press **Ctrl + Enter**. While the query runs, the button changes to **`Cancel`**.

See [Translate, cURL and ScriptForge](#translate-curl-and-scriptforge) for more on converting queries.

!!! note
    **`Upload`** and **`Share`** only appear if you have write access and are allowed to share. The buttons shown depend on your access and on the tab's mode (**CDR · SQL** or **Hearth**).

!!! tip "Stuck on a query?"
    Click the **Ask AI** (sparkle) icon to have the AI agent write or fix your query. If a query fails, click **`Ask AI about this error`** in the **Results** panel for a suggested fix. See [Ask AI](#ask-ai).

## Sidebar

### Sidebar Functions

+ **Search tables**: Type to filter the tree by name.
+ **Collapse all**: Closes every expanded item.
+ **Refresh tables**: Reloads every source's databases and tables.
+ **Hearth permissions** (shield icon): Opens the [Permissions Overview](#permissions-overview). It only appears if you can manage sharing.

Click a table to open it in the current tab. Right-click any item in the tree for more actions (see [Right-click Menus](#right-click-menus)).

### Table Access Indicators

**CDR** tables are marked **Read only**: you can query them but not edit them.

**Hearth** tables are coloured by your access level. When a Hearth table is open, the toolbar shows one of these badges:

| Badge | Meaning |
|---|---|
| **Can edit** | You can view and change its rows. |
| **View only** | You can view it but not change it. |
| **No access** | It hasn't been shared with you. |

Hearth databases have a share button next to them if you're allowed to share them.

!!! note "Source errors"
    If a source can't be loaded, a notice at the top of the sidebar explains why. Click **`Copy full error`** to copy the full details, for example to send to Support.

## Query Tabs

Each tab is an independent query with its own editor and results, similar to browser tabs.

+ Click :material-plus: to open a new tab.<br><img src= "/misc/img/db20.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
+ Right-click a tab to select `Duplicate tab`, `Close tab`, `Close other tabs` or `Close all tabs`.<br><img src= "/misc/img/db21.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
+ Each tab is labelled with its mode: **CDR · SQL** or **Hearth**.<br><img src= "/misc/img/db22.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br><img src= "/misc/img/db23.png" style="border: 2px solid #4472C4; border-radius: 8px;">

To run a tab's query, click **`Run`** or press **Ctrl + Enter**. While the query runs, the button changes to **`Cancel`**. <img src= "/misc/img/db24.png" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! info "Saved tabs"
    Your tabs are saved in this browser and return when you come back. They aren't shared between browsers or users. A restored tab shows no results until you run it again.

## Querying CDRs with SQL

Open a CDR table from the sidebar, or type SQL into a CDR tab. CDRs are stored in ClickHouse, so use ClickHouse SQL.

``` sql
    SELECT
        *
    FROM `cdr`.`breakout`
    LIMIT 1000
```

### How CDR Results Work

+ Results load in pages of 100 rows as you move through the grid. The row count appears above the grid.
+ Clicking a column header sorts the results on the server, not only the rows on screen.
+ If there's a syntax error, the message points to the line and column in your query.
+ CDR data is read-only in the **Data Browser**.

!!! warning "Always use ORDER BY"
    If your query has no `ORDER BY`, a warning explains that rows may repeat or go missing between pages. Add an `ORDER BY` to give the rows a stable order. <br><img src= "/misc/img/db25.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

!!! warning "60-second query limit"
    A query that takes longer than 60 seconds is stopped. Narrow it with a `WHERE` condition on `dt` or a smaller `LIMIT`.

## Querying Hearth Tables

Opening a Hearth table shows its rows. The editor holds a **Hearth query**: Hearth's REST query parameters, one per line or joined with `&`.

<img src= "/misc/img/db26.png" style="border: 2px solid #4472C4; border-radius: 8px;">

| Parameter | Description | Example |
|---|---|---|
| `fields` | Which columns to show. | `fields=id,name,status` |
| `sort` | Sort order. Prefix a column with `-` for descending. | `sort=-created_at` |
| `filter[column][op]` | Only show rows that match. | `filter[status][in]=open,pending` |

### Filter Operators

| Operator | Meaning |
|---|---|
| `eq` | Equal to |
| `neq` | Not equal to |
| `gt` | Greater than |
| `gte` | Greater than or equal to |
| `lt` | Less than |
| `lte` | Less than or equal to |
| `like` | Pattern match (case-sensitive) |
| `ilike` | Pattern match (case-insensitive) |
| `in` | Matches any value in a comma-separated list |
| `isnull` | Value is (or isn't) null |

**Example:**

```sql
fields=id,customer_id,name,source_status,state,cps,channels,tech_prefix,host,internal_destination,ring_timeout,caller_id,notes,agent_script,campaign_type,agents,outbound_multiplier,custom_disposition,flags,non_ai_destination,keypad_access
```

!!! note "Query syntax"
    + Paging (`limit`, `offset`) is handled by the grid, so don't set it yourself.
    + Lines that start with `#` are comments.
    + Hover over **Query syntax** in the toolbar for a quick reminder.

These are the same parameters as Hearth's REST API. See the [**Hearth Documentation**](https://docs.connexcs.com/hearth/) for how they behave.

### Results Grid Right-click Menu

Right-click any cell in the **Results** grid to see the following options:

<img src= "/misc/img/db26.png" style="border: 2px solid #4472C4; border-radius: 8px;">

| Option | Description |
|---|---|
| **Export CSV** | Downloads the results as a CSV file. |
| **Export Excel** | Downloads the results as an Excel file. |
| **Copy** | Copies the selected cells to your clipboard. |
| **Copy with Headers** | Copies the selected cells together with their column names. |
| **Cut** | Copies the selected cells to your clipboard and clears them. |
| **Paste** | Pastes values from your clipboard into the selected cells. |
| **Auto Size All Columns** | Resizes every column to fit its contents. |
| **Reset Layout** | Returns the columns to their default widths, order and visibility. |
| **Select All** | Selects every row in the grid. |
| **Deselect All** | Clears the current selection. |
| **Filter** | Opens a filter for the column, so you only see rows that match. |

!!! note "Editing from the menu"
    **Cut** and **Paste** change data, so they only work on Hearth tables where the badge shows **Can edit**, and only on cells that can be edited. CDR results are read-only.

!!! info "Filters on Hearth tables"
    On Hearth tables, a grid filter that Hearth can't express (such as `OR`) is skipped, and a **Not supported by Hearth, ignored:** notice appears.

## Results and Editing Rows

The **Results** panel shows the row count, any notices, and the grid.

### Edit Hearth Rows

If the toolbar badge shows **Can edit**:

1. Double-click a cell.<br><img src= "/misc/img/db27.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
2. Change the value.<br><img src= "/misc/img/db28.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
3. Press **Enter**.<br><img src= "/misc/img/db29.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

The change is saved to Hearth immediately. **Saving** appears while it's being written.

Some cells can't be edited. Hover over **Read-only** to see why:

+ **Primary key columns**: They identify the row.
+ **Auto-numbered (identity) columns**: The database sets them.
+ **Tables without a primary key**: A change couldn't be tied to a single row.
+ **View-only tables**: You only have view access.

If Hearth refuses a value (for example, because it breaks a unique index, a required value or a foreign key), the message says which rule failed.

### Tables You Can't Access

If you open a table you can't read, the **Results** panel explains why, covering your scopes, the database's visibility and who has access. It also explains how to get access: ask someone to share it with you, or ask an administrator.

<img src= "/misc/img/db29.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Errors

+ **`Copy full error`**: Copies an error's full details.
+ **`Ask AI about this error`**: Sends the query and the table's structure to the AI agent so it can suggest a fix.

<img src= "/misc/img/db30.png" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! info "Your data stays private"
    **Ask AI about this error** sends only the query and the table structure. Your rows are never sent.

## Key-Value Store

1. Click **Key Value** in the sidebar to open the store.
2. Keys are listed on the left. Use **Search keys** to filter them.
3. Click a key to see its value on the right.
4. Click **`Copy value`** to copy it.<br><img src= "/misc/img/db31.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

To reload the list, right-click **Key Value** and select `Refresh keys`. Close the panel to return to your query tab.

## Hearth Databases and Tables

!!! warning "Write access required"
    You need Hearth write access (the `api:write` scope) for the actions in this section. Without it, the menus only show read actions.

### Create a Database

1. Right-click **Hearth** and select `Create database`. <br><img src= "/misc/img/db8.png" width= "900" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
2. Enter a name:
    + Lowercase letters, digits and `_` only.
    + Must start with a letter.
    + Maximum 48 characters.

<br><img src= "/misc/img/db11.png" width= "500" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

> **Note**: An account can have up to 10 databases by default.

### Create a Table

Right-click a database and select `Create table`. <br><img src= "/misc/img/db12.png" width= "500" style="border: 2px solid #4472C4; border-radius: 8px;"></br> <br>The table designer opens, where you can configure:</br>

+ **Columns**: Set the name, type, **Required**, **Default**, **Primary key** and **Auto-numbered** (integers only). Some types also have length, precision or scale.
+ **Indexes**: Make filtering and sorting faster. A **Unique** index also stops two rows from having the same values.
+ **Foreign keys**: Link columns to another table in the same database, and choose what happens when the referenced row is deleted:
    :material-menu-right: `Block delete`- The referenced row can't be deleted.<br>
    :material-menu-right: `Clear the link`- The linking column is cleared.<br>
    :material-menu-right: `Delete these rows too`- The linked rows are deleted as well. <br><img src= "/misc/img/db13.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

### Change a Table

Right-click the table and select `Edit structure` to add or drop columns, indexes and foreign keys. <br><img src= "/misc/img/db32.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br><img src= "/misc/img/db33.png" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! warning "Plan column definitions up front"
    Hearth can't rename columns, change a column's type, or remove a default once it's set. Plan these when you create the table.

### Delete a Table or Database

Right-click the item and select `Delete table` or `Delete database`, then confirm by typing its name.

<img src= "/misc/img/db34.png" style="border: 2px solid #4472C4; border-radius: 8px;">

<img src= "/misc/img/db35.png" style="border: 2px solid #4472C4; border-radius: 8px;">

!!! danger "Deletion is permanent"
    Deleting a table or database can't be undone. [Download a backup](#download-a-backup) first if you might need the data.

!!! warning "App databases"
    Some databases, such as `anvil_db`, are used by apps. Changing their tables can break those apps, so check with whoever owns them first.

## Uploading Data into a Hearth Table

Open the table and click **`Upload`** in the toolbar, or right-click the table and select `Upload data`. **OR** Click **Upload icon** on top row  <img src= "/misc/img/db36.png" style="border: 2px solid #4472C4; border-radius: 8px;">

1. **Choose or drop a CSV or TSV file.** The file is read in your browser.<br><img src= "/misc/img/db37.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
2. **Check the columns.** If the file has columns the table doesn't, they're added once you approve them. Their types are guessed from the file, so check them. You can also select `Skip, and map columns myself` or `Design columns myself`.
3. **Map, review and upload.** The importer shows your rows, flags problems and uploads them. <br><img src= "/misc/img/db38.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br><img src= "/misc/img/db39.png" style="border: 2px solid #4472C4; border-radius: 8px;">
4. Click on `Validate and Upload`. <br><img src= "/misc/img/db40.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

5. The upload is completed. <br><img src= "/misc/img/db41.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
6. Results of the upload: <br><img src= "/misc/img/db42.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

!!! warning "Check guessed column types"
    A column's type can't be changed later, so check each guessed type carefully before you approve it.

!!! info "Background uploads"
    If you close the window during an upload, the upload continues in the background.

## Sharing and Permissions

### Share a Database/Table/Schema

1. Click the share button next to a database/table, or right-click it and select `Share`. **OR** Click on the `Share` button at the top.<br><img src= "/misc/img/db43.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br><br><img src= "/misc/img/db44.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>
2. Under **Who can access**, choose a level:

| Level | Who can access |
|---|---|
| **Private: specific people** | Only the people you add, each with **Can view** or **Can edit**. <br><img src= "/misc/img/db45.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;"></br>|
| **Everyone in your organisation** | Every user in this account.<br><img src= "/misc/img/db46.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;"></br> |
| **All Hearth users** | Every logged-in Hearth user. <br><img src= "/misc/img/db47.png" width= "400" style="border: 2px solid #4472C4; border-radius: 8px;"></br>|

!!! info "Integrations"
    **Integrations** (service accounts) only get what you grant them here, even when the database is shared with everyone.

!!! note "Things to know"
    + An empty database can't hold edit access yet. Create a table first.
    + You can't remove yourself.
    + If you remove your own edit access, you can't restore it yourself. Someone else with edit access has to.

### Permissions Overview

Click the shield icon in the sidebar header to open **Hearth permissions**. It shows who can reach each database. Expand a database to see each table's access.

The overview flags tables that:

+ **Differ from the schema**
+ Have **No one can access this table**

Click **`Re-apply sharing`** to fix them. This applies the database's current sharing to every table again.

For how Hearth's visibility levels and grants work, see the [**Hearth Documentation**](https://docs.connexcs.com/hearth/).

## Backup and Restore

Hearth has two kinds of backup, and you can restore both from the **Data Browser**. Each backup is a `.tar.gz` file holding a `manifest.json` (the table definitions) and one CSV file per table.

| | **Download backup** | **Back up to cloud storage** |
|---|---|---|
| **Where it goes** | A file downloaded to your computer | This deployment's cloud storage (S3), kept by Hearth |
| **What it contains** | The tables *you* can read, at one moment in time | The tables *you* can read, at one moment in time |
| **Who can use it** | Anyone who has the file | Only you. Other users never see your cloud backups. |
| **Requires** | Read access | Write access, and cloud storage set up on the deployment |

```mermaid
graph LR
    A[Hearth database] -->|Download backup| B[.tar.gz on your computer]
    A -->|Back up to cloud storage| C[Cloud storage S3]
    B -->|Restore from backup file| D[New or empty database]
    C -->|Restore from cloud storage| D
    style A fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
    style B fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
    style C fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
    style D fill:#ECEFF1,stroke:#4051b5,stroke-width:2px
```

### Download a Backup

Right-click a database and select `Download backup`. Your browser downloads `<database>.tar.gz`. <br><img src= "/misc/img/db48.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

!!! note "Partial backups"
    Tables you can't read are left out. If you need everything, ask someone with full access to make the backup.

### Back Up to Cloud Storage

Right-click a database and select `Back up to cloud storage`. Hearth makes the backup on its own, so you can close the window while it runs; you're notified when it's done. When it finishes, the backup has **`Download`** and **`Restore`** buttons.

If the deployment has no cloud storage, you're offered **`Download backup instead`**.

<img src= "/misc/img/db49.png" style="border: 2px solid #4472C4; border-radius: 8px;">

<img src= "/misc/img/db50.png" style="border: 2px solid #4472C4; border-radius: 8px;">

### Restore a Backup

Right-click **Hearth** and select `Restore from backup`, or right-click an empty database and select `Restore backup here`. <img src= "/misc/img/db51.png" style="border: 2px solid #4472C4; border-radius: 8px;">

1. Choose where to **Restore from**:

    === "A backup file"

        Choose or drop a `.tar.gz` file, either from **Download backup** or a downloaded cloud backup. Only the file's table list is read before you confirm.<br><img src= "/misc/img/db52.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

    === "Cloud storage"

        Choose a database to list your cloud backups of it, newest first. This works even for a database that has since been deleted; type its name.<br><img src= "/misc/img/db53.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

2. Choose where to **Restore into**:
    + **A new database**: The backup's own name is suggested, or `<name>_restored` if that name is taken.
    + **An existing, empty database**.

3. Click **`Restore`**.

Hearth restores the tables, rows, indexes, foreign keys and auto-numbering in **one step**. Either everything is restored or, if anything fails, nothing is changed. Once a backup file has been sent, you can close the window; you're notified when the restore finishes.

!!! warning "Restore rules"
    + **Hearth never adds to a database that already has tables.** To recover data into one that does, restore into a new database and copy what you need from there.
    + **Sharing isn't part of a backup.** Restored tables take the sharing of the database they're restored into. Check it afterwards.
    + **Very large backup files** may be too large to upload from the browser. Back the database up to cloud storage and restore it from there instead.

## Translate, cURL and ScriptForge

These toolbar buttons turn the current query into something you can use elsewhere:

+ **`Translate`**: Converts SQL into a Hearth query, or a Hearth query into SQL. Click **`Open in a Hearth tab`** to run the result.
+ **`cURL`**: Preview and copy the query as a `curl` command.
+ **`ScriptForge`**: Preview and copy the query as a ScriptForge script that uses `cxRest`. Replace `<api-username>` with the API user the script should run as.

!!! note "Translation limits"
    Only simple queries can be translated: one table, chosen columns, `AND` conditions and `ORDER BY`. Joins, `OR`, functions, `GROUP BY` and `DISTINCT` are reported rather than translated.

## Ask AI

Click **`Ask AI`** in the toolbar to open the AI agent and your conversations. Ask it to write or fix a query, and it updates the editor. Press **Ctrl + Z** in the editor to bring your own query back. <br><img src= "/misc/img/db16.png" style="border: 2px solid #4472C4; border-radius: 8px;"></br>

!!! info "AI-written queries"
    A query the AI writes only runs automatically if it only reads data. Anything else is left for you to check and run.

## Right-click Menus

| Item | Available actions |
|---|---|
| **Hearth** | Create database…, Restore from backup…, Expand/Collapse, Refresh tables |
| **CDR** | Expand/Collapse, Refresh tables |
| **Key Value** | Open, Refresh keys |
| **A Hearth database** | Create table…, Share…, Permissions overview, Copy name, Download backup, Back up to cloud storage, Restore backup here…, Expand/Collapse, Refresh tables, Delete database… |
| **A Hearth table** | Open, Open in new tab, Copy name, Copy column names, Copy as cURL, Upload data, Edit structure, Share schema, Delete table |
| **A CDR table** | Open, Open in new tab, Copy name, Copy column names, Copy SELECT query |
| **A query tab** | Duplicate tab, Close tab, Close other tabs, Close all tabs |

!!! note
    Actions that change data only appear if you have write access. Sharing actions only appear if you're allowed to share.

## Troubleshooting

| Message | Meaning and resolution |
|---|---|
| **Hearth:** notice in the sidebar | Hearth couldn't be reached or refused your login. Click **`Copy full error`** for the details. |
| **No access** on a table | The table hasn't been shared with you. Open it to see how to get access. |
| **Your login can't change Hearth data: it needs the api:write scope** | Your user has read-only Hearth access. Ask an administrator. |
| **Not supported by Hearth, ignored:** | A grid filter Hearth can't express (such as `OR`) was skipped. |
| **This change isn't available on this server (cp-api doesn't forward it)** | The Control Panel's API doesn't support that Hearth action on this deployment yet. |
| **The query took longer than 60 seconds** | Narrow the CDR query by date (`dt`) or add a smaller `LIMIT`. |
| **already has tables. Hearth only restores into a new or empty database** | Choose a new database name for the restore. |

For anything about Hearth itself (scopes, tokens, the REST API, error codes), see the [**Hearth Documentation**](https://docs.connexcs.com/hearth/).
