
# 06 – Services et mécanismes de sécurité

## 1. Introduction

Dans le cadre du projet de sécurisation du réseau LAN de Tunisie Télécom, plusieurs services et mécanismes ont été étudiés ou mis en place afin d'améliorer la sécurité et l'administration de l'infrastructure.

Le projet a notamment porté sur :
- La mise en place de la plateforme GLPI pour la gestion des services informatiques.
- L'utilisation d'une machine virtuelle Debian 11 pour héberger GLPI.
- L'étude de mécanismes complémentaires de sécurité, notamment l'IPS, le portail captif et l'authentification centralisée avec Active Directory et LDAP.
- La séparation des services réseau à travers une architecture organisée en différentes zones.

Il est important de distinguer les éléments effectivement réalisés des fonctionnalités envisagées comme évolutions de la solution.

## 2. Présentation de GLPI

### 2.1. Définition

GLPI (Gestionnaire Libre de Parc Informatique) est une solution open source de gestion des services informatiques (ITSM).

Elle permet notamment de gérer les équipements informatiques, les demandes d'assistance, les incidents et les interventions techniques.

### 2.2. Environnement de déploiement

Dans le cadre du projet, GLPI version 10 a été installé sur une machine virtuelle Debian 11.

La plateforme a été intégrée à l'environnement réseau afin de faciliter la gestion et le suivi des services informatiques.

### 2.3. Interface de gestion

L'interface GLPI permet d'accéder aux différentes fonctionnalités de gestion, notamment :
- La consultation des tickets.
- Le suivi des demandes et des incidents.
- La gestion des équipements informatiques.
- L'organisation des interventions.

![Interface de gestion des tickets GLPI](../images/glpi-interface-ticket.png)

### 2.4. Apports de GLPI

La mise en place de GLPI apporte plusieurs avantages :
- Centralisation des demandes et des incidents informatiques.
- Amélioration du suivi des interventions.
- Organisation des activités du support informatique.
- Facilitation de la gestion du parc informatique.
- Amélioration de la traçabilité des opérations.

## 3. Présentation de la DMZ

### 3.1. Définition

Une DMZ (Demilitarized Zone) est une zone réseau distincte permettant d'héberger certains services tout en limitant leur exposition au réseau interne.

Elle constitue un mécanisme de séparation entre les services hébergés et les ressources internes de l'organisation.

### 3.2. Application dans le projet

Dans l'architecture étudiée, le serveur GLPI est hébergé dans une machine virtuelle Debian 11 associée à une zone DMZ.

Cette organisation vise à :
- Séparer le serveur des autres ressources du réseau LAN.
- Faciliter le contrôle des communications.
- Limiter l'exposition des ressources internes.
- Préparer l'application de règles de filtrage spécifiques.

## 4. Étude des mécanismes de sécurité complémentaires

Certains mécanismes ont été étudiés dans le cadre de l'évolution de l'architecture vers une solution de sécurité basée sur FortiGate.

Ils représentent des possibilités d'amélioration et ne doivent pas être considérés comme des fonctionnalités effectivement déployées dans la maquette finale.

### 4.1. Système de prévention des intrusions (IPS)

Un système de prévention des intrusions (Intrusion Prevention System – IPS) permet d'inspecter le trafic réseau afin d'identifier certaines activités suspectes et de bloquer les communications correspondant à des menaces connues.

La fonctionnalité IPS de FortiGate représente une possibilité d'amélioration de la sécurité de l'infrastructure.

Son intégration pourrait notamment permettre :
- La détection de comportements réseau suspects.
- L'identification de menaces à partir de signatures.
- Le blocage de certains trafics malveillants.
- Le renforcement des mécanismes de filtrage réseau.

### 4.2. Portail captif

Un portail captif est un mécanisme permettant de contrôler l'accès à un réseau ou à un service à travers une interface d'authentification.

Dans une future architecture basée sur FortiGate, ce mécanisme pourrait être utilisé pour :
- Demander une authentification avant d'autoriser l'accès.
- Contrôler les connexions des utilisateurs.
- Appliquer des règles d'accès selon les profils.
- Améliorer la traçabilité des connexions.

### 4.3. Active Directory et LDAP

Active Directory est un service d'annuaire Microsoft permettant de centraliser la gestion des utilisateurs, des groupes et des ressources d'un domaine Windows.

LDAP (Lightweight Directory Access Protocol) est un protocole permettant d'interroger les informations stockées dans un service d'annuaire.

L'utilisation conjointe d'Active Directory et de LDAP peut faciliter :
- La centralisation des comptes utilisateurs.
- La vérification des informations d'authentification.
- L'exploitation des groupes utilisateurs.
- L'intégration avec des services compatibles.

Ces technologies constituent des pistes d'intégration pour renforcer la gestion centralisée des accès dans une architecture de sécurité plus avancée.

## 5. Complémentarité des mécanismes

Les différents composants étudiés répondent à des besoins complémentaires :

| Composant | Fonction principale | Statut dans le projet |
|---|---|---|
| GLPI | Gestion des services informatiques et des incidents | Installé et intégré |
| Debian 11 | Système d'exploitation hébergeant GLPI | Utilisé |
| DMZ | Séparation logique des services | Zone prévue dans l'architecture étudiée |
| FortiGate IPS | Détection et prévention des intrusions | Étudié comme évolution |
| Portail captif | Contrôle de l'accès des utilisateurs | Étudié comme évolution |
| Active Directory | Gestion centralisée des utilisateurs | Environnement étudié |
| LDAP | Protocole d'accès à l'annuaire | Mécanisme d'intégration étudié |

## 6. Conclusion

La mise en place de GLPI sur une machine virtuelle Debian 11 a permis d'ajouter une solution de gestion des services informatiques à l'environnement étudié.

Parallèlement, l'étude de mécanismes complémentaires tels que l'IPS, le portail captif et l'intégration avec Active Directory et LDAP a permis d'identifier plusieurs possibilités d'évolution de l'architecture.

Ces éléments contribuent à définir une approche globale visant à améliorer progressivement la sécurité, le contrôle des accès et l'administration de l'infrastructure LAN.
