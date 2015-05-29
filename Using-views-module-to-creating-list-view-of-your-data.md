This assignment will utilize the famous contrib "views" project. Download the views, views_data_export project. Enable the views, views_ui, views_data_export modules.

- admin/structure/views and admin/structure/views/add list all views and allow creating new view.
- Create  a new view that will list all nodes in your site with at least these fields: title, author name, edit link. Use different formats that views supply (table, unformatted list, ...), filter, sorting, menu, relationship, ... 
  + In that same view, add another display of type "block" and render the block in the home page.

- Expose your employee data to views by implementing hook_views_api(), hook_views_data(). Use correct field/filter/sort handler. Export filter to allow user to filter the employee by employee id. Allow sort employee by id,....

- Create a view for your employees in the admin ui, export the view's code to implement  hook_views_default_views(), so that the view is available when your module is installed. 
- Create an export display in the view that allows exporting your employee data.