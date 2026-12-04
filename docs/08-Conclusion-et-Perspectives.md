
# 08 – Conclusion générale et perspectives

## 1. Introduction

Le projet intitulé « Étude et conception d'une solution FortiGate pour la sécurisation d'un réseau LAN » a pour objectif de concevoir une architecture réseau sécurisée, organisée et résiliente, répondant aux besoins de protection d'une infrastructure informatique d'entreprise.

La solution proposée repose sur la segmentation du réseau, l'intégration de pare-feu FortiGate en haute disponibilité et la mise en place de différents mécanismes complémentaires de sécurité.

## 2. Bilan du projet

Ce projet a permis d'étudier et de concevoir une architecture de sécurisation du réseau LAN reposant sur plusieurs composants complémentaires.

Les principaux travaux réalisés concernent :

- La conception d'une architecture réseau segmentée en sept VLAN.
- La définition d'un plan d'adressage IP adapté aux différents départements.
- La configuration de commutateurs de niveau 3.
- La conception d'une architecture FortiGate en haute disponibilité Active-Passive.
- La définition de politiques de communication et de filtrage.
- L'intégration d'Active Directory et du protocole LDAP.
- La mise en place d'un portail captif.
- Le déploiement de GLPI dans une zone DMZ.
- L'intégration du mécanisme de prévention des intrusions (IPS).
- La réalisation de tests de connectivité et de validation.

Ces différents éléments contribuent à renforcer la sécurité et la disponibilité de l'infrastructure réseau.

## 3. Compétences techniques développées

La réalisation de ce projet a permis de mobiliser et de développer plusieurs compétences dans les domaines des réseaux, des systèmes et de la cybersécurité.

### 3.1. Réseaux informatiques

- Conception et segmentation d'une infrastructure LAN.
- Configuration des VLAN.
- Routage inter-VLAN.
- Configuration des commutateurs Layer 3.
- Gestion de la redondance réseau.
- Compréhension des mécanismes STP, HSRP, OSPF et Port-Channel.

### 3.2. Cybersécurité

- Configuration et administration de pare-feu FortiGate.
- Conception d'une architecture HA.
- Définition de politiques de sécurité.
- Contrôle des communications réseau.
- Prévention des intrusions.
- Isolation des segments sensibles.

### 3.3. Administration systèmes

- Administration de Windows Server 2019.
- Gestion des utilisateurs et des groupes Active Directory.
- Intégration LDAP.
- Déploiement et administration d'un serveur Debian 11.
- Installation et configuration de GLPI 10.

### 3.4. Virtualisation et simulation

- Utilisation de VMware Workstation.
- Simulation réseau avec GNS3.
- Mise en place d'environnements avec EVE-NG.
- Déploiement et configuration de machines virtuelles.

## 4. Difficultés rencontrées

La réalisation du projet a nécessité plusieurs phases de conception, de configuration et de vérification.

Les principaux défis techniques concernent :

- La coordination entre les différents segments VLAN.
- La gestion des communications entre les équipements réseau.
- La configuration et la synchronisation du cluster FortiGate.
- L'intégration des services Active Directory et LDAP.
- La configuration des communications entre les différentes zones réseau.
- La validation du fonctionnement global de l'architecture virtualisée.

La résolution de ces difficultés a permis d'approfondir la compréhension des interactions entre les équipements réseau, les systèmes d'exploitation et les mécanismes de sécurité.

## 5. Perspectives d'amélioration

Plusieurs évolutions peuvent être envisagées afin de compléter et d'améliorer la solution proposée.

### 5.1. Renforcement de la supervision

L'intégration d'une solution centralisée de supervision permettrait d'améliorer la visibilité sur l'état de l'infrastructure et de détecter plus rapidement les anomalies.

### 5.2. Centralisation des journaux

La mise en place d'une plateforme de centralisation et d'analyse des journaux permettrait de faciliter la détection des événements suspects et l'investigation des incidents de sécurité.

### 5.3. Automatisation des configurations

L'utilisation d'outils d'automatisation tels qu'Ansible pourrait faciliter la gestion des configurations réseau et réduire les interventions manuelles.

### 5.4. Renforcement des mécanismes de contrôle d'accès

L'intégration de mécanismes complémentaires de contrôle d'accès au réseau, comme le Network Access Control (NAC), pourrait permettre une gestion plus fine des connexions des équipements.

### 5.5. Amélioration de la détection des menaces

L'intégration d'une plateforme SIEM permettrait de centraliser les événements de sécurité, de corréler les alertes et d'améliorer les capacités de détection et de réponse aux incidents.

## 6. Conclusion générale

Ce projet a constitué une expérience importante dans le domaine de la sécurisation des infrastructures réseau.

La conception d'une architecture segmentée, associée à des pare-feu FortiGate en haute disponibilité et à différents mécanismes de sécurité, permet de proposer une approche structurée pour renforcer la protection d'un réseau LAN.

Au-delà des aspects techniques, ce travail a permis de consolider les connaissances en administration réseau, cybersécurité, systèmes et virtualisation.

Il constitue également une base solide pour envisager des évolutions futures vers des infrastructures plus automatisées, supervisées et résilientes.
