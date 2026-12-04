
# 04 – Architecture de la solution FortiGate

## 1. Introduction

Dans le cadre du projet de sécurisation du réseau LAN de Tunisie Télécom, une solution basée sur les pare-feu FortiGate a été conçue afin de renforcer la protection de l'infrastructure réseau.

L'architecture repose sur deux machines virtuelles FortiGate configurées en haute disponibilité (High Availability – HA), selon le mode Active-Passive.

Cette approche permet de garantir la continuité du service de sécurité en cas de défaillance du pare-feu principal.

## 2. Présentation de la solution

La solution mise en place repose sur les composants suivants :

- Deux instances FortiGate-VM64-KVM.
- Une configuration en cluster HA Active-Passive.
- Des interfaces dédiées aux connexions WAN et LAN.
- Des interfaces dédiées à la synchronisation du cluster.
- Des sous-interfaces VLAN pour la gestion des différents réseaux.
- Une adresse IP virtuelle de gestion du cluster.

L'objectif est de centraliser le contrôle des flux réseau et de renforcer la sécurité des communications entre les différents segments du LAN.

## 3. Architecture générale

L'architecture FortiGate est organisée autour de deux pare-feu virtuels :

- **FortiGate principal :** assure le traitement des flux réseau en fonctionnement normal.
- **FortiGate secondaire :** reste en attente et prend automatiquement le relais en cas de défaillance du nœud principal.

Les deux équipements fonctionnent comme un cluster logique afin d'assurer la continuité des services de sécurité.

## 4. Configuration des interfaces réseau

Les interfaces réseau ont été organisées selon leurs fonctions respectives.

| Interface | Fonction |
|---|---|
| Port1 | Connexion WAN |
| Port2 | Connexion LAN |
| Port3 | Connexion LAN / Trunk |
| Port5 | Synchronisation HA |
| Port6 | Synchronisation HA |

Les interfaces Port2 et Port3 permettent notamment de transporter les communications associées aux différents VLAN.

Les interfaces Port5 et Port6 sont réservées aux échanges nécessaires au fonctionnement du cluster HA.

## 5. Haute disponibilité (HA)

### 5.1. Principe Active-Passive

Le mode Active-Passive permet de disposer de deux pare-feu ayant des rôles complémentaires.

En fonctionnement normal, le nœud principal traite les communications réseau et applique les politiques de sécurité.

Le nœud secondaire surveille l'état du cluster et maintient la synchronisation nécessaire pour assurer une reprise du service en cas de défaillance.

### 5.2. Synchronisation du cluster

La synchronisation entre les deux instances permet de maintenir une configuration cohérente au sein du cluster.

Elle concerne notamment les paramètres de configuration et les informations nécessaires au fonctionnement du cluster.

### 5.3. Basculement automatique (Failover)

En cas de défaillance du nœud actif, le mécanisme de haute disponibilité permet au nœud secondaire de prendre le relais.

Ce mécanisme réduit les interruptions de service et améliore la disponibilité de l'infrastructure de sécurité.

## 6. Adresse IP virtuelle de gestion

Une adresse IP virtuelle a été définie pour faciliter l'administration du cluster.

**Adresse IP virtuelle :** `192.168.22.145`

Cette adresse constitue un point d'accès logique pour la gestion de l'environnement FortiGate.

Elle permet de simplifier l'accès administratif indépendamment du nœud actif du cluster.

## 7. Intégration dans l'architecture LAN

Les pare-feu FortiGate s'intègrent dans l'architecture LAN segmentée précédemment présentée.

Ils participent au contrôle des communications entre les différents segments réseau et à l'application des politiques de sécurité.

Leur intégration permet notamment :

- Le contrôle des flux réseau.
- La gestion des communications entre les VLAN.
- La mise en œuvre de politiques de filtrage.
- La protection des ressources internes.
- La centralisation des mécanismes de sécurité.

## 8. Environnement de virtualisation

La solution a été développée et testée dans un environnement virtualisé.

Les principales technologies utilisées sont :

- **FortiGate-VM64-KVM :** solution de pare-feu virtualisée.
- **GNS3 :** première plateforme utilisée pour la simulation réseau.
- **VMware Workstation :** environnement de virtualisation des machines.
- **EVE-NG :** environnement utilisé pour la mise en place et les tests de l'architecture réseau.

Cette approche permet de concevoir, configurer et tester l'infrastructure avant son éventuel déploiement dans un environnement réel.

## 9. Apports de l'architecture

L'intégration de deux pare-feu FortiGate en haute disponibilité apporte plusieurs avantages :

- Amélioration de la disponibilité des services de sécurité.
- Réduction des risques d'interruption liés à une panne matérielle ou logicielle.
- Centralisation du contrôle des communications.
- Meilleure gestion des flux entre les différents VLAN.
- Renforcement de la protection de l'infrastructure LAN.

## 10. Conclusion

L'architecture FortiGate constitue l'élément central de la solution de sécurisation du réseau LAN.

Le déploiement de deux instances virtuelles en mode Active-Passive permet d'améliorer la disponibilité des services de sécurité tout en assurant un contrôle centralisé des communications réseau.

Cette architecture constitue la base des mécanismes de filtrage, de prévention des intrusions et de contrôle d'accès présentés dans les prochaines parties du projet.
