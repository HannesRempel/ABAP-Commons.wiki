## Preparation

### Dependencies
* Install project [[ZBC_GUI]]

### Create Package (SE21)
* Name: ZBC_SALV_ENHANCEMENT
* Short description: SALV Enhancement
* Application component: BC-SRV-ALV
* Software component: Home

### Create Switch (SFW1)
* Name: ZBC_SALV_ENHANCEMENT
* Short text: SALV Enhancement
* Add package ZBC_SALV_ENHANCEMENT
* Activate switch

### Create Business function (SFW2)
* Name: ZBC_SALV_ENHANCEMENT
* Short text: SALV Enhancement
* Long text: Enhancement for CL_SALV_TABLE: editable columns, events for changed data, ...
* Type: G
* Add switch ZBC_SALV_ENHANCEMENT
* Activate business function

## Installation

### Objects
* Install [NUGG_ZBC_SALV_ENHANCEMENT.nugg](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/NUGG_ZBC_SALV_ENHANCEMENT.nugg) with SAPlink

### Class Enhancements (SE24)
1. Enhance class [CL_SALV_COLUMN_LIST](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_COLUMN_LIST.txt)
1. Enhance class [CL_SALV_COLUMNS_LIST](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_COLUMNS_LIST.txt)
1. Enhance class [CL_SALV_DATA_DESCR](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_DATA_DESCR.txt)
1. Enhance class [CL_SALV_DISPLAY_SETTINGS](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_DISPLAY_SETTINGS.txt)
1. Enhance class [CL_SALV_CONTROLLER_METADATA](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_CONTROL_METADATA.txt)
1. Enhance class [CL_SALV_FUNCTIONS](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_FUNCTIONS.txt)
1. Enhance class [CL_SALV_TABLE](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_TABLE.txt)
1. Enhance class [CL_SALV_EVENTS_TABLE](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_EVENTS_TABLE.txt)
1. Enhance class [CL_SALV_CONTROLLER_EVENTS](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_CONTROL_EVENTS.txt)
1. Enhance class [CL_SALV_GRID_ADAPTER](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_GRID_ADAPTER.txt)

### Source Code Plug-Ins
1. Install enhancement for function group [SLVC_FULLSCREEN](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SLVC_FULLSCREEN.slnk) with SAPlink
1. Install workaround for class [CL_SALV_FUNCTIONS](https://github.com/HannesRempel/ABAP-Commons/blob/master/ZBC_SALV_ENHANCEMENT/ENHO_ZBC_SALV_FUNCTIONS_FIX.slnk) with SAPlink

### Switch Framework (SFW5)
* Activate business function ZBC_SALV_ENHANCEMENT

## FAQ
### Transportation
* Add all objects and enhancements into one single workbench request. You can use this workbench request for transportion into all your systems.
* Use a second workbench request to transport the current state of the Switch Framework. This workbench request is valid only for the current system landscape.