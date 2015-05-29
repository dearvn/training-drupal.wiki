(Continue with your employee module)
- Understand use case for hook_install and hook_enable.
- Apply by creating 3 initial employees when your module is installed.

1/
- Create a separate module to define a new field type, used to store residence's identity card. Information includes id number, issuer place.
Defining a default widget and formatter for field type.
(Helpful hooks: hook_field_schema, hook_field_widget_form, hook_field_formatter_view)
Helpful example: "addressfield" project.

- Back to your employee module, Add a field of that type to your mbv bundle via hook_enable. 
Now test it by adding/saving/removing employees.
- Use of hook_uninstall to remove your field and field instance from mbv bundle when module employee is uninstalled. 

2/
- Create another field type, the employee reference, which stores id (integer) of an employee.
- Implement default widget and formatter.
- Create a field of this type and add to article. Demo by creating new articles.

3/ There exists a module called entity_reference. Demo the use of it for your employee reference field type.