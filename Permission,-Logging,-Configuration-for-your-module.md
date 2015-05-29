- Implement hook_permission, restrict access your pages: administer employee module, view <bundle> employee, add <bundle> employee, edit <bundle> employee, delete <bundle> employee; a separate permission on editing the employee id.

- Use of watchdog and watchdog_exception to log actions (deleting/adding employee) and unexpected situations (fail to save employee) in your module.

- Create a configuration page for your module: admin/config/employee/config. Allow admin to configure employee name field max number of characters, whether name is a required field. Change your add/edit form to reflect the config.
(Helpful functions: variable_get, variable_set, system_settings_form)

Note: go really quick on this task.