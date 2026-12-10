# Custom metadata visualisation

You can integrate custom visualisations of the metadata that are adapted to your use case.

Note: This visualisation is currently only used in the map view. It will be integrated in other places at a later point in time, so that no changes need to be made elsewhere, other than those documented here.

## Required modifications in the SmartMonitoringFrontend

1. Copy the file: sites/object/metadata_horizontal.html
2. Rename the file to custom_metadata.html
3. Open the file js/object/map.js
4. adjust the filename in the "meta_iframelink" entry

## Parameters passed on invocation

The following parameters are passed in the URL on invocation:

| Name            | Description |
| --------------- | ------ |
| oo_id           | ID of the observed object whose data is to be displayed. |
| data_collection | Name of the configured data table belonging to the object.        |

Note that the parameters are only passed if they are actually configured on the object.