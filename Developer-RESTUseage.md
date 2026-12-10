# REST usage

This page describes how to access the backend's REST interfaces from the frontend.

## High-Level-API

SmartMonitoringFrontent can use SWAC and its components, which already provide data access. For information on how to configure this, please refer to the SWAC documentation.
When using SWAC components, you do not need to implement data access.

## Low-Level-API

For cases where retrieving data through a SWAC component is not sufficient, the Low-Level API is available. Since version 3.0.0, the Low-Level API implemented in SWAC is also used here. For guidance on using the Low-Level API, please refer to the SWAC documentation.

## fetch-API

The fetch API should no longer be used directly in SmartMonitoringFrontend. At the current stage of development, there are still a few uses of the fetch API, which are being replaced gradually.