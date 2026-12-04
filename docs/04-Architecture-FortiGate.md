
# 04 – Étude de l'architecture de la solution FortiGate

## 1. Introduction

Dans le cadre du projet de sécurisation du réseau LAN de Tunisie Telecom, l'étude d'une solution basée sur les pare-feu FortiGate a été envisagée afin de renforcer la protection de l'infrastructure réseau.

FortiGate est une solution de sécurité développée par Fortinet. Elle permet notamment de contrôler les communications réseau, de filtrer les flux et de renforcer la protection des infrastructures informatiques.

Dans ce projet, son intégration constitue une perspective d'évolution de l'architecture LAN conçue et simulée.

## 2. Présentation de la solution FortiGate

La solution étudiée repose sur l'utilisation de pare-feu FortiGate virtualisés.

L'architecture envisagée comprend les éléments suivants :

- Deux instances FortiGate-VM64-KVM.
- Une architecture de haute disponibilité (High Availability – HA).
- Un fonctionnement en mode Active-Passive.
- Des interfaces dédiées aux connexions WAN et LAN.
- Des interfaces réservées à la synchronisation du cluster.
- Des sous-interfaces VLAN pour la gestion des différents réseaux.

L'objectif est de disposer d'un point central de contrôle des communications entre les différents segments du réseau.

## 3. Architecture générale envisagée

L'architecture proposée repose sur deux pare-feu virtuels ayant des rôles complémentaires :

- **FortiGate principal (Active) :** assure le traitement des communications réseau et l'application des politiques de sécurité.
- **FortiGate secondaire (Passive) :** reste en attente afin de prendre le relais en cas de défaillance du nœud principal.

Cette architecture permettrait d'améliorer la disponibilité des services de sécurité et de limiter les interruptions en cas de panne.

## 4. Organisation des interfaces réseau

Dans l'architecture étudiée, les interfaces réseau sont organisées selon les fonctions suivantes :

| Interface | Fonction envisagée |
|---|---|
| Port1 | Connexion WAN |
| Port2 | Connexion LAN |
| Port3 | Connexion LAN / Trunk |
| Port5 | Synchronisation HA |
| Port6 | Synchronisation HA |

Les interfaces LAN permettraient de transporter les communications associées aux différents VLAN.

Les interfaces dédiées à la synchronisation seraient utilisées pour les échanges nécessaires au fonctionnement du cluster HA.

## 5. Étude du mécanisme de haute disponibilité

### 5.1. Principe Active-Passive

Le mode Active-Passive repose sur deux pare-feu ayant des rôles distincts.

En fonctionnement normal, le nœud principal traite les communications réseau, tandis que le nœud secondaire reste en attente.

Cette organisation permettrait d'assurer une continuité des services de sécurité en cas de défaillance du nœud actif.

### 5.2. Synchronisation du cluster

Dans une architecture HA, les deux équipements doivent maintenir une configuration cohérente.

La synchronisation permet notamment de partager les paramètres nécessaires au fonctionnement du cluster et à la reprise du service.

### 5.3. Basculement automatique (Failover)

En cas de défaillance du nœud actif, le mécanisme de Failover permettrait au nœud secondaire de prendre le relais.

Ce mécanisme contribuerait à réduire les interruptions et à améliorer la disponibilité de l'infrastructure de sécurité.

## 6. Adresse IP de gestion envisagée

L'architecture étudiée prévoit une adresse IP de gestion :

**Adresse IP :** `192.168.22.145`

Cette adresse figure dans les éléments de conception de la solution et représente un point d'accès administratif envisagé pour l'environnement FortiGate.

Son utilisation effective dépendrait de la configuration et du déploiement de la solution.

## 7. Intégration dans l'architecture LAN

L'intégration future de FortiGate dans l'infrastructure LAN permettrait de renforcer le contrôle des communications entre les différents segments réseau.

Les principales fonctionnalités envisagées sont :

- Le filtrage des flux réseau.
- Le contrôle des communications entre les VLAN.
- La mise en place de politiques de sécurité.
- La protection des ressources internes.
- La centralisation de la gestion des règles de sécurité.

Cette intégration viendrait compléter les mécanismes de segmentation et de sécurisation déjà étudiés au niveau des commutateurs.

## 8. Environnement technique envisagé

L'étude de cette solution s'inscrit dans un environnement de conception et de simulation réseau.

Les technologies associées à l'architecture étudiée comprennent :

- **FortiGate-VM64-KVM :** solution de pare-feu virtualisée.
- **GNS3 :** plateforme de simulation réseau utilisée dans le projet.
- **VMware Workstation :** environnement de virtualisation.
- **EVE-NG :** environnement de simulation réseau utilisé dans le cadre du travail.

Ces outils permettent de concevoir et de préparer l'intégration de nouvelles solutions de sécurité dans une infrastructure réseau.

## 9. Apports attendus de la solution

L'intégration de FortiGate pourrait apporter plusieurs améliorations à l'infrastructure :

- Renforcement du contrôle des communications réseau.
- Filtrage des flux entre les différents segments.
- Protection complémentaire des ressources internes.
- Centralisation des politiques de sécurité.
- Amélioration de la disponibilité grâce à une architecture HA.
- Préparation de l'infrastructure à l'intégration de fonctionnalités de sécurité avancées.

## 10. Conclusion

L'étude de l'architecture FortiGate représente une perspective d'évolution importante pour le projet de sécurisation du réseau LAN de Tunisie Telecom.

L'utilisation de deux instances virtuelles en mode Active-Passive constituerait une solution permettant de renforcer la disponibilité et le contrôle des communications réseau.

Cette proposition pourrait être intégrée ultérieurement afin de compléter les mécanismes de segmentation, de routage et de sécurisation mis en place dans l'infrastructure LAN.
