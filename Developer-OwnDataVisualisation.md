# Custom data visualisation

You can integrate custom data visualisations adapted to your use case.

> Note: This visualisation is currently only used in the map view. It will be integrated in other places at a later point in time, so that no changes need to be made elsewhere, other than those documented here.

## Required modifications in the SmartMonitoringFrontend

1. Copy the file: sites/data/list_iframe.html
2. Rename the file to customlist_iframe.html
3. Open the file js/object/map.js
4. adjust the filename in the "data_iframelink" entry

## Parameters passed on invocation

The following parameters are passed in the URL on invocation:

| Name            | Description |
| --------------- | ------ |
| oo_id           | ID of the observed object whose data is to be displayed. |
| data_collection | Name of the configured data table belonging to the object.        |

Note that the parameters are only passed if they are actually configured on the object.