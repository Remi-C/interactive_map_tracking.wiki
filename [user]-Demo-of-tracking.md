# Demo of Tracking

For advanced use of tracking, you can also consult the page dedicated to [tracking with PostGIS layer]([User]-Tracking-with-a-PostGIS-layer), which also show example of hexagonal edit-duration map and edit-to-do map.

You can also style your tracking layer according to time or user_id as explained in the [[User Guide|[User]-User-Guide#coloring-camera-tracking-layer]]  

This page contains an example of single user tracking, not necessitating PostGIS, and an example of multi-user tracking, which necessitate PostGIS.


## Single User Tracking Demo
You will only need QGIS 2.6 and plugin

### Instructions
* open a QGIS project (empty or already existing)
* Load the demo tracking shapefile into the project , the shapefile is in [/demo](/Remi-C/interactive_map_tracking/demo/tracking/camera_position.shp)
* Now, instal the "Interactive Map Tracking" plug-in, from QGIS repository or from [github](/Remi-C/interactive_map_tracking)
* configure the plugin by clicking on its icon ( T )
  -  enable plugin and tracking by checking boxes
  - go in tracking tab
    + select camera_position positon as the tracking layer. If it doesn't appear in the list, refresh the list
    + set the threshold. It is a scale. You wil track camera position if 1/camera scale is _below_ the threshold
* Now move your camera (left/right + zomm/dezoom). If you are zoomed enough
  - your camera position wiil be added to camera_tracking
  - the user_id (your session name + IP) will be filled
  - the w_time (current time up to milliseconds) will be filled
  - any other field of tracking table will be put to NULL
  - all of this is instantaneous.

###Illustrations
With the tracking activated, if you are not zoomed enough, the camera position is not saved (no tracking)  
[[/images/plugin/demo_tracking_mono_user_1.png]]

If you zoom enough, the camera geometry is added to the tracking layer, here it is violet, and occupy perfectly the screen (because it is by definition what you see that is saved)  
[[/images/plugin/demo_tracking_mono_user_2.png]]

If you unzoom your new camera position is not saved, but you can see the previous camera position.  
If you click on it to see attributes, you can see that both `user_id` and `w_time` have been correctly filled  
[[/images/plugin/demo_tracking_mono_user_3.png]]



##Multi User Tracking Demo

###Instructions

Execute the script in [/demo](/Remi-C/interactive_map_tracking/demo/tracking/demo_tracking_postgis.sql) into your PostGIS server.  
This script create a postgis table that can be used for tracking with QGIS plugin "Interactive Map Tracking"

How to use it : 
* It will create a new table `tracking.camera_position`
* install `Interactive Map Tracking` from qgis plugin repository or from [github](https://github.com/Remi-C/interactive_map_tracking/)
* FOR EACH USER (AS MANY AS YOU WANT)
* start an empty QGIS project, or open an existing one
* configure the plugin by clicking on its icon ( T )
  - enable plug-in and tracking by checking boxes
  - go in tracking tab
    + select camera_position positon as the tracking layer. If it doesn't appear in the list, refresh the list
    + set the threshold. It is a scale. You wil track camera position if 1/camera scale is _below_ the threshold
  - Now move your camera (left/right + zomm/dezoom). If you are zoomed enough
    + your camera position will be added to `camera_tracking` layer
    + the `user_id` (your session name + IP) will be filled
    + the `w_time` (current time up to milliseconds) will be filled
    + any other field of tracking table will be put to NULL 

* you will see the position and history of position for each user that has activated tracking.

### Illustrations
This illistration show some styling over camera_tracking layer (police has been added to translate color code)  
This tracking is instantaneous  
[[/images/plugin/multi_user_tracking_edited_MQ.png]]

