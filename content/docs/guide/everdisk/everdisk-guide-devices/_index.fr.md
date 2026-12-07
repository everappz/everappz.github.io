---
title: "Se connecter à des serveurs"
date: 2026-08-20
description: "Utilisez l'onglet Appareils d'Everdisk pour vous connecter à d'autres serveurs de votre réseau. Ajoutez et parcourez des serveurs DLNA, WebDAV, FTP, SFTP et SMB et des NAS, diffusez de l'audio et de la vidéo, téléchargez des fichiers, et créez, téléversez, renommez, déplacez ou supprimez sur les serveurs qui l'autorisent."
keywords: ["onglet Appareils Everdisk", "se connecter à un NAS", "client DLNA iPhone", "client WebDAV iPhone", "client FTP iPhone", "client SFTP iPhone", "client SMB iPhone", "se connecter à un partage SMB", "parcourir un serveur réseau", "diffuser depuis un NAS", "télécharger depuis un serveur", "connexion cloud WebDAV"]
tags: ["everdisk", "guide", "devices", "connections"]
readingTime: 9
---


Everdisk n'est pas seulement un disque sans fil - c'est aussi un client pour les autres appareils de votre réseau. L'onglet **Appareils** vous permet de vous connecter à des serveurs **DLNA**, **WebDAV**, **FTP**, **SFTP** et **SMB**, y compris des Mac, PC Windows, machines Linux, NAS et serveurs multimédias, puis de parcourir, diffuser et télécharger leurs fichiers.

## L'écran Appareils

L'onglet Appareils comporte deux parties :

- **Connexions** - les serveurs que vous avez déjà enregistrés.
- **Appareils disponibles** - les serveurs qu'Everdisk détecte automatiquement sur votre réseau local.

Pour vous connecter à un serveur qu'Everdisk a déjà trouvé, il suffit d'appuyer dessus dans **Appareils disponibles**. Pour ajouter un serveur manuellement, appuyez sur le bouton **plus (+)** ou sur **Nouvelle connexion**.

## Ajouter une nouvelle connexion

Appuyez sur **Nouvelle connexion** et choisissez le type de serveur que vous voulez atteindre :

- **DLNA / UPnP** - idéal pour les serveurs multimédias. Diffusez vidéo, musique et photos depuis des médiathèques, des unités de stockage réseau et des TV et ordinateurs compatibles DLNA. Le DLNA est en lecture seule : vous pouvez parcourir, diffuser et télécharger, mais vous ne pouvez pas téléverser ni modifier de fichiers.
- **WebDAV** - connectez-vous à des serveurs de fichiers, des unités de stockage réseau et des lecteurs cloud qui prennent en charge WebDAV. Lecture et écriture lorsque le serveur l'autorise.
- **FTP** - courant sur les routeurs, les unités de stockage réseau et l'hébergement web. Le port par défaut est 21 (990 pour le FTPS sécurisé) ; vous pouvez définir un port personnalisé dans l'adresse, par exemple `ftp://host:2121`. Laissez l'identifiant et le mot de passe vides pour un accès anonyme.
- **SFTP** - connectez-vous de manière sécurisée via SSH. Le port par défaut est 22 ; utilisez un port personnalisé dans l'adresse si besoin, par exemple `sftp://host:2222`.
- **SMB** - connectez-vous à des Mac, PC Windows, serveurs Linux et unités de stockage réseau (NAS) qui partagent des dossiers via **SMB / CIFS**. Saisissez une adresse du type `smb://server-address/share-name/` (exemples : `smb://local-server-name/share-name/folder-path`, `smb://192.168.1.105/share-name/folder-path`, `smb://remote-server.com`). SMB ajoute deux champs facultatifs : un nom de **Groupe de travail**, et une **Version du protocole** que vous pouvez laisser sur **Version automatique** ou forcer sur **SMB1** ou **SMB2**. Si des fichiers ou dossiers comportant des caractères spéciaux refusent de s'ouvrir, essayez de basculer la version sur **SMB1**.

> Everdisk se connecte uniquement à ces protocoles réseau local et directement adressables. Il ne se connecte pas à des comptes cloud comme Google Drive ou Dropbox. Un lecteur cloud n'est accessible que si ce service propose une adresse **WebDAV** que vous pouvez saisir.

## Saisir l'adresse et se connecter

Dans l'éditeur de connexion, renseignez :

- **Titre** - un nom convivial pour la connexion.
- **URL / adresse** - l'adresse du serveur (des exemples sont affichés pour chaque type).
- **Identifiant** et **Mot de passe** - laissez les deux vides si le serveur autorise l'accès anonyme.

Pour le WebDAV, vous pouvez autoriser les certificats non valides si votre serveur en utilise un auto-signé. Si l'identité d'un serveur sécurisé ne peut pas être vérifiée, Everdisk vous demande de confirmer avant de lui faire confiance.

Les utilisateurs gratuits peuvent enregistrer jusqu'à **10** connexions. Premium supprime cette limite.

## Parcourir, diffuser et télécharger

Une fois connecté, appuyez sur le serveur pour l'ouvrir :

- **Parcourez** les dossiers en liste ou en grille, triez-les et voyez les miniatures. Les serveurs DLNA affichent aussi les détails musicaux et les pochettes.
- **Diffusez** de l'audio et de la vidéo. L'audio rejoint la file d'attente du mini-lecteur ; la vidéo se lit en plein écran. La navigation dans le fichier fonctionne pendant la diffusion.
- **Télécharger** des fichiers sur votre appareil. Sélectionnez-en plusieurs à la fois pour un téléchargement groupé. Les téléchargements apparaissent dans **Transferts de fichiers** et arrivent dans votre dossier **Documents**.
- Les **Infos** de n'importe quel élément affichent son type, sa taille, sa date, son chemin et ses détails multimédias.

## Modifier des fichiers sur un serveur

Sur les serveurs qui autorisent l'écriture - **WebDAV, FTP, SFTP et SMB** - vous pouvez aussi gérer les fichiers :

- **Nouveau dossier**
- **Envoyer des fichiers** depuis votre appareil
- **Renommer**, **Déplacer** et **Supprimer** (un élément ou plusieurs à la fois)

Les serveurs **DLNA** sont en lecture seule : ces actions n'y sont donc pas disponibles.

## Suivre vos transferts

Les téléchargements et les téléversements s'exécutent en arrière-plan et apparaissent dans **Transferts de fichiers**, que vous ouvrez depuis le coin supérieur gauche de l'onglet **Documents**. Vous pouvez y suivre la progression, et mettre en pause, reprendre, relancer, annuler ou effacer les tâches. Vous pouvez aussi ajuster les transferts dans [Réglages → Réseau](/docs/guide/everdisk/everdisk-guide-settings) (Wi-Fi uniquement ou Wi-Fi et données cellulaires, combien s'exécutent en même temps, et s'ils continuent en arrière-plan).

## Étapes suivantes

- [Fichiers et documents](/docs/guide/everdisk/everdisk-guide-files) - gérez tout ce que vous téléchargez.
- [Photos, musique et vidéo](/docs/guide/everdisk/everdisk-guide-media) - lisez ce que vous diffusez.
- [Paramètres](/docs/guide/everdisk/everdisk-guide-settings) - limites de connexion et options de transfert.
