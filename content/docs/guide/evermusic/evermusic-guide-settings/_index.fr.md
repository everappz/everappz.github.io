---
title: "Paramètres"
date: 2020-01-01
description: "Explorez tous les paramètres d'Evermusic, notamment la configuration audio, la synchronisation de la bibliothèque musicale, les dossiers hors ligne, les métadonnées, la personnalisation, l'accessibilité, les widgets, CarPlay et les options de sauvegarde."
keywords: [
  "Evermusic", "paramètres", "paramètres audio", "synchronisation bibliothèque musicale",
  "dossiers hors ligne", "égaliseur", "crossfade", "lecture sans coupure",
  "processeur audio", "paramètres playlist", "mise à niveau premium",
  "restaurer achats", "gestionnaire de fichiers", "éditeur de tags", "WiFi drive",
  "voiceover", "sauvegarde application", "accessibilité", "localisation",
  "widgets", "CarPlay", "audio spatial", "hauteur audio"
]
tags: ["evermusic", "guide", "paramètres"]
readingTime: 16
---


L'écran Paramètres est le centre de contrôle d'Evermusic. Depuis ici, vous pouvez mettre à niveau vers Premium, configurer le lecteur audio, gérer votre bibliothèque musicale, configurer le gestionnaire de fichiers, personnaliser l'interface, activer les widgets et CarPlay, sauvegarder vos données et accéder à l'aide et aux informations légales. Les sections sont regroupées sous des en-têtes : **Achats et mises à jour**, préférences de l'application, **Aide** et **Mentions légales et confidentialité**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Écran Paramètres d'Evermusic" image="/docs/guide/evermusic/evermusic-guide-settings/img/settings-main-screen.webp" >}}
{{< /cards >}}

## Achats et mises à jour

### Mise à niveau vers Premium

Mettez à niveau l'application vers la version Premium pour supprimer toutes les limites. La version gratuite offre un achat intégré à vie et deux options d'abonnement qui déverrouillent l'ensemble complet des fonctionnalités.

Le Partage familial est activé pour tous les achats et plans, vous permettant de partager la version Premium avec les membres de votre famille.

Vous pouvez en lire plus sur les achats et la version Premium ici : [Quelle est la différence entre Evermusic et Evermusic Premium](/docs/faq/evermusic/what-is-the-difference-between-evermusic-and-evermusic-premium/).

#### Evermusic Gratuit (icône bleue) vs Evermusic Pro (icône rouge)

Evermusic est publié sur l'App Store sous deux icônes / couleurs différentes :

- **Evermusic Gratuit (icône bleue)** est divisé en **deux applications App Store séparées avec des identifiants de bundle différents** — une pour **iOS / iPadOS** et une dédiée pour **macOS** (binaire universel qui fonctionne à la fois sur **Apple Silicon et les Mac Intel**). Les achats intégrés Premium sont **partagés entre les applications bleues iOS et Mac via iCloud** — achetez Premium sur iPhone et il s'active automatiquement sur le Mac (et vice versa), tant que les deux appareils utilisent le même identifiant Apple ID avec iCloud activé.
- **Evermusic Pro (icône rouge)** est une **application App Store unique** avec un **identifiant de bundle unique** qui fonctionne sur **iPhone, iPad et les Mac Apple Silicon (M1 et ultérieur)**. Elle a les **mêmes fonctionnalités qu'Evermusic Gratuit avec un plan Premium activé**. L'application rouge **ne prend pas en charge les Mac Intel**, c'est pourquoi son prix est légèrement inférieur à l'achat Premium équivalent dans l'application bleue. Evermusic Pro **ne collecte également aucun diagnostic ou analyse d'utilisateur** — les analyses sont complètement désactivées dans la version, sans option d'activation.

Étant donné que les identifiants de bundle diffèrent entre bleu et rouge, un achat intégré Premium activé dans l'application bleue ne déverrouille pas l'application rouge gratuitement, et vice versa. Si vous utilisez déjà l'application bleue avec Premium activé, il n'est pas nécessaire d'installer l'application rouge — vous avez déjà tout ce que Pro offre.

### Partage des achats entre iOS et Mac

Les achats à vie et les abonnements sont partagés entre iOS et Mac en utilisant iCloud. Si vous possédez déjà Premium sur iOS, assurez-vous d'avoir la dernière version installée et qu'iCloud est activé. Démarrez l'application sur iOS et attendez une minute pour que vos informations d'achat soient téléversées sur iCloud.

Vous pouvez également appuyer sur **Restaurer les achats** dans les paramètres de l'application. Ensuite, installez la dernière version de l'application depuis l'App Store sur votre Mac et démarrez l'application. Assurez-vous d'avoir une connexion Internet et d'être connecté avec le même compte iCloud et App Store sur les deux appareils. Attendez une minute que l'application télécharge les informations d'achat depuis iCloud. La version Premium devrait s'activer automatiquement sur votre Mac.

### Restaurer les achats sur un nouvel appareil

Pour restaurer votre achat sur un nouvel appareil, utilisez **Achats → Restaurer les achats**. Vous verrez la liste de vos achats. Si quelque chose manque, vérifiez que l'appareil est connecté au même compte iTunes qui a été utilisé pour effectuer les achats et qu'iCloud est activé.

### Achats

Restaurez les achats précédents depuis ce menu. Si vous rencontrez des erreurs d'activation, essayez d'activer l'option **Restaurer les achats au lancement de l'application**.

### Mise à jour du logiciel

Appuyez sur **Mise à jour du logiciel** pour vérifier si une version plus récente d'Evermusic est disponible. L'application comparera votre version installée avec la dernière version sur l'App Store et vous informera si une mise à jour est recommandée.

### Nouveautés

Ce menu devient disponible après la sortie d'une nouvelle version. Il affiche un résumé des changements et des nouvelles fonctionnalités incluses dans la mise à jour la plus récente.

## Paramètres du lecteur audio

Tous les paramètres du lecteur audio sont regroupés ici : égaliseur, lecture crossfade, cache du lecteur audio, chargement des chansons, et plus encore. Les paramètres sont organisés en sous-sections logiques.

### Général

Cette sous-section contient les paramètres généraux de la file d'attente de lecture, de la sortie audio et de la sauvegarde d'état.

#### Mode de répétition

Spécifie le comportement du lecteur audio lorsqu'une piste termine la lecture :

- **Répéter : Tout** – boucle toutes les pistes dans votre file d'attente du lecteur.
- **Répéter : Un** – répète uniquement la piste actuelle.
- **Répéter : Arrêter** – met en pause la lecture lorsque la piste actuelle se termine.
- **Répéter : Désactivé** – laisse votre file d'attente se lire sans répéter.

#### Mode de lecture aléatoire

Joue les pistes dans un ordre aléatoire. Cela mélange réellement la file d'attente et joue les pistes une par une dans le nouvel ordre. Valeurs disponibles : **Aléatoire : Désactivé** et **Aléatoire : Activé**.

#### Moteur de lecture

Valeurs possibles : **Standard** (AVFoundation) et **Effets sonores** (CoreAudio). Par défaut, le moteur Standard est utilisé. La lecture en fondu enchaîné, l'audio spatial et l'algorithme de hauteur audio ne fonctionnent qu'avec Standard. La lecture sans blanc, les effets audio, la correction de la hauteur, ainsi que la fréquence d'échantillonnage et le nombre de canaux de sortie audio ne fonctionnent qu'avec Effets sonores. Lorsque vous activez le crossfade ou la lecture sans blanc, l'application bascule vers le moteur qui les prend en charge. L'égaliseur audio fonctionne avec les deux moteurs, mais sur iPhone et iPad sous iOS 17.0–17.6, il ne peut pas être utilisé en même temps que le crossfade en raison d'un problème connu d'iOS : activer l'un désactive l'autre.

Les seules limitations d'Effets sonores sont le streaming internet de certaines stations de radio et certains formats audio, car il ne prend pas en charge tous les formats audio système (comme M4A et quelques autres).

#### Fréquence d'échantillonnage de sortie audio

Définissez la fréquence d'échantillonnage de sortie audio de 8 KHz à 384 KHz. Cette option est disponible uniquement lorsque le moteur de lecture Effets sonores est sélectionné.

#### Nombre de canaux de sortie audio

Définissez le nombre de canaux de sortie audio — **MONO** ou **STÉRÉO**. Cette option est disponible uniquement lorsque le moteur de lecture Effets sonores est sélectionné.

#### Algorithme de hauteur audio

Choisissez l'algorithme utilisé pour la correction de hauteur. Les valeurs disponibles sont **Domaine temporel**, **Spectral** et **Vitesse variable**. Utile si vous ajustez la vitesse de lecture et souhaitez contrôler la qualité audio résultante.

#### Audio spatial

L'audio spatial utilise des méthodes psychoacoustiques pour créer une expérience audio plus immersive sur des casques et des arrangements de haut-parleurs pris en charge. Valeurs possibles : **Désactivé**, **Mono et Stéréo**, **Multicanal**, **Mono, stéréo et multicanal**.

#### Mode de sortie audio

Disponible sur iOS uniquement. Vous permet d'activer le mode mixte pour que l'audio de cette application se mélange avec d'autres applications. Vous pouvez trouver des instructions sur la façon d'utiliser le mode mixte [ici](/docs/howto/how-to-record-video-while-playing-music-on-iphone).

#### Enregistrer la position de lecture

Garantit que l'application sauvegarde et restaure la position de lecture pour les chansons dans votre bibliothèque musicale.

#### Enregistrer la file d’attente de lecture

Enregistre la file d'attente de lecture avant de fermer l'application, facilitant la reprise là où vous vous étiez arrêté.

Une fois ces deux fonctionnalités activées, ouvrez n'importe quel dossier, album, artiste ou genre. Vous verrez une action **Continuer la lecture** en haut de l'écran, ainsi que la dernière chanson sauvegardée et la position de lecture. Appuyez sur **Continuer la lecture** pour restaurer. Pour reprendre la lecture d'un fichier individuel, appuyez simplement sur ce fichier.

### Personnalisation

Personnalisez l'apparence de l'écran du lecteur audio, choisissez quels contrôles sont visibles sur le lecteur, l'écran de verrouillage et la barre d'état, et configurez les boutons de saut de temps.

#### Style de l'écran du lecteur audio

Configurez le positionnement des barres d'outils et des contrôles principaux sur le lecteur audio.

#### Style de défilement des pochettes d'album

Choisissez le style de défilement pour les pochettes d'album sur l'écran du lecteur audio.

#### Éléments supplémentaires

Activez des éléments supplémentaires sur l'écran du lecteur audio. **Informations sur le format audio** affiche les informations techniques de la piste en cours de lecture au-dessus de la pochette ; **Curseur de volume audio** affiche le curseur de sortie audio sous les contrôles de lecture.

#### Actions sur l'écran principal

Configurez quels boutons sont visibles sur l'écran principal du lecteur audio. Les options disponibles incluent Mode Répétition et Lecture aléatoire, Piste suivante et Piste précédente, Passer du temps, Minuteur de mise en veille, Google Chromecast, AirPlay et Bluetooth, Égaliseur audio, Rechercher, Signets, Vitesse, Ajouter un signet, Ajouter aux favoris, Paroles, et plus encore.

#### Contrôles de lecture sur l'écran de verrouillage

Choisissez quels contrôles supplémentaires sont activés sur l'écran de verrouillage. Valeurs possibles : **Passer du temps**, **Ajouter un signet** et **Ajouter aux favoris**.

#### Intervalles de saut de temps

Sélectionnez les intervalles de temps utilisés par les boutons de saut de temps en avant et en arrière.

### Chargement des fichiers

Choisissez le type de réseau utilisé pour diffuser les chansons. Options disponibles : **Wi-Fi** et **Wi-Fi et Données cellulaires**.

#### Temps de préchargement

Définissez l'intervalle de mise en mémoire tampon. Augmentez cette valeur si vous avez une mauvaise connexion réseau.

#### Utiliser l'URL directe

Lorsqu'activé, une URL directe est utilisée pour charger la chanson si le serveur le prend en charge. Cela peut accélérer le chargement des chansons mais peut légèrement affecter la stabilité de lecture.

#### Optimiser le chargement des fichiers

Lorsqu'activé, le système optimise le chargement des chansons pour le moteur de lecture Standard, ce qui peut améliorer la stabilité de lecture. L'application utilise la technologie décrite [ici](/blog/audio-streaming-and-caching-in-ios-using-avassetresourceloader-and-avplayer/).

### Égaliseur audio

Configurez l'égaliseur audio. Vous pouvez en lire plus sur les préréglages et les configurations EQ [ici](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Appareils

Connectez-vous à un appareil AirPlay ou Google Chromecast (iOS uniquement).

### Vitesse de lecture

Ajustez la vitesse de lecture du lecteur audio. Pour un contrôle plus précis, activez le curseur précis en appuyant sur l'icône de configuration dans le coin supérieur droit.

### Lecture crossfade

Le crossfade permet aux chansons de s'enchaîner de manière transparente dans un mix continu — la prochaine chanson commence à jouer quelques secondes avant que la chanson actuelle ne se termine. Le crossfade n'est pas disponible pour AirPlay et Google Chromecast. Sur cet écran, choisissez combien de temps la chanson actuelle et la chanson suivante jouent simultanément. Le crossfade ne fonctionne qu'avec le moteur de lecture Standard et, sous iOS 17.0–17.6, il ne peut pas être utilisé en même temps que l'égaliseur audio (voir **Moteur de lecture** ci-dessus).

### Lecture sans blanc

La lecture sans blanc garantit que les chansons se lisent sans interruption ni silence entre elles. C'est parfait pour la musique classique, les enregistrements live et les albums conceptuels. La lecture sans blanc ne fonctionne qu'avec le moteur de lecture Effets sonores. Son activation fait basculer le moteur sur Effets sonores et désactive le crossfade.

### Cache de lecture

Les chansons dans la file d'attente du lecteur audio sont téléchargées automatiquement pour une lecture fluide. Si vous téléchargez des fichiers audio manuellement, vous pouvez désactiver cette option pour éviter les doublons. Vous pouvez également configurer la taille du cache du lecteur audio ici. En savoir plus sur le mode hors ligne et le cache de lecture ici : [Lire de la musique hors ligne dans Evermusic et Flacbox : télécharger et synchroniser du cloud vers les fichiers locaux](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Minuteur de mise en veille

Activez un minuteur pour arrêter la lecture après un délai spécifié. Pour un contrôle plus précis, activez le mode précis en appuyant sur l'icône de configuration dans le coin supérieur droit.

## Bibliothèque

Les paramètres de la bibliothèque musicale — synchronisation automatique, lecture des métadonnées, chargement des pochettes d'album, playlists, récents et favoris — sont ici.

### Analyse des métadonnées

Lorsque vous ajoutez des pistes à la bibliothèque, le lecteur de métadonnées les traite en arrière-plan et les organise par Artiste, Album, Genre et Compositeur. Vous pouvez ajuster la vitesse de lecture des métadonnées pour charger les données plus rapidement (au détriment de plus de batterie). Vous pouvez également désactiver entièrement le lecteur de métadonnées et afficher les noms de fichiers à la place des informations de tag.

Le lecteur de métadonnées ne met à jour que la base de données de la bibliothèque musicale ; il ne modifie pas les fichiers stockés dans votre compte cloud ou stockage local. Si vous avez besoin de modifier les métadonnées des fichiers audio, utilisez l'éditeur de tags intégré via l'action correspondante dans le menu des options.

Lorsque **Analyse en arrière-plan** est activé, le lecteur continue de travailler en mode arrière-plan. Si l'application utilise trop d'énergie pendant la lecture, iOS peut la suspendre.

Si vous avez une grande collection musicale, il est conseillé d'effectuer la synchronisation des métadonnées sur la version de bureau de l'application. Vous pouvez ensuite transférer la bibliothèque musicale synchronisée vers iOS en utilisant la fonctionnalité **Sauvegarde et restauration**.

Lorsque **Normaliser l'encodage des métadonnées** est activé, l'application normalise automatiquement l'encodage des métadonnées pour toutes les chansons. Cela corrige les problèmes où l'encodage des tags audio est défectueux (par exemple après la modification de fichiers sur un PC Windows) et empêche l'affichage de caractères incorrects dans les informations de la piste.

**Recharger les métadonnées** marque chaque fichier de votre bibliothèque musicale comme ayant des métadonnées manquantes, ce qui amène le lecteur de métadonnées à actualiser chaque enregistrement.

**Démarrer l’analyse des métadonnées** déclenche manuellement le lecteur de métadonnées. La progression est affichée sous l'action.

### Analyse du stockage cloud

La synchronisation automatique de la musique en ligne ajoute automatiquement des pistes des services cloud connectés à la bibliothèque musicale. Pour l'activer, ouvrez **Analyse du stockage cloud** dans les paramètres de la bibliothèque et sélectionnez **Dossiers cloud**.

Avec cette option activée, l'application analyse les dossiers sélectionnés, identifie les fichiers audio pris en charge et les ajoute à votre bibliothèque. Démarrez ou arrêtez la synchronisation avec l'action **Démarrer l’analyse** / **Arrêter l’analyse**.

La synchronisation en ligne ne s'exécute que lorsque l'application est au premier plan, donc la synchronisation d'une grande bibliothèque peut prendre du temps. Pour accélérer les choses, gardez l'application ouverte, connectez-la à une source d'alimentation et activez **Fenêtre → Empêcher le verrouillage de l’écran** dans les paramètres.

Alternativement, effectuez la synchronisation en ligne sur la version de bureau de l'application et transférez la bibliothèque musicale vers iOS en utilisant **Sauvegarde et restauration**.

Vous pouvez également choisir la fréquence d'exécution de la synchronisation en ligne avec **Intervalle d’analyse**. Définir l'intervalle sur **Immédiatement** déclenche une synchronisation chaque fois que vous ouvrez l'application.

### Analyser le stockage local

Analysez le stockage local, y compris les fichiers dans cette application et les fichiers sur cet appareil, afin d'ajouter des fichiers multimédias à votre bibliothèque.

#### Analyser les dossiers locaux

Appuyez sur **Démarrer l’analyse** pour analyser tous les dossiers locaux du répertoire Documents de l'application à la recherche de fichiers audio pris en charge. Les fichiers trouvés sont ajoutés automatiquement à la bibliothèque musicale. Utilisez **Intervalle d’analyse des dossiers locaux** pour choisir la fréquence de l'analyse ; avec **À chaque ouverture de l’application**, l'analyse s'effectue à chaque lancement. Les fichiers situés sur votre appareil mais en dehors du répertoire Documents de l'application ne peuvent pas être analysés, sauf si vous connectez leur dossier (voir ci-dessous), en raison des restrictions de sécurité iOS/macOS.

#### Analyse des dossiers externes

Analyse les dossiers de votre appareil que vous avez connectés à l'application. Choisissez les dossiers connectés à analyser dans **Dossiers externes**, et la fréquence d'analyse dans **Intervalle d’analyse des dossiers externes**.

Les dossiers hors ligne (dossiers cloud que vous avez rendus disponibles hors ligne) ne font pas partie de cet écran. Gérez-les dans **Gestionnaire de fichiers → Dossiers hors ligne synchronisés**, et définissez leur fréquence de vérification dans **Gestionnaire de fichiers → Intervalle de synchronisation des dossiers hors ligne**.

**Important :** il est conseillé de lancer périodiquement la synchronisation de la musique hors ligne pour maintenir votre bibliothèque musicale à jour avec vos fichiers locaux.

### Personnalisation

Configurez le style de l'écran de la bibliothèque. Deux options sont disponibles : **Menu simple** et **Menu à onglets**. Vous pouvez également activer ou désactiver les pochettes d'album dans l'écran de détail de l'album.

### Couvertures d'album

Choisissez comment l'application charge et stocke les pochettes d'album.

- **Type de réseau** — choisissez **Wi-Fi** ou **Wi-Fi et Données cellulaires** pour les téléchargements de pochettes.
- **Charger les couvertures d'album pour les fichiers en ligne** — lorsqu'activé, les pochettes d'album intégrées sont chargées pour les fichiers stockés dans le stockage cloud. Cela peut utiliser des données réseau supplémentaires.
- **Rechercher dans le dossier** — lorsqu'activé, si une piste n'a pas de pochette intégrée, l'application recherche des images JPEG ou PNG dans le même dossier et les utilise comme pochette d'album.
- **Qualité** — sélectionnez la qualité des pochettes d'album stockées sur votre appareil.
- **Afficher dans le dossier** — ouvrez le dossier où les pochettes d'album sont mises en cache pour les gérer ou les sauvegarder.
- **Supprimer tout** — supprimez les pochettes d'album mises en cache pour libérer de l'espace de stockage et forcer l'application à les recharger à la demande.

### Playlists

Activez l'option d'ajouter la même chanson à une playlist deux fois. Par défaut, cette option est désactivée.

### Récents

Gérez votre liste de chansons récemment lues.

- **Supprimer la liste** — supprimez toute la liste des chansons récemment lues.
- **Nombre d'éléments dans la liste** — définissez le nombre d'éléments qui apparaissent dans la liste.
- **Exporter la liste** — exportez votre liste de chansons récemment lues en M3U, CSV ou TXT. Des instructions détaillées sont disponibles [ici](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favoris

Gérez la liste de vos chansons favorites.

- **Édition simultanée** — lorsqu'activé, l'ajout d'une chanson aux favoris l'ajoute à la fois dans la bibliothèque musicale et la section des fichiers simultanément.
- **Supprimer la liste** — supprimez toute la liste des chansons favorites.
- **Exporter la liste** — comme Récents, exportez les favoris en M3U, CSV ou TXT.

### Supprimer la bibliothèque

Effacez la base de données de la bibliothèque musicale. Vos fichiers musicaux sur le stockage sont laissés intacts.

## Code d'accès

Active l'écran de protection par mot de passe si vous souhaitez protéger les données de votre application.

## Gestionnaire de fichiers

La section Gestionnaire de fichiers contrôle comment les fichiers sont transférés, stockés et prévisualisés.

### Type de réseau pour les transferts de fichiers

Choisissez votre préférence réseau pour télécharger des fichiers sur votre appareil.

### Limite de transfert de fichiers en parallèle

Définissez le nombre de threads de téléchargement parallèles. Un nombre plus élevé accélère les téléchargements mais nécessite plus de batterie.

### Tâches de transfert de fichiers

Affiche les tâches de téléversement et de téléchargement actuellement actives.

### Transferts en arrière-plan

Autorisez les téléchargements pendant que l'application est en arrière-plan. Si les transferts en arrière-plan consomment beaucoup d'énergie, iOS peut suspendre l'application.

### Enregistrer les fichiers téléchargés dans

Choisissez le répertoire de téléchargements par défaut, ou demandez à l'application de vous demander à chaque fois.

### Dossiers hors ligne synchronisés

Gérez la synchronisation hors ligne pour les dossiers sélectionnés. Pour activer la synchronisation hors ligne, appuyez sur le bouton à trois points à côté d'un dossier et sélectionnez **Activer le mode hors ligne**. Le contenu du dossier est téléchargé dans **Fichiers locaux → Dossiers hors ligne**, et les nouveaux fichiers ajoutés au dossier cloud sont téléchargés automatiquement sur votre appareil. Sur cet écran, vous pouvez démarrer manuellement la synchronisation des dossiers hors ligne, révéler le dossier hors ligne dans son dossier englobant et désactiver le mode hors ligne pour le dossier. La désactivation du mode hors ligne supprime toutes les copies locales des fichiers de votre appareil. En savoir plus sur les modes hors ligne [ici](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Intervalle de synchronisation des dossiers hors ligne

Choisissez la fréquence de synchronisation des dossiers hors ligne. **Immédiatement** déclenche une synchronisation chaque fois que vous ouvrez l'application.

### Afficher toutes les extensions de nom de fichier

Afficher les noms de fichiers complets, y compris les extensions, dans le gestionnaire de fichiers.

### Modifier les fichiers en ligne

Désactivez l'édition des fichiers en ligne pour passer en mode lecture seule pour les services cloud connectés et empêcher les suppressions accidentelles. Cette action supprime les opérations d'édition de fichiers de l'interface utilisateur.

### Lors de l’ouverture de fichiers externes dans cette application

Spécifiez comment l'application gère les fichiers importés depuis d'autres applications.

### Stockage des miniatures

Gérez et supprimez les miniatures de fichiers générées pour libérer de l'espace de stockage.

### Fichiers temporaires

Appuyez sur **Supprimer tout** pour vider le dossier de cache de l'application pour récupérer de l'espace de stockage.

## Éditeur de tags audio

Configurez l'éditeur de tags audio intégré.

### Mise à l'échelle de la pochette d'album

Choisissez la méthode de mise à l'échelle utilisée lorsqu'une pochette d'album est sauvegardée dans les tags audio.

### Mettre à jour les fichiers en ligne

Lorsqu'activé, l'application met automatiquement à jour les métadonnées d'un fichier sur le serveur cloud après que vous ayez terminé de l'éditer.

### Modifier des fichiers en ligne

Choisissez si l'application doit supprimer la copie téléchargée après avoir terminé l'édition d'un fichier en ligne sur un serveur cloud.

### Boutons sur l'écran principal

Choisissez quels boutons sont visibles sur l'écran principal de l'éditeur de tags audio.

## Widgets

Activez les widgets pour que l'application mette à jour les données des widgets pendant la lecture. Les mises à jour des widgets nécessitent de l'énergie supplémentaire, donc activez-les uniquement si vous utilisez réellement des widgets sur votre écran d'accueil ou votre écran de verrouillage.

Vous pouvez en lire plus sur les widgets Evermusic dans le [guide de navigation](/docs/guide/evermusic/evermusic-guide-navigation/).

## CarPlay

Changez les paramètres CarPlay ici. Ce menu est également disponible dans l'interface CarPlay pour que vous puissiez ajuster l'expérience pendant la conduite.

### Trier

Configurez les options de tri pour tous les écrans CarPlay.

### Éléments par page

Choisissez si l'application utilise la pagination sur l'écran CarPlay. La pagination maintient les menus réactifs sur les appareils avec une mémoire limitée et de grandes bibliothèques.

### Palette de couleurs

Sélectionnez le schéma de couleurs pour l'écran d'accueil CarPlay.

### Afficher les images

Désactivez les images sur l'écran CarPlay pour optimiser la vitesse de chargement et réduire l'utilisation de la mémoire sur les grandes bibliothèques.

### Reprendre lors de la connexion d’un appareil

Cette option se trouve désormais dans **Lecteur audio → Général**. Elle est désactivée par défaut : si la lecture a été mise en pause parce que CarPlay, un casque ou un autre appareil audio s'est déconnecté, elle ne reprend pas automatiquement lorsque l'appareil se connecte, ce qui évite un audio soudainement fort. Activez-la si vous souhaitez que la lecture reprenne automatiquement.

## Wi-Fi Drive

Activez Wi-Fi Drive pour transférer des fichiers d'un ordinateur vers votre appareil à l'aide d'un navigateur web de bureau. Des instructions détaillées sur la façon d'utiliser Wi-Fi Drive sont disponibles [ici](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personnalisation

Personnalisez l'interface utilisateur selon vos préférences.

### Icône de l'application

Choisissez une icône d'application alternative pour votre écran d'accueil.

### Schéma de couleurs

Choisissez le thème de l'interface utilisateur et activez le mode sombre. Lorsque **Par défaut** est sélectionné, l'application suit les paramètres d'apparence à l'échelle de l'appareil.

### Style d'arrière-plan

Modifiez le style d'arrière-plan de l'application. Actuellement, la seule option est **Pochette d'album floue**, qui utilise la pochette de la piste en cours de lecture comme arrière-plan flou de l'application.

### Apparence des éléments dans la liste

Ajustez comment les éléments sont affichés dans les listes. Utile sur les petits écrans — vous pouvez laisser l'application ajuster automatiquement la hauteur des lignes en fonction du contenu, ou afficher des icônes plus petites dans les cellules de liste pour donner plus d'espace au texte.

### Éléments par page

Par défaut, l'application utilise la pagination pour accélérer le chargement du contenu. Vous pouvez désactiver la pagination pour tout charger en même temps.

### Style de l'écran Fichiers locaux

Changez le style de présentation de la section **Fichiers locaux**.

### Style de l’écran Bibliothèque

Personnalisez l'apparence de l'écran **Bibliothèque** dans **Bibliothèque → Personnalisation**.

### Style de l'écran du lecteur audio

Configurez l'apparence de l'écran **Lecteur audio** dans **Lecteur audio → Personnalisation**.

### Style du menu contextuel

Choisissez le style du menu contextuel affiché lorsque vous appuyez sur le bouton Plus d'actions.

## Fenêtre

Configurez les préférences liées à la fenêtre. Sur iPad et Mac, **Nouvelle fenêtre** ouvre une fenêtre supplémentaire de l'application pour travailler dans plusieurs vues côte à côte. Sur iPhone et iPad, cet écran contient également **Empêcher le verrouillage de l’écran** (voir ci-dessous).

## Empêcher le verrouillage de l’écran

Se trouve dans **Fenêtre** sur iPhone et iPad. Choisissez si l'écran doit rester actif pendant que vous utilisez l'application. Utile lors de l'analyse de grandes bibliothèques ou lors de travaux d'édition de tags prolongés.

## Accessibilité

Activez le **Mode texte** pour masquer toutes les images dans l'interface utilisateur. Le Mode texte est activé automatiquement lorsque VoiceOver est actif et est également utile pour les configurations très petites ou en texte uniquement.

## Langue

Changez la langue de l'application et remplacez le paramètre système par défaut. Actuellement, l'application prend en charge les localisations suivantes : Afrikaans, Akan, Albanais, Amharique, Arabe, Arménien, Assamais, Aymara, Azerbaïdjanais, Bambara, Bengali, Basque, Biélorusse, Bosnien, Bulgare, Birman, Catalan, Cebuano, Chinois simplifié, Chinois traditionnel, Corse, Croate, Tchèque, Danois, Dhivehi, Dogri, Néerlandais, Anglais, Espéranto, Estonien, Ewe, Filipino, Finnois, Français, Galicien, Ganda, Géorgien, Allemand, Grec, Guarani, Gujarati, Créole haïtien, Haoussa, Hawaïen, Hébreu, Hindi, Hmong, Hongrois, Islandais, Igbo, Iloko, Indonésien, Irlandais, Italien, Japonais, Javanais, Kannada, Kazakh, Khmer, Kinyarwanda, Coréen, Krio, Kurde, Kurde sorani, Kirghiz, Laotien, Latin, Letton, Lingala, Lituanien, Luxembourgeois, Macédonien, Maithili, Malgache, Malais, Malayalam, Maltais, Maori, Marathi, Mizo, Mongol, Népalais, Sotho du Nord, Norvégien Bokmål, Nyanja, Odia, Oromo, Pachto, Persan, Polonais, Portugais, Punjabi, Roumain, Russe, Samoan, Sanskrit, Gaélique écossais, Serbe, Shona, Sindhi, Cingalais, Slovaque, Slovène, Somali, Sotho du Sud, Espagnol, Soundanais, Swahili, Suédois, Tadjik, Tamoul, Tatar, Télougou, Thaï, Tsonga, Turc, Turkmène, Ukrainien, Ourdou, Ouïghour, Ouzbek, Vietnamien, Gallois, Xhosa, Yiddish, Yoruba, Zoulou.

## Sauvegarde et restauration

Sauvegardez toutes vos données d'application ou migrez-les vers un autre appareil. Vous pouvez choisir ce qu'il faut inclure :

- **Base de données** — toutes les pistes et playlists de votre bibliothèque musicale. Les pistes hors ligne ne sont pas incluses pour maintenir la taille de la sauvegarde gérable.
- **Couvertures d'album** — toutes vos pochettes d'album mises en cache.
- **Paramètres** — tous vos paramètres d'application.

Appuyez sur **Sauvegarder les données de l'application** pour démarrer l'opération de sauvegarde. Les données de l'application sont écrites dans un seul fichier que vous pouvez utiliser ultérieurement pour restaurer l'état de l'application sur un nouvel appareil ou après la réinstallation de l'application.

Pour restaurer les données de l'application sur un nouvel appareil, déplacez le fichier de sauvegarde vers le nouvel appareil en utilisant un service cloud connecté ou iCloud et ouvrez-le sur le nouvel appareil.

Nous avons un guide détaillé étape par étape ici : [Comment transférer votre bibliothèque musicale entre appareils dans Evermusic : guide étape par étape](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Guide de l'utilisateur

Ouvrez le guide de l'application pour obtenir de l'aide et des conseils sur l'utilisation efficace de l'application.

## Foire aux questions

Trouvez des réponses aux questions fréquentes dans la section FAQ.

## Envoyer des commentaires

Vous avez des commentaires ou besoin d'aide ? Envoyez vos commentaires directement à notre équipe de support depuis l'application.

## Partager cette application

Partagez l'application avec vos amis pour aider à faire passer le mot.

## Obtenir plus d'applications

Explorez d'autres applications d'Everappz.

## Conditions d'utilisation

Décrit les conditions d'utilisation de l'application. Veuillez les lire avant d'utiliser l'application.

## Politique de confidentialité

Visitez la page de politique de confidentialité pour comprendre nos pratiques de traitement des données. Veuillez la lire avant d'utiliser l'application.

## Analyses et collecte de données

Vérifiez quels services sont activés pour les analyses et la collecte de données et désactivez ceux que vous ne souhaitez pas.

Dans **Evermusic Gratuit (icône bleue)**, les analyses et diagnostics sont activés par défaut pour nous aider à améliorer l'application — vous pouvez les désactiver ici à tout moment. **Evermusic Pro (icône rouge) ne comprend aucune analyse ou diagnostics** — la section est vide (ou masquée) car rien n'est collecté, et il n'y a pas d'option d'activation.

## Mentions légales

Contient des informations sur chaque bibliothèque utilisée dans l'application ainsi que le numéro de version de l'application et les informations de build.
