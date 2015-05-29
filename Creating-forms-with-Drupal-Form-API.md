Use drupal API (form rendering, input validation) to create form for gathering user input.
Create a form that allow user to input an employee's information, data include:

    name: text field, required, contains only alpha-numerical and space.
    gender: radios
    day of birth
    country: text field, provide hint when typing (Vietnam, US, ...).
    employee id: text field
    career: select list
    documents: file upload (allow pdf, png, jpg, txt only)
    hobbits: checkboxes (swimming, chatting, joking, football)
    note: text area
    2 buttons: 1 save, 1 clear

The save button just prints out what you get using drupal_set_message. The clear button reloads the form.

Other requirements:
+ use 2 functions for validations: 1 for name, 1 for the remaining form elements.
+ add description for each field
+ group the first 4 fields into a fieldset, the remaining into another (not including buttons).
+ move the form creation function out of .module file
