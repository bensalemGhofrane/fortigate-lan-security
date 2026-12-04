
# 02 – Architecture réseau

## 1. Présentation de l'architecture

Le projet porte sur l'étude et la conception d'une infrastructure réseau LAN pour Tunisie Telecom, avec pour objectif d'améliorer son organisation, sa disponibilité et sa sécurité.

L'architecture repose sur une infrastructure composée de commutateurs de niveau 2 (Layer 2) et de niveau 3 (Layer 3). Elle intègre plusieurs mécanismes permettant d'assurer la segmentation du réseau, le routage entre les différents VLAN et la redondance des équipements.

La topologie a été conçue et simulée afin de représenter une infrastructure réseau organisée autour des différents services de l'entreprise.

### Architecture globale

![Architecture réseau globale](../images/architecture-reseau-globale.png)

## 2. Segmentation du réseau

La segmentation logique du réseau est réalisée à l'aide des VLAN (Virtual Local Area Network).

Chaque VLAN correspond à un service ou à un groupe d'utilisateurs de l'entreprise.

Cette organisation permet de :

- Séparer logiquement les différents services.
- Organiser les communications au sein du réseau.
- Réduire les domaines de diffusion (Broadcast Domains).
- Faciliter l'administration de l'infrastructure.
- Préparer la mise en place de politiques de sécurité adaptées.

Les différents VLAN et leurs caractéristiques sont présentés dans le fichier dédié à la segmentation réseau.

## 3. Configuration des commutateurs Layer 2

Les commutateurs de niveau 2 assurent la connectivité des équipements au sein des différents segments du réseau.

Les principales configurations réalisées comprennent :

- Création et attribution des VLAN aux ports concernés.
- Configuration des liens d'accès et des liens trunk.
- Désactivation des ports inutilisés.
- Sécurisation des accès console et VTY.
- Chiffrement des mots de passe.
- Activation de la journalisation (Logging).
- Mise en place de mécanismes de protection des ports (Port Security).
- Désactivation des protocoles VTP et CDP dans le cadre du durcissement des équipements.

Ces configurations contribuent à améliorer la sécurité de la couche d'accès et à limiter les risques liés aux accès non autorisés.

## 4. Configuration des commutateurs Layer 3

Les commutateurs de niveau 3 assurent le routage entre les différents VLAN et participent à la disponibilité de l'infrastructure.

Les principales configurations comprennent :

- Activation du routage IP.
- Configuration des interfaces VLAN (SVI).
- Mise en place du routage inter-VLAN.
- Configuration du routage dynamique avec OSPF.
- Mise en place de HSRP pour la redondance des passerelles.
- Configuration de STP pour prévenir les boucles réseau.
- Configuration d'EtherChannel pour l'agrégation des liens.

Ces mécanismes permettent d'assurer la communication entre les différents segments et d'améliorer la résilience de l'architecture.

## 5. Mécanismes de redondance et de disponibilité

Plusieurs mécanismes ont été étudiés et configurés afin d'améliorer la continuité des communications au sein du réseau.

### 5.1. HSRP (Hot Standby Router Protocol)

HSRP est un protocole de redondance de premier saut permettant à plusieurs équipements de partager une passerelle virtuelle.

Un commutateur assure le rôle principal (Active), tandis qu'un autre reste en attente (Standby).

En cas d'indisponibilité de l'équipement principal, le commutateur secondaire peut prendre le relais afin de maintenir la disponibilité de la passerelle.

### 5.2. STP (Spanning Tree Protocol)

STP est un protocole de couche 2 qui permet d'éviter les boucles réseau dans les topologies comportant des liens redondants.

Il identifie les chemins à conserver et bloque les chemins redondants lorsque cela est nécessaire pour garantir une topologie sans boucle.

### 5.3. EtherChannel

EtherChannel permet de regrouper plusieurs liens physiques en un seul lien logique.

Cette technologie permet :

- D'augmenter la capacité de transmission.
- De répartir le trafic entre plusieurs liens.
- D'améliorer la tolérance aux défaillances d'un lien physique.

### 5.4. OSPF (Open Shortest Path First)

OSPF est un protocole de routage dynamique permettant aux équipements de partager leurs informations de routage.

Il calcule les meilleurs chemins disponibles pour acheminer les paquets entre les différents réseaux.

## 6. Durcissement des équipements réseau

Le durcissement (Hardening) consiste à appliquer des mesures de configuration visant à réduire les risques liés à l'exploitation des équipements réseau.

Les mesures appliquées dans le cadre du projet comprennent notamment :

- Désactivation des ports inutilisés.
- Sécurisation des accès d'administration.
- Chiffrement des mots de passe.
- Activation de la journalisation des événements.
- Désactivation de VTP et CDP.
- Mise en place de Port Security.

Ces mesures contribuent à réduire la surface d'exposition des équipements et à renforcer la sécurité de l'infrastructure LAN.

## 7. Conclusion

L'architecture conçue repose sur une combinaison de segmentation VLAN, de routage inter-VLAN, de routage dynamique et de mécanismes de redondance.

L'utilisation de technologies telles que OSPF, HSRP, STP et EtherChannel permet de proposer une infrastructure mieux organisée, plus disponible et plus facile à administrer.

Les configurations et les mécanismes étudiés constituent une base pour l'amélioration de la sécurité et de la fiabilité du réseau local.
