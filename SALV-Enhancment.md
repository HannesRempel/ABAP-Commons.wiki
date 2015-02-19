### Description
This project enhances the SALV classes with useful functions.
Some features are:
* Editable ALV Grid table
* New events GRID_CREATED, BEFORE_DATA_CHANGE, AFTER_DATA_CHANGE
* ...

### Examples
#### Editable ALV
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
go_columns->set_editable( ).  " this line makes the difference
go_table->display( ).
```

#### Events
```abap
```

### Own functions
```abap
DATA gt_data TYPE STANDARD TABLE OF t005.
DATA go_table TYPE REF TO cl_salv_table.
DATA go_columns TYPE REF TO cl_salv_columns_table.
DATA go_functions TYPE REF TO cl_salv_functions_list.
SELECT * FROM t005 INTO TABLE gt_data.
CALL METHOD cl_salv_table=>factory2 " this line makes the difference
  IMPORTING
    r_salv_table = go_table
  CHANGING
    t_table      = gt_data.
go_columns = go_table->get_columns( ).
go_columns->set_optimize( ).
go_functions = go_table->get_functions( ).
go_functions->add_function(   " no exception
    name     = 'Name'
    text     = 'Text'
    tooltip  = 'Tooltip'
    position = if_salv_c_function_position=>left_of_salv_functions
       ).
go_functions->add_function2( icon_toggle_display_change ).  " simplified
go_table->display( ).
```

#### More
* You can explorer the more complex example report [YBC_SALV_ENHANCEMENT_DEMO](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/PROG_YBC_SALV_ENHANCEMENT_DEMO.slnk).
* You can copy report [YBC_SALV_ENHANCEMENT_TEMPLATE](https://raw.githubusercontent.com/HannesRempel/ABAP-Commons/master/YBC_GUI_SALV/PROG_YBC_SALV_ENHANCEMENT_TEMPLATE.slnk) to create new reports.