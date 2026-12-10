# Data upload

## Function 1: Opening the upload page

Prerequisites:

- The backend and frontend are available

Procedure:

1. Displaying the list
   - Open the page via "Data" > "Data Upload"
   - All created installations and devices are displayed in the selection box
   - After selecting an object, use the button next to the selection box to go to the object's overview page

Exceptions:

1. No devices are available
   - A corresponding notification message is displayed
2. No object has been selected when the button to open the object page is clicked
   - A corresponding notification message is displayed

## Function 2: Uploading a simple, non-importable file — file selection

Prerequisites:

- Function 1 is available

Procedure:

1. Uploading a file
   - Click the blue link in the drag-and-drop area below the selection list to select a single file
   - The file is transferred to the server once selected
   - A status entry appears in the table below the drag-and-drop area
   - Green icons indicate that the file has been uploaded and saved successfully
   - After uploading, the file is shown on the object's page under "Files"

## Function 3: Uploading a simple, non-importable file — drag and drop

Prerequisites:

- Function 1 is available

Procedure:

1. Uploading a file
   - Drag and drop a simple, non-importable file into the area below the selection box
   - The file is then transferred to the server
   - A status entry appears in the table below the drag-and-drop area
   - Green icons indicate that the file has been uploaded and saved successfully
   - After uploading, the file is shown on the object's page under "Files"

## Function 4: Uploading multiple files

Prerequisites:

- Functions 1–3 are working correctly

Procedure:

1. Uploading multiple files
   - Drag and drop multiple files into the drag-and-drop area
   - The files are then transferred to the server
   - A status entry appears in the table below the drag-and-drop area for each file
   - Green icons indicate that each file has been uploaded successfully
   - After uploading, the files are listed on the object's page under "Files"

## Function 5: Uploading ZIP/GZIP archives containing non-importable files

Prerequisites:

- Function 1 is available

Procedure:

1. Uploading a single file in a ZIP/GZIP archive
   - Upload a ZIP/GZIP archive containing a single non-importable file
   - The archive is then transferred to the server
   - A status entry appears in the table below the drag-and-drop area
   - Green icons indicate that the archive has been uploaded and extracted successfully
   - A status entry is created for the file contained in the archive
   - The status indicates that the contained file has been saved; the ZIP/GZIP archive itself is not saved