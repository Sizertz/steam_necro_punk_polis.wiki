This is the tech section.

# Lighting




# VFX

## Steam

Pour le rendu Final, au vues de l'influence Steampunk sur le projet, il semblait clair qu'il est nécessaire d'avoir au moins un effet de vapeur.
Et c'est l'occasion d'essayer le plugin Niagara, intégré de base avec la version 5 d'Unreal Engine 5.

Après quelques tests, et en réadaptant un des presets du plugin, je suis arrivé a une version satisfaisante d'un effet de fuite de vapeur éventuellement réutilisable.

![image](https://user-images.githubusercontent.com/23343501/169045928-7a56f2c8-1926-4bd0-908b-95c0993fa5c8.png)


Il ne reste plus qu'a chercher d'autres idées a tester, pour tenter d'ajouter un peu de dynamisme a une scène presque statique.

(Idées en vrac: sparks, flash of lighting, fog)


# Matériaux

Deux solutions trouvés pour assigner des textures a des assets:

## Les objets ont étés texturés

Dans le cas où un travail a été fait en amont sur substance Painter, il a fallut créer un matériaux simple, pouvant accueillir les textures que l'on importerai pour un asset.

### Le *Base Material*

J'ai donc créé un matériel assez simple récupérant des textures et les renvoyant dans les sorties.
Cependant, j'ai fait de ces textures des paramètres.

![image](https://user-images.githubusercontent.com/23343501/169030319-796bc14f-67d0-47cd-a1f5-6af90cc5debc.png)

### Les Instances

Il est maintenant possible de créer des Instances de ce *"Base Material"*...

![image](https://user-images.githubusercontent.com/23343501/169030975-c5cffc50-7860-4229-811d-c27b649d0907.png)


.. Et d'éditer ces instances pour leur assigner une texture différente.

![image](https://user-images.githubusercontent.com/23343501/169031285-33338d4e-4de1-4dee-8853-b97d68994684.png)


Cela permet de se simplifier la vie avec un unique Matériau, qui peut être modifié a la guise.
Les textures s'adaptent naturellement aux UVs des assets, c'est donc adaptable.

Il faut juste penser a aller éditer les objets depuis le *Content Browser* pour leur assigner l'Instance du materiau, et ainsi éviter d'avoir a le faire a chaque fois.

![image](https://user-images.githubusercontent.com/23343501/169034256-a302ea06-c2bb-4279-96bf-fd98ffbe16f0.png)


## Les matériaux Quixel Bridge

Dans l'*Unreal Engine 5* nous avons la chance d'avoir une intégration native de l'application *Bridge* de Quixel.
Cette application nous permet d’accéder a la bibliothèque d'assets ET de textures de *Megascan*.

![image](https://user-images.githubusercontent.com/23343501/169036237-f1242d6c-e0da-49c7-ab27-29004e042dbd.png)

De là, on peut télécharger une texture et l'ajouter a notre projet, simplement en cliquant sur télécharger, et ajouter.

![image](https://user-images.githubusercontent.com/23343501/169036769-5a3b3247-6573-48f4-a75e-0395eece6adf.png)    
![image](https://user-images.githubusercontent.com/23343501/169036833-888d5539-3ac6-490e-ab4c-8823596b9812.png)

C'est vraiment la méthode la plus simple d'ajouter un matériau de qualité a un environnent, le seul soucis étant que sur des grandes surface, il suffit de reculer un peu, pour remarquer immédiatement que la texture se répète.
Il existe un plugin, nous permettant de masquer cet effet, en changeant la disposition des textures: Il s'agit de OpenLand

https://www.unrealengine.com/marketplace/en-US/product/openland-customizable-landscape-auto-material

Il est payant, et avec un peu de temps, il serait possible de s'en passer, mais vu la taille du projet, si l'on doit se résoudre a utiliser des textures de la librairie Megascan, il vaudra mieux l'avoir a disposition.



# Rendu

Pour un rendu Cinématique, et par "cinématique" j'entends "proche d'un rendu caméra", il faut faire quelques ajustements dans Unreal.


## Le *framerate*

Une caméra filmant a 24 images/secondes, il serait pertinent d'avoir un rendu final en 24 *fps*.
Pour le paramétrer, il faudra penser a modifier les valeurs de *framerate* lors des rendus caméra.
Le "Réalisme" viendrait du **Motion Blur** qui serait ajouté, ce qui rapprocherai a une valeur de 0.5 dans Unreal, des caméra qui ont un shutter-angle de 180°.

## La taille du capteur 

L'idée serait de passer en 16:9 DSR sur notre caméra Unreal, Ce qui nous permet d'émuler un capteur grand format directement avec la caméra.
Ce faisant, le champs de vision de la caméra augment, et il faudra le réadapter en utilisant la *focal length*.

## La profondeur de champs

Il s'agit d'un *flou de profondeur*, définis par la taille d'ouverture de *l'aperture* de la camera.
Il permet de faire ressortir une zone en appliquant un flou progressif, selon la distance de la zone de focus.
Vu que notre plan est un paysage, sans objet a faire particulièrement ressortir, il ne serait pas pertinent d'en avoir un.
Cependant, ça peut rester un choix artistique, et il vaut mieux savoir l'utiliser, car il est influencé par la valeur de *focal length*.


# Global Post Process

Un élément indispensable a avoir dans une scène Unreal, le "Post Process Volume" est un objet permettant d’influencer tous les aspects de l'image, les plus importants étant: La luminosité, le contraste, plusieurs outil de colorimétrie, des filtres, et enfin les paramètres de calcul de lumière.

![image](https://user-images.githubusercontent.com/23343501/168490917-f5dccfb1-7b99-4339-8042-4b36fc11fc6a.png)

Il est la base d'une scène, et devras être paramétré dès le début!

## Luminosity:

Première décision, la luminosité ! Étant donné la nature du rendu final (un travelling léger de caméra), il n'es pas très utile d'avoir une luminosité adaptative, et donc, nous paramétrerons la luminosité manuellement.

![image](https://user-images.githubusercontent.com/23343501/168490853-ebfcbcba-5733-4375-b5f7-ec40f8e81a61.png)

## Other Color Grading:

Pour ce qui est du contraste, de la colorimétrie et autres filtres, ce seront des options que nous pourrons tenter de modifier, lorsque l'on passera au lighting de la scène, pour avoir un contrôle sur le rendu final.

![image](https://user-images.githubusercontent.com/23343501/168490890-7247b810-df41-4b29-bf69-3269dc684329.png)

## Global illumination

Cependant, le Post Process Volume nous permet de passer outre les paramètre de lighting de base de notre scène, en choisissant nos méthodes de calcul de "Global Illumination" et de "Réflexion", qui par défaut dans Unreal Engine 5 sont définis sur *Lumen*.

![image](https://user-images.githubusercontent.com/23343501/168491164-fea1d4be-1658-4a5b-9289-c965513e6418.png)

Il s'agit d'un choix assez important, qui peut avoir une influence drastique sur le rendu final. Il est très utile d'activer *Lumen* pour les Sources lumineuses qui ne seront **Movable**.

## Lighting Build

Enfin, pour terminer, il permet d'influencer les paramètres de "*Lighting build*", grâce a quelques paramètres supplémentaires.

![image](https://user-images.githubusercontent.com/23343501/168491393-fbcbf204-3520-4bb1-a4d1-25f020e0c1a2.png)


## Notes

L'objet *Post Process Volume* peut être définis comme étant Global, ce qui permet d'influencer les paramètres par **Level**. Cependant, si on ajoute un nouveau *Post Process Volume*, ce nouvel objet aura la priorité lorsque la caméra sera dans l'espace du volume.
*(peut être assez utile pour créer des effets)*

![image](https://user-images.githubusercontent.com/23343501/168491570-76b46a0b-be41-4ad4-8246-43b37a38d50f.png)


# Build

Ce qu'il est important à savoir c'est que l'action "*Build*" n'est efficace que sur les sources de lumières dites *Statiques* ou *Stationnaires*.


## Lightmass Importance Volume

Le *Lightmass Importance Volume* est un volume qui vas permettre de restreindre le **bake** a certaines zones des levels.
Il peut être trouvé dans *Create -> Volume -> Lightmass Importance Volume*

*Il est important de drag drop un volume pour qu'il apparaisse dans un level, cliquer dessus n'es pas suffisant*

## Lightmass Portal

Un Autre volume qui vas permettre de prioriser une certaine zone, pour que la plupars des rayons y soient dirigés (*influence la qualité du Build, pas le lighting en lui même*).
Il peut être trouvé dans *Create -> All Classes -> Lightmass Portal*

## Lightmass Settings
### World Settings 
Tout ce qui vas suivre se passe dans les ***World Settings***

Les paramètres importants pour augmenter la qualité du *Build*: 

**-Num Indirect Lighting Bounces** Quantité de rebonds permis par les rayons provenant des lumières de la scène 

**-Num Sky Lighting Bounces** Quantité de rebonds permis par les rayons provenant du SkyDome et SkyLight 

**-Static lighting Level Scale** *Très important !* Il s'agit de la taille des rayons lumineux 1 = 1 UE Unit, et le baisser augmentera la qualité globale, au détriment du temps de calcul. 

**-Indirect Lighting Quality** la qualité Globale du build 

![image](https://user-images.githubusercontent.com/23343501/168588453-7ba7ff22-9d71-422a-b4b6-152494d92096.png)

## Lightmass Density

La résolution de nos ombres

Chaque objet de notre scène a une texture qui lui sera associé pour le calcul des ombres, et il est donc possible d'augmenter la résolution de notre texture pour augmenter la qualité du Build.

Il est possible de visualiser ça grâce au mode de vu *Lighting Density* dans le viewport. 

![image](https://user-images.githubusercontent.com/23343501/168589048-e5dec229-a974-4953-a7be-7fd102912eb2.png)

Tout ce qui apparaitra en rouge aura une qualité très haute (voir trop haute, et tout ce qui sera en bleu, risque de créer des artefacts **MOCHES**).

![image](https://user-images.githubusercontent.com/23343501/168589825-5894b579-7e9a-4c2e-8884-59f34eca858a.png)

Comme dis précédemment, c'est un réglage qui se fait **par objet**, il faut donc aller dans les paramètres *Lighting* de chaque objet pour manuellement augmenter la résolution là où ce sera nécessaire.

*(il vaut mieux travailler avec des puissances de 2)*

![image](https://user-images.githubusercontent.com/23343501/168590400-3d178d25-015a-4fc2-8ec1-733ad076eeab.png)

## Reflexion Capture

Lorsque l'on Build, les réflexions de nos objets sont calculés sellons une projection du monde autour de nous.
Le soucis étant que si on se place dans une caverne et que les objets au sol réfléchissent les lumières du ciel, ça ne semble pas très approprié.

**Introducing "Reflexion Capture"**, un objet qui créé une nouvelle carte de réflexion basé sur la projection autour d'elle.

Par défaut, tous les objets proche de cette *Reflexion Capture* seront influencés par cette dernière.