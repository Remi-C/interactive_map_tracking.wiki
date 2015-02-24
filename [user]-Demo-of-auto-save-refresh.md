#introduction
[[/images/plugin/auto_save_combined.png]]

##Instruction
This is a step by step demo.

You will need a working postgis server and QGIS 2.6

The sql script to use is located in [the demo folder](Remi-C/interactive_map_tracking/demo/auto-save/demo_autosave.sql).

+ execute this sql script. It will create a new table auto_save.line_to_poly_sync in your PostGIS database
+ create an empty QGIS 2.6 project, load the 2 geometrical layers of auto_save.line_to_poly_sync.
- You have now 2 postgis layers in your qgis project (line and poly)
+ Get the extension "Interactive Map Tracking" from QGIS plug-in repository or this github : https://github.com/Remi-C/interactive_map_tracking
+ Launch the extension by clicking on the icon ( T ), and enable it and auto-save by checking the comboboxes.
+ Edit the line layer. you can insert, delete, update the geometry, translate, etc
+ Each time you edit the line, the poly layer is automatically updated, and QGIS rendering refreshed
+ The poly associated to the line you changed is updated (with a random buffer so you see that something changed) instantaneously !
+ It still works without the plugin, but after each edit, you have to save it and refresh (for instance move camera, or zoom/dezoom)

## Illustrations
Create a line with new geometry tool
[[/images/plugin/demo_autosave_2.png]]

When you are finished, it is automatically saved. Then the trigger is fired inside the database, which creates the poly geometry. Then the QGIS map is automatically refreshed. 
Because it is so fast you don't see those steps.

[[/images/plugin/demo_autosave_3.png]]
[[/images/plugin/demo_autosave_4.png]]

Select the Node tool, and edit a line

[[/images/plugin/demo_autosave_5.png]]

When you release your click, the edit is autosaved as before, and the poly is again automatically recomputed by trigger. AS you can see, the poly is the new buffer around line with a new random radius
[[/images/plugin/demo_autosave_6.png]] 

Of course this example is not very useful, because a random buffer over a line is not that interestsing. However the mechanism can be adapted to do fairly advanced geometric processing, like in the image at the beginning of the page.
Geometry can also be totally decorelated like in this example of edition, where a geometrical edition of a point launch a trigger that compute the new value of a parameter, which is in turn used to generate new geometry

[[/images/plugin/autosave_complex_example.png]]