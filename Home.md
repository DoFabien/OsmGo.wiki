## Carte & navigation
<p align="center">
  <img src="./assets/map-vt.png?raw=true"/>
  <img src="./assets/map-ortho.png?raw=true"/>
</p>

### Navigation

##### Les 4 boutons du bas
1. Afficher/ cacher l'imagerie arienne 
2. Télécharger et afficher les données de la zone
3. Ajouter un nouvel objet
4. Recentrer la vue sur ma position

Le bouton en haut à gauche permet d'ouvrir le menu. Tout a droite, le contrôle permet de zoomer, connaitre l'orientation de la carte et de se réorienter au nord en cliquant sur la flèche.


### Représentation des objets 
 <p align="center">
  <img src="./assets/markers.png?raw=true"/>
</p>

Ces 3 formes de _markers_ référencent respectivement un objet **ponctuel**, **linéaire** ou **surfacique**.

Dans le cas des lignes et des polygones, ceux ci sont tout de même représentés mais l'interaction ne se fait qu'en cliquant sur le _marker_ qui le représente.

### Le menu
<p align="center">
  <img src="./assets/menu.png?raw=true/">
</p>
Le menu permet de : 

1. Accéder aux paramètres
2. Consulter le "A propos" (version de l'app, etc)
3. Se connecter / déconnecter à OSM
4. Supprimer les données qui ont été chargée. Il ne faut pas hésiter à le faire car, s'il y en a trop, cela peut ralentir l'app.

## Fiche
### Consultation
Après avoir cliquer sur un _marker_ , une fiche d'information s'ouvre
<p align="center">
  <img src="./assets/fiche.png?raw=true"/>
</p>

Le nom (_name_) se trouve dans la barre du haut. Quand le nom est absent "_sans nom_" est affiché. 

Ensuite vient les meta données à savoir l'auteur de la dernière modification, sa date et sa version.

Pour finir, les attributs de l'objet. Par défaut, ceux ci sont "traduit" si ils se trouvent dans les "_presets_". Il est possible d'afficher les tags "non traduit" en cliquant sur le bouton en haut à droite. 

La première ligne d’attribut représente toujours la clé principale (ex : shop=bakery, ou dans notre cas : amenity=bicycle_parking)

La barre de boutons se situant au pied de la page permet de : 
1. Fermer la fiche
2. Entrer en mode modification
3. Annuler ma modification / création (uniquement si l'objet à été modifié)
4. Ajouter le tag survey_date=#la date du jour# ( uniquement si l'objet n'a pas été modifié) 


### Ajout / modification

<p align="center">
  <img src="./assets/fiche-update.png?raw=true"/>
  <img src="./assets/fiche-raw.png?raw=true"/>
</p>

<p align="center">
  <img src="./assets/select-primary-tag-velo.png?raw=true"/>
</p>

<p align="center">
  <img src="./assets/fiche-modif-select.png?raw=true"/>
  <img src="./assets/list-type-cuisine.png?raw=true"/>
</p>

## Suivi et envoi des modifications
<p align="center">
  <img src="./assets/map-modif.png"/>
  <img src="./assets/send-data.png?raw=true"/>
</p>

## Paramètres


<p align="center">
  <img src="./assets/params.png?raw=true"/>
  <img src="./assets/param-2.png?raw=true"/>
</p>