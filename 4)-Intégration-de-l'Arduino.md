Intégration de l'Arduino

La partie Arduino va permettre de contrôler notre potager, et de nous donner des indications sur son environnement :

* Température ambiante
* Humidité ambiante
* Niveau de luminosité
* Prochain cycle d’irrigation

Le montage permettra également de piloter :

* La pompe à eau, en fonction d’un cycle prédéfini (20 secondes, toutes les 20mn)
* La lampe LED, en fonction de la luminosité ambiante et d’un cycle prédéfini (de 7h00 à 23h00)
* Un écran LCD, qui fournira visuellement des indications à l’utilisateur

Description des différents affichages :

![](http://doc.faclab.org/wp-content/uploads/2015/01/LCD-Screens.png)

###Installation de l’Arduino et de ses composants  
Afin de représenter au mieux le schéma de notre projet Arduino, j’ai utilisé l’outil de modélisation [Fritzing](http://fritzing.org/home/) (gratuit). Ce logiciel contient la plupart des principaux types d’Arduino, mais également une bibliothèque de composants permettant de modéliser facilement vos projets.

![](http://doc.faclab.org/wp-content/uploads/2015/01/MicroEdition-v3-1024x637.png)

Les fichiers sont disponibles en téléchargement ici : [MicroEdition_v3-Fritzing.zip](http://www.urbanpotager.com/wp-content/uploads/2015/01/MicroEdition_v3-Fritzing.zip)

Ils sont également disponible [sur github](https://github.com/UrbanaPlant/urbanpotager/tree/master/object/UrbanPotager%20-%20MicroEdition%20-%20v3/Arduino/Elec).

###Téléversement du code Arduino
Dans un premier temps, récupérer la dernière version du code source pour l’Arduino, disponible en téléchargement ici : [MicroEdition_v3-Arduino.zip](http://www.urbanpotager.com/wp-content/uploads/2015/01/MicroEdition_v3-Arduino.zip)

Téléchargez et installez les librairies nécessaires au bon fonctionnement du programme Arduino dans le répertoire `librairies` de votre Arduino IDE : [MicroEdition_v3-Arduino-Lib.zip](http://www.urbanpotager.com/wp-content/uploads/2015/02/MicroEdition_v3-Arduino-Lib.zip)

Les [librairies](https://github.com/UrbanaPlant/urbanpotager/tree/master/object/UrbanPotager%20-%20MicroEdition%20-%20v3/Arduino/libraries) et le [code](https://github.com/UrbanaPlant/urbanpotager/tree/master/object/UrbanPotager%20-%20MicroEdition%20-%20v3/Arduino/UrbanPotager) se trouvent également sur github.

Lancez votre Arduino IDE sur votre ordinateur, puis sélectionnez `Arduino UNO` comme type de carte, puis le bon port de communication (en général, `tty.usbserial-XXXXXX` sur un Mac et `COM X` sur PC). Ensuite, ouvrez le fichier `MicroEdition_v3.ino`

> **Attention** 
Lors du premier téléversement du programme, il faudra activer la ligne suivante dans la fonction « void setup() » afin d’initialiser l’horloge temps réelle avec l’horloge de votre ordinateur: 

	RTC.adjust(DateTime(__DATE__, __TIME__));
	
> Ensuite, remettez-là en commentaire, puis téléversez à nouveau le programme. 

Une fois le programme chargé, vous devriez voir apparaitre sur l’écran LCD les informations présentées précédemment, ainsi que l’heure.

###Modification des paramètres
Les paramètres par défaut, définis dans le programme sont les suivants :

* Interrogation des capteurs : toutes les 5 secondes
* Délais entre 2 cycles d’irrigation : 20 minutes
* Durée d’un cycle d’irrigation : 20 secondes
* Heure de démarrage de la lumière (jour) : 07h00 
* Heure d’extinction de la lumière (nuit) : 23h00
* Niveau de luminosité naturelle (*) : 90%

>  (*) La lumière artificielle se déclenchera si la luminosité ambiante se trouve en dessous de ce niveau (définit après quelques tests), et si le potager est dans un cycle de journée.

###Connexion de l’alimentation 12V/5V et du régulateur de tension
J’ai utilisé une alimentation T40-12-5 qui permet de convertir du courant 220V en 2 sorties 5V et 12V. Voici une explication pour connecter votre alimentation, alimenter l’Arduino, la pompe à eau et la lumière (via le module relais) :

![](http://doc.faclab.org/wp-content/uploads/2015/01/PowerSupply-Schema1-579x1024.png)

###Installation dans la structure
L’installation de l’Arduino et de ses composants (écran LCD, capteurs, LED, etc…) dans la structure n’est pas forcément évidente, et peut amener des problèmes avec les connexions.

Voici quelques images présentant l’installation choisie et l’emplacement des composants :

![](http://doc.faclab.org/wp-content/uploads/2015/01/Arduino-Installation-Vue1-300x170.png) ![](http://doc.faclab.org/wp-content/uploads/2015/01/Arduino-Installation-Vue2-300x170.png) ![](http://doc.faclab.org/wp-content/uploads/2015/01/Arduino-Installation-Vue3-300x170.png)
