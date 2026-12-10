# Dashboard

On the dashboard, the user is shown a welcome message and the application logo.

## Dashboard cards

Dashboard cards can be used on the dashboard. They display information or specific data from the database.

### Installation

The dashboard cards are installed and activated via Administration > Functions under `Dashboard cards`.

### Configuration

New cards can currently only be created via the database. For the required fields and possible values, please refer to the SWAC documentation `Dashboard component`.

After the initial configuration, the cards can be managed from the dashboard.

## Examples of use

The following describes some configuration examples for the dashboard.

### Favourites and history

The functionality "Favourites and history" can be enabled via Administration / Functions.
With the following entry in dashboard_cards, the favourites can then be displayed on the dashboard:

```sql
INSERT INTO smartmonitoring.dashboard_cards
(avail, "desc", title, card_visible_default, data_comp)
VALUES(true, 'object_dashboard_favs_desc', 'object_dashboard_favs', true, 'Favourites');
```

----------------------------------------------------------------------------------------------

# Dashboard

## 1. Short description

The dashboard is the welcome page of SmartMonitoring. It displays the application logo, a welcome message, and showcases of example data (such as maps and lists). If the installation is not yet complete, it also provides a button to launch the setup wizard.

## 2. Usage instructions

### Prerequisites

* The backend and frontend are available

### Procedure

1. Open the dashboard
   * Navigate to the home page (or click on the SmartMonitoring logo)
2. View showcases
   * Scroll down to the "Showcases" section
   * Example cards (e.g., "Landesmoorkulisse NRW", "Rhein-Kreis Neuss: Windenergieanlagen") are displayed
   * Clicking on a link below a showcase (e.g., "Flächen anzeigen", "Liste anzeigen") opens the corresponding map or data list view
3. Complete the installation (if applicable)
   * If the setup is not finished, a "Setup abschließen" (Complete setup) button is displayed in the top area
   * Clicking this button opens the 5-step setup wizard (see the Administration section below)

### Exceptions

* If no showcases are configured, the "Showcases" section may be empty or hidden.

## 3. Optional features

### Dashboard cards

In addition to showcases, custom dashboard cards can be used to display specific data from the database.

* The dashboard cards are installed and activated via "Administration" > "Functions" (see [Functionalities](Functions-Administration-Functions)).
* New cards can currently only be created via the database. For the required fields and possible values, refer to the SWAC documentation "Dashboard component".
* After the initial configuration, the cards can be managed from the dashboard.

#### Example: Favourites and history

The functionality "Favourites and history" can be enabled via "Administration" > "Functions".
With the following entry in `dashboard_cards`, the favourites can be displayed on the dashboard:

```sql
INSERT INTO smartmonitoring.dashboard_cards
(avail, "desc", title, card_visible_default, data_comp)
VALUES(true, 'object_dashboard_favs_desc', 'object_dashboard_favs', true, 'Favourites');
```

## 4. Administration

If the installation is not complete, the dashboard provides access to the setup wizard via the "Setup abschließen" button. The wizard consists of 5 steps:

1. Install CustomisationSet: Copy customisation files to the server root.

2. Configuring data sources: Check the configuration of data sources in configuration.js.

3. Install base tables: Install base tables (e.g., tbl_ootype, tbl_datatype, tbl_observedobject) and the navigation menu. A detailed view shows the status of each table.

4. Adjustment: Adjust language files, logos, and icons.

5. Add further functions: Access the function management (see Functionalities) to enable optional features.

**Reference:** [Installation](Administration-Installation)