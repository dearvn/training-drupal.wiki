- Update your employee schema to add column "data" of type blob so that employee can store additional data, add a uid field that stores the creator of the employee entity, add the created time (timestamp) of the employee. (Helpful hook: hook_update_N). Find where Drupal manage the latest N in database. Change hook_schema implementation to reflect the update. 
  + Update your hook_views_data accordingly.
  + Add a relationship that helps join your table with the users table. Add the relationship, add a column creator that shows the name of user who creates that employee.

- Configure cron to run on 1 hour period via administrative page and via drush command.
- Implement hook_cron to check if any of your employees leaves the employee id blank. Log all these. Please use Queue to process this (documented in hook_cron).
