#QGIS pluggin for StreetGen#

Developed by Lionel Atty (IGN).

##How to compile##
    make clean
    make
    (sudo) make deploy

##Implementation##

Here is a simple schema for global structure of the plugin :  
[[/images/plugin/dev_plugin_principle_schema.png]]

Her is another schema related to the web browser within the GUI for the doc and about page
[[/images/plugin/plugin_webview_schema_image.png]]

##dirty trick to check with mailing list##
 * ~~using the epsilon zoom to force refresh~~
  - ~~[thread on mailing list](http://lists.osgeo.org/pipermail/qgis-developer/2015-February/036682.html)~~
 * ~~using threads instead of qt signals~~
  - ~~[thread on mailing list](ts.osgeo.org/pipermail/qgis-developer/2015-February/036684.html)~~

##Todo##
 * ~~validate choices with qgis mailing list~~
 * ~~in qgis gui, add a text file to put the name of layer used for tracking~~
   ~~=> Commencé à être mis en place dans le dernier push. Possibilité de choisr le layer d'écriture (pour l'instant seul 'camera_position' enregistre/valide la requête de tracking)~~
 
 * ~~Chose the bahaviour regarding logging and message display, message priority~~
##Notes##

##Known bug##
###GUI
 * ~~dans la GUI, lorsqu'on l'on clique sur OK (quoiqu'on sélectionne), sort un stack d erreur python~~
 

 * en activant l'autosave et l'autorefresh : 
   - avec l'outil édition de geometrie : on perd le focus sur le sommet en cours d'édition
   - ~~avec l'outils créer et déplacer on perd la séléction~~
   - ~~avec l'outils déplacer on perd l'outils (plus aucun outils selectionné)~~
   - ~~avec l'outils créer on perd l'outils~~
   

 * ~~on peux rentrer dans une bloucle infinie lorsque la base renvoie une erreur : visiblement le pluggin re-essaye de commiter, il faudrait laisser l'erreur s'afficher comme elle le fait normalement.~~
 * ~~en cas d'erreur de la base, le message qu'elle envoie à QGIS n'est pas lisible (trop rapide, on peut pas cliquer dessus)~~
 
