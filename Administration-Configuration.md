# Configuration

This page provides an overview of the possible configuration settings for the SmartMonitoring frontend.

### Configure data sources

Open the `configuration.js` file in the root directory of the SmartMonitoring frontend. Configure the data sources there under "datasources". For further information on the available configuration options, see the SWAC framework documentation.

### Customise the appearance

The `/content folder` contains all the logos for the SmartMonitoringFrontend. Replace the logos here with your own.

#### Object icons

The icons for object types displayed in the object list (`sites/object/list.html`) must be stored under `/content/object/icons`.
The icon name is recorded in the `tbl_observedobject_type` table in the `icon` column. Only the file name should be specified here, without the path or file extension.

### Customise texts and language

The language files are located in the `/data/languages` folder. There is one file for each language, each containing all entries. You can make any changes you like to the texts and labels here in order to create a language suitable for your application.

#### Language entries for the side menu

The language entries for the side menu are also translated via the language file. Your entries begin with `menu_` and follow the naming convention of the page label.

### Customise the colouring of data

The colouring and highlighting of data with certain values are configured via `/customisations/data/datadesc.js`. This configuration is used for colouring the map display and, later, for other areas.

### Customise the labels for units of values

The label for the unit of values is defined in the /customisations/global.css file.

Example:
```css
[swac_attrname="yield"]:after {
    content: " W";
}
```

### Enable and disable functions

Some functions are optional and can be enabled. These can be activated via the Administration area under "Functions". The available functions are listed in the Wiki under the relevant function description.