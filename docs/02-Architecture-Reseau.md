# 02 – Architecture réseau

## 1. Présentation de l'architecture

Ce projet porte sur la conception d'une infrastructure réseau LAN sécurisée et hautement disponible pour Tunisie Telecom.

L'architecture proposée repose sur l'utilisation de commutateurs de niveau 2 (Layer 2) et de niveau 3 (Layer 3), la segmentation du réseau en VLAN, le routage inter-VLAN ainsi que plusieurs mécanismes de redondance.

La topologie a été conçue et simulée afin de représenter l'infrastructure réseau cible.

## 2. Segmentation du réseau

La segmentation du réseau est réalisée à l'aide des réseaux locaux virtuels (VLAN – Virtual Local Area Network).

Cette segmentation permet de :

- Organiser le réseau selon les différents services de l'entreprise.
- Séparer les flux de communication.
- Limiter les communications inutiles entre les segments réseau.
- Renforcer la sécurité interne de l'infrastructure.
- Faciliter l'administration du réseau.

## 3. Configuration et sécurisation des commutateurs Layer 2

Les commutateurs de niveau 2 assurent la connectivité au sein des différents segments du réseau.

Les principales configurations et mesures de sécurisation comprennent :

- Création et attribution des VLAN.
- Désactivation des ports inutilisés.
- Désactivation du VLAN 1 par défaut.
- Activation de la journalisation (Logging).
- Sécurisation des accès console et VTY.
- Chiffrement des mots de passe.
- Mise en place de mécanismes de sécurisation des ports (Port Security).

Ces mesures contribuent à réduire les risques d'accès non autorisés et à renforcer la protection des équipements réseau.

## 4. Configuration des commutateurs Layer 3

Les commutateurs de niveau 3 assurent les fonctions de routage et participent à la haute disponibilité de l'infrastructure.

Les principales configurations étudiées comprennent :

- Activation du routage inter-VLAN.
- Configuration des routes par défaut.
- Mise en place du protocole OSPF pour le routage dynamique.
- Configuration du protocole HSRP pour la redondance des passerelles.
- Mise en place du protocole STP pour prévenir les boucles réseau.
- Configuration d'EtherChannel pour l'agrégation des liens.
- Duplication des commutateurs afin d'améliorer la disponibilité.
- Désactivation des protocoles VTP et CDP.

## 5. Mécanismes de haute disponibilité et de redondance

Afin d'améliorer la disponibilité du réseau, l'architecture intègre plusieurs mécanismes complémentaires.

### 5.1. HSRP (Hot Standby Router Protocol)

HSRP permet d'assurer la redondance de la passerelle par défaut en utilisant une adresse IP virtuelle partagée entre plusieurs commutateurs de niveau 3.

Ce mécanisme permet de maintenir la continuité de la connectivité en cas d'indisponibilité du commutateur principal.

### 5.2. STP (Spanning Tree Protocol)

Le protocole STP permet d'éviter les boucles de commutation dans une topologie comportant des liens redondants.

Il contribue à garantir la stabilité du réseau et à prévenir les problèmes liés à la circulation répétitive des trames.

### 5.3. EtherChannel

EtherChannel permet de regrouper plusieurs liens physiques en un seul lien logique.

Cette technologie améliore la capacité de transmission et assure une meilleure tolérance aux pannes de liens.

### 5.4. OSPF (Open Shortest Path First)

OSPF est un protocole de routage dynamique permettant aux équipements réseau d'échanger des informations de routage et de déterminer les meilleurs chemins de communication.

## 6. Durcissement des équipements réseau

Des mesures supplémentaires de sécurisation ont été intégrées afin de limiter la surface d'exposition des équipements :

- Désactivation des services et ports inutilisés.
- Sécurisation des accès d'administration.
- Désactivation de VTP et CDP.
- Chiffrement des mots de passe.
- Activation de la journalisation des événements.
- Mise en place de mécanismes de protection des ports.

## 7. Conclusion

L'architecture réseau conçue repose sur une combinaison de segmentation, de routage, de redondance et de mesures de durcissement des équipements.

L'ensemble de ces mécanismes vise à améliorer la sécurité, la disponibilité et la fiabilité de l'infrastructure LAN de Tunisie Telecom.
