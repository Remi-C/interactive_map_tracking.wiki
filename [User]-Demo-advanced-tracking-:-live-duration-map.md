##Demo
This demo is build upon the basic demo :  basic tracking wiht PostGIS, in `./demo/tracking/demo_tracking_postgis.sql`

After having executed the queries in `./demo/tracking/demo_tracking_postgis.sql` ,
execute the queries in `./sql_for_postgis/auto_updated_map_of_duration_of_editing.sql`
(you will need some dependency function in [this collection of plpgsql functions](https://github.com/Remi-C/PPPP_utilities))

It will add to your database 2 layers : 
* `hexagonal_tracking.hexagonal_grid` 
  (creating a table to hold extent inserted by user) 
* `hexagonal_tracking.adding_cells_to_hex_grid` 
  (creating a table to hold extent inserted by user )

Create a new QGIS project or use an existing one, and insert those 2 layers,
plus the classical tracking layer `tracking.camera_position`

The first step is activate the plug-in (both auto-save and tracking).

Now when adding/deleting/moving/updating a geometry to `adding_cells_to_hex_grid`, it automatically add or remove the corresponding hexagonal tiles in the `hexagonal_grid` layer.

You can color the `hexagonal` layer with a style so using the `"total_time_spent"` attribute.
Put it to red if <=0, blue otherwise.
It is also possible to colour using a complex style, with red when <= 0 , then a panel of colours for value above 0.

This image shows a scenario where the user want to edit some data
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_01.png]]

The user add a polygon to `adding_cells_to_hex_grid` on the area where he wants to work  
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_02.png]]

The user has to enter the hexagonal cell size (here 30 meters)  
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_03.png]]

It automatically creates corresponding tiles in `hexagonal_grid`.
The tiles are red because there is no edition time spent on the area  
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_04.png]]

When the user begins to edit, his camera position is tracked.  
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_05.png]]

 When more than one position is saved, the hex grid is automatically updated in the previous working area (camera_position). This is a conservative behaviour that enable to take break or stop working without artificially inrceasing the time spent on an area. Moreover, the maximal editing time has been set to 5 minutes in this demo (editing time > 5 minutes are not taken into account).
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_06.png]]

Only the concerned cells are updated.
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_07.png]]

After some edition time, the user may have almost completed the area he was working on
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_09.png]]

This may be the time to extent the area, either by editing the original `adding_cells_to_hex_grid` geometry (moving it or editing the nodes), or by simply adding another geometry
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_11.png]]

If cell_size are identical, the cells are protected against duplication, so adding overlapping polygon in `adding_cells_to_hex_grid` is safe for the user
[[/images/plugin/demo/MQ/auto_update_of_hex_grid_13.png]]