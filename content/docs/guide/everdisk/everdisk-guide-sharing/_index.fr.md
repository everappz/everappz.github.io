---
title: "Partage"
date: 2026-08-20
description: "Découvrez comment fonctionne le partage dans Everdisk : appuyez sur Démarrer pour transformer votre iPhone ou iPad en disque sans fil, choisissez ce que vous partagez (fichiers, dossiers, photos et musique), lancez les cinq serveurs (DLNA, HTTP, WebDAV, SMB, FTP), chiffrez la connexion SMB avec SMB3 (AES), lisez les adresses de connexion, voyez qui est connecté, et gardez le partage actif via Wi-Fi ou câble USB."
keywords: ["partage Everdisk", "disque sans fil iPhone", "démarrer le partage", "partager des fichiers iPhone", "partager des photos sur le réseau", "DLNA HTTP WebDAV FTP", "quoi partager", "comment se connecter", "garder l'application ouverte", "partage Wi-Fi ou câble USB"]
tags: ["everdisk", "guide", "sharing"]
readingTime: 9
---


L'onglet **Partage** est le cœur d'Everdisk. C'est ici que vous transformez votre iPhone ou iPad en disque sans fil, que vous choisissez exactement ce que vous voulez partager, et que vous obtenez les adresses que les autres appareils utilisent pour se connecter. C'est le premier onglet que vous voyez à l'ouverture de l'application.

## Démarrer et arrêter le partage

Au centre de l'écran Partage se trouve un grand bouton rond.

- Appuyez sur **DÉMARRER** pour mettre en ligne tous vos serveurs activés d'un seul coup. Le bouton affiche **DÉMARRAGE…**, puis **ARRÊTER** une fois le partage actif.
- Appuyez sur **ARRÊTER** pour tout remettre hors ligne. Les appareils connectés sont déconnectés.

Tant que le partage est actif, les fichiers, photos et musiques que vous avez choisis sont accessibles à tout appareil du même réseau qui se connecte via l'une des cinq méthodes ci-dessous.

> Le partage ne fonctionne que lorsque l'application est ouverte. Voir **Gardez l'app ouverte** vers la fin de cette page pour comprendre pourquoi, et comment maintenir les gros transferts en cours.

## Choisir ce que vous partagez

Avant de démarrer, appuyez sur l'en-tête **Ce qu'il faut partager** pour ouvrir trois groupes. Vous pouvez partager n'importe quelle combinaison, et vous devez choisir au moins un élément pour pouvoir démarrer le partage.

**Fichiers et dossiers**

- Le dossier **Documents** de l'application est partagé par défaut. Vous pouvez arrêter de le partager si vous le préférez.
- Appuyez sur **Ajouter un dossier** pour partager un dossier situé n'importe où sur votre appareil, ou sur **Ajouter un fichier** pour partager des fichiers individuels.
- Chaque élément partagé dispose d'un bouton **Infos** et d'un bouton **Arrêter le partage**.

**Photos et vidéos**

- Activez **Autoriser l'accès à toute la photothèque** pour partager l'ensemble de vos photos et vidéos, ou
- Appuyez sur **Ajouter des photos** pour sélectionner uniquement les photos et vidéos que vous souhaitez partager.

**Musique**

- Activez **Autoriser l'accès à toute la bibliothèque musicale** pour partager toute votre musique, ou
- Appuyez sur **Ajouter des morceaux** pour ne partager que certains titres.
- Les morceaux protégés (DRM) ou stockés uniquement dans le cloud ne peuvent pas être partagés.

Si vous essayez de démarrer sans rien avoir sélectionné, Everdisk affiche une note **Rien à partager**. Si vous modifiez ce qui est partagé pendant que le partage est actif, **arrêtez puis redémarrez** pour appliquer le changement.

## Les cinq serveurs

Everdisk partage le même contenu de cinq façons à la fois. Chacune est conçue pour un type d'appareil différent, et chacune peut être activée ou désactivée dans **Réglages → Partage → Connexions**. Par défaut, les cinq sont activées.

- **TV et centre multimédia (DLNA)** - pour les smart TV et lecteurs multimédias. Ils détectent votre appareil tout seuls et affichent vos photos, vidéos et musiques, avec des miniatures d'aperçu.
- **Navigateur (HTTP)** - pour n'importe quel téléphone, tablette ou ordinateur. L'autre personne ouvre un lien dans un navigateur web pour parcourir et télécharger vos fichiers. Rien à installer.
- **Ordinateur (WebDAV)** - pour un Mac, un PC Windows ou une machine Linux. Votre appareil apparaît comme un lecteur réseau classique, ce qui vous permet de glisser des fichiers dans les deux sens.
- **Ordinateur (avancé) (SMB)** - un lecteur réseau pour Mac, Windows et Linux. Sur un Mac il apparaît tout seul dans la barre latérale du Finder ; sous Windows, ouvrez-le dans l'Explorateur de fichiers avec une adresse `smb://`. C'est la seule connexion que vous pouvez **chiffrer**, avec le chiffrement SMB3 (AES).
- **Autres apps et appareils (FTP)** - pour les applications de fichiers et les utilisateurs avancés qui parlent FTP.

Pour les instructions de connexion détaillées, étape par étape, pour chaque type, consultez [Connecter vos appareils](/docs/guide/everdisk/everdisk-guide-connect).

## Comment se connecter et adresses de connexion

Après avoir appuyé sur Démarrer, la section **Comment se connecter** affiche une carte pour chaque serveur actif, avec l'**adresse** exacte à saisir sur l'autre appareil. Chaque adresse est facile à copier : appuyez dessus pour la copier, utilisez le bouton **Partager** pour l'envoyer, ou appuyez sur le bouton **infos (ⓘ)** pour des instructions détaillées, protocole par protocole.

- La carte DLNA affiche une adresse de description d'appareil se terminant par `/device-desc.xml` pour les lecteurs qui en demandent une.
- Lorsque votre appareil est branché à un Mac avec un câble, une adresse supplémentaire apparaît avec un badge **Connexion par câble** qui utilise le nom `.local` de votre appareil.

Vous pouvez aussi ouvrir l'adresse sous forme de **QR code** pour que la caméra d'un autre appareil accède directement à la connexion.

## Appareils connectés

La section **Appareils connectés** liste en temps réel les appareils actuellement connectés à vous. Appuyez sur le bouton d'actions supplémentaires à côté de n'importe quel appareil pour **Bloquer cet appareil** si vous ne le reconnaissez pas. Les appareils bloqués se gèrent dans [Accès et confidentialité](/docs/guide/everdisk/everdisk-guide-access).

## Le nom et l'avatar de votre appareil

Chaque appareil possède un nom convivial (comme « Speedy-Hare ») et un avatar coloré. C'est le nom qu'une TV, un ordinateur ou une autre application affiche pour votre appareil sur le réseau, afin de le repérer facilement. Vous pouvez régénérer gratuitement le nom et l'avatar, ou définir un nom, une icône ou un avatar photo personnalisés avec Premium. Voir [Paramètres](/docs/guide/everdisk/everdisk-guide-settings).

## Partager en Wi-Fi ou par câble USB

Le partage peut fonctionner dans deux situations :

- **En Wi-Fi** - votre appareil et les autres appareils sont sur le même réseau Wi-Fi.
- **Par câble USB** - votre appareil est branché à un **Mac** avec un câble, même en l'absence totale de Wi-Fi. C'est plus rapide que le Wi-Fi et cela continue de fonctionner dans un avion, dans un hôtel ou sur un réseau verrouillé.

Si ni le Wi-Fi ni un câble ne sont disponibles, le bouton **DÉMARRER** est désactivé et une note **Pas de connexion Wi-Fi** apparaît. Si la connexion est perdue pendant le partage, Everdisk arrête automatiquement le partage et vous en informe. Appuyez sur le bouton infos de l'une de ces notes pour une explication complète.

## Gardez l'app ouverte

Comme votre iPhone ou iPad joue le rôle de serveur, **le partage ne fonctionne que lorsque Everdisk est ouvert à l'écran**. Si vous fermez l'application ou verrouillez l'appareil pendant longtemps, le système peut suspendre l'application et le partage s'arrête.

Pour les gros transferts :

- Gardez Everdisk ouvert et au premier plan.
- Branchez votre appareil sur une source d'alimentation.
- Réglez le **Verrouillage auto.** sur **Jamais** dans l'application Réglages d'iOS pendant le transfert.

Vous pouvez activer **Prévenir avant la déconnexion** (dans Réglages → Partage) pour qu'Everdisk vous rappelle de rouvrir l'application avant que le système ne la suspende. Appuyez sur le bouton infos de la bannière **Gardez l'app ouverte** pour plus de détails.

## Étapes suivantes

- [Connecter vos appareils](/docs/guide/everdisk/everdisk-guide-connect) - connectez une TV, un ordinateur, un navigateur, un téléphone ou un câble USB.
- [Accès et confidentialité](/docs/guide/everdisk/everdisk-guide-access) - ajoutez un mot de passe et contrôlez la modification.
- [Paramètres](/docs/guide/everdisk/everdisk-guide-settings) - activez ou désactivez les serveurs et ajustez la qualité.
