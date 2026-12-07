---
title: "Connecter vos appareils"
date: 2026-08-20
description: "Instructions étape par étape pour vous connecter à votre disque sans fil Everdisk : regardez sur un smart TV via DLNA, ouvrez vos fichiers dans n'importe quel navigateur web, montez votre appareil comme lecteur réseau dans le Finder, sous Windows ou Linux via WebDAV ou SMB (avec chiffrement SMB3/AES en option), connectez des applications de fichiers en FTP, et transférez par câble USB vers un Mac sans Wi-Fi."
keywords: ["se connecter à Everdisk", "diffuser vers la TV DLNA", "ouvrir des fichiers dans le navigateur", "monter un lecteur réseau Finder", "WebDAV Windows Linux", "application de fichiers FTP", "transfert par câble USB Mac", "connecter iPhone à un ordinateur", "lecteur réseau iPhone"]
tags: ["everdisk", "guide", "connect"]
readingTime: 11
---


Une fois que vous avez appuyé sur **DÉMARRER** sur l'écran [Partage](/docs/guide/everdisk/everdisk-guide-sharing), les autres appareils peuvent se connecter à vos fichiers de cinq façons différentes. Choisissez la méthode qui correspond a l'appareil que vous voulez utiliser. Dans tous les cas, l'**adresse** exacte dont vous avez besoin est affichée dans la section **Comment se connecter** de l'écran Partage.

> Les deux appareils doivent être sur le **même réseau Wi-Fi** - ou, pour un Mac, reliés par un **câble USB** (voir la dernière section).

## Regarder sur une TV (DLNA)

Utilisez cette méthode pour afficher des photos, vidéos et musiques sur un smart TV ou un lecteur multimédia.

1. Dans **Réglages → Partage → Connexions**, assurez-vous que **TV et centre multimédia** est activé (il l'est par défaut).
2. Sur l'écran Partage, appuyez sur **DÉMARRER**.
3. Sur votre TV, ouvrez son lecteur multimédia intégré ou son application de serveur multimédia (elle peut s'appeler Media Player, SmartShare, AllShare ou quelque chose de similaire).
4. Votre appareil apparaît dans la liste des serveurs multimédias sous son nom (par exemple « Speedy-Hare »). Sélectionnez-le.
5. Parcourez vos photos, vidéos et musiques partagées et lancez la lecture. Les miniatures d'aperçu apparaissent automatiquement.

Remarques :

- Le DLNA ne peut pas être protégé par mot de passe : cette connexion est donc ouverte à toute personne sur le même Wi-Fi tant qu'elle est activée.
- Si une vidéo refuse de se lire sur une TV ancienne, baissez la qualité vidéo dans **Réglages → Partage → Vidéos** pour qu'Everdisk la convertisse dans un format plus compatible.

## Ouvrir dans un navigateur web (HTTP)

Utilisez cette méthode pour transmettre des fichiers à quiconque dispose d'un navigateur web - aucune application à installer.

1. Dans **Réglages → Partage → Connexions**, assurez-vous que **Navigateur** est activé.
2. Appuyez sur **DÉMARRER**.
3. Sur l'écran Partage, copiez l'adresse **Navigateur** (ou affichez son QR code).
4. Sur l'autre téléphone, tablette ou ordinateur, ouvrez n'importe quel navigateur web (Safari, Chrome, Edge, Firefox) et saisissez cette adresse.
5. La page s'ouvre avec vos fichiers partagés.

Dans le navigateur, l'autre personne peut :

- Basculer entre l'affichage en **liste** et en **grille** et trier par nom, date ou taille.
- Voir de vraies **miniatures** pour les photos, vidéos, PDF et pochettes musicales.
- Ouvrir une photo dans une **galerie** plein écran avec balayage, zoom par pincement et diaporama.
- Écouter la musique dans un **lecteur** intégré avec file d'attente, lecture aléatoire et répétition.
- **Télécharger** n'importe quel fichier, ou télécharger un dossier entier (ou plusieurs éléments sélectionnés) sous forme d'un unique **Archive.zip**.
- **Envoyer** des fichiers vers votre appareil - uniquement si vous avez activé la **Modification des fichiers** (voir [Accès et confidentialité](/docs/guide/everdisk/everdisk-guide-access)).

## L'utiliser comme lecteur réseau (WebDAV)

Utilisez cette méthode pour que votre appareil apparaisse comme un disque classique sur un Mac, un PC Windows ou une machine Linux, afin de glisser des fichiers dans les deux sens.

**Sur un Mac (Finder)**

1. Dans **Réglages → Partage → Connexions**, assurez-vous que **Ordinateur** est activé.
2. Appuyez sur **DÉMARRER** et notez l'adresse **Ordinateur (WebDAV)**.
3. Dans le Finder, choisissez **Aller → Se connecter au serveur** (ou appuyez sur **⌘K**).
4. Saisissez l'adresse WebDAV exactement telle qu'elle est affichée et cliquez sur **Se connecter**.
5. Saisissez l'identifiant et le mot de passe si vous en avez défini un, sinon connectez-vous en tant qu'invité.
6. Votre appareil s'ouvre comme n'importe quel autre lecteur réseau. Glissez des fichiers dans un sens ou dans l'autre.

**Sous Windows**

1. Ouvrez l'**Explorateur de fichiers**, faites un clic droit sur **Ce PC** et choisissez **Ajouter un emplacement réseau** (ou connectez un lecteur réseau).
2. Saisissez l'adresse WebDAV affichée dans Everdisk.
3. Saisissez l'identifiant et le mot de passe si vous en avez défini un.

**Sous Linux**

1. Ouvrez votre gestionnaire de fichiers et choisissez **Se connecter au serveur** (ou utilisez `davs://` / `dav://`).
2. Saisissez l'adresse WebDAV affichée dans Everdisk.

Le fait que la connexion soit en lecture seule ou bidirectionnelle dépend du réglage **Modification des fichiers**. Lorsqu'il est activé, vous pouvez copier des fichiers sur votre appareil et les renommer ou les supprimer ; lorsqu'il est désactivé, le lecteur est en lecture seule.

## Se connecter via SMB (lecteur réseau chiffré)

SMB est un lecteur réseau pour Mac, Windows et Linux, bâti sur le partage de fichiers déjà présent dans ces systèmes : votre appareil apparaît donc comme un lecteur réseau ordinaire - et c'est la seule connexion que vous pouvez chiffrer.

1. Dans **Réglages → Partage → Connexions**, assurez-vous que **Ordinateur (avancé)** (la connexion SMB) est activé.
2. Appuyez sur **DÉMARRER** et notez l'adresse **SMB**, qui ressemble à `smb://192.168.1.20:4455/Share`.
3. Connectez-vous depuis votre ordinateur :
   - **Mac :** votre appareil apparaît tout seul dans la **barre latérale du Finder** sous **Emplacements** (Réseau) - il suffit de cliquer dessus et de se connecter. Pour vous connecter manuellement, choisissez **Aller → Se connecter au serveur** (**⌘K**) et saisissez l'adresse.
   - **Windows :** ouvrez l'**Explorateur de fichiers**, faites un clic droit sur **Ce PC** et choisissez **Connecter un lecteur réseau**, puis saisissez `\\<address>\Share` en utilisant l'hôte et le nom de partage indiqués sur l'écran Partage (ou tapez l'adresse `smb://` dans la barre d'adresse).
   - **Linux :** dans votre gestionnaire de fichiers, choisissez **Se connecter au serveur** et saisissez l'adresse.
4. Saisissez l'identifiant et le mot de passe si vous en avez défini un, sinon connectez-vous en tant qu'invité.
5. Le partage est nommé **Share**. Avec la **Modification des fichiers** activée, vous pouvez copier des fichiers dans les deux sens ; désactivée, il est en lecture seule.

**Activer le chiffrement (recommandé sur un Wi-Fi non fiable)**

SMB est la seule connexion Everdisk qui peut être chiffrée. Pour protéger chaque transfert avec le **chiffrement SMB3 (AES)** :

1. Dans **Réglages → Partage → Accès**, définissez un **Identifiant** et un **Mot de passe** - les connexions chiffrées ne peuvent pas être anonymes.
2. Dans **Réglages → Partage**, activez **Exiger le chiffrement SMB**.
3. Appuyez sur **ARRÊTER** puis de nouveau sur **DÉMARRER** pour que la modification prenne effet.

Votre client doit prendre en charge SMB3 - le Finder sur un Mac récent, ou **Windows 10 et versions ultérieures**. Le chiffrement SMB est une fonction Premium.

## Connecter une application de fichiers (FTP)

Utilisez cette méthode pour les applications de gestion et de transfert de fichiers qui parlent FTP (par exemple FileZilla ou Cyberduck sur un ordinateur).

1. Dans **Réglages → Partage → Connexions**, assurez-vous que **Autres apps et appareils** est activé.
2. Appuyez sur **DÉMARRER** et notez l'adresse **FTP**.
3. Dans votre application FTP, ajoutez une nouvelle connexion en utilisant cette adresse.
4. Saisissez l'identifiant et le mot de passe si vous en avez défini un, ou laissez-les vides pour un accès anonyme.

## Transférer par câble USB (Mac, sans Wi-Fi)

Utilisez cette méthode lorsqu'il n'y a pas de Wi-Fi, ou lorsque vous voulez le transfert le plus rapide et le plus privé. Elle fonctionne uniquement avec un **Mac**.

1. Branchez votre iPhone ou iPad au Mac avec le câble de charge habituel.
2. Si l'appareil vous le demande, appuyez sur **Se fier à cet ordinateur**.
3. Dans Everdisk, appuyez sur **DÉMARRER**. Une note **Connexion rapide disponible** apparaît et l'écran Partage affiche une adresse supplémentaire avec un badge **Connexion par câble** qui se termine par `.local`.
4. Sur le Mac, ouvrez le Finder → **Aller → Se connecter au serveur** (**⌘K**) et saisissez cette adresse `.local` (elle fonctionne aussi bien pour les connexions Navigateur qu'Ordinateur).
5. Votre appareil s'ouvre via le câble - plus rapide que le Wi-Fi, et les données ne touchent jamais le routeur ni Internet.

Remarques :

- Utilisez le **nom `.local`**, pas une adresse IP (les adresses IP ne fonctionnent qu'en Wi-Fi), et jamais `localhost`.
- La connexion par câble fonctionne **uniquement sur Mac**. Les PC Windows et les appareils Android doivent utiliser le Wi-Fi.
- Vous pouvez aussi glisser des fichiers dans le dossier Everdisk en utilisant le Finder sur un Mac, ou l'application Appareils Apple (ou iTunes) sous Windows, via le partage de fichiers iOS standard.

## Étapes suivantes

- [Accès et confidentialité](/docs/guide/everdisk/everdisk-guide-access) - ajoutez un mot de passe, autorisez les téléversements, bloquez un appareil.
- [Photos, musique et vidéo](/docs/guide/everdisk/everdisk-guide-media) - partagez toute votre bibliothèque et réglez la qualité.
- [Se connecter à des serveurs](/docs/guide/everdisk/everdisk-guide-devices) - atteignez d'autres appareils depuis Everdisk.
