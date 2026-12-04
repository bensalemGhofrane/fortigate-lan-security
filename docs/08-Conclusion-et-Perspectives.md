
# 08 – Conclusion générale et perspectives

## 1. Introduction

Le projet intitulé « Étude et conception d'une solution FortiGate pour la sécurisation d'un réseau LAN » a pour objectif d'étudier et de concevoir une architecture réseau sécurisée, organisée et résiliente, répondant aux besoins d'une infrastructure informatique d'entreprise.

Les travaux réalisés reposent principalement sur la segmentation du réseau, la configuration des commutateurs, la mise en place de mécanismes de redondance et le déploiement d'une plateforme de gestion des services informatiques.

L'étude de la solution FortiGate constitue également une perspective d'évolution permettant de renforcer davantage la sécurité de l'infrastructure.

## 2. Bilan du projet

Ce projet a permis de concevoir et de mettre en place une architecture réseau organisée autour de plusieurs composants complémentaires.

Les principaux travaux réalisés concernent :

- La conception d'une architecture réseau segmentée en sept VLAN.
- La définition d'un plan d'adressage IP adapté aux différents départements.
- La configuration de commutateurs de niveau 2 et de niveau 3.
- La mise en place du routage inter-VLAN avec OSPF.
- L'intégration des mécanismes de redondance HSRP, STP et EtherChannel.
- L'application de mesures de durcissement des équipements réseau.
- Le déploiement de GLPI 10 sur une machine virtuelle Debian 11.
- L'étude d'une architecture de sécurité basée sur FortiGate.

Ces réalisations ont permis de structurer le réseau, d'améliorer sa disponibilité et de renforcer le contrôle des communications entre les différents segments.

## 3. Compétences techniques développées

La réalisation de ce projet a permis de mobiliser et de développer plusieurs compétences dans les domaines des réseaux, des systèmes et de la cybersécurité.

### 3.1. Réseaux informatiques

- Conception et organisation d'une infrastructure LAN.
- Segmentation logique avec les VLAN.
- Configuration des commutateurs de niveau 2 et 3.
- Routage inter-VLAN.
- Configuration du protocole OSPF.
- Mise en place de HSRP pour la redondance des passerelles.
- Utilisation de STP et EtherChannel.
- Élaboration d'un plan d'adressage IP.

### 3.2. Cybersécurité

- Étude des architectures de sécurisation des réseaux LAN.
- Compréhension du fonctionnement des pare-feu FortiGate.
- Étude des mécanismes de haute disponibilité Active-Passive.
- Définition de règles de communication entre les VLAN.
- Isolation des segments sensibles.
- Application de mesures de durcissement des équipements réseau.
- Étude des mécanismes complémentaires tels que l'IPS et le contrôle d'accès.

### 3.3. Administration systèmes

- Utilisation de systèmes Windows Server et Debian.
- Installation et administration d'une machine virtuelle Debian 11.
- Déploiement de GLPI 10.
- Gestion des services informatiques à travers une plateforme ITSM.
- Découverte des mécanismes d'intégration avec les services d'annuaire.

### 3.4. Virtualisation et simulation

- Utilisation de VMware Workstation.
- Simulation et conception d'architectures réseau.
- Utilisation de GNS3 et EVE-NG.
- Déploiement et configuration de machines virtuelles.
- Tests et validation dans un environnement virtualisé.

## 4. Difficultés rencontrées

La réalisation du projet a nécessité plusieurs phases de conception, de configuration et de vérification.

Les principaux défis rencontrés concernent :

- La conception d'une architecture adaptée aux besoins des différents départements.
- La définition des règles de communication entre les VLAN.
- La configuration du routage inter-VLAN.
- La compréhension et la mise en place des mécanismes de redondance.
- La coordination des différents protocoles réseau.
- Le déploiement et l'intégration de GLPI dans l'environnement virtualisé.
- La vérification de la cohérence globale de l'architecture.

La résolution de ces difficultés a permis d'approfondir la compréhension des interactions entre les équipements réseau, les systèmes d'exploitation et les mécanismes de sécurisation.

## 5. Perspectives d'amélioration

Plusieurs évolutions peuvent être envisagées afin de compléter l'architecture réalisée et de renforcer davantage la sécurité de l'infrastructure.

### 5.1. Intégration d'une solution FortiGate

L'intégration de pare-feu FortiGate permettrait de centraliser le contrôle des communications entre les différentes zones réseau.

Cette évolution pourrait inclure :
- La mise en place de politiques de filtrage avancées.
- L'intégration d'un cluster en haute disponibilité Active-Passive.
- L'activation de mécanismes de prévention des intrusions (IPS).
- La mise en place d'un portail captif.
- L'intégration avec Active Directory et LDAP.

### 5.2. Renforcement de la supervision

L'intégration d'une solution centralisée de supervision permettrait d'améliorer la visibilité sur l'état de l'infrastructure et de détecter plus rapidement les anomalies.

Des outils tels que Zabbix ou Grafana pourraient être utilisés pour suivre les performances des équipements et surveiller les services réseau.

### 5.3. Centralisation des journaux

La mise en place d'une plateforme de centralisation et d'analyse des journaux permettrait de faciliter la détection des événements suspects et l'investigation des incidents de sécurité.

Une solution SIEM pourrait notamment permettre de centraliser les événements provenant des équipements réseau et des serveurs.

### 5.4. Automatisation des configurations

L'utilisation d'outils d'automatisation tels qu'Ansible pourrait faciliter la gestion des configurations réseau et réduire les interventions manuelles.

Cette approche permettrait également d'améliorer la cohérence et la reproductibilité des configurations.

### 5.5. Renforcement du contrôle d'accès

L'intégration d'une solution Network Access Control (NAC) pourrait permettre d'améliorer le contrôle des équipements qui se connectent au réseau.

Cette évolution offrirait une gestion plus fine des autorisations et contribuerait à limiter les accès non autorisés.

## 6. Conclusion générale

Ce projet a constitué une expérience importante dans le domaine de la conception et de la sécurisation des infrastructures réseau.

La mise en place d'une architecture segmentée, associée aux mécanismes de routage, de redondance et de durcissement des équipements, a permis de construire une infrastructure LAN mieux organisée et plus résiliente.

Le déploiement de GLPI a également permis d'intégrer un outil de gestion des services informatiques à l'environnement étudié.

Enfin, l'étude de la solution FortiGate a permis d'identifier des possibilités d'évolution vers une architecture de sécurité plus avancée, intégrant notamment le filtrage centralisé, la haute disponibilité et la prévention des intrusions.

Au-delà des aspects techniques, ce travail a permis de consolider les compétences en administration réseau, cybersécurité, systèmes et virtualisation, tout en constituant une base pour de futurs projets dans le domaine de la sécurité des infrastructures informatiques.
