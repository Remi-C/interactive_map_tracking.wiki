Le but est de convaincre les gens de tester , en 10+5 min de démo, le scénario serait : (basé sur xp thales, tunable): (L=Yoyo, R=Rémi, A=assistant). On va du plus généraliste au plus précis.
J'ai pas trop détaillée ta partie car tu vois sans doute mieux que moi quoi dire.

* on commence sur le site du projet but: intéresser
  - le déroulement de la démo : présentation générale, demo, présentation technique
  - le cadre : plug QGIS 2.6 python, fait par YoYo et Rémi, simple à installer/configurer
   - les 2 features avec les images 
   - (envoyer du rêve pour que les gens écoutent les détails après)
   ==> 5 min 
* on passe au dépôt : but: les gens doivent vouloir essayer sur leur machine après la démo
   ==> 1min30 sec
  - on commence sur le guide utilisateur pour leur dire qu'ils peuvent avoir plus de détails 
  - petite aparté pour indiquer qu'il est facile de reproduire la démo ( avec les pages wiki ici et la ), avec le serveur PostGIS de l'IGN 
  - petite aparté pour montrer où créer un bug/une demande d'amélioration (important pour qu'ils puissent nous contacter)

* on passe à la démo : but: impressionner, généraliser pour que les gens imagine comment s'en servir pour leurs besoins
   ( à chaque fois on charge des projet qgis déjà préparé pour que ce soit fluide )
  - GUI du plugin : on précise que le plug est easy to install, on montre l'icone et on présente le 1er onglet de la GUI
    ==> 1min30 sec
  - Tracking mono-user: 
    ==> 2min
    + on charge le shapefile de demo et une couche de open data Paris (projet qgis)
    + On configure le plugin en expliquant bien le threshold
    + On montre le tracking avec un seul zoom/dezoom, en expliquant bien ce qui a été enregistré (geom, user_id, w_time)
    + On fait comme si on éditait en se déplaçant
    + On de-zoom et on montre le coloriage par le temps pour bien montrer la succession
    + Petit speach de généralisation (prendre l'exemple d'un thésard qui saisi ses données, le plugin l'aide)
  - Auto-save-refresh simple
    ==> 2min
    + On charge la couche de démo (ligne -> polygon qui change de taille (et de couleur))
    + On enlève l'autosave
    + On crée une ligne, puis on sauvegarde/rafraîchi à la main
    + On active le plugin
    + On crée des lignes et les edits.
    + Petit speach de généralisation (on prend l'exemple d'une interaction systématique simple)
  
 - Tracking Multi-users (démo principale)
    ==> 4min
    + Y,R et A activent le tracking sur la même couche PostGIS, et affiche une même couche Open Data Paris
    + Y,R, A colorient le tracking par user
    + R et A se baladent en faisant semblant d'éditer, Y dezoom  et montre comment il voit les 2 autres se promener.
    + Y fait exprès d'aller vers A, on voit visuellement le conflit lorsque Y et A sont au même endroit
    + pendant ce temps, R lance le calcul de la carte hexagonal qui permet de savoir où les éditions ont été faites et pendant combien de temps.
    + R montre la carte hexagonal
    + Petit speach de généralisation (concurrence, visualiser ce qui reste à faire, se repartir les taches)


* On passe aux explications techniques : but: montrer que faire un plugin est simple, montrer que c'est facile de contribuer
==> 6min30
  - expliquer les grandes lignes de la création du plugin en se basant sur la doc
  - rappeler le principe du mecanisme event/listener (pour les gens qui connaissent pas les GUI)
  - expliquer les grandes lignes de comment marche chaque feature, en se basant sur une illustration que je dois faire
  - expliquer le future : avec un schéma clair, il explique comment on regroupe temporellement les camera trackées pour augmenter les perfs
  - généralisation : les blocs qui pourraient être intéressants pour d'autre plugin dans notre code.