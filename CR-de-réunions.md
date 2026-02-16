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