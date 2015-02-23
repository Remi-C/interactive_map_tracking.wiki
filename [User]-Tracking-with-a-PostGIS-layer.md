The tracking can be done with any QGIS vector layer.
However, it is particularly interesting when using a PostGIS vector layer.

It enables to perform multi-user tracking, easily tune the saved geometry, and compute editing-duration map.

##Multi-user tracking
[[multi_/images/plugin/user_tracking_edited.png]]
##Tune the saved screen camera geometry for more realistic tracking
##Compute editing-duration map
In the plug-in folder there is a SQL script that gives 2 example on how to compute an edition-duration map.

The first example compute intersection of camera geometry, then sum the time spent on each portion.
It could be used to identify place where most of the time was spent.
[[/images/plugin/editing_time_repartition.png]]

The second example use an hexagonal grid, and for each tile, sum the time spent editing it.


This map could be computed in real time and used to track the place remaining to edit (here : The red crossed tile are non-edited tiles.).
[[/images/plugin/edition_time_with_hexagonal_grid.png]]
