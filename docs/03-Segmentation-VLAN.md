
# 03 – Segmentation du réseau par VLAN

## 1. Introduction

La segmentation du réseau constitue une étape essentielle dans la sécurisation de l'infrastructure LAN du projet.

L'objectif est de diviser le réseau physique en plusieurs réseaux locaux virtuels (VLAN), afin de séparer les différents départements de l'entreprise, de contrôler les communications entre eux et de limiter les risques liés aux accès non autorisés.

Dans le cadre de ce projet, sept VLAN ont été définis pour organiser les équipements selon leur appartenance fonctionnelle.

## 2. Objectifs de la segmentation

La mise en place des VLAN répond aux objectifs suivants :

- Séparer logiquement les différents départements.
- Réduire les domaines de diffusion (Broadcast Domains).
- Contrôler les communications inter-VLAN.
- Renforcer l'isolation des services sensibles.
- Faciliter l'administration et la maintenance du réseau.
- Préparer l'intégration des mécanismes de sécurité assurés par les pare-feu FortiGate.

## 3. Plan de segmentation VLAN

L'architecture repose sur sept VLAN identifiés par des numéros allant de 10 à 70.

| VLAN ID | Département / Service | Adresse réseau |
|---|---|---|
| VLAN 10 | Direction / IT | 192.168.10.0/24 |
| VLAN 20 | ROC | 192.168.20.0/24 |
| VLAN 30 | Commerce | 192.168.30.0/24 |
| VLAN 40 | Finance | 192.168.40.0/24 |
| VLAN 50 | Ressources humaines (RH) | 192.168.50.0/24 |
| VLAN 60 | CSC | 192.168.60.0/24 |
| VLAN 70 | Services / ROC | 192.168.70.0/24 |

Chaque VLAN dispose de son propre sous-réseau IP, permettant une séparation logique des équipements et une gestion indépendante des communications.

## 4. Configuration de l'adressage IP

Chaque VLAN possède une passerelle par défaut permettant aux équipements de communiquer avec les autres réseaux lorsque les règles de sécurité l'autorisent.

Le plan d'adressage utilise le réseau `192.168.X.0/24`, avec une adresse de passerelle se terminant par `.254`.

| VLAN | Adresse réseau | Passerelle |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | 192.168.10.254 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.254 |
| VLAN 30 | 192.168.30.0/24 | 192.168.30.254 |
| VLAN 40 | 192.168.40.0/24 | 192.168.40.254 |
| VLAN 50 | 192.168.50.0/24 | 192.168.50.254 |
| VLAN 60 | 192.168.60.0/24 | 192.168.60.254 |
| VLAN 70 | 192.168.70.0/24 | 192.168.70.254 |

## 5. Architecture de communication inter-VLAN

La communication entre les différents VLAN est assurée par le routage inter-VLAN au niveau de l'infrastructure réseau.

Les commutateurs de niveau 3 (Layer 3) permettent le routage entre les sous-réseaux, tandis que les mécanismes de sécurité définissent les communications autorisées.

Le VLAN 10, correspondant à la Direction et au service informatique, dispose d'un accès aux différents VLAN afin de permettre les opérations d'administration et de supervision.

## 6. Politique de communication et d'isolation

Une politique de communication a été définie afin de répondre aux besoins fonctionnels de l'entreprise tout en protégeant les services sensibles.

Les règles principales sont les suivantes :

- Le VLAN 10 (Direction / IT) peut communiquer avec l'ensemble des VLAN.
- Les VLAN peuvent communiquer entre eux selon les règles définies.
- Les VLAN 40 (Finance) et 50 (Ressources humaines) sont isolés l'un de l'autre.
- Les communications entre les autres départements restent autorisées conformément à la politique réseau.

Cette organisation permet de protéger les informations sensibles des départements Finance et RH, tout en maintenant la connectivité nécessaire au fonctionnement de l'entreprise.

## 7. Rôle des commutateurs dans la segmentation

Les commutateurs administrables de niveau 3 jouent un rôle central dans la mise en œuvre de cette architecture.

Leur configuration permet notamment :

- La création et la gestion des VLAN.
- L'affectation des ports aux VLAN correspondants.
- Le transport des VLAN à travers les liaisons Trunk.
- Le routage entre les différents sous-réseaux.
- La disponibilité de l'infrastructure grâce aux mécanismes de redondance configurés.

Les commutateurs ADMIN et ADJOINT participent à cette architecture réseau afin d'assurer la continuité des services.

## 8. Apport de la segmentation à la sécurité

La segmentation VLAN constitue une première couche de protection de l'infrastructure LAN.

Elle permet de :

- Limiter les communications entre les départements.
- Réduire la propagation potentielle des incidents réseau.
- Isoler les services nécessitant une protection particulière.
- Améliorer la visibilité et le contrôle des flux.
- Faciliter l'application des politiques de sécurité au niveau des équipements réseau et des pare-feu FortiGate.

## 9. Conclusion

La segmentation VLAN permet d'organiser l'infrastructure LAN en plusieurs réseaux logiques correspondant aux différents départements de l'entreprise.

Cette architecture constitue une base importante pour la mise en œuvre de la solution de sécurité FortiGate, en facilitant le contrôle des communications, l'isolation des services sensibles et l'application des politiques de sécurité réseau.
