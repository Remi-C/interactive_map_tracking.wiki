#Detailed explanation about QGIS plugin

##generating the plugin the first time
The plugin is initially generated like this :+1: 

qgis plugin builder -> generate empty project.

This step construct all the infrastructure for plugin.

##files 
The user modified files are  : 
 - streetgen3.py  : main file , contain main plugin class
 - sg3_tools.py : contains only a function to build a geometry from screen extent
 - qgis_mapcanvas_tools.py : functions related to mapcanvas (rendering)
 - qgis_layer_tools.py : function to save change
 - qgis_gui_tools.py  : define the behavior of GUI button
 - (streetgen3_dialog_base.ui) : fabricated with qcreator, define the layout of plugin (button, shape ...)

##global behaviour
The global idea is as follow : 
 *  upon launching/stopping of plugin, 3 threads are started/stopped (always running : crone job)
  - autosave  (when a layer change , save immediately the change) 
  - autorefresh (when saving, refresh the screen)
  - tracking (when moving camera, save camera position)
 * There are some class variable acting as signal
 * the thread read constently this class variable
 * Upon some qgis events, some class variable may be changed
 * When a thread see a given state of class variable, it launches an action
   - save, refresh ...


##Call sequence

The call sequence between thread is always the same.
there are 2 groups of threads : autosave/refresh, and tracking.
 * autosave/refresh
   - it is always the autosave class varibale which is activated.
   - it conduces to execution of autosave function, which activate the refresh variable and desactivate the autosave variable
   - it conduces to execution of refresh function, which desactivate the refresh variable, and refresh.
 * tracking : 
   - some qgis event (camera change) activate the class tracking variable 
   - the thread ends up to launch tracking function, which write the current camera position, and desactivate the class tracking variable 