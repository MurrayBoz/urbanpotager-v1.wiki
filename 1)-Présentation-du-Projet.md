# UrbanPotager
UrbanPotager - Potager d'Intétrieur Automatisé et Inteligent

##Présentation du Projet UrbanPotager
![image presentation](http://doc.faclab.org/wp-content/uploads/2015/01/Banner-1024x398.png)

L’Urban Potager est un projet de jardin d’intérieur automatisé et open-source, développé par UrbanaPlant en partenariat avec le FacLab.

L’objectif de concevoir et développer un micro-jardin compact. Celui-ci pourra être installé dans tout type de logements, même sans surface cultivable (jardin, terrasse, balcon) et quelque soit son exposition au soleil.

###Fonctionnalités
![image fonctionnalités](http://doc.faclab.org/wp-content/uploads/2015/01/Presentation-UrbanPotager3-1024x713.png)
L’Urban Potager a pour objectif d’aider au maximum le cultivateur urbain à prendre de soin de ses plantes. Voici donc la liste des principales fonctionnalités :

* Possibilité de cultiver toute l’année 4 petites plantes aromatiques en hydro-culture, à partir de graines ou de boutures.
* Gestion des cycles de lumière, par un contrôle de l’éclairage piloté par minuteur, tout en favorisant l’éclairage naturel
* Gestion de l’irrigation sur la base de cycles prédéfinis
* Affichage d’une alerte en cas de faible niveau d’eau, et indication sur le volume d’eau à ajouter.
* Affichage des données du potager sur écran LCD (température, humidité, luminosité, heure, durée avant prochain cycle d’irrigation)

###Choix Techniques

####Irrigation
J’ai choisi d’intégrer un système hydroponique (culture en substrat neutre, et arrosage par dessous) pour sa simplicité de mise en œuvre, sa faible maintenance et son efficacité.

####Eclairage
Après avoir étudier et tester différentes options (lampes éco, ampoule CFL, néons T5, LED, etc…) mon choix s’est porté sur une barre de LED 12v bon marché, proposant un spectre adéquat à la croissance de plantes aromatiques (6400K) et de puissance lumineuse correcte (>1000 lumens)

####Contrôleur
J’ai choisi d’utiliser un Arduino et des capteurs compatibles pour la facilité de mise en œuvre, sa documentation et son faible coût.

###Liste du Matériel
La liste du matériel nécessaire est disponible au téléchargement ici: [MicroEdition_v3-Parts-List.xls ](http://www.urbanpotager.com/wp-content/uploads/2015/02/MicroEdition_v3-Parts-List.xls)

La liste du matériel est également disponible ici , sur github: <https://github.com/UrbanaPlant/urbanpotager/blob/master/object/List.xls>