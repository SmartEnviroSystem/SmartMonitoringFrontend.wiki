# Create a development copy of the database

To create a copy of the SmartMonitoring database for local development purposes, proceed as follows:

1. Open the Dbeaver tool
2. Navigate to the database to be copied (e.g. "smartmonitoring_gewaesser")
3. Right-click on the database name and select "Tools / Global Backup"
4. Create a local user that has the name of the database (e.g. "smartmonitoring_gewaesser")
5. Create the new local database with the same name as it exists on the server (e.g. "smartmonitoring_gewaesser") (database template: "template0", encoding: "UTF8")
6. Create the "smartmonitoring" schema
7. Open an SQL editor (right-click on the "public" schema / "SQL editor" / "New SQL script")
8. Execute the SQL script "CREATE EXTENSION postgis;"