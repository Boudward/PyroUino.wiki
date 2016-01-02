# Projet :

Réalisation d’un dispositif de tir pyrotechnique composé de deux modules autonomes qui communiquent entre eux sans fils : un « Maitre » (Le pupitre) et un « Esclave » (Le bornier). 

# Modifications :
* V1.1 – 30/12/15 – Remplacement du « maitre » par une tablette tactile
* V1.1 – 13/09/15 – Création   

# Fonctionnement global - Introduction :

Le pupitre de tir, constitué par une tablette tactile ou un ordinateur portable, permet, via une interface graphique spécifique, d’envoyer des consignes au bornier. 

Le bornier, est un module autonome construit autour d’un microcontrôleur programmable (type Arduino) qui récupère et exécute les consignes et ordres provenant du pupitre. 

Le bornier et le pupitre communiquent entre eux par un système sans fil afin d’échanger des informations et consignes (continuité des lignes, ordre de tir,..)

_Le nombre de lignes n’est pas fixé. Il peut varier sachant que l’interface graphique du pupitre et l’architecture et du bornier sont potentiellement extensibles. Outre les quantités de composant, c’est essentiellement l’encombrement du bornier et la taille de la tablette qui risquent d’être le plus impactés par le nombre de lignes._

Pour les néophytes de la pyrotechnie : les artifices sont lancés par le biais d’inflammateurs électriques que l’on déclenche avec un courant de forte intensité (1A environ). Dans notre cas, on se sert du bornier (sur lesquels sont branchés différentes lignes, elles-mêmes composés de plusieurs inflammateurs en série) pour alimenter les lignes, par l’intermédiaire de relais électromécaniques. Le bornier est situé à proximité directe des artifices. L’artificier quand à lui se place où il le souhaite en fonction du site (en général, pas très loin de la buvette…)

 
# Fonctionnement :
## Pupitre :
### Architecture détaillée :

Ecran :
Permet l’affichage des informations suivantes :
* Mode en cours (test/tir/enregistrement,…). En plus de l’indication en toute lettre, un bandeau change de couleur selon le type de mode sélectionné (par exemple noir = test, rouge =tir, enregistrement = vert,…)
* Numéros et états des lignes : ligne non tirée (numéro en rouge par exemple) / ligne tirée (numéro en vert par exemple). En phase test tous les numéros sont en noir.
* Tension de la batterie 
* Chronomètre
* Message pour l’utilisateur du genre « table verrouillée » si l’on est en mode tir et que la sécurité de tir est encore active ou « batterie faible » si l’on descend en dessous d’un niveau de charge donné de la batterie.

Exemple d’affichage pour une table de 30 lignes

Mode Test

![](https://cloud.githubusercontent.com/assets/13727795/12074291/48b60e74-b14a-11e5-9276-0c6331e2c8ab.JPG)

Affichage mode « séquenceur » 

![](https://cloud.githubusercontent.com/assets/13727795/12074293/48b78bd2-b14a-11e5-84b2-d7040cb30a6c.JPG)
 
Affichage mode « Tir » 

![](https://cloud.githubusercontent.com/assets/13727795/12074292/48b62044-b14a-11e5-9077-e7790bdc8bf8.JPG)
 

* Système HF :
Diffuse les consignes (mode TIR enclenché et sécurité déverrouillé, tir ligne n°…, etc.) au bornier.


Sélecteur de mode :
Permet de sélectionner le mode du pupitre parmi les suivants :
* Test : Mode passif sans action particulière. Permet de tester les boutons de tir (le numéro de ligne change de couleur sur l’écran LCD si le bouton est enfoncé par exemple) et de vérifier l’état de charge de la batterie. Peut permettre de faire une répétition par exemple. Peut également permettre de visualiser la séquence de tir enregistrée.
* Enregistrement : Dans ce mode, le chronomètre est piloté par une molette. Lorsque que l’on appuie sur une ligne, la table enregistre le temps et la ligne correspondante. Cela permet donc d’enregistrer tout une conduite pyrotechnique. L’enregistrement est conservé dans une mémoire permanente, ce qui permet de conserver un enregistrement même si l’on éteinte la table ou enlève la pile. L’enregistrement d’une séquence efface l’enregistrement précédent. Cela permet par la suite de tirer le feu en mode semi-auto. 
* Tir : Dans ce mode (sous réserve d’avoir déverrouillé la sécurité),  la table envoi l’ordre à l’émetteur d’activer la batterie et tir et transmet en temps réels les ordres de tir (selon l’état des boutons du pupitre). Le chronomètre démarre automatique dès la première mise à feu.
* Tir  enregistré : Dans ce mode (sous réserve d’avoir déverrouillé la sécurité),  la table envoi l’ordre à l’émetteur d’activer la batterie et tir et transmet les ordres de tir en fonction de la séquence pré-enregistré. La séquence démarre dès l’appui sur un premier bouton et déclenche également le chronomètre. Il est cependant possible dans ce mode de déclencher manuellement une ligne (pour anticiper un effet, ou faire partir une ligne de secours par exemple).

### Matériel :

Le pupitre de tir est constitué d’une tablette tactile (ou éventuellement d’un PC) connecté par port USB à un système de communication sans fil

* Tablette : Tablette tactile 7’’ sous Android
* Communication sans-fil : Module XBee S2 PRO 10mW


 
## Bornier :
### Architecture détaillée :

 
![](https://cloud.githubusercontent.com/assets/13727795/12074304/1bf4f2b4-b14b-11e5-9dc8-69c699f8d0e4.png)

* Interrupteur ON/OFF :
Permet d’alimenter ou non le micro-contrôleur (et donc le bornier).

* Test de continuité:
Ce bouton permet de faire un test de continuité sur l’ensemble des lignes (test réalisé avec une tension 5V issue de la carte du microcontroleur). Le microcontroleur teste une à une l’ensemble des lignes (durée totale maxi 0,5s) puis se sert des leds des lignes pour indiquer celles qui ont une résistivité jugée correcte. En effet si il y a un problème de branchement, la résistance mesurée sera anormalement grande ou éventuellement nulle. Lorsque l’on lache le bouton, on revient à l’état classique.

* Antenne HF :
Reçoit les consignes (mode TIR enclenché et sécurité déverrouillé, tir ligne n°…, etc.) émis par la table.

* Connectique de branchement des inflammateurs:
Bornier type bornier d’enceinte permettant de connecter les lignes

* Leds de contrôle:
Leds permettant d’afficher certaines informations type mode Tir activé, charge de batterie faible,…

* Leds lignes:
Leds qui s’allument lorsque l’on actionne la ligne (pour test de continuité ou Tir)

Matériel :

Le microcontrôleur du bornier s’occupe, de piloter les leds de contrôle, d’effectuer un test de continuité électrique des lignes, de mettre en sécurité la batterie de tir, de récupérer les ordres de tir (émis par la table), d’effectuer la mise à feu de chaque ligne. Le nombre d’entrée/sortie du microcontrôleur étant limité, on utilisera un circuit intégré de multiplexage temporel des sorties permettant avec 3 sorties de la carte de piloter autant de ligne que souhaité.

* Microcontrôleur : Arduino UNO
* Multiplexage des sorties: SN74HC595
* Communication sans-fil : Module  XBee S2 Pro 10mW 
* Cartes relais : SainSmart 8 voies 5V (relais AC250V 10A)
* Borniers : Borniers HIFI standard

Problématique de l’alimentation ? Une pile 9V est elle suffisante ? Variante batterie voiture 12V (très lourd !!) ? Batteries lithium polymer ? Possibilité de rajouter des panneaux solaires à étudier.
Piste pour optimiser la conso de l’arduino : robot-maker (Piste interressante : endormir le microcontroleur lorsqu’on n’utilise pas la table pas un temps donné)
Nota : l’arduino n’est pas capable d’alimenter un infini de CI. Il faut une alim externe stabilisée
Un condensateur de découplage est il nécessaire ?

A compléter d’un schéma détaillé avec les entrées/sorties du micro-controleur entre autres en indiquant les références des composants choisis.

A compléter d’un organigramme de programmation.
 

# Etude financière :

Prix approximatifs permettant de se donner une idée du prix Table+Bornier en fonction du nombre de lignes. Ces prix ne tiennent ni compte, des prix dégressif d’achat en gros, ni des frais de ports éventuels, ni de la réalisation des valises de transports ou tout autre accessoires. Les frais divers comprennent toute la connectique et les divers éléments non répertoriés (consommables de soudure, cartes électroniques, résistances, condensateurs, interrupteurs, potentiomètres, …)

![](https://cloud.githubusercontent.com/assets/13727795/12074305/1bf5171c-b14b-11e5-89b2-94ccc93e7c0d.png)
 
 
# Améliorations possibles :
## Pupitre
* Mot de passe à l’allumage ? Idem pour autoriser le tir ? 
* Possibilité de piloter plusieurs borniers avec une seule table
* Affichage des tests de continuité du bornier et de l’état des batteries
* Permettre l’enregistrement de plusieurs séquences en leur attribuant un nom, et choisir la séquence voulue lors de la sélection du mode semi-auto
* Permettre de charger ou télécharger depuis l’ordinateur une séquence d’enregistrement
* Emission d’un BIP sonore pour chaque mise à feu (si plusieurs départs simultanés alors plusieurs BIPs à la chaine)

## Bornier
* Intégration d’un afficheur LCD pour afficher les résultats de continuité et des tensions des batteries (courant fort et courant faible)
* Arrêt d’urgence coupe-circuit sur alimentation batterie (possibilité d’intégrer la batterie dans la valise de transport ?)
* Capteur humidité DHT11
* Alimentation sur batterie lythium (+panneau solaire ?)
* Mise en veille automatique (microcontroleur + module de communication + affichage +…) pour minimisation conso 
* Valise étanche (avec passe câble)


--- FIN ---



