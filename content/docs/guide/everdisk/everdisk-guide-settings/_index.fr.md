---
title: "Paramètres"
date: 2026-08-20
description: "Un tour complet des paramètres d'Everdisk : profil de l'appareil (nom et avatar), les cinq serveurs de connexion, les contrôles d'accès, le chiffrement SMB (SMB3/AES), la qualité photo et vidéo, les ports personnalisés, les miniatures DLNA, les options de réseau et de transfert, les options du gestionnaire de fichiers, et Premium."
keywords: ["paramètres Everdisk", "nom avatar de l'appareil", "serveurs de connexion", "qualité photo vidéo", "ports personnalisés HTTP WebDAV FTP", "miniatures DLNA", "transferts parallèles", "supprimer définitivement des fichiers", "cache des miniatures", "Everdisk Premium"]
tags: ["everdisk", "guide", "settings"]
readingTime: 12
---


L'onglet **Réglages** regroupe tout en cinq zones - **Partage**, **Réseau**, **Gestionnaire de fichiers**, **Visionneuses** et **Apparence** - plus Premium, les avis, l'aide, les commentaires et les liens légaux. Cette page explique en détail les réglages Partage, Réseau et Gestionnaire de fichiers ; **Visionneuses** choisit la visionneuse qui ouvre les fichiers PDF, Word, tableurs, présentations et OpenDocument, et **Apparence** définit le mode clair/sombre et la couleur d'accentuation. Cette page explique chaque réglage et sa valeur par défaut.

## Premium

En haut des Réglages, vous voyez votre statut Premium, ou un bouton **Passer à Premium**. Everdisk est gratuit avec quelques limites ; un achat unique **Premium à vie** les supprime. Voir [Premium](#premium-lifetime) à la fin de cette page.

## Paramètres de partage

### Général

- **Démarrer automatiquement le partage de l'appareil** - lance le partage dès l'ouverture de l'application. *(Premium.)*
- **Partager le dossier Documents** - partage le dossier Documents de l'application. Activé par défaut.
- **Prévenir avant la déconnexion** - vous rappelle de rouvrir l'application avant que le système ne la suspende en arrière-plan. Désactivé par défaut ; demande l'autorisation de notification la première fois.

### Profil de l'appareil

- **Nom de l'appareil** - le nom que les autres appareils voient pour vous sur le réseau. Appuyez pour le modifier. *(Premium.)*
- **Avatar de l'appareil** - l'icône et la couleur de fond de votre appareil. Vous pouvez choisir une icône, un dégradé de fond, ou **choisir un avatar dans Photos**. *(Premium.)*
- **Régénérer le nom et l'avatar** et **Régénérer l'avatar** - obtenez un nouveau nom et/ou avatar aléatoire. *(Gratuit.)*

### Accès

- **Identifiant** et **Mot de passe** - exigez une connexion pour les connexions Navigateur, Ordinateur et Autres applications.
- **Modification des fichiers** - laissez les appareils connectés téléverser, renommer et supprimer. Activé par défaut.
- **Appareils bloqués** - gérez les appareils que vous avez bloqués.

Voir [Accès et confidentialité](/docs/guide/everdisk/everdisk-guide-access) pour plus de détails.

### Connexions

Activez ou désactivez chaque serveur. Les cinq sont activés par défaut, et chacun dispose d'un bouton infos (ⓘ) avec des instructions de connexion :

- **TV et centre multimédia** (DLNA)
- **Navigateur** (HTTP)
- **Ordinateur** (WebDAV)
- **Autres apps et appareils** (FTP)
- **Ordinateur (avancé)** (SMB) - un lecteur réseau pour Mac, Windows et Linux ; sur un Mac il apparaît tout seul dans la barre latérale du Finder. La seule connexion qui peut être chiffrée.

### Photos

- **Format** - Original ou Le plus compatible (JPEG).
- **Qualité** - Original, Élevée, Moyenne ou Basse.

Tout autre choix qu'Original convertit les photos au moment du partage, ce qui est plus lent. La conversion est une fonctionnalité Premium.

### Vidéos

- **Format** - Original ou Le plus compatible (H.264 MP4).
- **Qualité** - Original, Élevée, Moyenne ou Basse.

Même principe que pour les Photos : Original est le plus rapide, et la conversion est Premium. Baissez la qualité si une TV ancienne ne parvient pas à lire une vidéo.

### Avancé

- **Port HTTP** (par défaut 80), **Port WebDAV** (par défaut 8080), **Port SMB** (par défaut 4455), **Port FTP** (par défaut 2121). Le DLNA choisit son port automatiquement. *(La modification des ports est Premium ; les utilisateurs gratuits peuvent voir les valeurs.)*

### Chiffrement SMB

- **Exiger le chiffrement SMB** - chiffre chaque transfert SMB avec le **chiffrement SMB3 (AES)** pour que personne d'autre sur le réseau ne puisse lire vos fichiers. Désactivé par défaut. Cela nécessite un **identifiant et un mot de passe** définis ci-dessus (les connexions chiffrées ne peuvent pas être anonymes) et un client qui prend en charge SMB3, comme le Finder sur un Mac récent ou Windows 10 et versions ultérieures. Les modifications prennent effet au prochain démarrage du partage. *(Premium.)*

### Miniatures DLNA

- **Afficher les miniatures** - publie des images d'aperçu pour les TV. Activé par défaut (gratuit).
- Choisissez les tailles à publier : **Petit (160 px)**, **Moyen (640 px)**, **Grand (1024 px)**, **Très grand (4096 px)**.

## Paramètres réseau

- **Transferts de fichiers** - utilisez le **Wi-Fi** uniquement, ou **Wi-Fi et données cellulaires**, pour les téléchargements et téléversements. Par défaut Wi-Fi.
- **Limite de transferts parallèles** - combien de transferts s'exécutent en même temps. Par défaut 5.
- **Transferts en arrière-plan** - maintient les transferts en cours pendant que vous utilisez d'autres écrans. Activé par défaut.
- **Miniatures des fichiers** - indique s'il faut récupérer les miniatures des fichiers sur les autres appareils en Wi-Fi uniquement ou aussi en cellulaire. Par défaut Wi-Fi.

## Paramètres du gestionnaire de fichiers

- **Supprimer définitivement les fichiers** - supprime immédiatement, sans corbeille. Désactivé par défaut. Voir [Accès et confidentialité](/docs/guide/everdisk/everdisk-guide-access).
- **Cache des miniatures** - voyez l'espace occupé par les miniatures en cache, et **Vider le cache des miniatures**.

## Avis

- **Réinitialiser tous les messages d'avis** - fait revenir les bannières de conseils que vous avez fermées. Vous le trouverez sur l'écran principal des Réglages, sous **Avis**.

## Commentaires et mentions légales

En bas, vous pouvez **Noter cette app**, **Envoyer un commentaire**, **Découvrir d’autres apps**, et ouvrir les **Conditions générales** et la **Politique de confidentialité**.

## Premium Lifetime

Everdisk est gratuit. Un unique achat **Premium à vie** - un paiement unique, pas un abonnement - débloque :

- **Dossiers illimités** - partagez plus de 5 dossiers.
- **Connexions illimitées** - enregistrez plus de 10 serveurs dans l'onglet Appareils.
- **Conversion des photos et vidéos** - partagez dans n'importe quelle qualité autre qu'Original.
- **Configuration avancée du serveur** - définissez vos propres ports HTTP, WebDAV, SMB et FTP, et exigez le chiffrement SMB3 (AES) pour les transferts SMB.
- **Démarrage automatique du partage** - lancez le partage automatiquement à l'ouverture de l'application.
- **Personnalisation de l'appareil** - un nom d'appareil, une icône d'avatar, un dégradé de fond ou un avatar photo personnalisés.

Premium est lié à votre Apple ID. Utilisez **Restaurer les achats** pour le débloquer sur vos autres appareils connectés avec le même Apple ID.

## Étapes suivantes

- [Partage](/docs/guide/everdisk/everdisk-guide-sharing) - l'écran Partage en détail.
- [Accès et confidentialité](/docs/guide/everdisk/everdisk-guide-access) - mots de passe, modification et blocage.
- [FAQ](/docs/faq/everdisk) - des réponses rapides aux questions fréquentes.
