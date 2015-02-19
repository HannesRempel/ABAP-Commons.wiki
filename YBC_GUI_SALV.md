### Properties
* Short description: SALV enhancement
* Application component: BC-SRV-ALV
* Superpackage: YBC_GUI
* Software component: Home

### Dependencies
* Package [[YBC_GUI_DYNPRO]]
* Notice of [SAP Note 695910 - Grid that can be edited and unreleased methods](http://service.sap.com/sap/support/notes/695910)
* Experience (Errors during installation can break your system. Install this project only if you are an experienced developer!)

### Installation
#### Objects
* Install [NUGG_YBC_GUI_SALV.nugg](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/NUGG_YBC_GUI_SALV.nugg) with SAPlink
* Update Interface [YIF_SALV_EVENTS_TABLE](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/INTF_YIF_SALV_EVENTS_TABLE.abap) (needed because of an error of SAPlink)

#### Class Enhancements
1. Enhance class [CL_SALV_COLUMN](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_COLUMN.txt)
1. Enhance class [CL_SALV_COLUMNS](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_COLUMNS.txt)
1. Enhance class [CL_SALV_COLUMNS_LIST](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_COLUMNS_LIST.txt)
1. Enhance class [CL_SALV_DATA_DESCR](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_DATA_DESCR.txt)
1. Enhance class [CL_SALV_DISPLAY_SETTINGS](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_DISPLAY_SETTINGS.txt)
1. Enhance class [CL_SALV_CONTROLLER_METADATA](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_CNTR_METADATA.txt)
1. Enhance class [CL_SALV_FUNCTIONS](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_FUNCTIONS.txt)
1. Enhance class [CL_SALV_TABLE](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_TABLE.txt)
1. Enhance class [CL_SALV_EVENTS_TABLE](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_EVENTS_TABLE.txt)
1. Enhance class [CL_SALV_CONTROLLER_EVENTS](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_CNTR_EVENTS.txt)
1. Enhance class [CL_SALV_GRID_ADAPTER](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YECL_SALV_GRID_ADAPTER.txt)

(Because SAPlink doesn't currently support class enhancements, you have to enhance classes manually.)

#### Source Code Plug-Ins
1. Install enhancement for function group [SLVC_FULLSCREEN](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YENH_SLVC_FULLSCREEN.slnk) with SAPlink
1. Install workaround for class [CL_SALV_FUNCTIONS](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/ENHO_YENH_CL_SALV_FUNCTIONS.slnk) with SAPlink

### Switch Framework (optional)
#### Switch
* Name: YBC_SALV_ENHANCEMENT
* Short text: SALV Enhancement
* Add package: YBC_GUI_SALV

#### Business function
* Name: YBC_SALV_ENHANCEMENT
* Short text: SALV Enhancement
* Long text: Enhancement for CL_SALV_TABLE: editable columns, events for changed data, ...
* Type: G
* Software component: Home
* Reversible: true
* Add switch: YBC_SALV_ENHANCEMENT