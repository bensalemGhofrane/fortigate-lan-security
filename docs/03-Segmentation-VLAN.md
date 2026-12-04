
# 03 – Segmentation du réseau par VLAN

## 1. Introduction

La segmentation du réseau constitue une étape essentielle dans l'organisation et la sécurisation de l'infrastructure LAN du projet.

Elle consiste à diviser le réseau physique en plusieurs réseaux locaux virtuels (VLAN – Virtual Local Area Network), afin de séparer logiquement les différents services de l'entreprise.

Dans le cadre de ce projet, sept VLAN ont été définis pour organiser les équipements selon leur appartenance fonctionnelle et faciliter la gestion des communications entre les différents départements.

## 2. Objectifs de la segmentation

La mise en place des VLAN répond aux objectifs suivants :

- Séparer logiquement les différents départements.
- Réduire les domaines de diffusion (Broadcast Domains).
- Organiser les communications entre les services.
- Isoler les départements nécessitant une protection particulière.
- Faciliter l'administration et la maintenance du réseau.
- Préparer l'application de politiques de sécurité adaptées.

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

Chaque VLAN possède son propre sous-réseau IP, ce qui permet de séparer logiquement les équipements et de faciliter l'administration de l'infrastructure.

### Schéma de segmentation VLAN

![Segmentation VLAN](../images/segmentation-vlan.png)

## 4. Configuration de l'adressage IP

Chaque VLAN dispose d'une passerelle par défaut permettant aux équipements de communiquer avec les autres sous-réseaux lorsque le routage et les règles de communication l'autorisent.

Le plan d'adressage utilise le réseau `192.168.X.0/24`, avec une passerelle se terminant par `.254`.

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

La communication entre les différents VLAN est assurée par le routage inter-VLAN au niveau des commutateurs de niveau 3 (Layer 3).

Cette configuration permet aux équipements appartenant à des sous-réseaux différents de communiquer lorsque les conditions de routage et les règles configurées le permettent.

Le VLAN 10, correspondant à la Direction et au service informatique, dispose d'un accès aux différents VLAN afin de faciliter les opérations d'administration et de supervision.

## 6. Politique de communication et d'isolation

Une politique de communication a été définie afin de répondre aux besoins fonctionnels de l'entreprise tout en séparant les services sensibles.

Les principales règles sont les suivantes :

- Le VLAN 10 (Direction / IT) peut communiquer avec l'ensemble des VLAN.
- Les communications entre les autres VLAN sont autorisées selon la politique réseau définie.
- Les VLAN 40 (Finance) et 50 (Ressources humaines) sont isolés l'un de l'autre.

Cette organisation permet de limiter les communications entre les services sensibles tout en maintenant la connectivité nécessaire au fonctionnement de l'entreprise.

## 7. Rôle des commutateurs dans la segmentation

Les commutateurs administrables de niveau 2 et de niveau 3 jouent un rôle essentiel dans la mise en œuvre de cette architecture.

Leur configuration permet notamment :

- La création et la gestion des VLAN.
- L'affectation des ports aux VLAN correspondants.
- Le transport des VLAN à travers les liaisons Trunk.
- Le routage entre les différents sous-réseaux grâce aux commutateurs Layer 3.
- La disponibilité de l'infrastructure grâce aux mécanismes de redondance.

Les commutateurs ADMIN et ADJOINT participent à cette architecture et aux mécanismes de redondance prévus dans la topologie.

## 8. Apport de la segmentation à la sécurité

La segmentation VLAN constitue une première mesure de protection de l'infrastructure LAN.

Elle permet de :

- Organiser les communications entre les départements.
- Limiter les échanges non nécessaires entre les services.
- Isoler logiquement les départements sensibles.
- Réduire les domaines de diffusion.
- Faciliter la mise en œuvre de politiques de sécurité complémentaires.

L'intégration d'un pare-feu professionnel, tel que FortiGate, constitue une perspective d'évolution permettant de renforcer davantage le filtrage et le contrôle des communications.

## 9. Conclusion

La segmentation VLAN permet d'organiser l'infrastructure LAN en plusieurs réseaux logiques correspondant aux différents départements de l'entreprise.

Associée au routage inter-VLAN et aux mécanismes de redondance, elle constitue une base importante pour améliorer l'organisation, la disponibilité et la sécurité du réseau local.

Elle prépare également l'infrastructure à l'intégration future de solutions de sécurité complémentaires.
