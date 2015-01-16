## Overview

### Description
This project enhances the SALV classes with useful functions.
Some features are:
* Editable ALV Grid table
* New events GRID_CREATED, BEFORE_DATA_CHANGE, AFTER_DATA_CHANGE
* ...

### Example
This easy example needs only some lines to display an editable ALV grid table. :-)

```abap
DATA gt_data TYPE STANDARD TABLE OF t005.
DATA go_table TYPE REF TO cl_salv_table.
DATA go_columns TYPE REF TO cl_salv_columns_table.
SELECT * FROM t005 INTO TABLE gt_data.
CALL METHOD cl_salv_table=>factory2
  IMPORTING
    r_salv_table = go_table
  CHANGING
    t_table      = gt_data.
go_columns = go_table->get_columns( ).
go_columns->set_optimize( ).
go_columns->set_editable( ).  " this line makes the difference
go_table->display( ).
```

* You can explorer the more complex example report [YBC_SALV_ENHANCEMENT_DEMO](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/PROG_YBC_SALV_ENHANCEMENT_DEMO.slnk) after installation.
* You can copy report [YBC_SALV_ENHANCEMENT_TEMPLATE](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/PROG_YBC_SALV_ENHANCEMENT_TEMPLATE.slnk) to create new reports.

## Preparation

### Dependencies
* Project [[OO-Dynpro]] is required

### Experience
Errors during installation can break the system. Install this project only if you are an experienced developer!
 
### Create Package (SE21)
* Name: YBC_SALV_ENHANCEMENT
* Short description: SALV Enhancement
* Application component: BC-SRV-ALV
* Software component: Home

### Create Switch (SFW1)
* Name: YBC_SALV_ENHANCEMENT
* Short text: SALV Enhancement
* Add package YBC_SALV_ENHANCEMENT
* Activate switch

### Create Business function (SFW2)
* Name: YBC_SALV_ENHANCEMENT
* Short text: SALV Enhancement
* Long text: Enhancement for CL_SALV_TABLE: editable columns, events for changed data, ...
* Type: G
* Add switch YBC_SALV_ENHANCEMENT
* Activate business function

## Installation

### Objects
* Install [NUGG_YBC_SALV_ENHANCEMENT.nugg](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/NUGG_YBC_SALV_ENHANCEMENT.nugg) with SAPlink
* Update Interface [YIF_SALV_EVENTS_TABLE](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/INTF_YIF_SALV_EVENTS_TABLE.abap) (needed because of an error of SAPlink)

### Class Enhancements (SE24)
1. Enhance class [CL_SALV_COLUMN](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_COLUMN.txt)
1. Enhance class [CL_SALV_COLUMNS](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_COLUMNS.txt)
1. Enhance class [CL_SALV_COLUMNS_LIST](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_COLUMNS_LIST.txt)
1. Enhance class [CL_SALV_DATA_DESCR](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_DATA_DESCR.txt)
1. Enhance class [CL_SALV_DISPLAY_SETTINGS](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_DISPLAY_SETTINGS.txt)
1. Enhance class [CL_SALV_CONTROLLER_METADATA](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_CNTR_METADATA.txt)
1. Enhance class [CL_SALV_FUNCTIONS](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_FUNCTIONS.txt)
1. Enhance class [CL_SALV_TABLE](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_TABLE.txt)
1. Enhance class [CL_SALV_EVENTS_TABLE](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_EVENTS_TABLE.txt)
1. Enhance class [CL_SALV_CONTROLLER_EVENTS](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_CNTR_EVENTS.txt)
1. Enhance class [CL_SALV_GRID_ADAPTER](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YECL_SALV_GRID_ADAPTER.txt)

### Source Code Plug-Ins
1. Install enhancement for function group [SLVC_FULLSCREEN](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YENH_SLVC_FULLSCREEN.slnk) with SAPlink
1. Install workaround for class [CL_SALV_FUNCTIONS](https://github.com/HannesRempel/ABAP-Commons/blob/master/YBC_SALV_ENHANCEMENT/ENHO_YENH_CL_SALV_FUNCTIONS.slnk) with SAPlink

### Switch Framework (SFW5)
* Activate business function YBC_SALV_ENHANCEMENT

## FAQ
### Why do I have to enhance classes manually?
* SAPlink doesn't currently support class enhancements.

### What should I consider when transportation?
* Add all objects and enhancements into one single workbench request. You can use this workbench request for transportion into all your systems.
* Use a second workbench request to transport the current state of the Switch Framework. This workbench request is valid only for the current system landscape.