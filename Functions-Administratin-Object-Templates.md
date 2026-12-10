# Object templates

Object templates are intended to make using SmartMonitoring for specific use cases easier. They consist of pre-made script files that install particular functions, create tables in the database, set default values, etc.

Below is the documentation for version 2.1:

## Function 1: Displaying available data templates

Prerequisites:

* The backend and frontend are available.
* The `DefaultNavigationRoutes` and `DefaultTimeControlledJobs` templates were installed during setup.

Procedure:

1. Open the data template management page (Administration > Data templates)
   * Display of the available templates
   * Display that the `DefaultNavigationRoutes` template is already installed

## Function 2: Installing a data template

Procedure:

1. Clicking the installation link starts the installation process
   * The installation link is hidden
   * An "Installing..." message is displayed in the centre of the screen
   * After a few seconds, a notification appears stating that the template has been installed
   * The tick next to the template is set to green
2. Repeated installation is prevented
   * The interface no longer offers the installation option once a template has been installed
3. Installing additional data templates
   * All additional data templates can also be installed (in parallel)

Exceptions:

1. The template data already exists in the database (for example, `UserDefaultResources`, if it was installed and then only the `SmartMonitoring` schema was deleted)
   * A message is displayed stating that the template is already installed
   * The tick next to the template is set to green