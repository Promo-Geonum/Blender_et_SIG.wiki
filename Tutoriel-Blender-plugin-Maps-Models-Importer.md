# **Tutoriel pour récupérer un fond de map3D via GoogleMap et l’importer dans Blender**

Maps Models Importer est un plugin Blender qui permet d’importer une vue 3D google maps dans Blender. Dans ce tutoriel, nous verrons comment capturer une vue google maps, l’importer dans Blender et la retravailler pour la rendre propre avant de l’exporter au format FBX.

## Étape 1 : téléchargement du plugin, de google chrome et de RenderDoc.

Téléchargez Maps Models Importer à cette adresse : https://github.com/eliemichel/MapsModelsImporter/releases

Différentes versions s’offrent à vous, chacune ayant ses spécificités notamment dans les versions de logiciels requis pour faire fonctionner le plugin. J’ai utilisé dans cette démonstration la version 0.3.5.

Téléchargez google chrome à cette adresse : https://www.google.com/intl/fr_fr/chrome

Faites une installation standard du programme.

Téléchargez la version de RenderDoc qui correspond à votre plugin Maps Models Importer à cette adresse : https://renderdoc.org/builds

Faites une installation standard du programme.

## Étape 2 : importer le plugin dans Blender.

Dans les préférences de Blender, il faut installer le plugin via « éditer » --> « préférence » --> « add-ons » --> « install » --> clic gauche sur le fichier contenant le plugin --> « install add-on ».

Une fois installer il faut la cocher le plugin :

<div align=center><img width="800" alt="img1" src="https://user-images.githubusercontent.com/57360765/102357103-4afebd00-3fae-11eb-827c-9b0cc2021bac.png"></div>

<div align=center>Figure 1 : Cocher plugin</div>


## Étape 3 : créer un raccourci Google chrome paramétré en mode développer.

Allez dans les dossiers du programme Google chrome (ex : C:\Program Files\Google\Chrome\Application).
Créez un raccourci de l’exe Google chrome --> clic droit sur l’exe --> créer un raccourci (il se crée sur votre bureau).
Cliquez sur le raccourci --> « propriétés » --> modifiez la cible en mettant : « C:\Windows\System32\cmd.exe /c "SET RENDERDOC_HOOK_EGL=0 && START "" ^"C:\Program Files\Google\Chrome\Application\chrome.exe^" --disable-gpu-sandbox --gpu-startup-dialog" ».
Le debug mode est activé.

## Étape 4 : paramétrer RenderDoc et capturer la vue 3D.

Cliquez sur le raccourci google chrome paramétré en mode développer et un message apparait :

<div align=center><img width="300" alt="img2" src="https://user-images.githubusercontent.com/57360765/102357266-7386b700-3fae-11eb-8248-82188f068ec4.png"></div>

<div align=center>Figure 2 : Fenêtre pop-up chrome</div>

Ce message indique que le raccourcis est fonctionnel.
Copiez le nombre de la fenêtre et collez le dans RenderDoc. Pour cela, allez dans « file » --> « inject into process » --> copier le dans l’espace process.

<div align=center><img width="350" alt="img3" src="https://user-images.githubusercontent.com/57360765/102357287-77b2d480-3fae-11eb-85d7-12155774940e.png"></div>

<div align=center>Figure 3 : Fenêtre process</div>

Cliquez sur « chrome.exe » puis sur « inject ».
Si l’ensemble des étapes ont été réalisé correctement, vous devez avoir le statut suivant :


<div align=center><img width="400" alt="img4" src="https://user-images.githubusercontent.com/57360765/102357327-7d101f00-3fae-11eb-9d59-d2c7330b1904.png"></div>

<div align=center>Figure 4 : Fenêtre statut</div>

Retournez sur google chrome. Appuyez sur le ok de la fenêtre pop-up (cf. figure 2). Google chrome affiche une page en debug mode.
Sur cette page recherchez google maps. Dans google maps, choisissez le lieu qui vous intéresse.
Passez en mode 3D, et orientez la vue. Dans notre exemple, je choisi le château de Carcassonne.


<div align=center><img width="800" alt="img5" src="https://user-images.githubusercontent.com/57360765/102357357-813c3c80-3fae-11eb-8046-c5ff664b6181.jpeg"></div>

<div align=center>Figure 5 : Vue plongée sur le château de Carcassonne</div>

Retournez dans RenderDoc, et cliquez sur « capture frame immediately ». Remuez un peu votre vue google maps avec le curseur.
Sauvegardez votre prise de vue 3D en cliquant sur le bouton « save » dans RenderDoc.

<div align=center><img width="400" alt="img6" src="https://user-images.githubusercontent.com/57360765/102357374-86998700-3fae-11eb-91f1-38771af2b832.png"></div>

<div align=center>Figure 6 : Sauvegarde de la vue google maps</div>

## Étape 5 : ouverture de la vue 3D dans Blender.
Ouvrez le ficher dans Blender en faisant : « fichier » --> « importer » --> « google maps capture » --> sélectionnez le fichier au format « .rdc » que vous avez créé précédemment.
Le cube présent par défaut dans Blender est supprimable. Cliquez dessus et en appuyez sur la touche supp du clavier.
Vous devez avoir quelque chose comme ceci :

<div align=center><img width="800" alt="img7" src="https://user-images.githubusercontent.com/57360765/102357396-8bf6d180-3fae-11eb-83fd-6faef68d877d.png"></div>

<div align=center>Figure 7 : Vue 3D du château de Carcassonne</div>

Ajoutez la texture de votre capture 3D en cliquant sur « Ombrage de vue ».

<div align=center><img width="800" alt="img8" src="https://user-images.githubusercontent.com/57360765/102357408-9022ef00-3fae-11eb-9604-8d0d5bcaaf5f.png"></div>

<div align=center>Figure 8 : Ajout de la texture</div>

Le résultat doit être le suivant :

<div align=center><img width="800" alt="img9" src="https://user-images.githubusercontent.com/57360765/102357427-9749fd00-3fae-11eb-86ca-30b780abf5db.png"></div>

<div align=center>Figure 9 : Vue 3D avec texture</div>

## Étape 6 : nettoyage de la donnée.
Notre objet 3D est composé d’un ensemble de petites tuiles non homogènes.

<div align=center><img width="400" alt="img10" src="https://user-images.githubusercontent.com/57360765/102357453-9d3fde00-3fae-11eb-9e87-5bc94b4a0581.png"></div>

<div align=center>Figure 10 : Vue 3D tuiles</div>

Nous allons voir comment uniformiser ces tuiles pour en former plus qu’une.
Dans Blender : cliquez sur « collection » --> « Sélectionnez objets » (cf. figure 11)

<div align=center><img width="800" alt="img1" src="https://user-images.githubusercontent.com/57360765/102357470-a466ec00-3fae-11eb-8eb0-54e290a3d38a.jpeg"></div>

<div align=center>Figure 11 : Sélection de l’ensemble de l’objet</div>

Faites contrôle + J pour joindre ces tuiles. 
Appuyez sur la touche « tab » pour passer en mode Edition.

<div align=center><img width="700" alt="img1" src="https://user-images.githubusercontent.com/57360765/102357487-a92ba000-3fae-11eb-9a19-7df0e7b22468.jpeg"></div>

<div align=center>Figure 12 : Mode édition activé</div>

Faites un clic droit sur l’objet --> « fusionner vertices » --> « by distance ».
Quittez le mode édition en appuyant sur la touche « tab ».
Le résultat est le suivant :

<div align=center><img width="800" alt="img1" src="https://user-images.githubusercontent.com/57360765/102357507-af218100-3fae-11eb-9a82-c28d8a9453aa.png"></div>

<div align=center>Figure 13 : Objet 3D sans texture</div>

<div align=center><img width="800" alt="img1" src="https://user-images.githubusercontent.com/57360765/102357573-c19bba80-3fae-11eb-970b-5e20777abd84.png"></div>

<div align=center>Figure 14 : Objet 3D avec texture</div>

## Étape 7 : exporter en FBX.
Dans Blender : « fichier » --> « exporter » --> « FBX ».