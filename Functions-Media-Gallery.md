# Media Gallery

## 1. Short description

The media gallery page provides an overview of all media files (images, videos) stored in the SmartMonitoring instance. It allows users to view and access media files, and documents how to retrieve them programmatically via the API. / It also documents how to access images programmatically via the API.

## 2. Usage instructions

### Prerequisites

* The backend and frontend are available
* At least one media file has been uploaded (see [Media upload](Functions-Media-Upload))
> I'm not sure about the previous line. Needs to be checked again.
> Should this page actually display images or just the js and py code?

### Procedure

1. Open the media gallery
    * From the start page or any other page Navigate to "Media" in the top menu
    * choose "Media gallery" from the drop-down mennu
2. View media file
    * The gallery displays all available media files
    * Use the "Show all" button to refresh the list
3. Access images programmatically
    * See the "Accessing images" section below for JavaScript and Python examples

### Exceptions

* If no media files have been uploaded, the message "No data available" is displayed
> **Note:** The current UI displays a generic text ("Here you can manage the available functions...") at the top of this page. This appears to be a UI bug and does not reflect the actual content of the media gallery.

## 3. Optional features

This function has no optional features.

## 4. Administration

The media gallery has no specific administration options. Media files are managed via the upload page.

**Reference:** [Media upload](Functions-Media-Upload)

## Accessing images

Images stored in SmartMonitoring can be accessed programmatically via the REST API.

### Access images with Javascript

```js
fetch('http://your_domain/SmartMonitoring/...', {
    method: "GET"
})
.then(response => response.json())
.then(data => {

    // Base URL where image files are served (adjust if necessary)
    const baseImageUrl = "http://localhost:8080/";

    data.records.forEach(record => {

        // The relative image path stored in the dataset
        const relativePath = record.path;

        // Build the full HTTP URL to the image
        const imageUrl = baseImageUrl.replace(/\/+$/, "") + "/" + relativePath.replace(/^\/+/, "");

        console.log("Image URL:", imageUrl);

        // Example: create an  element and display the image
        // const img = document.createElement("img");
        // img.src = imageUrl;
        // document.body.appendChild(img);
    });
})
.catch(err => console.error("Error fetching data:", err));
```

### Access images with Python

```python
import requests

# API endpoint for retrieving records
url = (
    "http://your_domain/SmartMonitoring/..."
)

response = requests.get(url)
data = response.json()

# Base URL where image files are served (adjust if necessary)
base_image_url = "http://localhost:8080"

def join_url(base, relative):
    """Safely join base URL and relative path without duplicate slashes."""
    return base.rstrip("/") + "/" + relative.lstrip("/")

for record in data.get("records", []):
    # Relative path stored in the dataset
    relative_path = record.get("path")

    # Build the full HTTP URL to the image
    image_url = join_url(base_image_url, relative_path)

    print("Image URL:", image_url)

    # Example: download the image (optional)
    # img_data = requests.get(image_url).content
    # with open("image.jpg", "wb") as f:
    #     f.write(img_data)
```