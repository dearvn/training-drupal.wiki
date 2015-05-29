* Create a module, name it whatever you want (do not use uppercase). Your first version should be 7.x-0.1. All your functions in your module should start with your module name.
* Drupal module is built around the concept of hooks. Hooks allow modules to integrate with drupal core and with other modules to perform specific tasks.
* Understand the concept and implementation mechanism of hook.

* Implement hook_menu() to create pages to demonstrate:
(https://api.drupal.org/api/drupal/modules%21system%21system.api.php/function/hook_menu/7)
+ a simple static page
+ use of wildcard to get arguments, auto-load wildcard. Demonstrate by rendering a node given its id in the url.
+ move page callbacks out of the .module file.
+ use of different menu types: menu tab, local action, menu_callback.
+ restrict access to your pages by permissions. just use existing permission from drupal core. e.g: "access content", "access administration pages"