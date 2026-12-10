# Functionalities

## General

To make a functionality toggleable, a new record must be created under the path `data/admin/functions/functions.json`.

```json
{
    "id": 2,
    "parent": 1,
    "name": "func_datamap_datashowmodal",
    "version": "3.0 alpha 1",
    "state": [
        {
            "type": "rest",
            "method": "get",
            "url": "records/tbl_systemconfiguration?storage=smartmonitoring&filter=id,eq,18",
            "check": "active=true"
        }
    ],
    "activate": [
        {
            "type": "rest",
            "method": "put",
            "body": "{\"id\": 18, \"active\": true}",
            "url": "records/tbl_systemconfiguration?storage=smartmonitoring"
        }
    ],
    "deactivate": [
        {
            "type": "rest",
            "method": "put",
            "body": "{\"id\": 18, \"active\": false}",
            "url": "records/tbl_systemconfiguration?storage=smartmonitoring"
        }
    ]
}
```

- `id` is a consecutive ID for all functionalities
- `parent` allows a functionality to be connected to a parent functionality, with the child items being displayed visually accordingly
- `name` of the functionality
  - under `data/languages/`, the display name and description can be specified, which are then displayed accordingly
- `state` defines how the status (enabled or disabled) is checked
- `activate` defines how a functionality is activated
- `deactivate` defines how a functionality is deactivated
- In the example above, data from the table `tbl_systemconfiguration` was read and manipulated. The record must first be created in the database, after which it can be used in the configuration of `state`, `activate`, and `deactivate` using its `id` (here 18)

## Activating and deactivating components/plugins

To make a component or plugin toggleable in the admin area, in addition to creating a new record under `data/admin/functions/functions.json`, the `activeOn` attribute must be specified in the component configuration file.

```js
window['datashowmodal_datamap_options'] = {
    activeOn: {
        fromName: 'tbl_systemconfiguration', // Name of the data table
        fromWheres: {
            filter: 'ckey,eq,func_datamap_datashowmodal&filter=active,eq,true'
        }
    }
}
```

- `activeOn` contains a `datarequestor`
- **Important**
  - If data is returned by the `datarequestor`, the component is enabled
  - otherwise, the component is disabled