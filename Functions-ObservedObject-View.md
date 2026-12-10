# Observed object view

The observed object view provides access to all information about a monitored device. It also provides the information needed to configure external data access.

## Function 1: Opening the page

Prerequisites:

* The backend and frontend are available
* An observed object has been created

Procedure:

1. Open the page
   * Navigate through "Object" > "List", then select one of the displayed objects
   * The object's overview page is displayed

## Function 2: Overview page without files

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open the overview
   * The overview loads when the page is opened
   * The overview can be opened at any time using the Home icon in the left-hand menu
2. Overview content
   * The number of previously uploaded files is shown as 0
   * The overview page contains a button for the file upload form
   * Selecting the "upload" button takes you to the upload page with the previously selected object already chosen

## Function 3: Displaying child objects

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open the child overview
   * The child overview can be opened at any time using the Child Objects button in the left-hand menu
2. Child overview content: no child devices
   * If the installation or device has no subordinate installations or devices, a corresponding message is displayed
3. Child overview content: child devices available
   * Any subordinate installations or devices belonging to the installation or device are listed
   * Selecting the child's name opens its overview page

## Function 4: Displaying collectable data

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open the display
   * The collectable data display can be opened at any time using the Database button in the left-hand menu
2. Display content: the device collects no data
   * If the device collects no data, a corresponding message is displayed
3. Display content: the device collects data
   * The measurement name, description and base unit are displayed (if available)
   * Hovering over the measurement name displays the description of the measured value type

## Function 5: Linking data

Prerequisites:

* Function 1 works correctly
* A further object with data records exists

Procedure:

1. Open the linked-data display
   * The linked data display can be opened using the Link button in the left-hand menu
2. Display content
   * A selection field allows the object from whose data a record should be linked to be selected; all objects configured for data collection are listed
   * A field is available for searching for a data record
     * Double-clicking the field in Firefox displays the list of data records
     * Entering text in the field displays matching data records
   * When a data record is selected, its values are displayed below the field
   * Changing the selection updates the display below the field
   * If no selection is made, nothing is displayed
   * Changing the linked object updates the available records in the data record field
   * The Save button saves the link in the database

## Function 6: Display linked data

Prerequisites:

* Function 1 works correctly
* A further object with data records exists

Procedure:

1. Open the linked-data display
   * The linked data display can be opened using the Link button in the left-hand menu
2. Link available
   * After reloading the page following a saved link, the linked record's data is displayed directly when the linked-data page is opened

## Function 7: Listing files

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open the file list
   * The file list can be opened using the Folder button in the left-hand menu
2. Display content: no files available
   * If no files have been uploaded, a corresponding message is displayed
3. Display content: files available
   * If files have been uploaded, they are listed here
   * The file name and upload date are displayed
   * The file can be downloaded using the Download button under "Actions"

## Function 8: Editing metadata

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open the metadata page
   * Metadata management can be opened using the Document button in the left-hand menu
2. Display content: no metadata can be defined
   * If no possible metadata has been defined, a corresponding message is displayed
3. Display content: metadata can be defined
   * Metadata defined in "Administration" > "Object Types" is listed and an input field is provided
   * Metadata can be saved using the "Save all" button
   * After saving, an entry is created in the database for each possible metadata item

## Function 9: Displaying metadata

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open the metadata page
   * Metadata management can be opened using the Document button in the left-hand menu
2. Display metadata
   * Data is shown in the corresponding input fields
   * Metadata can be edited
   * Changes can be saved using the "Save all" button

## Function 10: Displaying settings

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open the settings page
   * Settings management can be opened using the Settings button in the left-hand menu
2. Display available settings
   * A checkbox is displayed for enabling manual data collection

## Function 11: Editing settings

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open the settings page
   * Settings management can be opened using the Settings button in the left-hand menu
2. Manual data collection enabled
   * When data collection is enabled, the checkbox remains selected after the page is reloaded
   * A link to the manual data collection page appears after the description text
   * Selecting the enabled checkbox disables manual data collection again

## Function 12: Adding data synchronisation without a master URL

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open data synchronisation
   * Data synchronisation management can be opened using the Cloud button in the left-hand menu
   * The Add button is located below the table
2. Synchronisation display: add synchronisation settings without a configured master URL
   * Fields are displayed for the remote instance URL, access key, encryption and synchronisation activation
   * The remote object can only be selected after a valid URL for another instance has been entered
   * The remote object options list the objects available on the other instance
   * The synchronisation settings can be saved using the Save button

## Function 13: Adding data synchronisation with a master URL

Prerequisites:

* Function 1 works correctly
* The `masterURL` entry in `tbl_systemconfiguration` contains an accessible URL, for example `http://your_domain.de/SmartData/...`

Procedure:

1. Open data synchronisation
   * Data synchronisation management can be opened using the Cloud button in the left-hand menu
   * The Add button is located below the table
2. Synchronisation display: add synchronisation settings with a configured master URL
   * Fields are displayed for the remote instance URL, access key, encryption and synchronisation activation
   * The remote instance URL field is pre-populated with the master instance URL
   * The remote object can be selected immediately
   * The remote object options list the objects available on the master instance
   * The synchronisation settings can be saved using the Save button

## Function 14: Displaying data synchronisation

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open data synchronisation
   * Data synchronisation management can be opened using the Cloud button in the left-hand menu
2. Synchronisation display: no synchronisation settings available
   * An empty table with a corresponding notice is displayed
3. Synchronisation display: synchronisation settings available
   * All created synchronisation settings appear in the table

## Function 15: Changing data synchronisation

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open data synchronisation
   * Data synchronisation management can be opened using the Cloud button in the left-hand menu
2. Synchronisation display: synchronisation settings available
   * All created synchronisation settings appear in the table
   * The Edit button allows the settings to be changed and saved

## Function 16: Starting data synchronisation manually

Prerequisites:

* Function 1 works correctly

Procedure:

1. Open data synchronisation
   * Data synchronisation management can be opened using the Cloud button in the left-hand menu
2. Start synchronisation
   * All created synchronisation settings appear in the table
   * The Start button starts synchronisation manually

## Function 17: Overview page with files

Prerequisites:

* Functions 1 and 2 work correctly

Procedure:

1. Open the overview
   * The overview loads when the page is opened
2. Overview content
   * The number of previously uploaded files is displayed
   * When light characteristic or dark characteristic files have been uploaded, their numbers are also displayed
   * The overview page contains a button for the file upload form
   * Selecting the upload button takes you to the upload page with the previously selected object already chosen

## Function 18: Overview page without data collection capability

Prerequisites:

* Function 1 works correctly
* The object cannot collect data

Procedure:

1. Open the overview
   * The overview loads when the page is opened
2. Overview content
   * A message indicates that data cannot be collected for this object

## Function 19: Overview page without collected data

Prerequisites:

* Function 1 works correctly
* The object can collect data

Procedure:

1. Open the overview
   * The overview loads when the page is opened
2. Overview content
   * A message indicates that 0 data records have been collected

## Function 20: Overview page with collected data

Prerequisites:

* Function 1 works correctly
* The object can collect data and data has been collected

Procedure:

1. Open the overview
   * The overview loads when the page is opened
2. Overview content
   * A message indicates that N data records have been collected
   * A button is displayed that opens the data visualisation page, with the device preselected

## Function 21: Manual data collection button

Prerequisites:

* Function 1 works correctly
* Manual data collection is enabled in the object's settings

Procedure:

1. Open the overview
   * The overview loads when the page is opened
2. Overview content
   * A button is displayed that takes you to the data collection page
