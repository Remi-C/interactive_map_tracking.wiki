[[images/plugin/logo_LQ.png]]

##Overall
This QGIS 2.6 plug-in has been developed by Lionel Atty from IGN (France), with ideas of Rémi Cura (Thales, IGN).



This plug-in was designed to 
* allow __concurrent editing awareness or history of editing__ (tracking)
* enable QGIS to play well with PostGIS database that use trigger to __reconstruct geometry on the fly__

Features can be used independently, the user get to choose.

You can watch a short video presenting the features
[![Demo on video](https://raw.githubusercontent.com/wiki/Remi-C/interactive_map_tracking/videos/icon_video_LQ.png)](http://www.youtube.com/watch?v=grlkUvvSf3w&hd=1)
###feature
This plug-in add 2 features to QGIS, the user choose what feature he uses

####tracking the position 
* each time the user change its position on QGIS map canvas (aka camera position), the screen rectangle is saved along with a user id and a timestamp. That is, if the user zoom level is sufficient (it is a parameter)
* with correct QGIS styling, this enable to see : 
  + where the other users __are editing__ so two people won't hopefully edit the same area
  + where the other users (and self) __were editing__, so an user won't come and edit the same area twice
* Moreover, this tracking data can be analysed to produce : 
  + a map of editing time (gives the place where editing was short/long)
  + Reliable stats on editing time and area edited per user, which is essential in a benchmark

####autosave and refresh after an edit
* QGIS uses a sophisticated Do/Undo mechanism with a delayed writing system. However, when working with a data base that generates geometry on the fly (trigger), it is essential to commit each change immediately.
* The plug-in does exactly that : each modification (geometry or attribute) is saved immediately to the layer, and the canvas is re-rendered.
* this instantaneous commit allow to __create new user interaction__ that are within the database, as opposed to be within QGIS. Thus, this interactions can be used in other GIS software, and can be much more complex.


##Installing the plug-in
Installing this plug-in is extremely easy.  
It can be installed using two methods : 
* install from central plugin repository
  - in the option menu, check that QGIS proxy is correctly configured, so QGIS can access internet  
(`Http_proxy`, `proxy.ign.fr:3128`)
  - go in the plug-in menu, then select "Tracking And Autosave" for installation
  - an icone will be added to QGIS tool bar, click on it to activate/desactivate/configure the plug-in afterward
* install manually 
  - look for the folder `.qgis2`, it is at the root of your user folder 
    + linux : `/home/your_user_name`
    + windows XP: `C:\Documents and Settings\your_user_name`
    + windows 7 : `C:\Users\your_user_name`
  - copy the zipped plug-in (that you can get from this repository) to `.qgis2\python\plugins`
  - unzip the plug-in here
  - relaunch your QGIS

##Configure the plug-in

There are very little parameters to this plugin.

__By default the plug-in does nothing__ ! 


Notice that for the tracking you have to select a compatible layer to write the tracking information.
The layer can be any qgis vector layer type,  
but it must has __at least__ (other attributes will be filed with null) :+1: 
* A column `user_id` of type text
* A column `w_time` of type text (but following the iso format for time, for usage)


To control the plugin, click on the plug-in icon that has been added to QGIS icons when installing the plug-in.
[[/images/plugin/logo_LQ.png]]

Then configure the parameters : 
[[/images/plugin/GUI_of_plugin_explained.png]]

As a regular user, you shouldn't use the last tab (dev).


## Using the plug-in
###Tracking
When the tracking is activated, the position of the screen will be saved automatically every time you change you screen position in QGIS, if you are close enough (depending on the parameter).
Each screen geometry saved also has a user-id given by your computer, as well as a time of saving.

[[/images/plugin/principle_of_tracking.png]]

Both of this attributes can be used to display who did what and when within QGIS, or even create a map of editing time

###Coloring camera tracking layer
#### coloring camera tracking with time
 - edit style of layer
 - choose graduated
 - paste ` todatetime("w_time")` in column field
 - click button class
![coloring camera position](https://github.com/Remi-C/street_gen/blob/master/gui/doc/doc_github/coloring_camera_position.png)

#### coloring camera tracking with user_id
 - edit style of layer
 - choose graduated or classified
 - paste ` tostring("user_id")` in column field
 - click button class
![coloring camera position](https://github.com/Remi-C/street_gen/blob/master/gui/doc/doc_github/coloring_camera_position_by_user_id.png)

### Auto save and refresh feature
This feature can only be used on PostGIS vector layers, because it wouldn't make much sense elsewhere.

When activated, each edition (geometry or attribute) that you perform on a PostGIS vector layer is instantaneously saved, and QGIS display is refreshed afterward.  
This behaviour skip the whole Do/Undo QGIS feature, but allow to use on-the-fly generation of geometry in database.

[[/images/plugin/auto_save_combined.png]]
 
###Creating an edition-duration map
You can create an edition-duration map, see [[Using a PostGIS layer for tracking|[User]-Advanced-Tracking-with-a-PostGIS-layer]]

##Using the plug-in : Limitations
* tracking
  - when the tracking layer is not diplayed, no tracking
  - because the plug-in writes each camera position, it may slow navigation when using a lot of scroll/unscroll
  - In certain condition, non metric coordinates could cause weird behavior
* Autosave/refresh
  - The Do/Undo feature can't be used
  -  when using the node tool, auto saving will loose the selection of nodes 

##Improving the plug-in 
This is an open source project, any test/idea/contribution is welcome.
