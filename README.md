
# 🔐 Étude et conception d'une solution FortiGate pour la sécurisation d'un réseau LAN

<p align="center">
  <strong>Projet de fin d'études – Licence</strong><br>
  Tunisie Télécom – Kébili, Tunisie
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Cybersecurity-red">
  <img src="https://img.shields.io/badge/Network-LAN%20Security-blue">
  <img src="https://img.shields.io/badge/Firewall-FortiGate-orange">
  <img src="https://img.shields.io/badge/Status-Documentation%20en%20cours-yellow">
</p>

---

## 📌 Présentation du projet

Ce projet de fin d'études porte sur l'étude et la conception d'une solution de sécurisation d'un réseau LAN au sein de Tunisie Télécom – Kébili.

L'objectif principal est de renforcer la sécurité de l'infrastructure réseau à travers une architecture organisée, segmentée et résiliente, en s'appuyant sur les technologies de commutation, de routage et les mécanismes de sécurité proposés par FortiGate.

La solution étudiée repose notamment sur la segmentation VLAN, la redondance réseau, le contrôle des communications et l'intégration de services d'authentification et d'administration.

## 🎯 Objectifs

- Concevoir une architecture LAN sécurisée et évolutive.
- Segmenter le réseau selon les différents départements.
- Mettre en place des mécanismes de redondance réseau.
- Contrôler les communications inter-VLAN.
- Étudier l'intégration de pare-feu FortiGate en haute disponibilité.
- Renforcer la sécurité des accès et des ressources internes.
- Intégrer des services centralisés d'authentification et de gestion informatique.

## 🏗️ Architecture du réseau

L'infrastructure étudiée comprend plusieurs composants :

- Commutateurs administrables de niveau 3.
- Segmentation logique en sept VLAN.
- Routage inter-VLAN.
- Mécanismes de redondance et de haute disponibilité.
- Cluster de deux pare-feu FortiGate en mode Active-Passive.
- Serveur Windows Server 2019 avec Active Directory.
- Serveur Debian 11 hébergeant GLPI 10.
- Zone DMZ pour l'hébergement des services concernés.

## 🌐 Segmentation VLAN

| VLAN | Département | Réseau IP |
|---|---|---|
| 10 | Direction / IT | 192.168.10.0/24 |
| 20 | ROC | 192.168.20.0/24 |
| 30 | Commerce | 192.168.30.0/24 |
| 40 | Finance | 192.168.40.0/24 |
| 50 | Ressources humaines | 192.168.50.0/24 |
| 60 | CSC | 192.168.60.0/24 |
| 70 | Services / ROC | 192.168.70.0/24 |

Chaque VLAN dispose d'une passerelle dédiée suivant le schéma `192.168.X.254`.

Une politique d'isolation spécifique est prévue entre les VLAN Finance et Ressources humaines.

## 🛡️ Technologies et outils utilisés

| Catégorie | Technologies |
|---|---|
| Sécurité réseau | FortiGate |
| Commutation | VLAN, STP, HSRP, Port-Channel |
| Routage | Inter-VLAN, OSPF |
| Haute disponibilité | FortiGate HA Active-Passive |
| Systèmes | Windows Server 2019, Debian 11 |
| Annuaire | Active Directory, LDAP |
| Gestion IT | GLPI 10 |
| Virtualisation | VMware Workstation |
| Simulation réseau | GNS3, EVE-NG |

## 🔧 Mécanismes de sécurité étudiés

- Segmentation et isolation des réseaux.
- Filtrage des communications.
- Prévention des intrusions (IPS).
- Authentification via portail captif.
- Intégration Active Directory / LDAP.
- Isolation des services dans une DMZ.
- Gestion centralisée des ressources informatiques avec GLPI.

## 📂 Structure du repository

```text
fortigate-lan-security/
│
├── README.md
│
├── docs/
│   ├── 01-Introduction.md
│   ├── 02-Architecture-Reseau.md
│   ├── 03-Segmentation-VLAN.md
│   ├── 04-Architecture-FortiGate.md
│   ├── 05-Politiques-Securite.md
│   ├── 06-Services-Securite.md
│   ├── 07-Tests-et-Validation.md
│   └── 08-Conclusion-et-Perspectives.md
│
├── images/
│   ├── architecture-globale.png
│   ├── segmentation-vlan.png
│   └── fortigate-ha.png
│
└── presentation/
    └── soutenance.pdf
```

## 📚 Documentation

La documentation technique est organisée en plusieurs parties :

| Fichier | Description |
|---|---|
| [01 – Introduction](docs/01-Introduction.md) | Contexte et objectifs du projet |
| [02 – Architecture réseau](docs/02-Architecture-Reseau.md) | Conception de l'infrastructure |
| [03 – Segmentation VLAN](docs/03-Segmentation-VLAN.md) | Organisation des réseaux logiques |
| [04 – Architecture FortiGate](docs/04-Architecture-FortiGate.md) | Architecture du cluster de sécurité |
| [05 – Politiques de sécurité](docs/05-Politiques-Securite.md) | Contrôle des communications |
| [06 – Services de sécurité](docs/06-Services-Securite.md) | IPS, AD, LDAP, portail captif et GLPI |
| [07 – Tests et validation](docs/07-Tests-et-Validation.md) | Vérification de la solution |
| [08 – Conclusion et perspectives](docs/08-Conclusion-et-Perspectives.md) | Bilan et évolutions possibles |

## 📸 Captures et illustrations

Les schémas d'architecture et les captures d'écran de l'environnement de simulation seront ajoutés progressivement dans le dossier `images/`.

Ils permettront d'illustrer les différentes étapes de conception et de configuration de la solution.

## 🚀 Perspectives

Plusieurs améliorations peuvent être envisagées :

- Intégration d'une solution SIEM pour la centralisation des événements.
- Mise en place d'une supervision réseau avancée.
- Automatisation des configurations avec Ansible.
- Renforcement du contrôle d'accès au réseau avec une solution NAC.
- Amélioration des mécanismes de détection et de réponse aux incidents.

## 👩‍💻 Auteur

**Ghofrane Ben Salem**

Étudiante en Master 2 – Cybersécurité et Industrie Intelligente  
Faculté des Sciences de Sfax – Tunisie

Projet de fin d'études réalisé dans le cadre de la licence.

---

<p align="center">
  <strong>Network Security • Infrastructure Protection • FortiGate</strong>
</p>


## 📸 Aperçu du projet

### 1. Architecture réseau globale
![Architecture réseau globale](images/architecture-reseau-globale.png)

### 2. Segmentation VLAN
![Segmentation VLAN](images/segmentation-vlan.png)

### 3. Topologie des équipements réseau
![Topologie des switches](images/topologie-switches.png)

### 4. Haute disponibilité HSRP
![Architecture HSRP](images/ha-hsrp-switches.png)

### 5. Interface FortiGate
![Interface FortiGate - Journaux](images/fortigate-interface-journaux.png)

### 6. Interface GLPI
![Interface GLPI - Gestion des tickets](images/glpi-interface-ticket.png)

