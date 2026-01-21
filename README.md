Activité 1 : Segmentation Pédagogique et Règle de sécurité
 

Contexte professionnel : 
L'entreprise « Adatum » déploie une nouvelle infrastructure réseau basée sur la solution Full Stack Omada de TP-Link. En tant que technicien, vous devez initialiser le système, segmenter les flux et mettre en place des politiques de cybersécurité pour les employés, les stagiaires et les techniciens nomades.
Matériel mis à votre disposition :
•	1 Routeur/Passerelle ER7206.
•	1 Commutateur PoE SG2008P.
•	2 Point d'accés EAP223.
•	1 Contrôleur matériel OC200 ou OC220.
 
1.	Phase de découverte : Le contrôleur matériel OC200 est branché sur le réseau. En accédant à l'interface de gestion par défaut du routeur ER7206 (192.168.0.1), identifiez l'adresse IP attribuée au contrôleur dans la liste des clients DHCP.
2.	Adoption : Connectez-vous à l'interface du contrôleur et procédez à l'adoption du commutateur SG2008P et des bornes EAP223. 
3.	Renommer les équipements selon la convention suivante :
a.	Routeur: Routeur1
b.	Switch: Switch1
c.	Point d’accès : AP1 et AP2
Créer les VLANs suivants sur le routeur Omada avec les adresses de passerelle suivantes :
VLAN ID	Nom	Passerelle
1	Admin	192.168.0.1
20	Stagiaires	192.168.20.1
30	Externe	192.168.30.1

4.	Isolation : Bloquez tout accès au VLAN 20 depuis n’importe quel appareil du VLAN 30.
5.	Diffusion Wi-Fi : Configurez un réseau sans fil (SSID) nommé "Wifi_externe" et associez-le au VLAN ID 30 et un autre réseau sans fil (SSID) nommé « Wifi_stag » et associez-le au VLAN ID 20.
6.	Depuis un poste connecté au vlan 20 et un autre connecté au vlan 30, assurez-vous que la restriction établie précédemment (étape 4) soit effectif. 
 
Evaluation : Sommative.
Notation : Le compte rendu et les traces des activités des candidats.

