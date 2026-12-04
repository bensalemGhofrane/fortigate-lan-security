
# 07 – Tests et validation de la solution

## 1. Introduction

Après la conception et la mise en place de l'architecture réseau et de la solution de sécurité FortiGate, une phase de validation est nécessaire afin de vérifier le bon fonctionnement des différents composants.

Cette étape consiste à réaliser plusieurs tests permettant d'évaluer la connectivité réseau, l'isolation des VLAN, la disponibilité du cluster FortiGate et le fonctionnement des services intégrés.

Les tests sont réalisés dans un environnement virtualisé afin de valider les mécanismes configurés et d'identifier les éventuelles anomalies.

## 2. Objectifs des tests

La phase de validation vise à :

- Vérifier la connectivité entre les différents segments réseau.
- Contrôler l'application des règles de communication inter-VLAN.
- Vérifier l'isolation des départements Finance et Ressources humaines.
- Valider le fonctionnement du cluster FortiGate en haute disponibilité.
- Tester l'intégration Active Directory / LDAP.
- Vérifier l'accessibilité des services hébergés dans la DMZ.
- Évaluer le fonctionnement des mécanismes de sécurité.

## 3. Tests de connectivité réseau

### 3.1. Vérification des passerelles

Un premier ensemble de tests consiste à vérifier l'accessibilité des passerelles configurées pour chaque VLAN.

La commande `ping` permet de contrôler la connectivité IP entre les équipements et leurs passerelles respectives.

**Résultat attendu :**

Les équipements doivent pouvoir communiquer avec la passerelle correspondant à leur VLAN.

### 3.2. Vérification de la communication inter-VLAN

Des tests de connectivité sont réalisés entre des équipements appartenant à différents VLAN.

L'objectif est de vérifier que les communications autorisées fonctionnent conformément à la politique réseau définie.

**Résultat attendu :**

Les communications autorisées doivent être fonctionnelles, tandis que les communications interdites doivent être bloquées.

## 4. Tests d'isolation des VLAN

Une attention particulière est accordée à l'isolation des départements Finance et Ressources humaines.

| Test | Source | Destination | Résultat attendu |
|---|---|---|---|
| Test 1 | VLAN 10 | VLAN 20 | Autorisé |
| Test 2 | VLAN 10 | VLAN 40 | Autorisé |
| Test 3 | VLAN 40 | VLAN 50 | Bloqué |
| Test 4 | VLAN 50 | VLAN 40 | Bloqué |
| Test 5 | VLAN 20 | VLAN 30 | Selon la politique configurée |
| Test 6 | VLAN 60 | VLAN 70 | Selon la politique configurée |

Ces tests permettent de vérifier la cohérence entre la segmentation logique du réseau et les règles de sécurité appliquées.

## 5. Tests de haute disponibilité FortiGate

### 5.1. Vérification de l'état du cluster

Une vérification de l'état du cluster HA est effectuée afin de confirmer le fonctionnement des deux instances FortiGate.

Les éléments observés comprennent :

- L'identification du nœud principal.
- L'identification du nœud secondaire.
- L'état de synchronisation du cluster.
- La disponibilité des interfaces dédiées au heartbeat.

### 5.2. Vérification du mécanisme de basculement

Le mécanisme de basculement (Failover) est évalué afin de vérifier la capacité du nœud secondaire à prendre le relais en cas d'indisponibilité du nœud principal.

**Résultat attendu :**

Le nœud secondaire doit pouvoir devenir actif lorsque le nœud principal est déclaré indisponible, conformément à la configuration HA.

## 6. Tests d'authentification Active Directory / LDAP

Les tests d'authentification permettent de vérifier l'intégration entre les services FortiGate, Active Directory et LDAP.

Les vérifications portent notamment sur :

- La communication avec le serveur Active Directory.
- La disponibilité du service LDAP.
- La reconnaissance des comptes utilisateurs.
- L'authentification à travers le portail captif.
- L'importation des utilisateurs dans GLPI.

**Résultat attendu :**

Les utilisateurs disposant d'identifiants valides doivent pouvoir s'authentifier sur les services concernés, selon les autorisations configurées.

## 7. Tests des services hébergés dans la DMZ

La validation de la DMZ consiste à vérifier l'accessibilité du serveur GLPI et le fonctionnement de ses services.

Les tests portent sur :

- L'accessibilité du serveur Debian 11.
- L'accès à l'interface web GLPI.
- La disponibilité de la plateforme GLPI 10.
- La communication avec Active Directory via LDAP.
- Le respect des règles de communication entre la DMZ et les autres zones réseau.

**Résultat attendu :**

Le service GLPI doit être accessible depuis les zones autorisées et les communications doivent respecter les politiques de sécurité définies.

## 8. Validation des mécanismes de sécurité

Les mécanismes de sécurité intégrés sont également vérifiés afin de s'assurer de leur disponibilité et de leur cohérence avec l'architecture.

| Mécanisme | Élément vérifié |
|---|---|
| VLAN | Séparation logique des réseaux |
| Routage inter-VLAN | Connectivité entre les segments autorisés |
| FortiGate HA | Disponibilité et synchronisation du cluster |
| IPS | Fonctionnement du mécanisme de prévention des intrusions |
| Portail captif | Authentification des utilisateurs |
| LDAP | Communication avec Active Directory |
| DMZ | Isolation du serveur GLPI |

## 9. Synthèse des tests

Les différents tests permettent d'évaluer le comportement de la solution sur plusieurs aspects :

- La connectivité et l'organisation logique du réseau.
- Le respect des politiques de communication.
- L'isolation des départements sensibles.
- La disponibilité des équipements de sécurité.
- Le fonctionnement des services d'authentification.
- L'accessibilité contrôlée des services hébergés dans la DMZ.

Les résultats détaillés et les captures d'écran associées peuvent être ajoutés afin de documenter les vérifications réalisées.

## 10. Conclusion

La phase de tests et de validation constitue une étape indispensable dans la réalisation du projet.

Elle permet de vérifier la cohérence de l'architecture conçue et le fonctionnement des différents mécanismes de sécurité intégrés.

L'ensemble de ces vérifications contribue à évaluer la pertinence de la solution FortiGate pour la sécurisation du réseau LAN et à identifier les éventuelles améliorations à apporter.
