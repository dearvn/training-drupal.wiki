
* Using hook_schema, create a database table to store your employee's data. Employee data include: numeric id, employee id, full name, dayofbirth.
* When is hook_schema called? When does Drupal remove the table from the database?

* Install the "entity" project/module. We will use this to help us create/load/update/store our employees.
* What the difference between Drupal core's entity vs the "entity" module. E.g: controller class, interfaces?

+ Understand the concept of entity type, bundle and entity.
+ Use hook_entity_info() to declare "employee" entity type with 1 bundle "employee".
+ Create a form to add/edit employee info, save it to the database (via entity api). Create a page to display your employee given eid in your own theme.
+ Allow delete an employee given eid.

You may want to look at: entity_create(), entity_load(), entity_save(), entity_delete()
Don't forget to use wildcard auto-loader menu.