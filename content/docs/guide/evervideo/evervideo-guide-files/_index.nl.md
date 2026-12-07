---
title: "Bestanden"
date: 2020-02-01
lastmod: 2026-06-01
description: "Leer hoe je het tabblad Bestanden gebruikt in Evervideo op iPhone, iPad en Mac. Verbind clouddiensten, NAS-apparaten, mediaservers en RTSP-streams op één plek. Beheer offlinevideo's, de overdrachtsrij, downloads, Wi-Fi Drive, iTunes / Finder Bestandsdeling en USB-schijven. Inclusief iCloud Drive, Google Drive, Dropbox, OneDrive, MEGA, Box, pCloud, Synology, QNAP, Plex, Jellyfin, Emby, Subsonic, Navidrome, SMB, WebDAV, NFS, FTP / SFTP, DLNA en S3-compatibele opslag."
keywords: [
  "Evervideo bestanden", "Evervideo verbindingen", "Evervideo lokale bestanden",
  "cloud video instellen iPhone", "Google Drive video verbinden", "SMB videostreaming",
  "WebDAV videospeler iOS", "DLNA video iPhone", "NAS videostreaming",
  "Wi-Fi Drive videooverdracht", "Evervideo iTunes bestandsdeling", "RTSP iPhone",
  "Evervideo Plex", "Evervideo Jellyfin", "Evervideo Emby",
  "Evervideo Subsonic", "Evervideo Navidrome",
  "Evervideo offline modus video", "Evervideo overdrachtsrij",
  "Evervideo bestandsbeheer", "Evervideo Documenten map",
  "videospeler Synology", "videospeler QNAP",
  "videospeler Apple Time Capsule", "USB DAC video",
  "iXpand videospeler", "S3 videospeler"
]
tags: ["handleiding", "evervideo", "bestanden", "verbindingen", "cloud", "NAS", "Plex", "RTSP"]
readingTime: 14
---

Het tabblad Bestanden is de alles-in-één bestandsbeheerder van Evervideo. In tegenstelling tot de meeste videoapps die cloudopslag en lokale bestanden in aparte tabbladen plaatsen, voegt Evervideo beide samen in één scrollbaar scherm zodat je van een Plex-server naar een cloudmap naar de Documenten-map van je iPhone kunt gaan zonder tussen tabbladen te wisselen.

Het tabblad Bestanden is opgedeeld in duidelijke secties die in deze volgorde op je scherm verschijnen:

- **Snelle toegang** — recente items en favorieten voor bestanden en mappen die je het meest recentelijk hebt geopend.
- **Bestanden in deze applicatie** — wat zich bevindt in de sandbox-Documenten-map van Evervideo.
- **Bestanden op deze iPhone / iPad / Mac** — video's elders op je apparaat, beschikbaar via de systeembestandskiezer.
- **Cloudopslag** — elk cloudaccount, NAS en mediaserver die je hebt verbonden.
- **Lokaal netwerk** — **Beschikbare apparaten** toont via Bonjour / mDNS automatisch ontdekte servers en schijven op je lokale netwerk.

In de rechterbovenhoek van het scherm Bestanden is een knop Overdrachten (een pictogram met draaiende pijlen). Tik erop om de Overdrachtsrij te openen waar je elke download en upload via al je bronnen bijhoudt.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Bestanden Across Verbonden Opslagplaatsen" image="/docs/guide/evervideo/img/evervideo-files-connected-storages.webp" >}}
{{< /cards >}}

## Verbinding maken met cloudopslag

De sectie Cloudopslag van het tabblad Bestanden is waar elk verbonden account, NAS, mediaserver en stream zich bevindt — naast elkaar, in één scrollbare lijst.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Cloudopslag Sectie in het tabblad Bestanden" image="/docs/guide/evervideo/img/evervideo-connections.webp" >}}
{{< /cards >}}

- Open het tabblad **Bestanden**.
- Scroll naar de sectie **Cloudopslag**.
- Tik op **Cloudopslag verbinden** in het menu.
- Kies een cloudopslagdienst uit de lijst.
- Voer je inloggegevens in op de officiële autorisatiepagina van de cloudprovider en tik op **Gereed**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Verbinding maken met een cloudopslagdienst" image="/docs/guide/evervideo/img/evervideo-connect-cloud-storage.webp" >}}
{{< /cards >}}

Als je problemen ondervindt, controleer dan je internetverbinding en je gebruikersnaam / wachtwoord. In de Premium-versie van de app kun je een onbeperkt aantal diensten toevoegen; de gratis versie ondersteunt maximaal drie.

## Ondersteunde cloudopslagdiensten, mediaservers en protocollen

Evervideo ondersteunt een uitzonderlijk breed scala aan bronnen voor je video's. Alles hieronder werkt vanuit één Cloudopslag verbinden-stroom.

**Persoonlijke cloudopslag:** iCloud Drive · Dropbox · OneDrive · Google Drive · MEGA · Box · pCloud · Yandex Disk · WD My Cloud Home · MediaFire · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).

**Zelfgehoste mediaservers:** Plex · Jellyfin · Emby · Subsonic (en elke Subsonic-compatibele server — Airsonic, Funkwhale, Gonic, Ampache) · Navidrome · Nextcloud (en ownCloud via de gedeelde API) · Synology Drive · QNAP.

**NAS- en bestandsdelingsprotocollen:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP · FTPS · SFTP (SSH-bestandsoverdrachtprotocol, wachtwoord of publieke-sleutelverificatie) · NFS · DLNA / UPnP (afspelen en downloaden).

**Live- en IP-camerastreams:** RTSP — wijs Evervideo naar een willekeurige `rtsp://`-URL en het speelt meteen af. Ideaal voor beveiligingscamera's, IPTV-streams, deurbelvideo's, babyfoons en vergelijkbare live bronnen.

**S3-compatibele objectopslag:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces en elk ander S3-API-eindpunt.

**Apparaatbibliotheken:** de Foto's-bibliotheek (alle video's, schermopnamen, fotoalbums) en de iTunes-bibliotheek (Albums, Genres, Afspeellijsten) — beide worden weergegeven in de Bibliotheek zodat je niets hoeft te kopiëren.

**Lokaal netwerk ontdekken:** Beschikbare apparaten in de sectie Lokaal netwerk somt automatisch elke Bonjour / mDNS-dienst op je Wi-Fi-netwerk op — Plex, Jellyfin, Emby, Synology, QNAP, AirPort-routers met aangesloten schijven, Apple Time Capsule — zodat je op één tik verbinding kunt maken zonder een IP-adres in te typen.

Elke verbinding gebruikt de officiële SDK of het open protocol van de dienst, met OAuth-gebaseerde autorisatie waar ondersteund. Je kunt meerdere accounts van dezelfde dienst verbinden (bijvoorbeeld twee Google Drive-accounts, of zowel een Plex- als een Jellyfin-server) en ze naast elkaar bekijken in de sectie Cloudopslag.

## Beveiliging en privacy

Evervideo gebruikt alleen officiële SDK's en beveiligde verbindingen om te communiceren met verbonden clouddiensten. Je gebruikersnaam en wachtwoord zijn niet toegankelijk voor de applicatie — alle overdrachten zijn TLS-versleuteld.

Wanneer je je gebruikersnaam en wachtwoord invoert, toont de applicatie je de officiële autorisatiepagina van de cloudserviceprovider, en het volledige autorisatieproces vindt buiten de applicatie plaats. De cloudserviceprovider stuurt vervolgens een auth-token naar de applicatie na succesvolle autorisatie, en dat token wordt gebruikt voor API-aanroepen.

Een auth-token is een digitale sleutel waarmee toepassingen van derden namens jou met cloudopslag kunnen communiceren. Het token wordt op je apparaat opgeslagen in de beveiligde systeemopslag van Apple (Keychain), die versleuteld is in rust en beschermd door je apparaatcode of biometrische vergrendeling. Je kunt bestanden van verbonden clouddiensten naar je apparaat downloaden; die bestanden worden geplaatst in de map Documenten van de app en kunnen op elk moment worden verwijderd via de ingebouwde bestandsbeheerder.

De applicatie deelt geen informatie van je verbonden cloudaccounts met Everappz, adverteerders of derden. Je kunt de toegang tot je cloudaccount op elk moment intrekken door de accountinstellingspagina in je webbrowser te openen.

## Auth-token weigeren

Om een auth-token in te trekken, log je in op je cloudaccount in een webbrowser en navigeer je naar de beveiligings- of verbonden-apps-pagina. Daar kun je elke app van derden vinden die is verbonden met je cloudaccount en verwijderen. Gedetailleerde instructies voor Google-accounts zijn [hier](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account) beschikbaar.

Je kunt het cloudaccount ook loskoppelen binnen de applicatie zelf — wanneer je dat doet, wordt het auth-token onmiddellijk van je apparaat verwijderd. Als je de applicatie van je apparaat verwijdert, worden alle gedownloade gegevens en toegangstokens automatisch meegenomen.

## Een cloudopslag loskoppelen of configuratie wijzigen

- **Toegang tot cloudopslagopties** — zoek de verbonden dienst in de sectie **Cloudopslag** van het tabblad Bestanden.
- **Tik op de knop "..."** naast de servicetitel om extra opties te openen:
  - **Hernoemen** — wijzig de naam van de clouddienst zoals die in je lijst verschijnt.
  - **Instellingen** — wijzig de configuratie of verificatiegegevens. Soms moet je de verbonden clouddienst opnieuw autoriseren als het autorisatietoken is verlopen.
  - **Ontkoppelen** — verbreek de verbinding tussen de app en de clouddienst volledig. Dit verwijdert alle video's die aan die dienst zijn gekoppeld uit je mediabibliotheek, maar laat ze ongewijzigd op de server.

## Verbinding maken met een computer of NAS

Je kunt je computer, persoonlijke NAS of ander netwerkapparaat verbinden via het SMB-, WebDAV-, FTP / FTPS-, SFTP-, NFS- of DLNA-protocol. Dit is de eenvoudigste manier om een bestaande thuis-mediabibliotheek — of die nu op een Mac, Windows-pc, Synology, QNAP, Apple Time Capsule of WD My Cloud Home staat — in Evervideo te brengen zonder iets te kopiëren.

### Verbinding maken met een computer via SMB

- Tik op **Cloudopslag verbinden → SMB**.
- Voer het IP-adres van de computer en de gedeelde mapnaam in met het formaat `smb://computer-ip-address/shared-folder-name`.
- Kies de protocolversie: **Auto**, **SMB1** of **SMB2**.
- Voer je gebruikersnaam en wachtwoord in (indien vereist).
- Tik op **Gereed**.

Als de verbinding succesvol is, verschijnt de share in de sectie Cloudopslag. Een volledige handleiding over hoe je je Mac of pc verbindt via SMB is [hier](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/) beschikbaar.

### Verbinding maken met een NAS via WebDAV

Alle stappen zijn hetzelfde als bij SMB, behalve het URL-veld. Gebruik `http://server-name` of `https://server-name` als de server SSL ondersteunt. WebDAV werkt met Synology, QNAP, Nextcloud, ownCloud, WD My Cloud Home en elke andere server met een WebDAV-eindpunt.

Een volledige handleiding over WebDAV is [hier](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac) beschikbaar.

### Verbinding via DLNA / UPnP

Deel een mediabibliotheek op je Windows-pc of NAS via het DLNA / UPnP-protocol en open het in Evervideo zoals beschreven [hier](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone). DLNA wordt breed ondersteund, maar hiermee kun je alleen video's afspelen of downloaden — je kunt geen bestanden uploaden of nieuwe mappen maken op een DLNA-server.

### Verbinding via FTP, FTPS of SFTP

Evervideo ondersteunt ook de klassieke bestandsoverdrachtsprotocollen. Om een server via FTP of FTPS te verbinden, tik je op Cloudopslag verbinden → FTP, voer je de host-URL in als `ftp://server-name` (of `ftps://server-name` voor een versleutelde verbinding), geef je je gebruikersnaam en wachtwoord op en tik je vervolgens op Gereed. Voor SFTP (SSH-bestandsoverdrachtprotocol) kies je SFTP en geef je een wachtwoord of SSH-sleutelpaar op.

### Verbinding met een NFS-share

Evervideo bevat NFS-ondersteuning (Network File System) — handig voor Linux-hosts, BSD-servers en NAS-apparaten die liever videobibliotheken via NFS dan via SMB beschikbaar stellen. Kies NFS in het menu Cloudopslag verbinden, voer het serveradres en het geëxporteerde pad in en tik op Gereed.

## Een Plex Media Server verbinden

Evervideo kan rechtstreeks verbinding maken met een Plex Media Server en door je Movies-, TV Shows- en Home Videos-bibliotheken bladeren. Tik op Cloudopslag verbinden → Plex, meld je aan met je Plex-account, kies een server en de bibliotheek verschijnt naast je clouddiensten. Plex-servers op hetzelfde lokale netwerk worden ook automatisch ontdekt onder Lokaal netwerk → Beschikbare apparaten.

## Een Jellyfin- of Emby-server verbinden

Zowel Jellyfin (open-source) als Emby (commercieel) mediaservers werken native in Evervideo. Tik op Cloudopslag verbinden → Jellyfin of Emby, voer je server-URL in (doorgaans iets als `http://server-ip:8096`) en je inloggegevens en je bibliotheek is klaar om te streamen.

## Een Subsonic- of Navidrome-server verbinden

Evervideo spreekt de Subsonic API, wat betekent dat het werkt met Subsonic zelf, Navidrome en elke andere Subsonic-compatibele server — inclusief Airsonic, Funkwhale, Gonic, Logitech Media Server (LMS) en Ampache. Tik op Cloudopslag verbinden → Subsonic, voer de server-URL en inloggegevens in en de bibliotheek verschijnt in de sectie Cloudopslag.

## Een RTSP-stream verbinden (IP-camera's, live tv, IPTV)

Evervideo heeft native RTSP-ondersteuning, zodat je het kunt wijzen naar elke RTSP-bron — beveiligingscamera's, deurbelvideo's, IPTV-providers, babyfoons, uitzendfeeds — en Evervideo zal de stream live ophalen en decoderen. Tik op Online links → Link toevoegen, plak de volledige URL (`rtsp://camera-ip:port/stream-path`), geef gebruikersnaam en wachtwoord op indien vereist en tik op Gereed.

## Verbinding maken met S3-compatibele objectopslag

Voor zelfhosters en gevorderde gebruikers die cloud-objectopslag gebruiken, bevat Evervideo een S3-compatibele connector. Tik op Cloudopslag verbinden → S3-opslag en voer de eindpunt-URL, regio, toegangssleutel, geheime sleutel en bucketnaam in. Dit werkt met AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces en elk ander S3-API-eindpunt.

## Beschikbare apparaten

Deze sectie toont elk apparaat op je lokale netwerk waarmee je verbinding kunt maken vanuit Evervideo via Bonjour / mDNS-ontdekking — Plex, Jellyfin, Emby, Synology, QNAP, AirPort-routers met aangesloten schijven, Apple Time Capsule enzovoort. Om een verbinding tot stand te brengen:

- Scroll naar de sectie Lokaal netwerk in het tabblad Bestanden en tik op Beschikbare apparaten.
- Tik op het apparaat waarmee je verbinding wilt maken.
- Voer indien nodig je aanmeldingsgegevens in om de verbinding te voltooien.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Beschikbare apparaten op het lokale netwerk" image="/docs/guide/evervideo/img/evervideo-available-devices.webp" >}}
{{< /cards >}}

## Wi-Fi Drive

Met Wi-Fi Drive kun je bestanden draadloos van je computer naar je iOS-apparaat overdragen via elke desktopbrowser, Finder of File Explorer. Je apparaat en computer moeten op hetzelfde Wi-Fi-netwerk zijn.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Wi-Fi Drive" image="/docs/guide/evervideo/img/evervideo-wifi-drive.webp" >}}
{{< /cards >}}

### Wi-Fi Drive inschakelen

- Scroll in het tabblad Bestanden naar Computer → Verbinden via Wi-Fi om het hoofdscherm van Wi-Fi Drive te openen.
- (Optioneel) Stel een gebruikersnaam en wachtwoord in voor de ingebouwde webserver.
- Tik op Wi-Fi Drive starten.

### Wi-Fi Drive openen op je computer

- Open een webbrowser op je computer (Chrome, Firefox, Safari, enz.).
- Voer de URL in die door de applicatie wordt getoond.
- Sleep bestanden van je computer naar de webpagina — ze beginnen over te dragen naar je iOS-apparaat.

Je kunt Wi-Fi Drive ook rechtstreeks koppelen in **Finder** op macOS (Ga → Verbinding maken met server…) of File Explorer op Windows (Netwerkstation koppelen…) en je iPhone of iPad behandelen als een gewone netwerkschijf.

Gedetailleerde instructies zijn [hier](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive) beschikbaar.

## iTunes / Finder Bestandsdeling

iTunes-bestandsdeling (nu Finder-bestandsdeling op macOS Catalina en hoger) laat je bestanden overdragen via een Lightning- of USB-C-kabel. Sluit het apparaat aan, open Finder op Mac (of iTunes op Windows), zoek Evervideo in de applijst en kopieer bestanden naar de gedeelde map.

## Een USB-flashdrive of SD-kaart verbinden

Sluit een USB-schijf of SD-kaart aan op je iPhone, iPad of Mac via de Lightning-naar-USB / USB-C-adapter of kaartlezer. Open Bestanden → Bestanden op deze iPhone → Mappen openen..., navigeer naar de schijf en selecteer een videobestand of -map. Evervideo speelt bestanden direct van de schijf af zonder ze naar de interne opslag te kopiëren — handig voor zeer grote 4K-bibliotheken.

## Mappen bekijken in verbonden opslag

Tik op een verbonden clouddienst om de bestandsbrowser te openen. Mappen tonen videominiaturen wanneer beschikbaar en het tikken op een video start het afspelen onmiddellijk terwijl het de rest van het bestand op de achtergrond blijft streamen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Mappen bekijken in verbonden opslag" image="/docs/guide/evervideo/img/evervideo-all-connected-device-folders.webp" >}}
{{< /cards >}}

## Snelle toegang

De sectie Snelle toegang bevindt zich bovenaan het tabblad Bestanden. Het geeft je snelle toegang tot je favoriete en onlangs geopende bestanden en mappen — zowel van clouddiensten als van apparaatopslag. Wanneer je een bestand of map van de cloud opent, wordt het toegevoegd aan de lijst Onlangs geopend. Je kunt diep geneste mappen als Favorieten markeren om ze snel te openen zonder door de mapstructuur te graven.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Online links en snelle toegang" image="/docs/guide/evervideo/img/evervideo-connections-online-links.webp" >}}
{{< /cards >}}

## Bestanden in deze applicatie

Deze sectie toont bestanden en mappen die zijn opgeslagen in de sandbox-Documenten-map van Evervideo — alles wat je van de cloud hebt gedownload, via Wi-Fi Drive hebt overgedragen, via Finder-bestandsdeling hebt gekopieerd of vanuit een andere app hebt geïmporteerd.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Bestanden in deze applicatie" image="/docs/guide/evervideo/img/evervideo-files-in-this-application.webp" >}}
{{< /cards >}}

### Map Documenten

De map Documenten is de root van alles in Bestanden in deze applicatie. Je kunt submappen maken, bestanden hernoemen, verplaatsen en ze naar wens groeperen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Lokale bestanden — Map Documenten" image="/docs/guide/evervideo/img/evervideo-local-files-documents.webp" >}}
{{< /cards >}}

## Bestanden op deze iPhone / iPad / Mac

Deze sectie toont video's die zich op je apparaat maar in andere applicaties bevinden. Je kunt ze importeren in Evervideo via de systeembestandskiezer:

- Tik op Bestanden openen... om specifieke bestanden te selecteren.
- Tik op Mappen openen... om een hele map te selecteren.

Je kunt ook Map verbinden gebruiken om een koppeling te maken naar een map op je apparaat met lees- / schrijftoegang — perfect voor werken met een map op iCloud Drive of een aangesloten USB-schijf zonder iets te kopiëren.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Bestanden op dit apparaat" image="/docs/guide/evervideo/img/evervideo-files-on-this-device.webp" >}}
{{< /cards >}}

## Speciale mappen

In het tabblad Bestanden zie je verschillende speciale mappen die Evervideo automatisch aanmaakt en gebruikt:

- **Downloads** — elk bestand dat van de cloud is gedownload, verschijnt hier standaard. Aanpasbaar via Instellingen → Bestandsbeheer → Gedownloade bestanden opslaan in.
- **Spelercache** — de cache van de mediaspeler. Standaard downloadt de speler aanstaande video's voor soepel afspelen. Je kunt de cache uitschakelen in de appinstellingen of gewoon deze map verwijderen.
- **iCloud** — bestanden in deze map worden gesynchroniseerd op alle apparaten die zijn verbonden met hetzelfde iCloud-account.
- **Offline mappen** — wanneer je een map, afspeellijst, album of genre markeert als offline beschikbaar, worden de bestanden in deze map gedownload.

## Bovenwerkbalk

De bovenwerkbalk, onder de navigatiebalk, biedt verschillende acties die je kunt tonen of verbergen met een veegbeweging naar beneden:

- **Zoeken** — een zoekopdracht uitvoeren binnen de huidige map of sectie.
- **Afspelen voortzetten** — als ingeschakeld in de instellingen, herstel de spelerswachtrij en laatste videopositie voor de huidige map.
- **Alles afspelen** — scan de huidige map en submappen en voeg bestanden toe aan de spelerswachtrij.
- **Alles shufflen** — zoals Alles afspelen, maar schud eerst.

## Mapopties

Wanneer je een map opent, tik op de **"..."** knop in de rechterbovenhoek voor deze acties:

- **Selecteren** — activeer de bestandsselectiemodus.
- **Nieuwe map** — maak een nieuwe map aan in de huidige map.
- **Offline-modus inschakelen** — schakel offlineSync in voor de huidige map. Nieuwe bestanden die online worden toegevoegd, worden automatisch gedownload.
- **Bestanden uploaden** — upload bestanden van je apparaat naar de online map.
- **Zoeken** — zoek binnen de map.
- **Sorteren** — sorteer bestanden op naam, grootte, datum gewijzigd of metadata.
- **Raster / lijstweergave** — schakel tussen tabelweergave en miniatuurweergave. Miniatuurweergave toont grote videoposterpreviews.

## Selectiemodus

Tik op **"..."** in de rechterbovenhoek en kies **Selecteren** om de selectiemodus te activeren. Er verschijnen selectievakjes naast elk bestand en elke map. Tik om een of meerdere items te selecteren en voer vervolgens batchacties uit: Volgende afspelen, Later afspelen, Toevoegen aan bibliotheek, Toevoegen aan afspeellijst, Kopiëren, Uploaden, Verplaatsen, Hernoemen of Verwijderen.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Selectiemodus in de bestandsbeheerder" image="/docs/guide/evervideo/img/evervideo-selection-mode-in-files.webp" >}}
{{< /cards >}}

Als je verbonden cloudopslag liever als alleen-lezen wilt behandelen (om onbedoeld verwijderen te voorkomen), schakel dan Instellingen → Bestandsbeheer → Online bestanden bewerken → Uit in om alle destructieve bewerkingen uit de UI te verbergen.

## Bestandsacties

Tik op het **"..."** pictogram naast de bestandstitel om het actiemenu te tonen:

- **Volgende afspelen** — voeg het bestand in aan het begin van de spelerswachtrij.
- **Later afspelen** — voeg het bestand toe aan het einde van de spelerswachtrij.
- **Toevoegen aan bibliotheek** — neem het bestand op in je mediabibliotheek, georganiseerd per Album en Genre.
- **Toevoegen aan afspeellijst** — voeg het bestand toe aan een bestaande afspeellijst of maak een nieuwe aan.
- **Toevoegen aan favorieten** — voeg het bestand toe aan je favorietenlijst voor snelle toegang.
- **Downloaden** — download het bestand of de map naar je apparaat voor offline gebruik.
- **Hernoemen** — hernoem het bestand rechtstreeks op de externe opslag.
- **Verplaatsen** — verplaats het bestand naar een andere map binnen je cloudopslag.
- **Toevoegen aan archief** — bundel het bestand in een enkel ZIP-bestand (Premium-functie).
- **Openen in** — exporteer het bestand naar een andere compatibele app via het systeem Deelblad.
- **Verwijderen** — verwijder het bestand permanent. **Deze actie kan niet ongedaan worden gemaakt.**

## Mapacties

Voor elke map in je cloudopslag zijn er veel acties beschikbaar door op het pictogram **"..."** naast de maptitel te tikken.

- **Alles afspelen** — vervang de huidige spelerswachtrij door alle video's in de map.
- **Volgende afspelen / Later afspelen** — voeg de hele map toe aan de wachtrij.
- **Toevoegen aan bibliotheek** — voeg de inhoud van de map toe aan je mediabibliotheek.
- **Toevoegen aan afspeellijst** — voeg de hele map toe aan een afspeellijst.
- **Toevoegen aan favorieten** — voeg de map toe aan je favorieten.
- **Offline-modus inschakelen** — meer dan een eenvoudige download, dit bewaakt de map continu op nieuwe bestanden en downloadt ze automatisch zodra ze online verschijnen.
- **Downloaden** — download alle inhoud van de map naar je apparaat voor offline toegang.
- **Hernoemen / Verplaatsen** — hernoem of verplaats de map op externe opslag.
- **Toevoegen aan archief** — bundel de mapinhoud in een ZIP-bestand (Premium-functie).
- **Verwijderen** — verwijder de map en zijn inhoud permanent. **Deze actie kan niet ongedaan worden gemaakt.**

## Overdrachtsrij

In de rechterbovenhoek van het tabblad Bestanden is een knop **Overdrachten** (een pictogram met draaiende pijlen). Tik erop om de Overdrachtsrij te openen — een lijst van elke actieve download en upload via al je bronnen, met realtime voortgang, snelheid en ETA per bestand.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Bestandsoverdrachtsrij" image="/docs/guide/evervideo/img/evervideo-file-transfers.webp" >}}
{{< /cards >}}

Je kunt overdrachten pauzeren, hervatten, mislukte overdrachten opnieuw proberen, items herordenen om specifieke downloads te prioriteren of ze afzonderlijk annuleren. Je kunt ook de overdrachtsrijsnelheid (maximale parallelle taken), het netwerktype (alleen Wi-Fi of Wi-Fi en mobiele data) en achtergrondoverdrachten aanpassen in Instellingen → Bestandsbeheer.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evervideo Acties op de bestandsoverdrachtsrij" image="/docs/guide/evervideo/img/evervideo-file-transfers-actions.webp" >}}
{{< /cards >}}

## Offline modus en gesynchroniseerde offline mappen

De offline modus is een handige functie waarmee je je favoriete video's kunt bekijken zelfs wanneer je niet verbonden bent met internet. Wanneer je de offline modus inschakelt voor een map, afspeellijst, album of genre, worden alle bestanden in die verzameling automatisch naar je apparaat gedownload voor offline afspelen. Ze verschijnen in de sectie Offline mappen.

Wanneer je nieuwe bestanden aan de externe server toevoegt, worden ze ook automatisch gedownload — zodat je offline verzameling actueel blijft zonder dat je iets hoeft te doen. Om handmatig opnieuw te synchroniseren, tik je op de drie puntjes in de rechterbovenhoek van een offline map en selecteer je Synchroniseren.

Je kunt de synchronisatietimeout aanpassen in Instellingen → Bestandsbeheerder → Synchronisatie-interval voor offline mappen.

Gedetailleerde instructies zijn [hier](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/) beschikbaar.

