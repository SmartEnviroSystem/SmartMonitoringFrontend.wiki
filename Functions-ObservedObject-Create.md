# Create observed object

## 1. Short description

The "Create observed object" page provides a form to add a new object (such as a measurement station, a sensor, or an organisational unit) to the SmartMonitoring system. It allows assigning a specific type and an optional parent object to build a hierarchy.

## 2. Usage instructions

### Prerequisites

* The backend and frontend are available
* The user has the necessary permissions to create objects

### Procedure

1. Open the page
   * Navigate to "Objects" in the top menu
   * Select "New object" from the drop-down menu
2. Fill in the object details
   * **Name:** Enter the name of the new object
   * **Description:** Enter a description explaining what the object is or does
   * **Table:** Specify the associated database table (if applicable)
   * **Type:** Select the object type from the drop-down menu. The available options are:
     * `Point of interest`
     * `Organisational entry`
     * `Time series data`
     * `Geo and time series data`
     * `Rasterdata`
     * `Picturedata`
   * **Parent object:** Optionally select an existing object from the drop-down menu to nest the new object beneath it in the hierarchy. If the new object is a top-level object, leave it as "No selection".
3. Save the object
   * Click the "Create" (Anlegen) button at the bottom of the form

### Exceptions

* If required fields (such as Name or Type) are left empty, the object will not be created and an error message may be displayed.

## 3. Optional features

This function has no optional features.

## 4. Administration

This page is the primary administration interface for creating objects. Managing existing objects is done via the [Observed object list](Functions-ObjectList).

**Reference:** [Observed object list](Functions-ObjectList)