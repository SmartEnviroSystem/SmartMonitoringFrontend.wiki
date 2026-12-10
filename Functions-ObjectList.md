# Observed object list

The ObservedObject list should display all created objects and their hierarchy. From here, users can access the object page and the object status.

## Function 1: Displaying the list of existing object

Prerequisites:
* The backend and frontend are available
* An object has been created
* A object with a child device has been created

Procedure:
1. Displaying the list
  * Open the page via "Object" / "List"
  * All created systems and devices are listed
  * Devices subordinate to other devices are indented accordingly (with any level of nesting)
  * The device ID is also displayed

Exceptions:
1. No devices are present
  * A corresponding notification is displayed

------------------------------------------------------------------------------------

# Observed object list

The ObservedObject list displays all created objects and their hierarchical structure. From this view, users can inspect object details, navigate to child objects, and access data statistics, visualizations, lists, maps, and API endpoints depending on the object type.

## Function 1: Displaying the list of existing objects

Prerequisites:
- The backend and frontend are available
- At least one object has been created
- An object with child objects/devices has been created (to verify hierarchy indentation)

Procedure:
1. Displaying the list
  - Open the page via "OBJEKTE" / "Liste" ("Object" / "List") in the navigation bar
  - All created objects, systems, and devices are listed as cards under "Verwaltete Objekte"
  - Child objects subordinate to parent objects are indented accordingly (supporting multiple levels of nesting) and numbered sequentially per hierarchy level (`1.`, `2.`, etc.)
  - Each object card displays its icon (or a default placeholder), its name, and a badge indicating its object type (`POINT OF INTEREST`, `ORGANISATIONAL ENTRY`, `TIME SERIES DATA`, `GEO AND TIME SERIES DATA`, `RASTERDATA`, `PICTUREDATA`)
  - Depending on the object type, context-specific action links are available on each card:
    - `DETAILS`: Opens the object detail view ("Übersicht" with object type and description, and "Kindobjekte" listing direct child objects)
    - `STATISTIK`: Opens the object data statistics view ("Object data in detail")
    - `DATENVISUALISIERUNG`: Opens the data visualization view
    - `DATENLISTE`: Opens the tabular/list data view ("Daten > Liste")
    - `DATENKARTE`: Opens the geographic map view ("Datenkarte") for objects with geocoordinates (`GEO AND TIME SERIES DATA`, `RASTERDATA`)
    - `DATA-API`: Opens the API documentation and code examples ("Daten > API") for supported data types (`RASTERDATA`, `PICTUREDATA`)

Exceptions:
1. No objects are present
  - A corresponding notification is displayed

-------------------------------------------------------------------------------------------

# Observed object list

## 1. Short description

The observed object list page displays all created objects and their hierarchy. It acts as a control center from which users can access the details, statistics, data visualisation, data list, data map, and API for each individual object.

## 2. Usage instructions

### Prerequisites

* The backend and frontend are available
* At least one object has been created
* An object with a child device has been created to see the hierarchy

### Procedure

1. Open the page
    * Navigate to "Object" in the top menu
    * Select "List" from the drop-down menu
2. View the object hierarchy
    * All created systems and devices are listed
    * Child devices are indented beneath their parent objects (any nesting depth)
    * Each object displays a type badge on the right (e.g., `POINT OF INTEREST`, `TIME SERIES DATA`, `RASTERDATA`)
3. Interact with an object
    * **DETAILS:** Opens the object's overview page (see [Observed object view](Functions-ObservedObject-View))
    * **STATISTIK:** Opens the statistics page for the object's data (see [Object statistics](Functions-ObservedObject-Statistics))
    * **DATENVISUALISIERUNG:** Opens the visualisation charts for the object (see [Visualisation](Functions-Datavisualisation-Iconic))
    * **DATENLISTE:** Opens the raw data table for the object (see [Data table](Functions-Datamanagement-Datatable))
    * **DATENKARTE:** Opens the map view showing the object's data points (see [Data map](Function-Datamap))
    * **DATA-API:** Opens the API documentation for retrieving the object's data (see [Data API](Functions-Datamanagement-DataApi))
4. Context menu
    * A menu in the upper area allows quick access to: "List", "Dashboard", "New object" (Create new object), "Schema", and "Map".

### Exceptions

* If no objects exist, a corresponding notification message is displayed.

> **Note on current UI state:** Several sub-pages currently display loading errors (e.g. `HTTP Status 404` or "Error loading data"). This affects the statistics, visualisation and data list views for some example datasets.

## 3. Optional features

This function has no ptional features.

## 4. Administration

The object list has no specific administration options. Objects are created and managed via the "New object" function.

**Reference:** [Create observed object](Functions-ObservedObject-Create)