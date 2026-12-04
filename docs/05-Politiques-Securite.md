
# 05 – Politiques de sécurité et contrôle des accès

## 1. Introduction

La mise en place de mesures de sécurité constitue une étape essentielle dans la protection d'une infrastructure LAN.

Dans le cadre de ce projet, plusieurs mécanismes ont été étudiés et configurés afin d'organiser les communications entre les différents segments du réseau et de limiter les accès non nécessaires.

La segmentation VLAN, associée aux configurations de sécurisation des commutateurs, constitue la première couche de protection de l'infrastructure.

L'intégration d'une solution professionnelle telle que FortiGate représente une perspective d'évolution permettant de renforcer davantage le contrôle des communications.

## 2. Objectifs des politiques de sécurité

Les mesures de sécurité définies dans le cadre du projet visent à :

- Organiser les communications entre les différents VLAN.
- Limiter les communications non nécessaires.
- Isoler les départements manipulant des informations sensibles.
- Renforcer la sécurité des équipements réseau.
- Réduire les risques d'accès non autorisés.
- Préparer l'intégration de mécanismes de filtrage complémentaires.

## 3. Politique de communication entre les VLAN

Une politique de communication a été définie en fonction des besoins des différents départements.

Les principales règles sont les suivantes :

| Source | Destination | Politique |
|---|---|---|
| VLAN 10 – Direction / IT | Tous les VLAN | Autorisé |
| VLAN 20 – ROC | Autres VLAN | Autorisé selon la politique définie |
| VLAN 30 – Commerce | Autres VLAN | Autorisé selon la politique définie |
| VLAN 40 – Finance | VLAN 50 – RH | Bloqué |
| VLAN 50 – RH | VLAN 40 – Finance | Bloqué |
| VLAN 60 – CSC | Autres VLAN | Autorisé selon la politique définie |
| VLAN 70 – Services / ROC | Autres VLAN | Autorisé selon la politique définie |

Cette organisation permet de maintenir les communications nécessaires au fonctionnement de l'infrastructure tout en séparant les départements Finance et Ressources humaines.

## 4. Isolation des départements sensibles

### 4.1. Département Finance

Le VLAN 40 est réservé au département Finance.

En raison de la sensibilité des informations traitées, les communications entre ce VLAN et le VLAN des Ressources humaines sont interdites conformément à la politique réseau définie.

### 4.2. Département Ressources humaines

Le VLAN 50 est dédié au département des Ressources humaines.

Son isolation vis-à-vis du VLAN Finance permet de limiter les échanges directs entre les deux départements.

### 4.3. Objectifs de l'isolation

Cette séparation logique contribue à :

- Limiter les communications non nécessaires.
- Réduire l'exposition des données sensibles.
- Séparer les environnements des différents départements.
- Renforcer la confidentialité des informations internes.

## 5. Sécurisation des équipements réseau

Plusieurs mesures de durcissement ont été intégrées aux configurations des commutateurs.

Elles comprennent notamment :

- La désactivation des ports inutilisés.
- La sécurisation des accès console et VTY.
- Le chiffrement des mots de passe.
- L'activation de la journalisation (Logging).
- La désactivation des protocoles VTP et CDP.
- La mise en place de mécanismes de protection des ports (Port Security).

Ces mesures permettent de réduire les risques liés à l'utilisation non autorisée des équipements réseau.

## 6. Perspectives d'amélioration avec FortiGate

L'intégration future d'un pare-feu FortiGate permettrait de renforcer le contrôle des communications au sein de l'infrastructure.

Les fonctionnalités envisagées comprennent :

- Le filtrage des flux réseau.
- La création de politiques de sécurité centralisées.
- Le contrôle des communications entre les VLAN.
- La prévention des intrusions (IPS).
- L'inspection du trafic réseau.
- La journalisation et l'analyse des événements de sécurité.

Ces fonctionnalités constitueraient une couche de protection complémentaire aux mécanismes déjà configurés sur les commutateurs.

## 7. Authentification et contrôle d'accès : perspectives

La centralisation de l'authentification représente une autre possibilité d'amélioration de l'infrastructure.

L'utilisation d'Active Directory (AD) et du protocole LDAP pourrait permettre de centraliser la gestion des comptes utilisateurs et de faciliter leur authentification auprès des services compatibles.

Un portail captif pourrait également être envisagé afin de contrôler l'accès au réseau selon les règles d'authentification définies.

Ces mécanismes sont présentés comme des possibilités d'évolution et non comme des fonctionnalités dont le déploiement est confirmé dans le cadre du projet.

## 8. Journalisation et surveillance

La journalisation constitue un élément important de l'administration et de la sécurisation d'une infrastructure réseau.

Les mécanismes de Logging configurés sur les équipements permettent de conserver des informations sur les événements et de faciliter les opérations de diagnostic.

Une évolution vers une solution centralisée de supervision et d'analyse des événements permettrait notamment de :

- Regrouper les journaux provenant des équipements.
- Faciliter l'identification des anomalies.
- Améliorer le suivi de l'activité réseau.
- Accélérer l'analyse des incidents.
- Renforcer la visibilité sur l'infrastructure.

## 9. Apports des mesures de sécurité

Les mécanismes étudiés et configurés apportent plusieurs avantages :

- Meilleure organisation des communications inter-VLAN.
- Isolation logique des départements sensibles.
- Renforcement de la sécurité des commutateurs.
- Réduction des risques liés aux accès non autorisés.
- Amélioration de l'administration de l'infrastructure.
- Préparation à l'intégration de solutions de sécurité avancées.

## 10. Conclusion

La sécurisation du réseau LAN repose sur plusieurs mécanismes complémentaires, notamment la segmentation VLAN, l'isolation des départements sensibles et le durcissement des équipements réseau.

Ces mesures constituent une première couche de protection de l'infrastructure.

L'intégration future de solutions telles que FortiGate, associée à des mécanismes d'authentification centralisée et de surveillance, permettrait de renforcer davantage la sécurité et le contrôle des communications.
