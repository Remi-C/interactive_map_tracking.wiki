#QGIS pluggin for StreetGen#

Developed by Lionel Atty (IGN).

## Specs##
###Principe
 * On souhaite avoir un pluggin qgis installable sur la version 2.6.X de QGIS, plateforme window (XP+) et linux, à partir du dépôt de plugin qgis officiel
 * Tous les comportements attendus doivent être modifié dans ce plugin, et surtout pas par modification des sources de QGIS.
###Comportement attendu
On demande 3 modifications du fonctionnement classique de QGIS

 * Sauvegarde automatique après une éditions
 * Rafraichissement automatique de l’affichage après une édition
 * Sauvegarde automatique de la zone affichée lors d’un déplacement de caméra
 * Optionnellement, on pourras étudier l’auto-validation du formulaire avec les valeurs par défaut lors de la création de géométrie.

###Details
####Sauvegarde automatique après une éditions
On parle ici d’édition de géométrie ou de formulaire, ce qui se résume en édition dans qgis.Pour cela, il faut déjà pouvoir éditer la couche (petit crayon).
Lorsqu’on edite une géométrie (creation/destruction/modification/attributs), ces modifications sont stockées en local par QGIS. Il faut manuellement demander à QGIS de sauvegarder ces modifications pour qu’elles soient effectivement envoyées à la base de donnée. Pour cela il faut normalement soit cliquer sur l’icone de sauvegarde correspondante (à coté du crayon), soit utiliser le raccourci clavier.
On souhaite que dès lors qu’on édite une géométrie, cette édition soit automatiquement sauvegardée.


Piste d’implémentation :
 * Ajouter un listener à l’évenement QT qui est déclenché par la fin de l’édition d’une géométrie.Ce listener appellera la fonction de sauvegarde de l’édition

####Raffraichissement automatique après une éditions
Le mecanisme de communication entre QGIS et la base de données ne permet pas actuellement à QGIS de savoir quand rafraichir l’affichage.
Ainsi, si la base de donnée modifie la géométrie d’un objet par exemple, QGIS ne rafrfiachira pas la vue de cet objet, et on verra toujours l’ancienne version de la géometrie. 
Un changement de caméra met automatiquement à jours l’affichage, ou l’utilisation du bouton rafraichir.
On pourrait doté QGIS d’un mécanisme de notification (postgres : LISTEN NOTIFY) mais on peut résoudre le poblème plus simplement, puisqu’on sait déjà quand raffraichir.

On souhaite que lors de l’édition d’une géométrie, l’affichage soit raffraichi automatiquement.


Piste d’implémentation :
 * Ajouter un listener à l’évenement QT qui est déclenché par la sauvegarde de l’édition d’une géométrie.Ce listener appellera la fonction de raffraichissement du rendu

####Sauvegarde automatique de la zone affichée lors d’un déplacement de caméra 
Dans un contexte de travail multi utilisateur, il est important de savoir ce que font les autres utilisateurs, et aussi ce qu’ils ont déjà fait.

Il s’agit d’une amélioration de performance, mais pas d’une obligation, puisque la base gérera très bien plusieurs personnes qui saisissent la même zone en même temps. On veut juste éviter les duplicata
On pourrait mettre en place un mécanisme dédié, mais ce n’est pas la peine, puisque on a déjà la possibilité de communiquer avec la base de données à travers l’édition d’une couche vectorielle.
On a donc simplement besoin d’une automation qui ajoute la zone de rendu à une couche vectoriel lorsque la caméra change, avec un attribut représentant le nom de l’utilisateur si disponible (sinon on peut utiliser la base) (le reste peut être géré en base)


Piste d’implémentation :
 * Ajouter un listener à l’évenement QT qui est déclenché par le changement de caméra.Ce listener déclenche l’ajout de la zone de rendu en tant que polygone (rectangle) à une couche d’un nom donné (par exemple “whos_where”)

##How to compile##
    make clean
    make
    (sudo) make deploy

##Implementation##

##Limitation##
 * no auto save as long as the rendering is not complete
 * dont use the count feature per layer with tracking

##dirty trick to check with mailing list##
 * ~~using the epsilon zoom to force refresh~~
  - ~~[thread on mailing list](http://lists.osgeo.org/pipermail/qgis-developer/2015-February/036682.html)~~
 * ~~using threads instead of qt signals~~
  - ~~[thread on mailing list](ts.osgeo.org/pipermail/qgis-developer/2015-February/036684.html)~~

##Todo##
 * ~~validate choices with qgis mailing list~~
 * ~~in qgis gui, add a text file to put the name of layer used for tracking~~
   ~~=> Commencé à être mis en place dans le dernier push. Possibilité de choisr le layer d'écriture (pour l'instant seul 'camera_position' enregistre/valide la requête de tracking)~~
 
 * Chose the bahaviour regarding logging and message display, message priority
##Notes##
### coloring camera tracking with time
 - edit style of layer
 - choose graduated
 - paste ` todatetime("writing_time")` in column field
 - click button class
![coloring camera position](https://github.com/Remi-C/street_gen/blob/master/gui/doc/doc_github/coloring_camera_position.png)

### coloring camera tracking with user_id
 - edit style of layer
 - choose graduated or classified
 - paste ` tostring("user_id")` in column field
 - click button class
![coloring camera position](https://github.com/Remi-C/street_gen/blob/master/gui/doc/doc_github/coloring_camera_position_by_user_id.png)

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
 
