# Data table

On the data list page, data from a database table is displayed in tabular form. All available attributes are shown.

## Functionalities
The following functionalities are always provided by this page:

1. Display of records, including all available attributes, in table form
2. Generation of a link via which the data can be accessed using the REST API

## Functionalities for special data

### Geodata
If the data being displayed is recognised as geodata, the following functions are additionally available:

1. Automatic conversion of a geoposition (column type: POSTGIS GEOMETRY or POINT) into the more readable columns "latitude" and "longitude"
2. Link to the data map with selection of the record, via which access to the map is gained
3. Link to display the records belonging to the cluster of the record on the map

For functionalities 2 and 3, the "Data Map" functionality must be enabled in the Administration.

## Additional optional functions

### Record Labelling
Controls for adding or removing labels to a record are displayed in the table.

This functionality must be enabled in the Administration.