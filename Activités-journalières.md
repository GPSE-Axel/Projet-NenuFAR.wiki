# Le lundi 16/02
* Réunion hebdomadaire (voir CR sur le wiki)
* Installation de ESP-IDF sur VS code 
* Prise en main de l'interface ESP-IDF et premiers essais de téléversements de programmes sur la carte

# Le mardi 17/02
* Préparation de la soutenance CDR
* Recherches sur la programmation du RMT d'une ESP32

# Le mercredi 18/02
* Visite observatoire de Nançay
* Préparation de la soutenance CDR

# Le jeudi 19/02
* Préparation de la soutenance CDR
* Passage de la soutenance CDR
* Recherches sur la programmation du RMT d'une ESP32

# Le vendredi 20/02
* Recherche sur les SFP
* Imprévu sur la livraison : La livraison était incomplète, j'irai donc la chercher à mon retour de vacances.

# Le lundi 02/03
* Récupération commande 
* Essais de communication via RMT sur ESP32

# Le mardi 03/03
* Visualisation à l'oscilloscope d'un premier signal (0101) 16 Mb/s en utilisant le RMT de l'ESP32

# Le mercredi 04/03
* Le signal à 16 Mb/s n'est pas contrôlable -> dès que le signal à envoyer n'est plus 0101, le signal devient un 1 continu
* Recherche de la limite de vitesse pratique en modifiant les paramètres dans le code

# Le jeudi 05/03
* Recherche de la limite de vitesse pratique en modifiant les paramètres dans le code
* Atteinte d'une vitesse maximale contrôlable de 10 Mb/s

# Le vendredi 06/03
* Essai de réception d'un signal de 10 Mb/s

# Le lundi 09/03
* Réception d'un signal 10Mb/s propre 
* Réunion hebdomadaire

# Le mardi 10/03
* Étude du schéma électrique nécessaire pour les HFBR et les PLT/PLR

# Le mercredi 11/03
* Réalisation d'un premier schéma électrique et calcul des résistances nécessaires

# Le jeudi 12/03
* Modification du schéma électrique
* Début de routage

# Le vendredi 13/03
* Finalisation du routage

# Le lundi 16/03
* Modification du schéma et du routage
* Réunion hebdomadaire
* Modification/optimisation du routage suite à la réunion hebdomadaire et à un point avec M. Weber

# Le mardi 17/03
* Récupération des composants auprès du technicien
* Réalisation du circuit des HFBR sur breadboard et carte à trous (résultats non concluants)

# Le mercredi 18/03
* Tests pour faire fonctionner l'émetteur HFBR
* Modification de la valeur de la résistance 5V-collecteur
* Test émetteur et récepteur HFBR concluants

# Le jeudi 19/03
* Réalisation du circuit TosLink sur breadboard
* Problème avec la fibre (ne se clipse pas)

# Le vendredi 20/03
* Utilisation d'un câble TosLink perso pour confirmer que le circuit fonctionne

# Le lundi 23/03
* Réunion hebdomadaire
* Modification du schéma et du routage en fonction des composants disponibles
* Confirmation du bon fonctionnement du schéma électrique sur breadboard après une erreur sur l'émission du TosLink (l'erreur venait d'un défaut du composant suite à une erreur de branchement)
* Impossibilité de joindre Mme. Novello pour la réalisation du PCB

# Le mardi 24/03
* Réponse de Mme. Novello et vérification du routage
* Planification de la gravure du PCB au lendemain matin
* Récupération des composants CMS 
* Écriture de la fiche technique
* Ajout des photos du circuit sur breadboard sur le github

# Le mercredi 25/03
* Gravure du PCB
* Vérification des continuités
* Soudure des composants et re-vérification des continuités
* Premier test émetteur concluant pour le TosLink et non concluant pour le HFBR

# Le jeudi 26/03
* Test émetteur concluant pour le HFBR
* Test récepteur concluant pour le TosLink et le HFBR 
* Tests débit normal (qlq Mb/s) avec la carte ESP32 non concluants avec le TosLink et les HFBR

# Le vendredi 27/03
* Tests débit normal (qlq Mb/s) avec GFB et oscilloscope concluants avec le TosLink et les HFBR


