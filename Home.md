# Sommaire
1. [Imprimante 3D - Qu'est-ce que c'est ?](#imprimante-3d---quest-ce-que-cest-)
1. [Avant d'acheter une imprimante 3D](#avant-dacheter-une-imprimante-3d)
1. [Les logiciels pour imprimante 3D](#les-logiciels-pour-imprimante-3d)
1. [Pour démarrer avec votre PrintrBot](#pour-d%C3%A9marrer-avec-votre-printrbot)
1. [Les différents filaments - Températures et calcul poids-longueur](#les-diff%C3%A9rents-filaments)
1. [Les upgrades printrbot possibles](#les-upgrades-printrbot-possibles)
1. [Bonnes pratiques](#best-practices---liens)
1. [Quelques astuces concrètes](#quelques-astuces-concr%C3%A8tes)
1. [Créer vos fichiers 3D](#cr%C3%A9er-vos-fichiers-3d)
1. [Références et sites d'objets 3D](#r%C3%A9f%C3%A9rences)

# Imprimante 3D - Qu'est-ce que c'est ?

Nous avons testé :
* une PrintrBot simple en métal avec plateau chauffant ; [Lien vers le site constructeur](http://printrbot.com/product-category/3d-printers/simple-metal/)
* une PrintrBot Plus en métal avec plateau chauffant que nous utilisons avec Octoprint sur une Raspberry Pi 3 et avons changer le firmware Marlin par Klipper qui permet d'augmenter les vitesses d'impression.

et voici ci-dessous toutes les informations que nous avons pu récolter au fur et à mesure de nos tests.


# Nous utilisons actuellement un serveur Octoprint avec Klipper
 * Et [une Raspberry pi 3 pour héberger octoprint et klipper](Serveur-3D-avec-RPI)




# Les logiciels pour imprimante 3D


## Octoprint (also using a Raspberry Pi)
* Download : http://octoprint.org/
* Tutoriaux : http://www.tested.com/tech/3d-printing/464412-setting-3d-print-server-printrbot-simple-metal-using-octopi/

## Simplify3D (payant)
* Download : https://www.simplify3d.com/
* Définition des paramètres : http://jinschoi.github.io/simplify3d-docs
* Tutoriaux : https://www.simplify3d.com/support/tutorials/ 
* Quelques avantages
 * Extruder multiplier; extruder width; 
 * Coast at end : permet de stopper l'extrusion pour enlever la pression de la buse
 * Retraction vertical lift
 * First layer settings (height, Width, Speed)
 * Optimize start points
 * Support
 * [horizontal size compensation](https://forum.simplify3d.com/viewtopic.php?f=8&t=2042) : permet d'adapter la tolérance entre les éléments à imprimer
 * [Multi part printing](https://www.simplify3d.com/support/tutorials/multi-part-printing/)
 * Bridging specific settings 
 * Le mode d'impression "vase" : Layer > Single outline corkscrew printing mode

## Autre logiciels testés précédemment
### Cura (gratuit)
* Download : [cura-software](https://ultimaker.com/en/products/cura-software)
* Guide en français : [Guide de démarrage PrintrBot simple](http://bulbzone.net/guide-de-demarrage-printrbot-simple/)
* Guide en anglais : [wiki.ultimaker.com](http://wiki.ultimaker.com/Cura)

### Repetier (gratuit)
* Download : http://www.repetier.com/downloads/
* Tutoriaux : http://www.repetier.com/tutorials/

### Repetier server ([also using a Raspberry Pi](Serveur-3D-avec-RPI) (version armel)
* Download : https://www.repetier-server.com/download-repetier-server/
* Tutoriaux : [Créer un serveur d'impression 3D](Serveur-3D-avec-RPI)

# Pour démarrer avec PrintrBot
* Getting Started Guide 
(https://github.com/Printrbot/)
(https://reprap.org/wiki/Printrboard)

* Printrbot Simple Metal (Model 1403) 
* Printrbot Metal Plus (Model 1504)



# Les différents filaments
## Les types de filaments
* **PLA**, issu d'amidon de maïs, présente l'avantage d'être biodégradable, c'est un bioplastique.
 * **PLA phosphorescent (Glow-in-the-Dark)** : matériau phosphorescent
 * **PLA Photochromatique** : les couleurs changent lorsque l’objet est exposé à la lumière UV, comme la lumière du soleil
 * **PLA étincelle (Sparky)** : filament contenant des paillettes
 * **PLA + PHA** : Le PHA, polyhydroxyalcanoate, est, comme le PLA, un bio-polyester, de sorte que le mélange reste 100% biodégradable, il améliore la robustesse du PLA
 * **PLA + fibre de carbon** : PLA mélangé avec 15% de fibres de carbone. Il est conçu pour imprimer des pièces ultra-rigides, légères et solides (ColorFabb XT-CF20)
 * **PLA + bois**
 * **PLA + bambou**
 * **PLA + Brique** 
* **ABS**, acrylonitrile butadiène styrène ou ABS est un polymère thermoplastique présentant une bonne tenue aux chocs, relativement rigide, léger et pouvant être moulé.
* Spéciaux
  * **Ninjaflex TPE (élastomère thermoplastique)**, très souple, les impressions 3D en TPE peuvent facilement être pliées, elles reviendront à leur forme initiale.
 * **PETG** TODO

Une liste plus complète est disponible ici : [Choisir son filament](http://www.additiverse.com/actualites/2015-01-18/comment-choisir-son-filament-pour-son-imprimante-3d)

## Les températures

Type de filament | Couleur | Température recommendée | Plage de température | Caractéristiques 
------------ | ------------- | ------------- | ------------- | ------------- 
**PLA** | Noir | 195c | 190c - 210c | -
**PLA** | Autres couleurs | 210c | 205c - 220c | -
**PLA Glow-in-the-Dark** | Bleu| 190c | 185c - 205c | -
[**PLA + PHA**](http://colorfabb.com/pla-pha) | Toutes couleurs | 190c | 190c - 210c | Vitesse d’impression: 40 - 100 mm/s ; Température plateau chauffant: 50-60C 
[**PLA + fibre de carbon**](http://colorfabb.com/xt-cf20) | Noir | 245c | 240c - 260c | - 
[**TPE Ninjaflex Semiflex**](http://bulbzone.net/boutique/filament/3852/) | Noir "Midnight" | 215c | 210 - 225c | Vitesse d’impression : 30 mm/s ; Température plateau chauffant: 20-50C 
**PETG** : TODO

## Calcul poids-longueur
_[Référence et calcul de votre longueur restante](http://www.filimprimante3d.fr/content/10-longueur-des-filaments)_

* Bobine 500g PLA 1.75 mm  : 175 mètres
* Bobine 500g ABS 1.75 mm  : 205 mètres
* Bobine 500g Flex 1.75 mm : 182 mètres

# Les upgrades PrintrBot possibles
## Quelques pièces importantes pour optimiser votre PrintrBot Simple Metal

* Améliorer la ventilation sans refroidir la buse d'impression
 * [Cooling fan - Intake Velocity Stack!](http://www.thingiverse.com/thing:607836)
 * [Improved Printrbot Fan Duct](http://www.thingiverse.com/thing:356001) ([Attention version corrigée ici, voir les commentaires](http://hmfpa.org/file/perm/ShroudModified.STL))

<img src="http://thingiverse-production-new.s3.amazonaws.com/renders/12/51/63/54/e1/Zoom_preview_featured.jpg" width="100">
<img src="http://thingiverse-production-new.s3.amazonaws.com/renders/10/c5/5e/05/41/DSC07722_preview_featured.jpg" width="100">

* Des pieds flexibles pour minimiser le bruit
 * [PrintrBot Simple Metal Small Feet (PLA)](http://www.thingiverse.com/thing:332578)
_Attention: le poids de la bobine à tendance à les écraser_
 * [Printrbot Simple Metal - Ninjaflex Feet](http://www.thingiverse.com/thing:591030)

<img src="http://thingiverse-production-new.s3.amazonaws.com/renders/7d/cb/ca/e8/3b/20140515IMG_3955_preview_featured.jpg" width="100">
<img src="http://thingiverse-production-new.s3.amazonaws.com/renders/e8/9b/cd/13/61/IMG_20141212_195721261_preview_featured.jpg" width="100">

* Tenir les cables
 * [Printrbot Cable Straps](http://www.thingiverse.com/thing:356011)

<img src="http://thingiverse-production-new.s3.amazonaws.com/renders/a2/61/24/c9/ce/pb_pla2_preview_featured.jpg" width="100">

* Imprimer en NinjaFlex
 * [PrintrBot Metal NinjaFlex adapter](http://www.thingiverse.com/thing:439617)
 * [Guide For Ninjaflex on printrbot simple (1405)](http://www.thingiverse.com/thing:422289)

<img src="http://thingiverse-production-new.s3.amazonaws.com/renders/63/0b/cf/79/8b/IMG_20140824_181935327_preview_featured.jpg" width="100">
<img src="http://thingiverse-production-new.s3.amazonaws.com/renders/4d/85/84/38/6b/IMG_20150109_213524_preview_featured.jpg" width="100">

* Support de bobine situé en bas (pour éviter les tremblements avec un poids en hauteur, merci Bulbzone ;)
 * [Spool Holder for Printrbot Simple Metal](https://www.youmagine.com/designs/spool-holder-for-printrbot-simple-metal)

<img src="https://d36c0vbvwjb9cx.cloudfront.net/uploads/image/file/66141/small_photo_3.JPG" width="100">

## Upgrade matériel
* [Utiliser le plateau Zebra](http://bulbzone.net/tutos/guide-dutilisation-du-plateau-zebra/)
* Agrandir l'axe X : [http://printrbot.com/shop/simple-x-axis-upgrade/](http://printrbot.com/shop/simple-x-axis-upgrade/)
* Agrandir l'axe Y : [http://printrbot.com/shop/play-y-axis-upgrade-heated-bed-optional/](http://printrbot.com/shop/play-y-axis-upgrade-heated-bed-optional/)
* Agrandir l'axe Z : [http://printrbot.com/shop/simple-super-z-upgrade/](http://printrbot.com/shop/simple-super-z-upgrade/)
* Embouts de diamètre différents : [http://printrbot.com/shop/tip-6-pack/](http://printrbot.com/shop/tip-6-pack/)

# Quelques explications utiles

 * [configs Printrbot](https://docs.google.com/spreadsheets/d/1FntcZTm4M7FzUf9ej9DEmRYf1LaH76J8TU3VzK3Ox8g/pubhtml
```
Plus 1504 MARLIN Config

echo:Steps per unit:
echo: M92 X80.00 Y80.00 Z2020.00 E96.00
echo:Maximum feedrates (mm/s):
echo: M203 X100.00 Y100.00 Z5.00 E14.00
echo:Maximum Acceleration (mm/s2):	
echo: M201 X2000 Y2000 Z30 E10000
echo:Acceleration: S=acceleration, T=retract acceleration
echo: M204 S3000.00 T3000.00
echo:Advanced variables: S=Min feedrate (mm/s), T=Min travel feedrate (mm/s), B=minimum segment time (ms), X=maximum XY jerk (mm/s), Z=maximum Z jerk (mm/s), E=maximum E jerk (mm/s)
echo: M205 S0.00 T0.00 B20000 X20.00 Z0.40 E5.00
echo:Home offset (mm):
echo: M206 X0.00 Y0.00 Z0.00
echo:PID settings:
echo: M301 P22.20 I1.08 D114.00
echo:Min position (mm):
echo: M210 X0.00 Y0.00 Z0.00
echo:Max position (mm):
echo: M211 X250.00 Y250.00 Z265.00	
echo:Bed probe offset (mm):
echo: M212 X20.00 Y0.00 Z0.00
```

```
Simple 1403 MARLIN Config

echo:Steps per unit:
M92 X80.00 Y80.00 Z2020.00 E96.00
echo:Maximum feedrates (mm/s):
echo: M203 X125.00 Y125.00 Z5.00 E14.00
echo:Maximum Acceleration (mm/s2):
echo: M201 X2000 Y2000 Z30 E10000
echo:Acceleration: S=acceleration, T=retract acceleration
echo: M204 S3000.00 T3000.00
echo:Advanced variables: S=Min feedrate (mm/s), T=Min travel feedrate (mm/s), B=minimum segment time (ms), X=maximum XY jerk (mm/s), Z=maximum Z jerk (mm/s), E=maximum E jerk (mm/s)	
echo: M205 S0.00 T0.00 B20000 X20.00 Z0.40 E5.00
echo:Home offset (mm):
echo: M206 X0.00 Y0.00 Z0.00
echo:PID settings:
echo: M301 P22.20 I1.08 D114.00
echo:Min position (mm):
echo: M210 X0.00 Y0.00 Z0.00
echo:Max position (mm):
echo: M211 X152.40 Y152.40 Z152.40
echo:Bed probe offset (mm):
echo: M212 X10.00 Y0.00 Z0.00	
```



TODO
auto leveling
start end gcode
Horizontal Size Compensation

# Best practices - liens
* [https://www.simplify3d.com/support/print-quality-troubleshooting/](https://www.simplify3d.com/support/print-quality-troubleshooting/)
* [how-to-succeed-when-printing-in-pla](http://www.matterhackers.com/articles/how-to-succeed-when-printing-in-pla)
* [30-getting-better-prints](http://support.3dverkstan.se/article/30-getting-better-prints)
* [Réussir la première couche](https://www.simplify3d.com/support/tutorials/perfecting-the-first-layer/)


# Quelques astuces concrètes
* Toujours effectuer une origine (home) de tous les axes (X Y Z) à chaque démarrage. Ceci peut être ajouté dans le gcode de démarrage (start gcode), ainsi qu'ajouter un ajustement du plateau sur 3 points (auto bed leveling/compensation with G29).

Voici un exemple:

```
G28 X0 Y0 Z0; home X, Y and Z axes

G29 ; auto bed leveling

G1 Z10 F1200; 
G1 X120 Y5 Z0.3 F1200; remove extra 
G92 E0; reset extrusion distance
G1 E8;
G92 E0; reset extrusion distance
G1 E-2; retract
```

# Comment lisser les pièces ?

 * Heliox - Comment lisser des impressions 3D en PLA ? (https://www.youtube.com/watch?v=0oXsnx59KO0)
 * Heliox - Lisser ses impressions 3D à l'acétone. Résultat magnifique ! (https://www.youtube.com/watch?v=jkiiuZFGavs)

# Créer vos fichiers 3D

* [Autodesk Fusion 360](Autodesk-Fusion-360)
* [Meshmixer](http://www.meshmixer.com/)
* [Autodesk 123Design](http://www.123dapp.com/design)

# Références 
## vers les sites d'objets 3D (fichiers stl)
* [thingiverse](http://www.thingiverse.com/)
* [cults3d](https://cults3d.com/)
* [youmagine](https://www.youmagine.com/)
* [pinshape](https://pinshape.com/)
* [cubehero](https://cubehero.com/)
* [fabster](http://www.fabster.com/)
* [grabcad (avec sources)](https://grabcad.com (avec source))

## Autres
* [Aide pour github wiki](https://guides.github.com/features/mastering-markdown/)
* [Comment-choisir-son-filament-pour-son-imprimante-3d](http://www.additiverse.com/actualites/2015-01-18/comment-choisir-son-filament-pour-son-imprimante-3d)
* [Marlin Wiki G-Code reference](http://reprap.org/wiki/G-code)