# Object types
> CHECK AGAIN
The administration page for managing object types allows users to manage the types of objects available to them (e.g. **plant**, temperature sensor, PV module, ...). It allows users to specify the measurable values associated with each object type and name their units. Users can also specify which metadata can be recorded for an object of each type.

## Function 1: Create a measurement type

Prerequisites:

- The backend and frontend are available
- Measurement types from a template installation may already be available

Procedure:

1. Create a measurement type
  - Clicking the "Add" button opens a dialogue
  - Enter the name, description, data type and base unit
  - Saving creates the measurement type in the database
  - Saving adds the measurement type to the list of measurement types

2. Display the measurement types
  - Once the page has loaded, all available measurement types are displayed for selection

3. Edit a measurement type
  - Its name, description and base unit can be changed

## Function 2: Manage object types

Prerequisites:

- The backend and frontend are available
- Measurement types have been created
- Object types from a template installation may already be available

Procedure:

1. Create an object type 
  - Clicking the "Add" button opens a dialogue
  - Enter the name and description
  - Saving creates the object type in the database
  - Saving adds the object to the list of object types

2. Display the object types
  - Once the page has loaded, all available object types are displayed for selection

3. Edit an object type
  - Its name and description can be changed

## Function 3: Manage metadata types

Prerequisites:

- The backend and frontend are available
- Measurement types have been created
- An object type has been created

Procedure:

1. Create a metadata type
  - Selecting an object type's name opens the editor
  - Under "Add metadata type", input fields for the name and description appear
  - Saving creates the metadata type in the database
  - Saving adds the metadata type to the list of metadata types for that object

2. Display the metadata types
  - Once the page has loaded, all available metadata types are displayed for the object type

3. Edit a metadata type
  - Its name and description can be changed