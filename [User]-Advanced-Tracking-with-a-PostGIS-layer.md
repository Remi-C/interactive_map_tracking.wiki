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

## Detect conflicts
We propose a simplistic example of automatic conflict detection.
For both type of conflict (user to its past self, and user to another user), we create a PostGIS view that will shows area of conflict.
So the behaviour is that  when the user is in a conflict situation, a big messages immediately shows on the screen, with info to deal with the problem

###Single user conflict : edition on an already edited area
Here is an example with QGIS styling for a user to past-self conflict.

The conflict appears when an user edit in the same area where he was editing more than 5 minutes ago.
In this scenario, the user edited the area in the past, and there is no reason to come back here, hence the warning.
[[/images/plugin/single_user_conflict.png]]

###Multi user conflict : edition at the same time of the same area by different users

Here is another example of user to user conflcit.

This conflict when two different users are editing in the same area, approximately at the same time (in less than 5 minutes of interval).
In this scenario, several users are editing the same data, and we don't want theim to edit the same place at the same time, hence the warning.
[[/images/plugin/multi_user_conflict.png]]

### Both conflict
Of course both conflicts (or more) could be created, with custom logic (for instance create several groups of user, one editing group, one quality/control group, etc).
Here is an example of both conflict being used at the same time.
[[/images/plugin/both_conflict.png]]

##Compute editing-duration map
In the plug-in folder there is a SQL script that gives 2 example on how to compute an edition-duration map.
`example_editing_duration_map.sql`
The first example compute intersection of camera geometry, then sum the time spent on each portion.
It could be used to identify place where most of the time was spent.
[[/images/plugin/editing_time_repartition.png]]

The second example use an hexagonal grid, and for each tile, sum the time spent editing it.


This map could be computed in real time and used to track the place remaining to edit (here : The red crossed tile are non-edited tiles.).
[[/images/plugin/grid_with_log_scale_and_todo.png]]

