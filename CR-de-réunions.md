# CR de réunion du 11/02: 

## Réunion exceptionnelle 

### Sujet : Commande des composants

Après présentation du fichier [Comparatif composants.xlsx](https://github.com/GPSE-Axel/Projet-NenuFAR/blob/main/Comparatif%20composants.xlsx), les composants retenus sont : 
* Émetteur PLT133/T10W et récepteur PLR237/T10BK
* Émetteur HFBR-1412Z et récepteur HFBR-2412Z

Les premiers ont un faible coût mais correspondent aux caractéristiques voulues sur courte distance. Les deuxièmes, plus chers, sont adaptés à des distances plus importantes.

Nous ne commandons pas de composants de type SFP mais j'approfondirai mes recherches dessus afin de les faire fonctionner sans PHY à plus faible débit.

J'effectuerai également des recherches sur les microcontrôleurs capables d'envoyer et de recevoir du 16Mb/s (débit maximum théorique atteignable avec les composants commandés), et je sélectionnerai une fibre POF 1mm pour la commande.

La commande est effectuée par l'observatoire de Nançay, qui la réceptionnera. Nous viendront chercher les composants à l'observatoire le mardi 17 février matin et en profiterons pour visiter et voir l'application réelle du projet.


# CR de réunion du 16/02: 

## Réunion hebdomadaire

### Sujets : Commande, visite et point d'avancement

Suite à un questionnement sur la réception de la commande, nous avons réalisé que nous avions eu une incompréhension quant à la commande des composants. La commande sera donc effectuée aujourd'hui (le 16/02) et nous reportons la visite à l'Observatoire du 17/02 au 18/02. Dans le cas où la commande ne serait pas arrivée le 18/02, je viendrai la chercher le 19 ou 20 matin en venant à Polytech. 

Concernant l'avancement, j'ai pu me renseigner sur les capacités de la Raspberry Pi 4 et j'en ai conclu qu'il était possible d'émettre (via SPI) mais pas de recevoir des données à la fréquence maximale souhaitée (16Mb/s). J'ai donc continué ma recherche avec l'ESP32 qui semble être capable d'émettre et de recevoir des données à une vitesse suffisante en passant  par le RMT (Remote Control Periphral). Je continuerai donc mes recherches dessus jusqu'à la réception des composants et testerai avec GBF et oscilloscopes l'émission et la réception de signaux de 16 Mb/s afin d'être prêt dès l'arrivée des composants.


# CR de réunion du 09/03: 

## Réunion hebdomadaire

### Sujet : Avancement et réception commande

Concernant la réception de la commande, un dernier colis FS est arrivé. J'irai le chercher demain (le 10/03) matin à 9h. 
Aujourd'hui, je ferai l'inventaire des composants reçus afin de m'assurer que nous avons bien tous les composants.

Au sujet de l'avancement, j'ai pu confirmer qu'il était possible d'utiliser une ESP32, cependant, on ne pourra atteindre que 10 Mb/s (en place des 16 espérés). En fonction du temps disponible, j'essaierai de trouver un autre microcontrôleur permettant d'atteindre le débit voulu.
J'ai donc pu effectuer la transmission et ai presque fini la réception d'un signal à 10Mb/s en utilisant la technologie RMT de l'ESP32.


# CR de réunion du 16/03: 

## Réunion hebdomadaire

### Sujet : Avancement

Lors de la semaine passée, j'ai pu réaliser le schéma électrique de la carte sur EasyEDA. Utiliser EasyEDA m'a permis de faciliter la réalisation d'un premier routage. Le schéma est séparé en 4 "modules", un par émetteur ou récepteur. 

Les HFBR fonctionnent en 5V, il faut donc rehausser la tension d'entrée de l'émetteur à l'aide d'un transistor. Du côté de la réception, on utilise VCC (3,3V) en référence sur le pin de données. On utilise également des capacités de découplage pour les 2 HFBR. 
Concernant les PLT et PLR, on utilise des capacités de découplage, ainsi qu'une inductance en entrée du VCC (3,3V) pour le PLR.

Après avoir vu le routage, M. Viou a noté qu'il faudrait certainement élargir les piste VCC (3,3V) et 5V.

Il a également été évoqué l'éventualité de remplacer l'ESP32 par une Raspberry PICO pour augmenter le débit de donnée, mais cela reste secondaire. La prochaine étape est de tester le circuit électrique sur breadboard et ensuite de réaliser le PCB. La réalisation du PCB ne se fera qu'après vérification du fonctionnement sur breadboard, et après vérification du routage par M. Weber et Mme. Novello.

Le fichier du schéma électrique est le suivant : [Schematic_Projet-indus_2026-03-16.pdf](https://github.com/GPSE-Axel/Projet-NenuFAR/blob/main/Schematic_Projet-indus_2026-03-16.pdf)

# CR de réunion du 23/03: 

## Réunion hebdomadaire

### Sujet : Avancement et fiche technique

J'ai pu exposer l'avancement du projet au niveau des tests effectués sur le circuit afin de vérifier son bon fonctionnement avant la réalisation du PCB. Le circuit a été réalisé sur breadboard et sur carte à trous. Malgré quelques difficultés, les tests ont été concluants en nous arrivons à envoyer et recevoir des signaux sur les HFBR ainsi que sur la technologie TosLink.

Nous avons aussi évoqué la fiche technique et elle sera rédigée en anglais.


# CR de réunion du 30/03: 

## Réunion hebdomadaire

### Sujet : Avancement et présence soutenance

Depuis la dernière réunion, la carte a été gravée, débuguée, les composants ont été soudés et les tests électriques ont été effectués. Les émetteurs et récepteurs ont été testés et fonctionnent correctement (envoi et réception d'un état haut et d'un état bas). Une fois utilisés avec l'ESP32 à quelques Mb/s, les données reçues sont incorrectes. En liant directement les pins d'émission et de réception électriquement, il reste quelques erreurs, mais elles sont moins nombreuses. J'ai donc ensuite testé l'émission avec un GBF à quelques Mb/s et j'ai observé la réception à l'oscilloscope. Les observations étaient correctes. 

Les mesures ont été faites avec 5 m de fibre pour le TosLink, et 2 m de fibre pour les HFBR. M. Viou m'a informé que le TosLink ne serait pas utilisé sur plus de 5 m et n'était donc pas utile de faire des mesures sur de plus grandes distances. Concernant les HFBR, il serait intéressant de faire d'autres mesures sur de plus grandes distances.

J'effectuerai donc les mesures sur plus grande distance avec les HFBR dans la semaine.

Je rédigerai également la fiche technique aujourd'hui et la rendrai à M. Weber demain.

Concernant la soutenance, M. Viou, ainsi que M. Berthet (tuteur de Cédric et Mustafa) seront présents pour les soutenances dès la première soutenance à 9h30. Ils ont été informés du lieu (site Galilée en F207) ainsi que de l'heure.