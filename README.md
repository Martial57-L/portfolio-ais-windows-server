# Projet AIS – Administration Windows Server 2025

## Présentation

Projet d'administration d'une infrastructure Windows Server 2025 réalisé dans le cadre de ma formation Administrateur d'Infrastructures Sécurisées (AIS) chez O'clock.

## Objectifs du projet

- Installer et configurer Windows Server 2025.
- Déployer un domaine Active Directory.
- Configurer les services DNS.
- Administrer les utilisateurs, groupes et unités d'organisation (OU).
- Mettre en place des stratégies de groupe (GPO).
- Sécuriser les accès aux ressources partagées.
- Administrer les serveurs à distance.

## Technologies utilisées

- Windows Server 2025
- Windows 11
- Active Directory Domain Services (AD DS)
- DNS
- GPO
- SMB et NTFS
- RSAT
- Windows Admin Center
- PowerShell

## Réalisations techniques

### 1. Installation et configuration du serveur

- Installation de Windows Server 2025.
- Configuration d'une adresse IP fixe.
- Configuration des paramètres réseau.
- Administration du serveur à distance.

### 2. Active Directory et DNS

- Installation du rôle AD DS.
- Création d'un domaine Active Directory.
- Configuration du service DNS.
- Intégration d'un poste Windows 11 au domaine.
- Création des utilisateurs, groupes et unités d'organisation.
- Application de la méthode AGDLP pour la gestion des permissions.

![Organisation Active Directory](captures/active-directory-ou-groupes.png)

### 3. Gestion des stratégies de groupe (GPO)

- Configuration d'un fond d'écran commun.
- Mise en place d'une bannière de connexion.
- Configuration d'une stratégie de verrouillage des comptes.
- Déploiement de lecteurs réseau.
- Application centralisée des paramètres utilisateurs et ordinateurs.

![Configuration des GPO Windows Server](captures/windows-server-gpo.png)

### 4. Gestion des partages réseau

- Création de dossiers partagés avec le protocole SMB.
- Organisation des ressources par service : Direction, RH et Comptabilité.
- Configuration des permissions de partage et NTFS.
- Gestion des accès à l'aide des groupes Active Directory.
- Application du principe du moindre privilège.

![Partages SMB Windows Server 2025](captures/windows-server-partages-smb.png)

## Vérifications techniques

Les points de contrôle abordés durant les travaux pratiques sont :

- Intégration d'un poste client au domaine.
- Résolution des noms DNS.
- Application des stratégies de groupe.
- Accès aux dossiers partagés.
- Contrôle des permissions utilisateurs.
- Administration à distance.

## Compétences développées

- Administration d'une infrastructure Windows Server.
- Gestion centralisée des identités et des accès.
- Administration des services réseau.
- Sécurisation des ressources informatiques.
- Gestion des stratégies de groupe.
- Documentation technique.

## Bilan

Ce projet m'a permis de développer mes compétences en administration systèmes et réseaux dans un environnement Windows Server.

Les travaux pratiques réalisés m'ont permis de comprendre le fonctionnement d'une infrastructure Active Directory, la gestion centralisée des utilisateurs et la sécurisation des accès aux ressources.

Ce projet s'inscrit dans mon parcours de reconversion professionnelle vers le métier d'administrateur systèmes et réseaux.
