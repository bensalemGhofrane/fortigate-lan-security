
# 05 – Politiques de sécurité et contrôle des accès

## 1. Introduction

La mise en place de politiques de sécurité constitue une étape essentielle dans la protection de l'infrastructure LAN.

Après la segmentation du réseau en plusieurs VLAN et l'intégration des pare-feu FortiGate, il est nécessaire de définir des règles permettant de contrôler les communications entre les différents segments.

L'objectif est de garantir que chaque département accède uniquement aux ressources nécessaires, tout en assurant la disponibilité des services et la protection des données sensibles.

## 2. Objectifs des politiques de sécurité

Les politiques de sécurité définies dans le cadre du projet visent à :

- Contrôler les communications entre les différents VLAN.
- Limiter les accès non autorisés.
- Protéger les départements manipulant des informations sensibles.
- Autoriser les communications nécessaires au fonctionnement de l'entreprise.
- Renforcer la sécurité globale du réseau LAN.
- Centraliser le contrôle des flux à travers les mécanismes de sécurité FortiGate.

## 3. Politique de communication entre les VLAN

La politique de communication repose sur les besoins fonctionnels des différents départements.

Les règles principales sont présentées dans le tableau suivant :

| Source | Destination | Politique |
|---|---|---|
| VLAN 10 – Direction / IT | Tous les VLAN | Autorisé |
| VLAN 20 – ROC | Autres VLAN | Autorisé selon les besoins |
| VLAN 30 – Commerce | Autres VLAN | Autorisé selon les besoins |
| VLAN 40 – Finance | VLAN 50 – RH | Bloqué |
| VLAN 50 – RH | VLAN 40 – Finance | Bloqué |
| VLAN 60 – CSC | Autres VLAN | Autorisé selon les besoins |
| VLAN 70 – Services / ROC | Autres VLAN | Autorisé selon les besoins |

Cette politique permet de maintenir les communications nécessaires tout en assurant l'isolation entre les départements Finance et Ressources humaines.

## 4. Isolation des départements sensibles

### 4.1. Département Finance

Le VLAN 40 est dédié au département Finance.

Compte tenu de la sensibilité des informations financières, ses communications avec le VLAN des Ressources humaines sont interdites.

### 4.2. Département Ressources humaines

Le VLAN 50 est dédié au département des Ressources humaines.

L'isolation entre les VLAN 40 et 50 permet de limiter les échanges directs entre ces deux départements et de renforcer la confidentialité des données.

### 4.3. Objectif de l'isolation

Cette séparation contribue à :

- Réduire les accès non nécessaires.
- Limiter l'exposition des données sensibles.
- Réduire les risques de propagation d'incidents entre les segments concernés.
- Renforcer la confidentialité des informations internes.

## 5. Rôle des pare-feu FortiGate

Les pare-feu FortiGate constituent un élément central de la stratégie de sécurité.

Ils permettent notamment de mettre en œuvre différents mécanismes :

- Filtrage du trafic réseau.
- Contrôle des communications.
- Application de politiques de sécurité.
- Prévention des intrusions (IPS).
- Gestion des accès aux ressources réseau.
- Surveillance des événements de sécurité.

Ces mécanismes contribuent à renforcer la protection des communications et des ressources internes.

## 6. Authentification et contrôle d'accès

Le projet intègre également un mécanisme d'authentification basé sur Active Directory (AD) et LDAP.

Cette intégration permet d'utiliser les comptes utilisateurs du domaine pour gérer l'accès aux services concernés.

Le portail captif constitue un mécanisme complémentaire permettant de contrôler l'accès au réseau selon les modalités d'authentification définies.

L'utilisation d'Active Directory facilite ainsi la centralisation de la gestion des utilisateurs.

## 7. Journalisation et surveillance

La surveillance des événements constitue un élément important de la politique de sécurité.

Les mécanismes de journalisation permettent notamment de :

- Suivre les événements liés aux communications réseau.
- Identifier les tentatives d'accès non autorisées.
- Analyser les événements détectés par les mécanismes de sécurité.
- Faciliter le diagnostic des incidents.
- Améliorer la visibilité sur l'activité du réseau.

## 8. Apports des politiques de sécurité

La définition de ces politiques apporte plusieurs bénéfices :

- Meilleur contrôle des communications inter-VLAN.
- Protection renforcée des départements sensibles.
- Centralisation de la gestion des accès.
- Réduction de la surface d'exposition du réseau.
- Amélioration de la visibilité sur les événements de sécurité.
- Renforcement de la confidentialité et de l'intégrité des données.

## 9. Conclusion

Les politiques de sécurité définies dans ce projet permettent d'encadrer les communications entre les différents segments du réseau LAN.

L'association de la segmentation VLAN, des mécanismes de filtrage FortiGate et de l'authentification basée sur Active Directory constitue une approche complémentaire pour renforcer la sécurité de l'infrastructure.

Ces mécanismes contribuent à construire une architecture réseau mieux contrôlée, plus organisée et plus résiliente face aux risques de sécurité.
