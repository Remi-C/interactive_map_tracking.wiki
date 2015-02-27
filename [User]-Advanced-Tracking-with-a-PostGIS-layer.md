The tracking can be done with any QGIS vector layer.
However, it is particularly interesting when using a PostGIS vector layer.

It enables to 
 * perform multi-user tracking
 * create single user and mutli user __conflict detection__
 * easily tune the saved geometry
 * and compute __editing-duration map__.

The following examples can be found in `./sql_for_postgis/`

##Multi-user tracking
When several people are tracking on the same postgis layer, it is possible to see where and when each was/is editing.
This is simply a matter of styling in qgis.
The user_id is computed in qgis and is composed of os session name, and ip.

This image demonstrates the tracking of 3 people working simultaneously to edit data (a road network).
Each knows immediately if another user is editing in the same area.
Each user can also see the remaining place to edit

[[/images/plugin/multi_user_tracking_edited.png]]

##Tune the saved screen camera geometry for more realistic tracking
The example of tracking : 
`example_smothing_tracking_geom`
It shows how to add a trigger to the tracking table, so that instead of saving the real camera screen, ie a rectangle, it saves a rectangle with rounded corners.

This is not only for aesthetic purpose, we observed that user tend to edit what is toward the center of the screen. If a feature to edit is in the corner, user tend to move the camera.

####

##Compute editing-duration map
In the plug-in folder there is a SQL script that gives 2 example on how to compute an edition-duration map.
`example_editing_duration_map.sql`
The first example compute intersection of camera geometry, then sum the time spent on each portion.
It could be used to identify place where most of the time was spent.
[[/images/plugin/editing_time_repartition.png]]

The second example use an hexagonal grid, and for each tile, sum the time spent editing it.


This map could be computed in real time and used to track the place remaining to edit (here : The red crossed tile are non-edited tiles.).
[[/images/plugin/grid_with_log_scale_and_todo.png]]

