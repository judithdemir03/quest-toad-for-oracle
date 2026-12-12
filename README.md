<h1 align="center">Quest Toad For Oracle - Oracle Database Development and DBA Client for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Quest Toad For Oracle - Oracle database client, PL/SQL editor, schema browser, SQL tuning</i></p>

<p align="center"><img src="./assets/cover.png" alt="Quest Toad For Oracle on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Grab the Installer</h2>

<p align="center">
  <a href="https://judithdemir03.github.io/quest-toad-for-oracle/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Quest Toad For Oracle
​
Quest Toad for Oracle is a Windows desktop client from Quest Software for Oracle database work. It bundles a schema browser, SQL and PL/SQL editor, query builder, and DBA utilities into one environment used by developers and database administrators.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 2-core 2.0 GHz | 4-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Connection to Oracle listener (1521/TCP) | Low-latency LAN to database |
| Storage | 1 GB free | 2 GB free SSD |
| Oracle client | Oracle Instant Client 19c | Full Oracle Client 19c or 21c, matching DB version |

## Recipes

### Recipe 1: Connect to a database with a saved login

Open a session to your Oracle instance without retyping credentials each time.

1. Click **Session > New Connection** and pick an entry from the connection list.
2. Enter username, password, and the connect string or TNS alias, then click **Connect**.
3. Tick **Save password** and give the connection a display name, then click **OK**.
4. Reopen later via **Session > New Connection** and double-click the saved entry.
​
**Gotcha:** Saved passwords use the Windows credential store tied to your user profile, so they will not carry over to a different Windows account or machine.

### Recipe 2: Browse and filter schema objects

Find a table, view, or package quickly without writing a data dictionary query.

1. Open the **Schema Browser** from the main toolbar or press its shortcut.
2. Select the schema from the owner dropdown at the top left.
3. Choose the object type tab (Tables, Views, Packages, and so on).
4. Type a partial name into the filter box to narrow the object list.

**Gotcha:** The browser caches object lists; press **Refresh** (F5) after DDL changes made in another session or the new object will not appear.
​
### Recipe 3: Edit and compile a PL/SQL package

Modify stored procedure code and push it back to the database with error checking.

1. In the Schema Browser, expand **Procedures** or **Packages** and double-click the object.
2. Switch to the **Code** tab and edit the source in the editor pane.
3. Press **F9** (Execute) to compile, or click the **Compile** button with debug info.
4. Check the **Compiler** tab at the bottom for errors and warnings.

**Gotcha:** Compiling a package body invalidates dependent objects; recompile dependents or expect ORA-04068 on the next call from a live session.

### Recipe 4: Run a query and export results to Excel

Execute a SELECT and hand the rows off as a spreadsheet.

1. Open a **SQL Editor** window (**File > New > SQL Editor** or Ctrl+T).
2. Type the query and press **F9** to execute it into the grid.
3. Right-click the result grid and choose **Export Dataset**.
4. Select **Excel** as the format, set the target file, and click **OK**.

**Gotcha:** Large result sets can stall the export; add a WHERE clause or raise the fetch array size in options before exporting millions of rows.

### Recipe 5: Format and review a SQL statement

Clean up messy SQL before sharing or committing it.

1. Paste the statement into a SQL Editor window.
2. Select the text and press **Ctrl+Shift+F** to invoke the formatter.
3. Adjust rules in **Formatter Options** if the default style does not match your team.
4. Use **Explain Plan** (Ctrl+E) to inspect the execution plan for the formatted query.

**Gotcha:** Formatting can rewrite hints and comments if the parser does not recognize a custom syntax; save a copy before applying the formatter to production scripts.
​
### Recipe 6: Compare two schemas for differences

Spot missing objects or changed definitions between environments.

1. Open **Database > Compare > Schemas** from the main menu.
2. Set the source and target connections in the two dropdowns.
3. Choose the object types to compare and click **Compare**.
4. Review the difference tree, then generate a sync script from the toolbar.

**Gotcha:** The comparison uses the logged-in user's privileges; objects you cannot see in the data dictionary will silently appear as missing on the target side.

## FAQ

### How do I switch between multiple open database sessions?

Each connection spawns its own editor and browser windows, and the **Window** menu lists them all. Use the connection bar at the bottom of the main window to bring a specific session forward.

### Can Toad for Oracle generate DDL for an existing table?

Yes. Right-click the table in the Schema Browser and choose **Generate Statement > Create**. The script lands in a new editor tab, ready to review or save.

### Where does Toad store my editor and formatting preferences?

Per-user settings live under `%APPDATA%\Quest Software\Toad for Oracle`. Back up that folder before upgrading to keep your layouts, templates, and formatter rules.

### Does Toad support debugging stored procedures?

Yes, for packages and procedures compiled with debug information. Open the object, click **Debug**, set breakpoints in the code pane, and step through with the debug toolbar.

## Notes

Toad, Toad for Oracle, and Quest Software are trademarks of Quest Software Inc. Oracle and Java are trademarks of Oracle Corporation. This page is an independent informational reference and is not affiliated with or endorsed by Quest Software or Oracle.

<!-- m:71821e1438 -->
