## Description
There are three technologies to create an ALV Grid table:

1. REUSE_ALV_GRID_DISPLAY: This function is obsolete and it is very complex to use.
1. CL_GUI_ALV_TREE: This class up-to-date, but it is also very complex to use.
1. CL_SALV_TABLE: This class is an adaptor for class CL_GUI_ALV_TREE. It is recommended to use this class, because it is the easiest way to use ALV Grid tables. The biggest disadvantage is the lack of possibility to create an editable ALV. Another disadvantage is the necessity to create a dynpro for user functions.

Class CL_SALV_TABLE uses one of the three available adapter types:

1. CL_SALV_LIST_ADAPTER: This class provides only a list and provides not all functions. This adapter is used automatically for background processes.
1. CL_SALV_FULLSCREEN_ADAPTER: This is default adapter for most reports. It provides all functions, but it is not possible to add user functions.
1. CL_SALV_GRID_ADAPTER: This adapter provides also all functions and furthermore it is possible to add user functions. The only disadvantage is the necessity to create a dynpro.

This project enhances the SALV classes with useful functions to fill this gap:

* User functions without the necessity to create a dynpro
* Native support of editable SALV tables
* New events GRID_CREATED, BEFORE_DATA_CHANGE, AFTER_DATA_CHANGE
* A lot of new useful methods

## Examples
### User functions
```abap
DATA gt_data TYPE STANDARD TABLE OF t005.
DATA go_table TYPE REF TO cl_salv_table.
DATA go_columns TYPE REF TO cl_salv_columns_table.
DATA go_functions TYPE REF TO cl_salv_functions_list.
SELECT * FROM t005 INTO TABLE gt_data.
CALL METHOD cl_salv_table=>factory2 " alternative full screen mode
  IMPORTING
    r_salv_table = go_table
  CHANGING
    t_table      = gt_data.
go_columns = go_table->get_columns( ).
go_columns->set_optimize( ).
go_functions = go_table->get_functions( ).
go_functions->add_function( " no raise of exception CX_SALV_METHOD_NOT_SUPPORTED
    name     = 'Name'
    text     = 'Text'
    tooltip  = 'Tooltip'
    position = if_salv_c_function_position=>left_of_salv_functions
       ).
go_functions->add_function2( icon_toggle_display_change ). " simplified
go_table->display( ).
```
### Editability
```abap
DATA gt_data TYPE STANDARD TABLE OF t005.
DATA go_table TYPE REF TO cl_salv_table.
DATA go_columns TYPE REF TO cl_salv_columns_table.
SELECT * FROM t005 INTO TABLE gt_data.
CALL METHOD cl_salv_table=>factory
  IMPORTING
    r_salv_table = go_table
  CHANGING
    t_table      = gt_data.
go_columns = go_table->get_columns( ).
go_columns->set_optimize( ).
go_columns->set_editable( ). " no syntax error
go_table->display( ).
```

### Events
```abap
CLASS lcl_report DEFINITION FINAL.
  PUBLIC SECTION.
    CLASS-METHODS main.
  PRIVATE SECTION.
    CLASS-METHODS _on_after_data_change FOR EVENT after_data_change OF yif_salv_events_table IMPORTING changes.
ENDCLASS.
CLASS lcl_report IMPLEMENTATION.
  METHOD main.
    DATA lt_data TYPE STANDARD TABLE OF t005.
    DATA lo_table TYPE REF TO cl_salv_table.
    DATA lo_columns TYPE REF TO cl_salv_columns_table.
    DATA lo_events TYPE REF TO cl_salv_events_table.
    DATA lo_change_settings TYPE REF TO ycl_salv_change_settings.
    SELECT * FROM t005 INTO TABLE lt_data.
    CALL METHOD cl_salv_table=>factory2
      IMPORTING
        r_salv_table = lo_table
      CHANGING
        t_table      = lt_data.
    lo_columns = lo_table->get_columns( ).
    lo_columns->set_optimize( ).
    lo_columns->set_editable( ).
    lo_events = lo_table->get_event( ).
    SET HANDLER _on_after_data_change FOR lo_events.
    lo_change_settings = lo_table->get_change_settings( ).
    lo_change_settings->check_on_enter( ).
    lo_table->display( ).
  ENDMETHOD.
  METHOD _on_after_data_change.
    DATA lt_changes TYPE ybc_salv_t_change.
    DATA ls_change TYPE REF TO ybc_salv_s_change.
    DATA lv_old TYPE string.
    DATA lv_new TYPE string.
    lt_changes = changes->get_changes( ).
    LOOP AT lt_changes REFERENCE INTO ls_change.
      lv_old = ls_change->r_change->get_value_old( ).
      lv_new = ls_change->r_change->get_value_new( ).
      MESSAGE i001(00) WITH lv_old '->' lv_new space.
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

### More
* Copy report [YBC_SALV_ENHANCEMENT_TEMPLATE](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/PROG_YBC_SALV_ENHANCEMENT_TEMPLATE.abap) to create new reports.
* Explorer report YBC_SALV_ENHANCEMENT_DEMO to see a more complex example.

## Using
### User functions
* Create SALV table with method CL_SALV_TABLE=>FACTORY2 (or CL_SALV_TABLE=>FACTORY with a container)
* Add user function with method CL_SALV_FUNCTIONS->ADD_FUNCTION2 (or CL_SALV_FUNCTIONS->ADD_FUNCTION)

### Editable table
* Call method CL_SALV_COLUMNS->SET_EDITABLE (or CL_SALV_COLUMN->SET_EDITABLE)
* Data table is updated as expected (also in case of F3, Shift+F3 and F12)

### Change events
Change events are fired in following cases:
* Before following events:
  * IF_SALV_EVENTS_ACTIONS_TABLE~DOUBLE_CLICK
  * IF_SALV_EVENTS_ACTIONS_TABLE~LINK_CLICK
  * IF_SALV_EVENTS_FUNCTIONS~BEFORE_SALV_FUNCTION
  * IF_SALV_EVENTS_FUNCTIONS~ADDED_FUNCTION
* After pressing enter key (if method YCL_SALV_CHANGE_SETTINGS->CHECK_ON_ENTER has been called)
* After every value change (if method YCL_SALV_CHANGE_SETTINGS->CHECK_ON_MODIFIED has been called)
* After displaying the data table (F3, Shift+F3 and F12)
* At any other time (call method method YCL_SALV_CHANGE_SETTINGS->CHECK_CHANGED_DATA)

Please note: CL_SALV_LIST_ADAPTER doesn't fire change events.

## Installation
* Install package [[YBC_GUI_SALV]]