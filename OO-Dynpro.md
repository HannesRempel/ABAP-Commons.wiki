### Description
This project provides an interface to support dynpros in ABAP Objects without the necessity to create a dynpro.

### Example
```abap
DATA go_dynpro TYPE REF TO yif_oo_dynpro.
DATA go_container TYPE REF TO cl_gui_container.
DATA go_editor TYPE REF TO cl_gui_textedit.
DATA gv_text TYPE string.
go_dynpro = ycf_oo_dynpro=>create_dynpro( ).
go_container = go_dynpro->get_container( ).
CREATE OBJECT go_editor
  EXPORTING
    parent = go_container.
go_dynpro->call_dynpro( ).
CALL METHOD go_editor->get_textstream
  IMPORTING
    text   = gv_text
  EXCEPTIONS
    OTHERS = 0.
CALL METHOD cl_gui_cfw=>flush
  EXCEPTIONS
    OTHERS = 0.
MESSAGE gv_text TYPE 'I'.
```

### Installation
* Install package [[YBC_GUI_DYNPRO]]