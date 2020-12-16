# Tutoriel sur le plugin Blender GIS afin d'extraire des données OSM et de les importer dans Blender

## Introduction 
Ce tutoriel permet, à partir de Blender et du plugin BlenderGIS, de récupérer des données OSM afin de les ajouter à un modèle 3D en présentant les bâtiments et infrastructures en 3D sur une image aérienne. 
GitHub et Lien de téléchargement de BlenderGIS : https://github.com/domlysz/BlenderGIS   

## Téléchargement du plugin 
Premièrement il vous faut télécharger le fichier ZIP sur le lien ci-dessus. 
Enregistrer le sur votre ordinateur à l’emplacement de votre choix. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357920-29520580-3faf-11eb-81e5-56fd274094e7.PNG" width="200">
<div align=center>Figure 1 : Téléchargement du plug-in</div></div>

## Ajout du plugin sous Blender 
Ouvrez Blender, puis dans le menu _Edit_ -->_Preferences…_ -->_Add-ons_. 

Cliquer sur le bouton d’installation d’un nouveau plugin. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102355645-72ed2100-3fac-11eb-9b77-0163c84aa905.PNG">
<div align=center>Figure 2 : Installation d'un nouveau plug-in</div></div>

Dans ce menu, rechercher l’emplacement du fichier ZIP BlenderGIS télécharger précédemment. Sélectionner le fichier ZIP, puis cliquer sur : 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357341-7ed9e280-3fae-11eb-8837-e078673a3fc0.PNG">
<div align=center>Figure 3 : Install Add-ons</div></div>


Ensuite n’oubliez pas d’activer le plugin en le cochant : 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357319-7bdef200-3fae-11eb-8c69-383cd1caaaa3.PNG">
<div align=center>Figure 4 : Activation plug-in</div></div>


En déroulant la petite flèche du plugin sur l’image ci-dessus, on accède aux propriétés du plugin. Dans ces propriétés, aller sur Basemaps, puis renseigner un fichier de stockage des fichiers temporaires.
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357306-797c9800-3fae-11eb-816f-227f2959aeac.PNG" width="300">
<div align=center>Figure 5 : Stockage des caches</div></div>


Le plugin est ensuite prêt à être utiliser. 

## Utilisation de Blender GIS 
### Chargement du fond de carte : 
Cliquer sur le nouvel onglet _GIS_ -->_Web geodata_ -->_Basemap_. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357335-7e414c00-3fae-11eb-9d62-422da79c8880.PNG" width="300">
<div align=center>Figure 6 : Ajout de la basemap</div></div>


On sélectionne ensuite la source de la donnée que nous voulons récupérer ainsi que la couche. Dans ce tutoriel nous laisserons les valeurs par défaut : Source Google, Layer Satellite. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357309-7a152e80-3fae-11eb-95a5-8892c5ef2720.PNG" width="300">
<div align=center>Figure 7 : paramètres de la basemap</div></div>


On zoom ensuite dans le fond de carte sur la zone géographique qui nous intéresse. Ici nous choisirons la ville de Carcassonne. Il est également possible de se rendre sur une zone géographique avec une recherche avec le raccourci clavier « **G** ». 

Un fois que vous trouvez la zone qui vous intéresse, utiliser le raccourci clavier « **E** » pour capturer la zone à l’écran.  
Voici le résultat obtenu : 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357320-7bdef200-3fae-11eb-98b6-a0be0f70c126.PNG" width="400"></div>
<div align=center>Figure 8 : Aperçu basemap</div>

### Chargement de l’élévation de la carte : 
Il faut tout d’abord sélectionner le fond de carte, il doit être avec des contours orange.   
Puis dans _GIS_ --> _Web geodata_ --> _Get elevation SRTM_.  
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357332-7e414c00-3fae-11eb-9df8-9db451d3e4e8.PNG" width="200">
<div align=center>Figure 9 : Ajout de l'élévation 1</div></div>

Choisissez ensuite la source de l’élévation. Nous choisirons ici celui par défaut : OpenTopography SRTM 30 m. Cliquer sur OK. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357295-78e40180-3fae-11eb-912a-d0ca30c3235f.PNG" width="200">
<div align=center>Figure 10 : Ajout de l'élévation 2</div></div>

Il en résulte que le fond de plan prend la forme de la topographie du terrain. 

### Chargement des données OSM sur le fond de plan :
Toujours avec le fond de carte sélectionné, on récupère les données OSM. 
_GIS_ --> _Web Geodata_ --> _Get OSM_.  
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357329-7da8b580-3fae-11eb-9635-90cf75422b60.PNG" width="200">
<div align=center>Figure 11 : Get OSM</div></div>

Dans le menu Get OSM, On sélectionne les éléments que l’on souhaite (ils passent de gris à bleu). On coche également Elévation from object qui permet d’extruder les objet sur la carte. 
On laisse le reste par défaut, puis on clique sur OK. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357274-7681a780-3fae-11eb-9189-44e65c9861f2.PNG" width="200">
<div align=center>Figure 12 : Sélection des objets OSM</div></div>

Cette opération peut prendre un peu de temps. Dépendant également de la taille de la zone choisie. 
On aboutit ensuite à une extraction de données contenant notre sélection à l’étape précédente.  Il est possible d’afficher ou non les couches grâce au panneau de gauche. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357303-797c9800-3fae-11eb-996a-547f8357212d.PNG" width="200">
<div align=center>Figure 13 : Affichage des objets</div></div>

Voici le résultat obtenu à cette étape à Carcassonne : 

<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357324-7d101f00-3fae-11eb-8ea1-a607f59c0aaf.PNG" width="400"></div>
<div align=center>Figure 14 : Aperçu résultat</div>

### Ajout de textures sur les bâtiments : 
Nous allons ensuite, à partir du fond de carte draper les textures sur les bâtiments. 
Dans un premier temps il faut sélectionner les bâtiments en cliquant dessus : Ils apparaissent tous en orange. Puis on appuie sur « **tabulation** ».  Les arêtes des bâtiments s’affichent en noirs. C’est le mode Edition.
On appuie ensuite sur « **3** ».  On passe en mode de sélection de faces. On clique sur un toit, il doit passer en orange claire. 
On sélectionne ensuite tous les toits : dans l’onglet _Select_ -->_Select Similar_ -->_Normal_. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357277-771a3e00-3fae-11eb-80ec-d92e2721d2c4.PNG" width="200">
<div align=center>Figure 15 : Sélection des toits</div></div>

Dans le panneau de droite, on clique sur le pictogramme avec un terre rouge. C’est l’onglet d’édition de matériaux. Grace au bouton **+** on ajoute deux matériaux. Pour chaque nouveau matériau on clique sur « **New** ». On renomme le second en « **toits** » par un double clique. 
Avec la sélection des toits active, on sélectionne le matériau toit et on clique sur « **Assign** » ce qui va permettre d’assigner cette matière a cette sélection. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357265-7386b700-3fae-11eb-990e-56ff33bcce41.PNG" width="200">
<div align=center>Figure 16 : Assignation des matériaux</div></div>

On passe ensuite en vu nadirale. Soit avec le raccourci « **7** » ou en cliquant sur l’axe Z n bleu en haut à droite. 
Faite le raccourci « **U** » puis « **Project from view** ». 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357267-741f4d80-3fae-11eb-9b68-8d1d2dc5a9de.PNG" width="200">
<div align=center>Figure 17 : Project from View</div></div>

En bas à gauche, cocher le paramètre « **Scale to bounds** » qui aide à récupérer les textures de l’image. 

Effectuer un cliquer-glisser afin de dupliquer votre écran. Ce clique part de la droite du bouton option en haut à droite dans la partie grise et se déplace vers la gauche. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357313-7aadc500-3fae-11eb-8d1a-77e477b792eb.PNG" width="200">
<div align=center>Figure 18 : Duplication de l'écran</div></div>

Basculer le volet de droite en mode « **Edition UV** »
En haut à droite sélectionner l’icône montagne. 
Choisissez « **Export_google_sat_wm.** » 
Cela permet d’afficher le fond de plan. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357315-7aadc500-3fae-11eb-9348-a3e1bdae54b7.PNG" width="200">
<img src="https://user-images.githubusercontent.com/57370094/102357270-74b7e400-3fae-11eb-9fa8-500835c199a1.PNG" width="300">
<div align=center>Figure 19 et 20: Edition UV & Affichage du fond de plan</div></div>

Les toits sont décalés par rapport au fond de plan il
faut les replacés.  Pour cela faite un raccourci « **G** »
Puis déplacer un bâtiment au bon endroit par
rapport au fond de plan. 

Une fois ce bâtiment correctement placé, sélectionner dans le menu du haut avec une cible, l’outil 2D Cursor. Puis avec un « **ctrl+clique droit** » apposer le curseur sur le bâtiment correctement placé. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357298-78e40180-3fae-11eb-9679-e1d4a44b43f4.PNG" width="200">
<div align=center>Figure 21 : Curseur 2D</div></div>

Déplacer vous ensuite à un endroit ou les bâtiment ne sont pas correctement placés à un autre endroit sur la carte. 

Puis avec les raccourcis « **S** » pour agrandir/rétrécir et « **R** » pour orienter, ajuster la position des autres bâtiments par rapport à ce point d’ancrage. 

Une fois cela fait, passer en mode « **Shade Editor** » sur l’écran de droite. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357286-77b2d480-3fae-11eb-8b60-784eccfd0108.PNG" width="200">
<div align=center>Figure 22 : Shade Editor</div></div>

Grace à un « **MAJ+A** » ajouter dans ce mode, une texture d’image avec l’outil de recherche. 
<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357336-7ed9e280-3fae-11eb-9ce5-859e0a2b6cab.PNG" width="200">
<div align=center>Figure 23 : Ajout texture d'image</div></div>

Dans cette nouvelle fenêtre choisissez votre image de texture (avec l’icône montagne). Connecter le rond jaune de couleur 
Les toits possèdent maintenant la texture de l’image Google drapée.

<div align=center>
<img src="https://user-images.githubusercontent.com/57370094/102357246-6d90d600-3fae-11eb-9478-e48e48d8ba10.PNG" width="800"></div>
<div align=center>Figure 24 : Résultat final</div></div>
