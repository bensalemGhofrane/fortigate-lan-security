
# 06 – Services et mécanismes de sécurité

## 1. Introduction

Dans le cadre du projet de sécurisation du réseau LAN de Tunisie Télécom, plusieurs mécanismes de sécurité ont été étudiés et intégrés afin de renforcer la protection de l'infrastructure.

Ces mécanismes reposent sur différentes technologies complémentaires permettant de contrôler les accès, de surveiller les communications et de faciliter l'administration des services réseau.

Les principaux services abordés dans ce projet sont :

- Le système de prévention des intrusions (IPS).
- Le portail captif avec authentification Active Directory.
- L'intégration LDAP.
- La plateforme GLPI hébergée dans une zone DMZ.

## 2. Système de prévention des intrusions (IPS)

### 2.1. Présentation

Le système de prévention des intrusions (Intrusion Prevention System – IPS) constitue un mécanisme de sécurité permettant d'inspecter le trafic réseau afin d'identifier et de bloquer certaines activités malveillantes.

Dans le cadre de ce projet, la fonctionnalité IPS de FortiGate contribue à renforcer la protection du réseau contre différentes menaces.

### 2.2. Objectifs

L'utilisation de l'IPS vise à :

- Détecter les activités réseau suspectes.
- Identifier certains comportements associés aux attaques connues.
- Bloquer les communications correspondant aux signatures de menaces configurées.
- Renforcer la protection des ressources internes.
- Compléter les mécanismes classiques de filtrage réseau.

### 2.3. Apport pour l'infrastructure

L'intégration de l'IPS permet d'ajouter une couche de protection supplémentaire au niveau du pare-feu, en complément des politiques de filtrage et du contrôle des communications.

## 3. Portail captif et authentification

### 3.1. Présentation

Le portail captif est un mécanisme permettant de contrôler l'accès au réseau à travers une interface d'authentification.

Dans ce projet, le portail captif a été associé à Active Directory afin d'utiliser les comptes utilisateurs du domaine pour l'authentification.

### 3.2. Fonctionnement général

Le processus d'authentification repose sur les étapes suivantes :

1. L'utilisateur tente d'accéder au réseau ou au service protégé.
2. Il est redirigé vers le portail captif.
3. Il saisit ses identifiants.
4. Les informations d'authentification sont vérifiées à travers l'intégration avec Active Directory via LDAP.
5. L'accès est accordé ou refusé selon le résultat de l'authentification et les règles configurées.

### 3.3. Avantages

- Centralisation de l'authentification.
- Utilisation des comptes existants dans Active Directory.
- Meilleur contrôle des accès utilisateurs.
- Réduction de la gestion individuelle des comptes.
- Renforcement de la traçabilité des accès.

## 4. Intégration Active Directory et LDAP

### 4.1. Présentation d'Active Directory

Active Directory (AD) est un service d'annuaire Microsoft permettant de centraliser la gestion des utilisateurs, des groupes et des ressources d'un domaine Windows.

Dans le cadre du projet, Windows Server 2019 a été utilisé pour mettre en place l'environnement Active Directory.

### 4.2. Protocole LDAP

LDAP (Lightweight Directory Access Protocol) est un protocole permettant d'interroger et de consulter les informations stockées dans un service d'annuaire.

Son intégration permet aux services compatibles de communiquer avec Active Directory pour vérifier les informations des utilisateurs et exploiter les groupes définis dans l'annuaire.

### 4.3. Intégration dans le projet

L'intégration AD/LDAP permet notamment :

- La centralisation des comptes utilisateurs.
- L'authentification des utilisateurs du domaine.
- L'exploitation des groupes Active Directory.
- L'intégration avec le portail captif FortiGate.
- La gestion simplifiée des accès aux services concernés.

## 5. Mise en place d'une zone DMZ

### 5.1. Présentation

Une DMZ (Demilitarized Zone) est une zone réseau distincte utilisée pour héberger des services nécessitant une séparation par rapport au réseau interne.

Dans ce projet, la DMZ accueille le serveur GLPI afin de séparer ce service des autres ressources du réseau LAN.

### 5.2. Objectifs

La mise en place de cette zone vise à :

- Isoler les services hébergés de l'infrastructure interne.
- Contrôler les communications entre les différentes zones.
- Limiter l'exposition directe des ressources internes.
- Faciliter l'application de politiques de filtrage spécifiques.

## 6. Déploiement de GLPI

### 6.1. Présentation

GLPI est une solution open source de gestion des services informatiques (ITSM) permettant notamment de gérer les équipements, les demandes d'assistance et les incidents informatiques.

Dans le cadre du projet, GLPI version 10 a été installé sur une machine virtuelle Debian 11 hébergée dans la DMZ.

### 6.2. Intégration LDAP

L'intégration LDAP permet de connecter GLPI à Active Directory afin de faciliter l'importation et la gestion des utilisateurs du domaine.

Cette intégration contribue à centraliser les informations utilisateurs et à simplifier l'administration de la plateforme.

### 6.3. Apports de GLPI

L'utilisation de GLPI permet notamment de :

- Centraliser les informations relatives au parc informatique.
- Organiser la gestion des incidents et des demandes.
- Faciliter le suivi des interventions informatiques.
- Améliorer la gestion des ressources IT.
- Exploiter les comptes utilisateurs issus d'Active Directory.

## 7. Complémentarité des mécanismes de sécurité

Les différents services intégrés remplissent des fonctions complémentaires :

| Mécanisme | Fonction principale |
|---|---|
| FortiGate IPS | Détection et prévention des intrusions |
| Portail captif | Contrôle de l'accès au réseau |
| Active Directory | Gestion centralisée des utilisateurs |
| LDAP | Communication avec le service d'annuaire |
| DMZ | Isolation des services |
| GLPI | Gestion des services informatiques |

L'association de ces mécanismes permet de renforcer la sécurité globale de l'infrastructure et d'améliorer l'administration des ressources informatiques.

## 8. Conclusion

L'intégration des différents services de sécurité permet de compléter l'architecture réseau conçue dans le cadre de ce projet.

La combinaison de FortiGate, de l'IPS, du portail captif, d'Active Directory, de LDAP et de GLPI contribue à améliorer le contrôle des accès, la protection des ressources et la gestion de l'infrastructure informatique.

Ces composants constituent des éléments importants de la solution globale de sécurisation du réseau LAN.
