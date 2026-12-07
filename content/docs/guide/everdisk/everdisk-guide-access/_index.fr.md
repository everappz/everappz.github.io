---
title: "Accès et confidentialité"
date: 2026-08-20
description: "Gardez votre partage Everdisk en sécurité : protégez l'accès avec un identifiant et un mot de passe, chiffrez la connexion SMB avec SMB3 (AES), contrôlez si les appareils connectés peuvent téléverser, renommer et supprimer grâce à la Modification des fichiers, bloquez les appareils inconnus, choisissez entre corbeille et suppression définitive, et comprenez pourquoi tout reste sur votre réseau local."
keywords: ["protection par mot de passe Everdisk", "chiffrement SMB", "chiffrement SMB3 AES", "bouton modification des fichiers", "bloquer un appareil", "appareils bloqués", "supprimer définitivement des fichiers", "réseau local uniquement", "partage de fichiers privé", "DLNA sans mot de passe", "sécurité réseau"]
tags: ["everdisk", "guide", "access", "privacy", "security"]
readingTime: 8
---


Everdisk garde vos fichiers sur votre propre réseau et vous donne des contrôles simples sur qui peut y accéder et ce qu'ils peuvent faire. Vous trouvez ces contrôles dans **Réglages → Partage → Accès**, ainsi que quelques réglages connexes dans le Gestionnaire de fichiers.

## Protéger l'accès avec un identifiant et un mot de passe

Par défaut, toute personne du même réseau disposant de votre adresse peut ouvrir vos fichiers partagés. Pour exiger une connexion :

1. Allez dans **Réglages → Partage → Accès**.
2. Saisissez un **Identifiant** et un **Mot de passe**.
3. Désormais, les connexions **Navigateur (HTTP)**, **Ordinateur (WebDAV)**, **Ordinateur (avancé) (SMB)** et **Autres apps et appareils (FTP)** demandent toutes ces informations avant d'afficher vos fichiers.

Laissez les deux champs vides pour un accès ouvert. Votre mot de passe est stocké de manière sécurisée dans le Trousseau de l'appareil.

> **Le DLNA est toujours ouvert.** La connexion TV et centre multimédia (DLNA) ne peut pas être protégée par mot de passe : une fois activée, tout appareil sur le même Wi-Fi peut parcourir vos médias partagés. Désactivez-la si vous ne voulez que des connexions protégées, et ne partagez que sur des réseaux de confiance.

## Chiffrer la connexion SMB (SMB3 / AES)

Un identifiant et un mot de passe contrôlent **qui** peut se connecter, mais les données elles-mêmes circulent encore en clair sur la plupart des connexions. **SMB est la seule connexion qu'Everdisk peut chiffrer**, ce qui brouille chaque transfert pour que personne d'autre sur le même réseau ne puisse le lire.

Pour l'activer :

1. Définissez un **Identifiant** et un **Mot de passe** comme ci-dessus - les connexions chiffrées ne peuvent pas être anonymes.
2. Allez dans **Réglages → Partage** et activez **Exiger le chiffrement SMB**.
3. **Arrêtez et redémarrez** le partage pour que la modification prenne effet.

Chaque transfert SMB est alors protégé par le **chiffrement SMB3 (AES)**. L'appareil qui se connecte doit prendre en charge SMB3 - le Finder sur un Mac récent, ou **Windows 10 et versions ultérieures**. C'est un excellent choix sur un Wi-Fi auquel vous ne faites pas totalement confiance. Le chiffrement SMB est une fonction Premium.

## Autoriser ou bloquer la modification (Modification des fichiers)

Le bouton **Modification des fichiers** détermine si les appareils connectés peuvent seulement consulter vos fichiers, ou aussi les modifier.

- **Activé** (par défaut) : les appareils connectés peuvent **téléverser, renommer et supprimer** vos fichiers partagés - votre appareil fonctionne alors comme un vrai lecteur réseau bidirectionnel.
- **Désactivé** : vos fichiers partagés sont en **lecture seule**. Les autres peuvent consulter et télécharger, mais ne peuvent rien ajouter ni modifier.

L'activer affiche un bref avertissement, car cela permet à d'autres personnes de modifier vos fichiers. Il porte un badge **Important** tant qu'il est activé.

## Bloquer un appareil

Si vous voyez un appareil que vous ne reconnaissez pas :

1. Sur l'écran Partage, repérez-le sous **Appareils connectés**.
2. Appuyez sur son bouton d'actions supplémentaires et choisissez **Bloquer cet appareil**.

Les appareils bloqués sont listés dans **Réglages → Partage → Accès → Appareils bloqués**, où vous pouvez en **débloquer** un ou **Débloquer tous les appareils**. Le blocage suit l'appareil même si son adresse réseau change (pour les connexions Navigateur, Ordinateur et TV).

## Corbeille ou suppression définitive

Lorsqu'un fichier est supprimé - par vous dans le gestionnaire de fichiers, ou par un appareil connecté - il va normalement dans une **corbeille** récupérable pour que vous puissiez le récupérer.

Si vous préférez que les fichiers soient supprimés immédiatement sans récupération possible, activez **Supprimer définitivement les fichiers** dans **Réglages → Gestionnaire de fichiers → Suppression des fichiers**. C'est désactivé par défaut. **Cela concerne le gestionnaire de fichiers de l'appareil** et **les suppressions effectuées sur le réseau** ; cela ne change pas la façon dont la photothèque ou la bibliothèque musicale du système gèrent la suppression.

## Tout reste local

Everdisk ne partage que sur votre **réseau local** - rien n'est téléversé sur Internet et il n'y a pas de compte cloud entre les deux. Quelques points à connaître :

- Everdisk a besoin de l'autorisation iOS **Réseau local** pour que les appareils à proximité puissent le trouver. Si cette autorisation est désactivée, une note explique comment la réactiver dans l'application Réglages d'iOS.
- Pour une confidentialité maximale, ne partagez que lorsque vous êtes sur un réseau Wi-Fi **domestique ou privé** de confiance, et soyez prudent sur les Wi-Fi publics. Un identifiant et un mot de passe aident, mais ne remplacent pas un réseau de confiance.
- L'**option la plus privée de toutes est un câble USB vers un Mac** - les données passent directement par le câble et ne touchent jamais le routeur ni Internet. Voir [Connecter vos appareils](/docs/guide/everdisk/everdisk-guide-connect).

## Étapes suivantes

- [Partage](/docs/guide/everdisk/everdisk-guide-sharing) - choisissez ce que vous partagez et lancez le partage.
- [Paramètres](/docs/guide/everdisk/everdisk-guide-settings) - tous les réglages Accès et Gestionnaire de fichiers au même endroit.
