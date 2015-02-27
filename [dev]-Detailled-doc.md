#Detailed explanation about QGIS plugin

##generating the plugin the first time
The plugin is initially generated like this :+1: 

qgis plugin builder -> generate empty project.

This step construct all the infrastructure for plugin.

##files 
The user modified files are  : 
 - interactive_map_tracking.py  : main file , contain main plugin class
 - imt_tools.py : contains only a function to build a geometry from screen extent
 - qgis_mapcanvas_tools.py : functions related to mapcanvas (rendering)
 - qgis_layer_tools.py : function to save change
 - qgis_gui_tools.py  : define the behavior of GUI button
 - (interactive_map_tracking_dialog_base.ui) : fabricated with qcreator, define the layout of plugin (button, shape ...)

##global behaviour
The global idea is as follow : 
* tracking
  - the user select a tracking layer. 
    + The compatibility is checked before it can be chosen
    + The plugin generate a user_id by concatenating os.user and ip address
  - the user select a threshold, so that camera position won't be saved if (min(width, height)>threshold)
   + the user is a positive float
  - then , each time the user moves the camera (zoom, displacement), the plugin listen to those type of events and launch a function
  - when there is an event, a function is called that : 
    + compute a rectangle polygon out of screen geometry
    + get time (QT)
    + add a new row to postgis layer, with geometry, time, user_id. The primary key column is set to 0 or NULL 
* autosave/commit
 - the user activate the feature in the plugin GUI
 - when the user select/deselect a __PostGIS__ vector layer, the plugin start listening to edit events. 
   + when an edit event is fired, the plugin launch the autosave function
   + at the end of autosave function, the plugin launch autorefresh function

##Call sequence
The call sequence is done by QT events/signals used by QGIS for communication between core engine, processes, plugins, ...

List of QGIS signals we used/intercepted/tracked in our plugin:

- For AutoSave&Refresh:

    - [CurrentLayerChanged(QgsMapLayer* layer)](http://qgis.org/api/classQgisInterface.html#a7e502c8c406538e6b518c4d93cc741d8) : emitted whenever current (selected) *layer* changes. Emitted by **QgisInterface**.
    - [LayerModified()](http://qgis.org/api/classQgsVectorLayer.html#a9171cdf6efb256841701ea07cdde2e7d) : This signal is emitted when modifications has been done on *layer*. Emitted by **QgsVectorLayer**
    - [renderComplete(QPainter*)](http://qgis.org/api/classQgsMapCanvas.html#a4bdb701f5f08067ff4ce00de9e19b662) : Emitted when the *canvas* has rendered. Emitted by **QgsMapCanvas**

- For Tracking Position:
    - [extentsChanged()](http://qgis.org/api/classQgsMapCanvas.html#a2a91ee382ce605e3382b74693f9c4d80) : Emitted when the *extents* of the *map* change. Emitted by **QgsMapCanvas**
    - [renderComplete(QPainter*)](http://qgis.org/api/classQgsMapCanvas.html#a4bdb701f5f08067ff4ce00de9e19b662) : Emitted when the *canvas* has rendered. Emitted by **QgsMapCanvas**

For informations, 
Python type of class used (from QGIS Python interface):
- *QgsVectorLayer* : `<class 'qgis._core.QgsVectorLayer'>`
- *QgisInterface* : `<class 'qgis._gui.QgisInterface'>`
- *QgsMapCanvas* : `<class 'qgis._gui.QgsMapCanvas'>`
