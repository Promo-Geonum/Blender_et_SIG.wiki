Dans ce tutoriel, nous verrons comment il est possible d'importer des données du modèle CityGML dans Blender. Nous verrons également les réflexes à adopter pour que l'import s'effectue sans complications majeures.

### Les données :

Les données utilisées pour ce tutoriel sont disponibles ici : https://www.cityjson.org/datasets/#datasets-converted-from-citygml 
Il s'agit des données de la ville de Vienne dont la validité des bâtiments est de 98,5% et le détail des bâtiments est en LoD2.

# Installation du plugin

1. Téléchargez le référentiel au format zip  via l'onglet code. Le fichier se nomme "Import_CityGML-master".

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103701417-4bcfb100-4fa6-11eb-8013-431fea426941.PNG" width="600">
<div align=center>Figure 1 : Téléchargement du plugin</div></div>

2. Lancer Blender et allez à Edit > Preferences > Add-ons et appuyez sur Install

3. Sélectionnez le ZIP téléchargé et appuyez sur Install Add-on from File....

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103701418-4c684780-4fa6-11eb-870b-35469bd2c60a.PNG" width="500">
<div align=center>Figure 2 : Installation du plugin</div></div>

4. Activez le plugin depuis la liste, en cochant la case vide à côté du nom de l'add-on. (Facultatif: s'il s'agit d'une mise à jour, décochez et cochez à nouveau le plugin pour le recharger!)

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103701420-4d00de00-4fa6-11eb-9758-b2e7e8d80b19.PNG" width="500">
<div align=center>Figure 3 : Activation du plugin</div></div>

# Définition du point d'origine d'importation

Une fois le plugin installé, il y a quelques étapes intermédiaires avant d'importer nos données. En effet, les objets importés sont situés en 0,0,0 (leur origine) mais les points de maillage peuvent être par exemple x = 12342222, y = 23343322, z = 23. Les modèles de villes peuvent être énormes. C'est la raison pour laquelle il y a des problèmes dans Blender avec l'affichage de la géométrie. Cela induit des problèmes de zoom, de rotation, d'ombres, de coupure de vue, etc. Nous devons donc définir un point d'origine.

## 1. Point d'origine

Les fichiers CityGML sont lisibles dans Notepad (Notepad ++ est bien meilleur, en particulier pour les très gros fichiers texte). Nous pouvons trouver des séries de coordonnées entre les balises. Pour cela il nous faut rechercher dans le script la balise _gml:posList _ou _gml:pos_

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103701423-4d00de00-4fa6-11eb-97d0-4719efadac9c.PNG" width="800">
<div align=center>Figure 4 : Identification des coordonnées</div></div>

Au regard de la série de coordonnées que nous observons à l'aide de Notepad++ nous pourrions définir le point d'origine d'importation x = 1400, y = 340000, z = 0

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103701425-4d00de00-4fa6-11eb-88f2-04e1144c5cf2.PNG" width="500">
<div align=center>Figure 5 : Point d'origine d'importation</div></div>

## 2. Import de l'échelle

Nous pouvons mettre à l'échelle toute la géométrie importée pour être plus proche de l'origine mondiale.

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103701426-4d997480-4fa6-11eb-940e-c1c6cd8ca275.PNG" width="500">
<div align=center>Figure 6 : Import d'échelle</div></div>

## 3. Recalculer les clips de vue

Si vous travaillez sur de gros objets, il serait intéressant de changer les clips de vue. Les options peuvent recalculer ces clips en fonction de la taille des objets.

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103701429-4e320b00-4fa6-11eb-995b-aeda8415a43e.PNG" width="500">
<div align=center>Figure 7 : recalcul des des clips de vue</div></div>

# Import du fichier

Une fois les étapes précédentes effectuées, on peut aisément importer notre fichier en cliquant sur "pick an xml file(s)

<div align=center>
<img src="https://user-images.githubusercontent.com/65822880/103701442-512cfb80-4fa6-11eb-9371-e135e85d9ced.PNG" width="700">
<div align=center>Figure 8 : Import du ficher</div></div>

_NB : Il peut arriver que les polygones aient des trous une fois importés. Les polygones dans CityGML peuvent être créés par deux (ou plus) anneaux. Dans ce cas, la bague intérieure est interprétée comme vide et est soustraite de la bague extérieure. https://en.wiki.quality.sig3d.org/index.php/Modeling_Guide_for_3D_Objects_-_Part_1:_Basics_(Rules_for_Validating_GML_Geometries_in_CityGML)#gml:Polygon_