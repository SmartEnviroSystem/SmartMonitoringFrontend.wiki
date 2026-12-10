# Object map

The object map displays the positions of observed objects (measuremnet stations, sensors, etc.) on a map.

Example of the map for displaying water measurement stations:
![Map for displaying measuremt stations](uploads/9d9b9d1e7397653d92aa626203670cd7/Karte_zur_Darstellung_der_Messstationen.png)

## Toggleable functions

- **Create new object:** Allows users to create a new object on the map
- **Object data:** Allows users to view and edit object data
- **Navigation:** Allows users to navigate on the map to objects or arbitrary locations
- **MagicMappers:** Allows users to use the MagicMapper, which provides a more precise location
- **Search:** Allows users to search for locations on the map
- **Filter:** Allows users to filter objects on the map by their type
- **Click interactions:** Allows users to toggle the click interactions on the map
- **Location tracking:** Allows users to continuously track their own location on the map.
- **Help:** Proides users with help for the above functions.

---------------------------------------------------------------------------

# Object map

## 1. Short description

The object map displays the positions of observed objects (measurement stations, sensors, etc.) on an interactive map. It allows users to navigate, filter objects, add spatial models, and optionally track their own location.

## 2. Usage instructions

### Prerequisites

* The backend and frontend are available
* At least one observed object with geographic coordinates has been created

### Procedure

1. Open the map
   * Navigate to "Objects" in the top menu and select "Map" from the drop-down menu.
2. View and interact with objects
   * The map loads and displays the positions of all geolocated objects.
   * You can navigate (pan/zoom), click on objects to view their data, and filter objects by type.
3. Add a model to the map
   * Enter a URL to a model in the "URL zum Model" field, or click the "Model hinzufügen" (Add model) button.
   * When uploading a file, if the file type is not recognized, a dialogue appears asking you to select the appropriate type: `JSON`, `GeoJSON`, `Shapefile`, `GeoTIFF`, or `WMS`.
4. Handle location tracking (optional)
   * Upon first loading the map, a prompt may ask: "May we know your location?".
   * Choose one of the following options:
     * **Yes, show my location once**
     * **Yes, track my location permanently**
     * **No, do not use location**
   * You can check the box "Remember decision" to avoid being asked again.

### Exceptions

* If the file type of an uploaded model is not recognized, the system prompts you to manually select the correct file type from a list.

## 3. Optional features

Depending on the administration settings, the following features can be toggled on the map (see [Functionalities](Functions-Administration-Functions)):

* **Create new object:** Allows the user to create a new object directly on the map.
* **Object data:** Allows the user to view and edit object data.
* **Navigation:** Allows the user to navigate on the map to objects or arbitrary locations.
* **MagicMappers:** Allows the user to use the MagicMapper, which provides a more precise location.
* **Search:** Allows the user to search for locations on the map.
* **Filter:** Allows the user to filter objects on the map by their type.
* **Click interactions:** Allows the user to toggle the click interactions on the map.
* **Location tracking:** Allows the user to continuously track their own location on the map.
* **Help:** Provides the user with help for the above functions.

**Note:** The visibility of these features depends on the active functions configured in the [Functionalities](Functions-Administration-Functions) administration page.

## 4. Administration

The availability of the features listed in section 3 is controlled via the administration area. To enable or disable them:

1. Open the "Administration" menu.
2. Select "Functions".
3. Toggle the desired map features.

**Reference:** [Functionalities](Functions-Administration-Functions)