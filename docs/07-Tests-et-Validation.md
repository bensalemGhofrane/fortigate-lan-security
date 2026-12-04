
# 07 – Tests et validation de la solution

## 1. Introduction

Après la conception et la mise en place de l'architecture réseau, une phase de validation a été réalisée afin de vérifier le fonctionnement des différents composants de l'infrastructure.

Cette étape permet de contrôler la connectivité réseau, le fonctionnement de la segmentation VLAN, le routage inter-VLAN ainsi que les mécanismes de redondance et les services mis en place.

Les tests ont été effectués dans un environnement virtualisé afin de vérifier la cohérence de l'architecture et le respect des objectifs du projet.

## 2. Objectifs des tests

La phase de validation vise à :

- Vérifier la connectivité entre les équipements réseau.
- Contrôler l'accessibilité des passerelles de chaque VLAN.
- Vérifier le fonctionnement du routage inter-VLAN.
- Contrôler les règles de communication entre les départements.
- Vérifier l'isolation des VLAN Finance et RH.
- Valider les mécanismes de redondance des commutateurs.
- Vérifier le fonctionnement de la plateforme GLPI.

## 3. Tests de connectivité réseau

### 3.1. Vérification des passerelles

Un premier ensemble de tests consiste à vérifier l'accessibilité des passerelles configurées pour chaque VLAN.

La commande `ping` permet de contrôler la connectivité IP entre les équipements et leurs passerelles respectives.

**Résultat attendu :**

Les équipements doivent pouvoir communiquer avec la passerelle correspondant à leur VLAN.

### 3.2. Vérification de la communication inter-VLAN

Des tests de connectivité sont réalisés entre des équipements appartenant à différents VLAN.

L'objectif est de vérifier le fonctionnement du routage inter-VLAN assuré par les commutateurs de niveau 3.

**Résultat attendu :**

Les communications autorisées doivent fonctionner conformément à la politique réseau définie.

## 4. Tests de segmentation et d'isolation des VLAN

Une attention particulière est accordée à la séparation des différents départements et à l'isolation des VLAN Finance et Ressources humaines.

| Test | Source | Destination | Résultat attendu |
|---|---|---|---|
| Test 1 | VLAN 10 | VLAN 20 | Autorisé |
| Test 2 | VLAN 10 | VLAN 40 | Autorisé |
| Test 3 | VLAN 40 | VLAN 50 | Bloqué |
| Test 4 | VLAN 50 | VLAN 40 | Bloqué |
| Test 5 | VLAN 20 | VLAN 30 | Selon la politique configurée |
| Test 6 | VLAN 60 | VLAN 70 | Selon la politique configurée |

Ces vérifications permettent de contrôler l'application des règles de communication et de confirmer la séparation logique des réseaux.

## 5. Tests des mécanismes de redondance

### 5.1. Vérification de la redondance des commutateurs

L'architecture repose sur deux commutateurs de niveau 3, ADMIN et ADJOINT, afin d'améliorer la disponibilité du réseau.

Les vérifications portent notamment sur :
- L'état des commutateurs.
- Le fonctionnement du mécanisme HSRP.
- L'état des liens redondants.
- Le fonctionnement du protocole STP.
- La disponibilité des chemins de communication.

### 5.2. Vérification du fonctionnement de HSRP

HSRP (Hot Standby Router Protocol) permet de mettre en place une passerelle virtuelle partagée entre plusieurs équipements.

Ce mécanisme permet d'assurer la continuité de la passerelle en cas d'indisponibilité du commutateur actif.

**Résultat attendu :**

La passerelle virtuelle doit rester disponible grâce au mécanisme de redondance configuré.

### 5.3. Vérification de STP et EtherChannel

Les mécanismes STP et EtherChannel contribuent à améliorer la disponibilité et la stabilité des liaisons réseau.

Les vérifications portent sur :
- La prévention des boucles de niveau 2 grâce à STP.
- L'état des liens regroupés dans EtherChannel.
- La disponibilité des connexions entre les commutateurs.

## 6. Tests de la plateforme GLPI

La plateforme GLPI installée sur Debian 11 a également fait l'objet de vérifications.

Les tests portent notamment sur :
- L'accessibilité du serveur Debian.
- L'accès à l'interface web GLPI.
- Le fonctionnement de la plateforme GLPI 10.
- L'accès aux fonctionnalités de gestion des tickets.
- La consultation et le suivi des demandes informatiques.

**Résultat attendu :**

La plateforme GLPI doit être accessible et permettre l'utilisation des fonctionnalités de gestion des services informatiques.

![Interface de gestion des tickets GLPI](../images/glpi-interface-ticket.png)

## 7. Vérification du durcissement des équipements

Des mesures de sécurisation ont été prises en compte dans la configuration des équipements réseau.

Les vérifications concernent notamment :
- L'application des mesures de durcissement retenues.
- La limitation des protocoles et services inutiles.
- La sécurisation de l'administration des équipements.
- La vérification des configurations des commutateurs.
- La cohérence des paramètres réseau.

## 8. Synthèse des tests

| Élément vérifié | Objectif | Résultat attendu |
|---|---|---|
| Passerelles VLAN | Vérifier la connectivité locale | Passerelles accessibles |
| Routage inter-VLAN | Vérifier les communications entre VLAN | Communications conformes aux règles |
| Segmentation VLAN | Séparer les départements | Séparation logique fonctionnelle |
| Isolation Finance/RH | Empêcher les communications entre VLAN 40 et 50 | Communication bloquée |
| HSRP | Assurer la redondance de la passerelle | Passerelle virtuelle disponible |
| STP | Prévenir les boucles réseau | Topologie stable |
| EtherChannel | Regrouper plusieurs liens physiques | Liens opérationnels |
| GLPI | Vérifier le service de gestion informatique | Interface accessible |
| Durcissement | Renforcer la sécurité des équipements | Configuration conforme aux mesures retenues |

## 9. Perspectives de validation

L'intégration future d'une solution FortiGate matérielle ou virtuelle permettrait d'étendre les possibilités de validation.

Des tests complémentaires pourraient alors porter sur :
- Le fonctionnement du cluster FortiGate en haute disponibilité.
- L'application des politiques de filtrage.
- La détection et la prévention des intrusions avec IPS.
- L'authentification des utilisateurs via un portail captif.
- L'intégration avec Active Directory et LDAP.
- Le contrôle des communications entre les différentes zones réseau.

Ces tests constituent des perspectives d'évolution et ne font pas partie des validations réalisées dans la maquette présentée.

## 10. Conclusion

La phase de tests et de validation permet de vérifier la cohérence de l'architecture réseau conçue et le fonctionnement des mécanismes effectivement mis en place.

Les vérifications portent principalement sur la connectivité, la segmentation VLAN, le routage inter-VLAN, la redondance des commutateurs, le durcissement des équipements et le fonctionnement de GLPI.

Les résultats obtenus permettent d'évaluer la solution réalisée et de mettre en évidence les possibilités d'évolution vers une architecture intégrant une solution FortiGate.
