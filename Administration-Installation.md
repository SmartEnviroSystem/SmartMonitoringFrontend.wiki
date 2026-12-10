# Installation

This guide helps you to set up a SmartMonitoring step by step. After following this guide you will have a working SmartMonitoring with default functions enabled and a general purpose design.

This guide uses the default software stack, but you can exchange the used database and REST API with any TreeQL compatible API (some functions may be limited then).

1. Prerequisites
   1. Install Payara Server version 6 or higher
   2. Install PostgreSQL version 11 or higher
2. Copy the release files into the `docroot` folder
3. Open `https://your-domain.org/SmartMonitoringFrontend`
   1. You should see a message that installation is not completed yet
4. Open `https://your-domain.org/SmartMonitoringFrontend/sites/admin/setup.html`
   1. Go through the steps

---

> **Note:** The following section describes an older version and is kept for reference only.

########################## OLD VERSION BELOW ########################

Install SmartMonitoringFrontend with the following steps

1. First install the backend as described in the SmartMonitoringBackend wiki
2. Download the current version (repository directory: `/versions`)
3. Extract the ZIP file and upload the files to a directory in the `docroot` of your web server
4. Open the URL where you stored the files in your browser (for example `http://localhost:8080/SmartMonitoring`)
5. Configure the SmartMonitoringFrontend

## View for the object list

To ensure that the object list always displays objects in their hierarchical form correctly, a special view was developed.

```sql
CREATE VIEW view_oo_hierarchy AS WITH RECURSIVE hierarchy AS (
    -- Base layer: select the top-level parent objects (that is, objects without parents)
    SELECT
        o.*, 
        o.id AS root_id,
        0 AS depth,
        CAST(lpad(o.id::text, 10, '0') AS VARCHAR) AS path
    FROM
        tbl_observedobject o
    WHERE
        o.parent_id IS NULL

    UNION ALL

    -- Recursive layer: select child objects based on the previous result set
    SELECT
        o.*,
        h.root_id,
        h.depth + 1 AS depth,
        CONCAT(h.path, '>', lpad(o.id::text, 10, '0')) AS path
    FROM
        tbl_observedobject o
    INNER JOIN
        hierarchy h ON o.parent_id = h.id
)

SELECT * FROM hierarchy
ORDER BY root_id, path;
```

Do not forget to set the permissions for the view

`ALTER VIEW view_oo_hierarchy OWNER TO smartmonitoring_NAME;`

## View for objects without locations

To make the view for objects without locations work, the following script must be executed in the database

```sql
CREATE VIEW view_oo_without_locations AS
WITH RECURSIVE hierarchy AS (
    -- Base layer: select the top-level parent objects (that is, objects without parents)
    SELECT
        o.*,
        o.id AS root_id,
        0 AS depth,
        CAST(LPAD(o.id::text, 10, '0') AS VARCHAR) AS path
    FROM
        tbl_observedobject o
    WHERE
        o.parent_id IS NULL

    UNION ALL

    -- Recursive layer: select child objects based on the previous result set
    SELECT
        o.*,
        h.root_id,
        h.depth + 1 AS depth,
        CONCAT(h.path, '>', LPAD(o.id::text, 10, '0')) AS path
    FROM
        tbl_observedobject o
    INNER JOIN
        hierarchy h ON o.parent_id = h.id
)

SELECT
    h.*
FROM hierarchy h
LEFT JOIN
    tbl_location_join_oo ljo ON h.id = ljo.oo_id
WHERE
    ljo.oo_id IS NULL
ORDER BY
    h.root_id, h.path;
```

After that, the permissions for the relevant database user still need to be set.

## Installation for SmartMonitoringFrontend water data

1. Make sure a PostgreSQL instance is running
2. Execute the SQL script from this archive in an empty PostgreSQL database (name: `smartmonitoring__gewaesser2`)
3. Install the dependencies for your domain according to the instructions in the wiki:
   * SmartData
   * SmartFile
   * SmartDataPorter
4. Place the `SWAC` and `SWACtemplate` folders from this archive in the `docroot` folder of the domain of your Payara server
5. (Adjust the database and the `datamap-config.js` file according to your data and upload the corresponding CSVs under `Upload`)