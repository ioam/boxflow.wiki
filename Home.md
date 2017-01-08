Welcome to the boxflow wiki!

# TODO (ordered by priority)

* Fix height bug for LabelledBox.
* Remove name field from GUI and replace with 'Group' dropdown. Specified as a dictionary in Python side and goes into definitions at the same level as nodtype (i.e. 'inputs, 'outputs', 'nodetype', 'group').
* Batch updates both client and server side for better performance.
* When in ``add_link`` in python, put param setting in try/except and issue 'remove_link' command on except (i.e prevent invalid connections).
* Make a tool subclass that allows easier debugging.
* Make it easier to connect when zoomed out.

# Wishlist (unordered)

* Add 'display_params' to Nodes e.g 'display_free_parameters:true' and 'viewport:true'.
* Multiple output ports (maybe generalize ``propagate``?)
* Allow ``demo_graph`` to be specified from Python.
* Implement DAG checking.
* Improve registration of interfaces.


