You will encounter cases where all data is remotely stored (queried via REST).

The interface allowing manipulating those data will be managed by your Drupal module. 
There's a "package" entity existed and exposed by an API: https://docs.google.com/document/d/1KK3vglxDAbl5Eu5uhcNGNWIMeJZsu46oPMSaQhfRicw/edit
Model this entity. Describe it's data to views. Implement add/edit/list/view functionality.

There's also a need to join (relationship) between 2 remote data (entity). Example: the user entity stores the organization id. There's a need to show the org's name in the user table (views). The mca_core project has implemented this. Look at the code and explain how it is done.

Helps:
Remote Entity: use helper functions of the mca_rest module. Implement a controller class.
Remote views data: Understand and implement custom "views query plugin", "views field handler", ...