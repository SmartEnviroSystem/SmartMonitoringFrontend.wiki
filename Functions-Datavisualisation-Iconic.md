# Visualisation
> Note: F14 needs to be checked again

## Function 1: List of available ObservedObjects (level 1)

Prerequisites:
* The backend and frontend are available
* Two ObservedObjects have been created at the root level

1. Displaying ObservedObjects
   * Both ObservedObjects are displayed
   * An icon appears after each object; clicking it opens that object's overview page

## Function 2: List of available ObservedObjects (level 3)

Prerequisites:
* The backend and frontend are available
* Three ObservedObjects have been created

1. Displaying ObservedObjects
   * ObservedObjects are indented according to their level
   * An icon appears after each object; clicking it opens that object's overview page

## Function 3: Displaying the available datasets

Prerequisites:
* The backend and frontend are available
* An ObservedObject has been created and data has been recorded for it

1. Displaying ObservedObjects
   * A "plus" icon appears before the ObservedObject
2. Displaying dataset ranges
   * Clicking the "plus" icon:
      * Lists the dataset ranges beneath the ObservedObject as "Dataset y to x"
      * Lists up to 10 dataset ranges, each representing 10% of the data

## Function 4: Selecting the available datasets

Prerequisites:
* The backend and frontend are available
* An ObservedObject has been created and data has been recorded for it
* Function 3 works

1. Displaying dataset ranges
   * A checkbox appears before each dataset range
2. Retrieving datasets
   * Selecting a checkbox:
      * Loads the data for the corresponding dataset range
      * Displays the data in the charts
      * Adds the data to the table
   * Clearing a checkbox:
      * Removes the data for the corresponding dataset range from the charts
      * Removes the data for the corresponding dataset range from the table

## Function 5: Selecting all available datasets

Prerequisites:
* The backend and frontend are available
* An ObservedObject has been created and data has been recorded for it
* Functions 3 and 4 work

1. Retrieving datasets
   * Selecting the checkbox before an ObservedObject:
      * Selects all checkboxes for its dataset ranges
      * Loads the ObservedObject's data
      * Displays the data in the charts
      * Adds the data to the table
   * Clearing the checkbox before the ObservedObject:
      * Clears all checkboxes for its dataset ranges
      * Removes the data from the charts
      * Removes the data from the table

Exceptions:
1. The ObservedObject is not configured to collect data
   * The selection box is greyed out
   * Hovering over the selection box displays the message "This object does not collect data"
2. The ObservedObject can collect data, but none is available yet
   * The selection box is greyed out
   * Hovering over the selection box displays the message "No data available"

## Function 6: Display settings

Prerequisites:
* The backend and frontend are available
* An ObservedObject has been created and data has been recorded for it

1. Display
   * A "Display" section is shown
   * A "New display settings" button is available
   * The section contains a drop-down list of saved display settings that match the currently selected ObservedObject
   * The drop-down list has the default option "Automatic"
   * When a display setting is selected:
     * It is applied to the loaded data
     * An "Edit display settings" button appears beneath the list
   * When the default option "Automatic" is selected:
     * The previously applied display settings are removed from the data
     * The "Edit display settings" button disappears

Exceptions:
1. No matching display settings exist
   * The display settings drop-down list is greyed out
2. No ObservedObject is selected
   * The display settings drop-down list is greyed out
   * The "New display settings" button is greyed out

## Function 7: Creating display settings

Prerequisites:
* The backend and frontend are available
* An ObservedObject has been created and data has been recorded for it

1. Click the "New display settings" button without first selecting a filter
   * The display settings dialogue opens and offers various configuration options (see Function "Display settings dialogue")

## Function 8: Editing display settings

Prerequisites:
* The backend and frontend are available
* An ObservedObject has been created and data has been recorded for it
* An ObservedObject has been selected
* Display settings already exist for the ObservedObject

1. Click the "Edit display settings" button
   * The display settings dialogue opens and offers various configuration options (see Function "Display settings dialogue")
   * The options from the previously selected display setting are pre-selected

## Function 9: Copying display settings

Prerequisites:
* The backend and frontend are available
* An ObservedObject has been created and data has been recorded for it
* An ObservedObject has been selected
* A filter already exists for the ObservedObject

1. Click the "Edit display settings" button
   * The display settings dialogue opens and offers various configuration options (see Function "Display settings dialogue")
   * The options from the previously selected display settings are pre-selected
   * Changing the name of the display setting and saving it creates a new display setting

## Function 10: Display settings dialogue

Prerequisites:
* The backend and frontend are available
* An ObservedObject has been created and data has been recorded for it
* An ObservedObject has been selected
* "New display settings" has been clicked, or an existing display setting has been loaded

1. Filter name
   * The name of the display settings is shown (changing the name creates a new display setting when saved)
2. Axis configuration
   * The values to display on the x-axis can be specified
   * The values to display on the y-axis can be specified
   * If the ObservedObject has a `ts` measurement:
     * `ts` is automatically assigned to the x-axis
     * The first measurement after `ts` is assigned to the y-axis
   * If the ObservedObject has no `ts` measurement:
     * The first measurement is assigned to the x-axis
     * The second measurement is assigned to the y-axis
   * The "Add values on the y-axis" option is available
     * When enabled, the number of measurements with the same y-value is shown as a total
3. Filters
  * Filters can be created to restrict the displayed data
  * Any number of filters can be combined
  * Clicking "New filter" creates a filter
  * The measurement can be selected in the first drop-down list
  * The filter operators `<`, `>` and `=` are available
  * After selecting the `<` or `>` operator, all possible values are shown in a new drop-down list
  * After selecting the `=` operator, all possible values are shown in a new selection area
  * The `=` filter allows multiple values or all values to be selected
4. Grouping
  * A measurement can be selected as the grouping measurement
  * After selecting a grouping value, groups can be created
  * All records for the x-axis value are divided into blocks by the grouping value, and the blocks are displayed side by side

Example:
* The x-axis is set to `co2`, the y-axis to `co2` (summed), and "Month" is selected as the grouping value. The months January, February and March are created as groups. The chart displays the `co2` values for each month

## Function 11: Automatically selecting matching display settings

Prerequisites:
* Function 10 works
* Two devices have been created with types that cannot use shared display templates

Procedure:
1. Select an ObservedObject for which display settings have already been saved
   * The display settings appear in the drop-down list
2. Deselect the ObservedObject
   * The drop-down list is cleared
3. Select two ObservedObjects, then deselect one
   * The drop-down list is updated for the remaining selected ObservedObject

Exceptions:
1. Two ObservedObjects are selected that do not have any shared display settings
   * The options under `Display settings` are cleared

## Function 12: Calculated display

Prerequisites:
* Function 10 works
* A device (for example, a temperature sensor) has been created and data has been recorded for it

Procedure:
1. Create a new "Calculated display" in the display settings
   * The calculated display can be given a measurement name
   * The calculated display contains a function body for a calculation
   * The function body can refer to the names of other measurements, including calculated measurements
   * The function body is evaluated automatically (anything JavaScript can do)
   * Security: DOM manipulation and HTTP requests are filtered out
2. Important calculation type: multiplication
   * Two measurements in a record are multiplied (for example, `u*i` to calculate the `p` value for characteristic curves)
3. Important calculation type: date-part extraction
   * Extraction of date components: The year, month and day can be extracted from a timestamp

Exceptions:
1. A measurement name that does not exist has been entered
   * An appropriate error message appears when saving

## Function 13: Visualising air temperature, pressure and humidity

Prerequisites:
* The backend and frontend are available
* The `BME280` data template has been installed
* A device of type `BME280` has been created
* Data has been added to the device (for example, using the sensor simulator)

Procedure:
1. Select BME280 data for visualisation
  * The default display settings for the BME280 are activated
  * Default display settings:
    * Air temperature, pressure and humidity are displayed on the y-axis
    * The three values are scaled so that the curve for each value can be seen
    * Air pressure usually has the highest values (around 1,000). Its scale is shown on the right, while the scale for temperature and humidity (values up to 100) is shown on the left

## Function 14: Visualising data from the wellbeing recorder

Prerequisites:
* The backend and frontend are available
* The `Wellbeing recorder` / `Wohlfühlerfasser` data template has been installed
* A device of type `Wellbeing recorder` / `Wohlfühlerfasser` has been created
* The "manual data entry" feature has been enabled for the wellbeing recorder device
* Several records have been entered manually

Procedure:
1. Select `wellbeing recorder` / `Wohlfühlerfasser` data for visualisation
  * The default display settings for the `wellbeing recorder` / `Wohlfühlerfasser` are activated
  * Default display settings:
    * Bar chart: x-axis: `ts`, y-axis: `state`
    * Line chart: x-axis: `ts`, y-axis: `state`
    * Pie chart: disabled
  * Display setting: "Number of ratings"
    * Pie chart: disabled
    * Bar chart: x-axis: `state`, y-axis: count of the x-axis values
    * Filtering by `ts` must be possible

## Function 15: Displaying characteristic curve data

Prerequisites:
* The backend and frontend are available
* A device of any characteristic curve type has been created
* A characteristic curve has been uploaded

Procedure:
1. Select one record from the characteristic curve device for visualisation
   * The default display settings for characteristic curves are activated
   * Default display settings:
     * x-axis: `u`
     * y-axis: `i` and `p` (calculated from `u*i`)
     * The `u/i` and `u/p` curves are shown in different colours and labelled
2. Select one record each from two (or more) different characteristic curve devices for visualisation
   * The default display settings for characteristic curves are activated
   * Default display settings:
     * x-axis: `u`
     * y-axis: `i` and `p` (calculated from `u*i`)
     * The `u/i` and `u/p` curves for device 1 are shown in different colours and labelled
     * The `u/i` and `u/p` curves for device 2 are shown in different colours and labelled

Exceptions:
1. Two devices are selected that cannot be visualised with the same display settings
   * An appropriate error message is displayed

## Function 16: Visualising heating output data

Prerequisites:
* The backend and frontend are available
* The `Environ` data template has been installed
* A device of type `Vergleich_24h` has been created
* Several records with the value `heater_wattage_count24h` have been collected

Procedure:
1. Select `Vergleich_24h` data for visualisation
  * The default display settings for `Vergleich_24h` are activated
  * Default display settings:
    * x-axis: calculated measurement `Day` from the `ts` column
    * y-axis: `heater_wattage_count24h`, sum of heating values

## Function 17: Visualising a neighbourhood comparison

Prerequisites:
* The backend and frontend are available
* The `Environ` data template has been installed
* A device of type `Nachbarschaftsvergleich` has been created
* Several records have been collected for the neighbourhood comparison

Procedure:
1. Select neighbourhood comparison data for visualisation
   * CO2 comparison display settings:
     * x-axis: calculated measurement "Month"
     * y-axis: `co2_kg_...lowest`, `co2_kg_..._middle`, `co2_kg_..._heigh`, `T6613.co2`
     * Values are grouped by month, showing the total for all "Low", "Middle" and "High" measurements
