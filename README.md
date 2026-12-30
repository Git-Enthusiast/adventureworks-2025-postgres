# AdventureWorks 2025 for Postgres

This is Microsoft's AdventureWorks 2025 OLTP sample database, converted from the SQL Server backup so you can use it in PostgreSQL. All 71 tables (760,167 rows) are included, along with the keys, indexes, views, functions, procedures and table triggers.

The original database is in Microsoft's [sql-server-samples](https://github.com/microsoft/sql-server-samples) repository. This is an unofficial conversion and is not affiliated with Microsoft.

## Getting started

First, make sure you have PostgreSQL installed. Type `psql --version` in a terminal to check.

### Mac

    brew install postgresql@16

### Windows

Download the installer from [postgresql.org](https://www.postgresql.org/download/windows/) and follow the steps. It includes pgAdmin.

## Load the database

Choose **one** of these options.

### Option 1: Run the script

Unzip `adventureworks2025_sql.zip`, open a terminal in that folder, and run these two lines:

    psql -U postgres -c "CREATE DATABASE adventureworks2025;"
    psql -U postgres -d adventureworks2025 -f adventureworks2025.sql

### Option 2: Use pgAdmin (PostgreSQL 16 or newer)

1. Create an empty database called `adventureworks2025`.
2. Right-click it and choose **Restore**.
3. Select `adventureworks2025.backup` and click **Restore**.

## Check that it worked

    SELECT count(*) FROM Sales.SalesOrderHeader;

You should get `31465`. You're all set!

## Good to know

- Names are lowercase, so `Person.Person` works without quotes.
- Text searches are case-sensitive. Use `ILIKE` to ignore case.
- Procedures that return rows are now functions: `SELECT * FROM dbo.uspGetBillOfMaterials(800, '2025-01-01');`
- `hierarchyid` is stored as a text path such as `/1/2/`, and `geography` as a point (longitude, latitude).
- XML schema validation, XML indexes and user permissions were not converted.
- Tested on PostgreSQL 16.

## License

The original database is © Microsoft Corporation, released under the MIT License. See [LICENSE](LICENSE).
