# Tutoriel Blender GIS

## Introduction 
Ce tutoriel permet, à partir de Blender et du plugin BlenderGIS, de récupérer des données OSM afin de les ajouter à un modèle 3D en présentant les bâtiments et infrastructures en 3D sur une image aérienne. 
GitHub et Lien de téléchargement de BlenderGIS : https://github.com/domlysz/BlenderGIS   

## Téléchargement du plugin 
Premièrement il vous faut télécharger le fichier ZIP sur le lien ci-dessus. 
Enregistrer le sur votre ordinateur à l’emplacement de votre choix. 

<img src="https://user-images.githubusercontent.com/57370094/102357920-29520580-3faf-11eb-81e5-56fd274094e7.PNG" width="200">


## Ajout du plugin sous Blender 
Ouvrez Blender, puis dans le menu _Edit_ -->_Preferences…_ -->_Add-ons_. 

Cliquer sur le bouton d’installation d’un nouveau plugin. <img src="https://user-images.githubusercontent.com/57370094/102355645-72ed2100-3fac-11eb-9b77-0163c84aa905.PNG">

Dans ce menu, rechercher l’emplacement du fichier ZIP BlenderGIS télécharger précédemment. Sélectionner le fichier ZIP, puis cliquer sur : ![install addons](https://user-images.githubusercontent.com/57370094/102357341-7ed9e280-3fae-11eb-8837-e078673a3fc0.PNG)

Ensuite n’oubliez pas d’activer le plugin en le cochant : ![enableaddon](https://user-images.githubusercontent.com/57370094/102357319-7bdef200-3fae-11eb-8c69-383cd1caaaa3.PNG)

En déroulant la petite flèche du plugin sur l’image ci-dessus, on accède aux propriétés du plugin. Dans ces propriétés, aller sur Basemaps, puis renseigner un fichier de stockage des fichiers temporaires.

Le plugin est ensuite prêt à être utiliser. 

## Utilisation de Blender GIS 
### Chargement du fond de carte : 
Cliquer sur le nouvel onglet _GIS_ -->_Web geodata_ -->_Basemap_. 

<img src="https://user-images.githubusercontent.com/57370094/102357335-7e414c00-3fae-11eb-9d62-422da79c8880.PNG" width="300">

On sélectionne ensuite la source de la donnée que nous voulons récupérer ainsi que la couche. Dans ce tutoriel nous laisserons les valeurs par défaut : Source Google, Layer Satellite. 

<img src="https://user-images.githubusercontent.com/57370094/102357309-7a152e80-3fae-11eb-95a5-8892c5ef2720.PNG" width="300">

On zoom ensuite dans le fond de carte sur la zone géographique qui nous intéresse. Ici nous choisirons la ville de Carcassonne. Il est également possible de se rendre sur une zone géographique avec une recherche avec le raccourci clavier « **G** ». 

Un fois que vous trouvez la zone qui vous intéresse, utiliser le raccourci clavier « **E** » pour capturer la zone à l’écran.  
Voici le résultat obtenu : 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357320-7bdef200-3fae-11eb-98b6-a0be0f70c126.PNG" width="400"></div>

### Chargement de l’élévation de la carte : 
Il faut tout d’abord sélectionner le fond de carte, il doit être avec des contours orange.   
Puis dans _GIS_ --> _Web geodata_ --> _Get elevation SRTM_.  

<img src="https://user-images.githubusercontent.com/57370094/102357332-7e414c00-3fae-11eb-9df8-9db451d3e4e8.PNG" width="200">

Choisissez ensuite la source de l’élévation. Nous choisirons ici celui par défaut : OpenTopography SRTM 30 m. Cliquer sur OK. 

<img src="https://user-images.githubusercontent.com/57370094/102357295-78e40180-3fae-11eb-912a-d0ca30c3235f.PNG" width="200">

Il en résulte que le fond de plan prend la forme de la topographie du terrain. 

### Chargement des données OSM sur le fond de plan :
Toujours avec le fond de carte sélectionné, on récupère les données OSM. 
_GIS_ --> _Web Geodata_ --> _Get OSM_.  

<img src="https://user-images.githubusercontent.com/57370094/102357329-7da8b580-3fae-11eb-9635-90cf75422b60.PNG" width="200">

Dans le menu Get OSM, On sélectionne les éléments que l’on souhaite (ils passent de gris à bleu). On coche également Elévation from object qui permet d’extruder les objet sur la carte. 
On laisse le reste par défaut, puis on clique sur OK. 

<img src="https://user-images.githubusercontent.com/57370094/102357274-7681a780-3fae-11eb-9189-44e65c9861f2.PNG" width="200">

Cette opération peut prendre un peu de temps. Dépendant également de la taille de la zone choisie. 
On aboutit ensuite à une extraction de données contenant notre sélection à l’étape précédente.  Il est possible d’afficher ou non les couches grâce au panneau de gauche. 

<img src="https://user-images.githubusercontent.com/57370094/102357303-797c9800-3fae-11eb-996a-547f8357212d.PNG" width="200">

Voici le résultat obtenu à cette étape à Carcassonne : 

<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357324-7d101f00-3fae-11eb-8ea1-a607f59c0aaf.PNG" width="400"></div>
