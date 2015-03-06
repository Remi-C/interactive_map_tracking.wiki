
## GENERAL :
 * update doc :
   - add video
   - ~~doc détaillée sur les signaux (remplacer la partie sur les threads)~~
   - ~~doc de niveau user qui explique chaque paramètre de la GUI~~
   - ~~je m'occupe de faire la doc des features~~
 * ~~envoyer le pluggin sur le dépôt QGIS~~
   - ~~ajouter un texte de license dans tous les fichiers~~

##NEW FEATURE :
 * tracking : 
   - in 2.8 , propose to create automatically an imemory tracking layer, propose to save it afterward
   - ~~grouping of screen position saving for more efficient tracking~~
 

## Finished

 * ~~tests complets~~ :
   - ~~vérifier que la GUI fonctionne bien, même en cas de cochage/decochage sur des couches bizarres~~
 * ~~clean du code~~ :
   - ~~docstring minimaliste dans le code~~
   - ~~un peu de commentaires pour expliquer le pourquoi du comment, surtout en cas de trick~~

* ~~c'est le plug qui enregistre le nom d'utilisateur et le timestamp lors d'un changement de caméra~~
   - ~~fabriquer un user_id et le stocker dans la colonne user_id::text~~
   - ~~fabriquer un writing_timestamp::text (type= texte, mais format = castable vers QT::timestamp )~~
   - ~~calculer max(hauteur,largeur). Si max > seuil, ne pas écrire~~
   - ~~ajouter un champ de float seuil dans la GUI.tracking~~
   - ~~ajouter un texte "tracking layer need at least 2 attributes: user_id::text and writing_timestamp::text" dans GUI.tracking~~
   - ~~enlever le mode seulement layer postgis pour GUI.tracking.list~~
   - ~~ajouter un message d'erreur si echec de l'enregistrement de la position  (saving position failed : are you sure the selected tracking layer has at least 2 attributes : "user_id"::text and "writing_timestamp"::text)~~
