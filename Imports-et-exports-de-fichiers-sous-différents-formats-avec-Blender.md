Dans ce tutoriel, nous allons utiliser quelques outils Blender et le Add-On BlenderGIS. 

# Les données nécessaires :

-	Fichier Shp bâtiments et terrain, 
-       GeoTiff et PRJ raster exportés de QGis

# Réglages :
## 1.	Réglage des vues 

Le pavé numérique est très pratique dans Blender pour régler facilement les vues. Sur les ordinateurs portables sans numpad, il est possible de l'émuler en utilisant Emulate Numpad selon le chéma suivant : Edit --> Préférence --> input --> Emulate Numpad 
<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103628406-3f643d80-4f3f-11eb-80c3-19e1be02e9e8.PNG" width="700">
<div align=center>Figure 1 : Emulation étape 1</div></div>

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103629192-4e97bb00-4f40-11eb-9ad7-37abbe90ac96.PNG" width="500">
<div align=center>Figure 2 : Emulation étape 2</div></div> 
  
## 2.	Ajout du plugin BlenderGIS (_cf. tuto BlenderGIS_)

## 3.	Import des fichiers shp avec BlenderGIS

Pour effectuer cette action, nous avons besoin d'une scène vide. Supprimez tous les objets de la scène de démarrage (Caméra, Cube et la lumière directionnelle). Pour cela, appuyez sur la touche [A] de votre clavier pour tout sélectionner --> clique droit sur cube + Delete

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103629197-4f305180-4f40-11eb-8a73-b12b9854f901.PNG" width="300">
<div align=center>Figure 3 : Suppression des objets</div></div>

On peut par la suite importer nos fichiers Shp : GIS --> Import --> Shapefile

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103629198-4f305180-4f40-11eb-881e-886f7d11a1f1.PNG" width="300">
<div align=center>Figure 4 : Import shp</div></div>


Pour chaque objet (REM, Lyon et Terrain), on va :
Supprimer les doubles sommets : 
-	Basculer en mode édition [Tab] ; 
-	Sélectionnez Tout [A] ; 
-	Supprimer les doubles [Barre d'espacement] ["Supprimer le double"] ;
Mise en cohérence des entités (elles doivent toujours pointer à l'extérieur des visages de la maille). Même s'il s'agit d'un outil automatique, les résultats sont généralement bien ; 
-	Sélectionnez l'objet [A] ; 
-	EDIT MODE [Tab] ; 
-	Mise en cohérence [CTRL + N (normales à l'extérieur) et [CRTL + SHIFT + N (normales Inside)] 

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103629199-4fc8e800-4f40-11eb-866c-769eba3d1ee7.PNG" width="500">
<div align=center>Figure 5 : Mise en cohérence</div></div>

## 4.	Import image raster 

GIS --> Import --> Georeferenced raster

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103629187-4d668e00-4f40-11eb-873f-e07e4b61ac8b.PNG" width="500">
<div align=center>Figure 6 : Import raster</div></div>

## 5.	Division des bâtiments

Il nous faut à présent diviser l’objet par partie libre (sur le modèle utilisé dans le tutoriel, il doit prendre environ 15 à 25 minutes) : 
-	Basculez en mode édition [Tab] ; 
-	Sélectionnez Tout [A] ; 
-	Séparer [P] ; 
-	By loose Parts ;

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103629191-4e97bb00-4f40-11eb-8ad1-12820f42b797.PNG" width="300">
<div align=center>Figure 7 : Division par pièces libres</div></div>

## 6.	Déplacement des objets sélectionnés (Lyon) sur différentes couches 

-	Sélectionnez les objets à déplacer à l'aide de la fenêtre de sélection [B] ou à l'aide du bouton "sélectionner pattern" dans le menu Select (partie inférieure de l'interface graphique) ; 
-	Les objets de la hiérarchie sur le côté droit de l'interface utilisateur ; 
-	Déplacer vers la couche [M] ; 
-	Sélectionnez la deuxième couche [deuxième carré gris] ; 

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103663043-f3ca8780-4f70-11eb-9c53-3eb5d2db6dec.PNG" width="300">
<div align=center>Figure 8 : Déplacements d'objets</div></div>

## 7.	Sauvegarde 

A cette étape il est important d’enregistrer notre projet --> Shift + Ctrl + S

## 8.	Division par partie libre

La division par partie libre fonctionne bien si les géométries sont simples (comme dans le couche de Lyon). Pour les géométries complexes, il est préférable de diviser manuellement les bâtiments par sélection :
-	en MODE ÉDITION [Tab] désélectionner le mode de découpage [deselect clipping mode]
-	sélectionnez un bâtiment [B] ;

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103663048-f4fbb480-4f70-11eb-9a57-8871706430de.PNG" width="500">
<div align=center>Figure 9 : Sélection de batiments</div></div>
 
-	Séparer [P] ; 
-	Separate by Selection; 
-	Changez les [normals] si nécessaire, dans certains cas nous devons le faire manuellement
-	Sélection par visages en mode édition [Tab] ; 
-	Appuyez sur [N] pour ouvrir l'onglet des propriétés et dans [Mesh Display] sélectionnez [Normals].

## 9.   Exporter les modèles (_exportation par nom_)

Pour sélectionner uniquement les objets portant le même nom, il faut 
-	Basculer en mode édition [Tab] ; 

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103663045-f4631e00-4f70-11eb-8762-0ee9b57a0ed9.PNG" width="500">
<div align=center>Figure 10 : Mode édition</div></div>

-	Désélectionnez tout en utilisant [A] ; 
-	Sélectionner un modèle dans la [Scene selection] en haut à droite de l'interface --> Lyon et REM
-	Puis, File --> Export --> Wavefront (.obj)

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103665038-3b521300-4f73-11eb-9297-50b0871b8aeb.PNG" width="200">
<div align=center>Figure 11 : Export au format Wavefront (.obj)</div></div>

_nb : Lors de l'export, nous devons utiliser "Objects as OBJ Groups" pour les bâtiments (Lyon et les couches REM), afin d'obtenir tous les bâtiments en tant qu'objets distincts_
