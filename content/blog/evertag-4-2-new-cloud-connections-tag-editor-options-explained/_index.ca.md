---
title: "Evertag 4.2: noves connexions al núvol, opcions de l'editor d'etiquetes explicades"
date: 2026-05-09
description: "Evertag 4.2 afegeix connexions a Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, FTP, SFTP i NFS, refresca Wi-Fi Drive i actualitza la interfície per a Liquid Glass. Aquesta entrada també explica totes les opcions de l'editor d'etiquetes — incloses ID3v2.4 vs ID3v2.3, escalat de la coberta, etiquetes duplicades, modes de pujada al núvol i les opcions correctes per a Spotify i altres serveis de streaming."
keywords: ["Evertag 4.2", "actualització Evertag", "editor d'etiquetes ID3 iPhone", "ID3v2.4 vs ID3v2.3", "editar etiquetes FLAC iOS", "editar etiquetes MP3 iPhone", "editar coberta àlbum iOS", "editor d'etiquetes per a Spotify", "editor d'etiquetes Plex", "editor d'etiquetes Apple Music", "editor d'etiquetes al núvol Evertag", "editor d'etiquetes Internxt", "editor d'etiquetes Proton Drive", "editor d'etiquetes QNAP", "editor d'etiquetes Nextcloud", "editor d'etiquetes Amazon S3", "editor d'etiquetes SFTP iPhone", "editor d'etiquetes àudio FTP", "editor d'etiquetes NFS iPhone", "Wi-Fi Drive editor d'etiquetes", "duplicar etiquetes ID3", "escalat de coberta", "disseny Liquid Glass", "editor de metadades d'àudio iOS 2026"]
tags: ["Evertag", "Evertag 4.2", "Editor d'etiquetes", "ID3", "ID3v2.4", "ID3v2.3", "Etiquetes FLAC", "Etiquetes MP3", "Coberta d'àlbum", "Internxt", "Proton Drive", "QNAP", "Nextcloud", "Amazon S3", "SFTP", "FTP", "NFS", "Wi-Fi Drive", "Liquid Glass", "Novetats"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**TL;DR:** [Evertag 4.2](/products/evertag) és una actualització important de l'editor d'etiquetes d'àudio per a iPhone, iPad i Mac. Hem eliminat errors clau d'edició d'etiquetes i hem afegit més de 6 noves connexions al núvol i a servidors — **Internxt**, **Proton Drive**, **QNAP**, **Nextcloud**, **Amazon S3**, a més dels protocols **FTP**, **SFTP** i **NFS**. Wi-Fi Drive estrena interfície renovada, mode de selecció múltiple, una cua de pujada més intel·ligent i transferències més ràpides. Tota l'app s'ajusta al disseny **Liquid Glass**. Aquesta entrada també aprofundeix en les opcions de l'editor d'etiquetes d'Evertag — explicant **ID3v2.4 vs ID3v2.3**, **escalat de la coberta**, **etiquetes duplicades**, **modes de pujada al núvol**, **eliminació del fitxer baixat** i exactament quines opcions triar si prepareu àudio per a **Spotify**, **Apple Music**, **Plex**, **Jellyfin** o qualsevol altre servei de streaming.

---

## Hola a tothom!

Una gran actualització d'Evertag és aquí. Hem eliminat errors clau d'edició d'etiquetes i hem afegit **més de 6 noves connexions al núvol i a servidors** perquè gestionar les metadades d'àudio sigui més fàcil que mai — tant si la vostra biblioteca viu en un núvol amb foco en privacitat, en un NAS autoallotjat o en un servidor genèric FTP/SFTP/NFS.

[Descarregueu Evertag 4.2 a l'App Store](https://apps.apple.com/app/evertag-audio-files-tag-editor/id1498082611) o actualitzeu des de la vostra versió actual.

## Suport ampliat de núvol i servidors

Evertag es connecta ara nativament a una gamma més àmplia d'opcions de núvol i emmagatzematge autoallotjat. Podeu editar etiquetes ID3, MP4, FLAC, OGG i APE en fitxers visquin on visquin.

### Emmagatzematge al núvol amb foco en privacitat: Internxt i Proton Drive

Si us importen el xifratge d'extrem a extrem i l'emmagatzematge sense coneixement, dos dels noms més respectats en núvol privacy-first ja són natius a Evertag:

- **Internxt** — núvol espanyol de codi obert, amb xifratge post-quàntic i conforme amb el RGPD. Pla gratuït disponible.
- **Proton Drive** — emmagatzematge xifrat d'extrem a extrem dels creadors de Proton Mail i Proton VPN, amb seu a Suïssa. Pla gratuït disponible i plans de pagament per a biblioteques més grans.

Ara podeu editar metadades directament sobre fitxers d'àudio guardats en qualsevol dels dos serveis — el fitxer es manté xifrat en trànsit i només les noves etiquetes es tornen a escriure.

### Solucions autoallotjades: QNAP, Nextcloud, Amazon S3

Per a usuaris que gestionen la seva pròpia infraestructura:

- **QNAP** — connexió API nativa als dispositius NAS de QNAP. Editeu etiquetes en fitxers del vostre QNAP via Wi-Fi local o accés remot.
- **Nextcloud** — connecteu amb qualsevol instància de Nextcloud autoallotjada o gestionada.
- **Amazon S3** — apunteu Evertag a qualsevol cubell S3 (o emmagatzematge compatible amb S3 com Backblaze B2, Wasabi, MinIO, Cloudflare R2) i editeu metadades al lloc.

### Nous protocols de xarxa: FTP, SFTP, NFS

Evertag 4.2 afegeix tres protocols clàssics per a usuaris amb servidors propis, homelabs o NAS genèrics:

- **SFTP (SSH File Transfer Protocol)** — la resposta correcta per a **edició remota i segura d'etiquetes des del vostre propi servidor**. SFTP funciona sobre SSH, així que tota la transferència (autenticació i dades d'àudio) està xifrada. Si teniu un VPS, un servidor dedicat o una màquina Linux a casa amb accés SSH, podeu editar etiquetes en fitxers remots sense exposar res més. Admet autenticació amb contrasenya i amb clau.
- **FTP** — l'estàndard històric de transferència d'arxius. Útil per a NAS domèstics antics que exposen FTP però no tenen integració nativa per API.
- **NFS (Network File System)** — el protocol de compartició de facto a Linux i a la majoria de NAS. Menys sobrecàrrega que SMB amb el mateix maquinari.

> **Consell:** SFTP és el protocol que voleu per editar a distància per Internet obert. FTP i NFS són millors a la xarxa local — no els exposeu a Internet excepte que els emboliqueu amb una VPN.

## Millores de Wi-Fi Drive

[**Wi-Fi Drive**](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/) és la funció integrada d'Evertag per **transferir fitxers d'àudio sense fils entre el vostre ordinador i el vostre iPhone o iPad — sense iTunes, sense cables i sense compte al núvol**. Ambdós dispositius han d'estar a la mateixa xarxa Wi-Fi.

A Evertag 4.2, Wi-Fi Drive estrena:

- **Interfície moderna i renovada** — més neta, més fàcil de llegir d'un cop d'ull i actualitzada per a Liquid Glass.
- **Mode de selecció múltiple** — trieu diversos arxius o carpetes i actueu-hi en bloc.
- **Cua de pujada més intel·ligent** — millor informació de progrés i resistència a errors de xarxa.
- **Velocitat i fiabilitat globals millorades** — transferències més ràpides per a biblioteques grans.

És la manera més ràpida de moure un lot d'arxius d'àudio de l'ordinador al telèfon, editar-ne les etiquetes i tornar-los — sense cap servei de tercers.

## Opcions de l'editor d'etiquetes: anàlisi a fons

Aquesta és la part que la majoria d'usuaris no llegeixen mai — i la part que decideix si les vostres etiquetes funcionen a tot arreu o només en algunes apps. Obriu Evertag i entreu a la secció d'**opcions de l'editor d'etiquetes d'àudio**. Aquí teniu què fa cada opció i quina triar segons el que vulgueu aconseguir.

### Escalat de la coberta

Quan guardeu la coberta de l'àlbum dins d'un fitxer d'àudio, Evertag pot redimensionar la imatge abans d'incrustar-la. Les opcions són:

- **Petit** — menor impacte en la mida del fitxer, qualitat d'imatge més baixa.
- **Mitjà** — opció equilibrada per a la majoria d'usuaris.
- **Gran** — alta qualitat, ideal per a reproductors amb pantalles grans i CarPlay.
- **Extra gran** — qualitat molt alta, augment notable de la mida del fitxer.
- **Original (Desactivat)** — incrusta la coberta a la resolució original. **Sense escalat.**

**Per què importa:**

- **Més qualitat = arxiu més gran.** Una coberta de 3.000 × 3.000 píxels pot afegir diversos MB a cada pista. Multiplicat per tot un àlbum, el cost en disc s'acumula ràpid.
- **Alguns reproductors no manegen bé imatges incrustades molt grans.** Dispositius més antics, certs sistemes de cotxe i alguns reproductors d'escriptori heretats poden encallar-se amb cobertes superiors a ~1.500 px o no mostrar-les.
- **Per a la majoria de fluxos al núvol i streaming**, **Mitjà** o **Gran** és el punt òptim. Useu **Original** només quan necessiteu qualitat d'arxiu o prepareu fitxers per a un reproductor en què confies.

> L'opció **Original** forma part de la millora de personalització premium d'Evertag. Les mides estàndard (Petit/Mitjà/Gran/Extra gran) són gratuïtes.

### Opcions de desament d'etiquetes: ID3v2.4 vs ID3v2.3

És l'ajustament més important per a la compatibilitat. ID3v2 és el format de metadades dins els fitxers MP3. Hi ha dues versions molt utilitzades, i es diferencien en detalls subtils però importants.

#### ID3v2.4

- Més recent, admet **codificació de text UTF-8** — manipulació correcta d'escriptures no llatines (xinès, rus, japonès, àrab, hebreu, etc.).
- Més tipus de marc (volum relatiu, presets d'equalitzador, etc.).
- **Recomanada per a reproductors moderns** que la suporten.

#### ID3v2.3

- Més antiga però **la versió d'ID3 amb major compatibilitat universal**.
- No admet UTF-8 directament (utilitza UTF-16 per a text Unicode).
- **Recomanada quan necessiteu màxima compatibilitat** amb reproductors antics, equips de cotxe i certes apps d'escriptori.

#### Quan activar ID3v2.4 a Evertag

- Utilitzeu **reproductors d'àudio moderns** com Evermusic, Plex, Jellyfin, Navidrome, foobar2000, VLC, Apple Music (versions actuals) o reproductors Android moderns. ✅ **Activeu ID3v2.4.**
- La vostra biblioteca conté **caràcters no llatins** (xinès, coreà, japonès, rus, àrab, grec, hebreu). ✅ **Activeu ID3v2.4** — UTF-8 els maneja amb molta més neteja.

#### Quan desactivar ID3v2.4 a Evertag (utilitzeu ID3v2.3)

- Prepareu fitxers per a un **equip de cotxe o capçal antic** que no llegeix etiquetes v2.4.
- Veieu **text il·legible o etiquetes buides** en algunes apps després d'editar — això és un senyal clar que allà no s'admet v2.4. Torneu a v2.3.
- Apunteu a **reproductors d'escriptori heretats** o reproductors portàtils antics (primers iPods, certs reproductors MP3 de 2000–2010).

> **Regla pràctica:** si les vostres etiquetes es veuen correctament a tot arreu amb v2.4, deixeu-la activada. Si fins i tot un reproductor important mostra caràcters erronis, espais en blanc o no llegeix les etiquetes, desactiveu v2.4 i torneu a desar.

#### Etiquetes duplicades

Quan activeu **Etiquetes duplicades**, Evertag escriu els camps de metadades comuns (títol, artista, àlbum, etc.) a **les seccions ID3v1 i ID3v2** del fitxer. Això millora la compatibilitat amb reproductors molt antics que només llegeixen ID3v1 (l'etiqueta original de 128 bytes al final del fitxer).

- **La majoria d'usuaris no la necessiten.** Els reproductors moderns llegeixen ID3v2 primer.
- **Activeu-la només si** treballeu amb maquinari vintage o programari específic que ignora ID3v2.

### Actualitzar fitxers en línia: com gestiona Evertag les edicions al núvol

Quan editeu etiquetes en un fitxer guardat en un núvol connectat (Google Drive, Dropbox, OneDrive, iCloud, Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, SFTP, etc.), Evertag ha de tornar a pujar el fitxer modificat. Vosaltres decidiu com:

- **Mostrar missatge de confirmació** *(predeterminat, recomanat)* — Evertag pregunta abans de pujar. Millor per a usuaris cautelosos i biblioteques compartides.
- **Actualitzar automàticament les metadades del fitxer** — puja en silenci després de cada edició. Millor per a usuaris sols amb connexions ràpides i fiables que editen molt.
- **No actualitzar les metadades del fitxer** — Evertag edita només la còpia local. Útil per previsualitzar canvis sense enviar-los al núvol.

### Editar fitxers en línia: neteja del fitxer local

Per editar un fitxer remot, Evertag el descarrega primer al dispositiu. Després d'editar, trieu què passa amb aquesta còpia local:

- **Eliminar sempre el fitxer descarregat** — Evertag esborra el fitxer temporal després d'editar. **Recomanat** si aneu justos d'emmagatzematge o treballeu amb fitxers d'altri.
- **No eliminar el fitxer descarregat** — conserva el fitxer editat al vostre dispositiu. Útil si voleu una còpia offline i una còpia al núvol actualitzada.

### Botons a la pantalla principal

La pantalla principal de l'editor d'etiquetes d'Evertag pot mostrar o amagar botons per a operacions individuals. Activeu només els que realment utilitzeu per mantenir la interfície enfocada:

- **Cerca automàtica d'etiquetes d'àudio** — troba metadades que faltin en línia a partir de l'empremta d'àudio del fitxer.
- **Cerca manual d'etiquetes d'àudio** — cerca per títol/artista quan la cerca automàtica falla.
- **Cercar la portada de l'àlbum** — troba i incrusta cobertes d'alta qualitat.
- **Desar coberta de l'àlbum** — exporta la coberta incrustada a la vostra fototeca o arxius.
- **Normalitzar la codificació** — corregeix text no llatí mal codificat per encodings antics (molt útil per a pistes en ciríl·lic, xinès i japonès ripades amb programari heretat).
- **Eliminar etiquetes d'àudio** — esborra totes les etiquetes del fitxer. Útil abans d'una nova etiqueta neta.

### Mostra etiquetes ampliades

Activeu això per mostrar tot el conjunt de camps de metadades més enllà del bàsic títol/artista/àlbum/any — incloent BPM, director, artista original, estat d'ànim, copyright, codificador, comentaris, lletres i més. Funció per a usuaris avançats; la majoria dels casuals no la necessita.

### Editar fitxers simultàniament

Activat, Evertag us permet editar metadades a **múltiples fitxers seleccionats alhora** — establir el mateix album artist, any o gènere per a tot un àlbum en una sola operació. És la manera més ràpida de posar ordre en una biblioteca gran i desordenada.

## Editar etiquetes per a Spotify, Apple Music i plataformes de streaming

Una pregunta habitual: «vaig editar les meves etiquetes a Evertag, vaig pujar els fitxers i el servei de streaming mostra metadades equivocades. Què passa?».

Resposta curta: **els serveis de streaming no sempre respecten les vostres etiquetes locals**. Apple Music i Spotify tenen les seves pròpies bases de dades internes — quan reconeixen una pista, sobreescriuen les metadades mostrades amb les seves. Però per a **fitxers pujats**, els vostres fitxers locals (la funció «Biblioteca» d'Apple Music, els Fitxers locals de Spotify) i les **pujades de distribuïdor a plataformes de streaming**, les vostres etiquetes sí que importen. Aquí teniu com configurar Evertag en cada cas:

### Preparar fitxers per a Apple Music (Cloud Music Library / iTunes Match)

- **ID3v2.4: ON** — Apple Music maneja UTF-8 correctament.
- **Coberta de l'àlbum: Gran** — les apps d'Apple mostren bé les cobertes grans; Original és excessiu.
- **Etiquetes duplicades: OFF** — no són necessàries.
- Assegureu-vos que **Album Artist** estigui ben omplert — Apple Music l'usa per a l'agrupació.

### Preparar fitxers per als Fitxers locals de Spotify

Els Fitxers locals de Spotify només mostren fitxers ben etiquetats. Les etiquetes que Spotify llegeix són limitades.

- **ID3v2.4: ON** en la majoria dels casos. Si una pista no apareix correctament a Spotify després d'editar, **proveu de desar amb ID3v2.4: OFF** (és a dir, com a ID3v2.3) — l'analitzador de Spotify ha estat històricament conservador amb v2.4.
- **Coberta de l'àlbum: Mitjana o Gran** — Spotify la redimensiona de totes maneres.
- Ompliu com a mínim **Títol**, **Artista**, **Àlbum** i **Número de pista**.

### Preparar fitxers per a pujada per distribuïdor (DistroKid, TuneCore, CD Baby, etc.)

Si sou artista i pugeu el vostre propi treball a plataformes de streaming, el vostre distribuïdor sol llegir les etiquetes però també demana metadades a la seva interfície. En qualsevol cas:

- **ID3v2.3** sol ser l'opció més segura — moltes canonades de distribuïdor es van construir fa anys i prefereixen el format antic.
- Incrusteu coberta **Gran** (la majoria de distribuïdors exigeixen ≥ 1.400 × 1.400 px — consulteu les seves directrius).
- No us baseu en etiquetes ampliades — els distribuïdors només llegeixen els camps principals.

### Preparar fitxers per a Plex, Jellyfin, Navidrome, Subsonic, Emby

Aquests servidors multimèdia autoallotjats són molt tolerants. Llegeixen tant v2.3 com v2.4 sense problemes i manegen UTF-8 bé.

- **ID3v2.4: ON** està bé.
- **Coberta de l'àlbum: Gran** o **Extra gran** — aquests servidors envien la coberta a clients mòbils i pantalles CarPlay, així que la qualitat importa.
- **Album Artist** molt recomanat — és el que Plex/Jellyfin usen per agrupar àlbums per artista correctament.

### Preparar fitxers per a equips de cotxe i maquinari antic

- **ID3v2.4: OFF** (utilitzeu ID3v2.3) — els capçals antics sovint no admeten v2.4.
- **Coberta de l'àlbum: Mitjana** — moltes pantalles de cotxe s'encalmen amb cobertes grans incrustades.
- **Etiquetes duplicades: ON** — alguns equips de cotxe antics només llegeixen el reserva ID3v1.

## Altres millores

### Disseny Liquid Glass

La interfície d'Evertag 4.2 s'ajusta al nou material **Liquid Glass** d'Apple a tota l'app — superfícies translúcides, animacions més suaus i controls refinats que encaixen de manera natural amb iOS, iPadOS i macOS.

### Biblioteques de connexió actualitzades

Hem refrescat les biblioteques internes que Evertag utilitza per parlar amb **WebDAV**, **SMB**, **DLNA**, **Dropbox**, **Google Drive**, **OneDrive** i altres serveis. Resultat: menys errors de connexió en casos límit, millor compatibilitat amb versions noves de servidor i major fiabilitat en editar etiquetes en fitxers remots.

### Correccions de traducció i localització

Múltiples correccions d'idioma a la interfície a partir del feedback directe dels usuaris. Millor encaix del text en botons petits en diversos idiomes.

### Petites millores inspirades en els vostres comentaris

Moltes millories menors basades en ressenyes de l'App Store i correus a support@everappz.com. Llegim cada missatge.

## Aconseguiu Evertag 4.2

[**Descarregueu Evertag a l'App Store**](https://apps.apple.com/app/evertag-audio-files-tag-editor/id1498082611) o actualitzeu des de l'App Store. Evertag és una descàrrega gratuïta amb millores opcionals dins de l'app per a funcions avançades. Les noves connexions al núvol, els protocols de xarxa, les millores de Wi-Fi Drive i la interfície Liquid Glass formen part de l'actualització base.

Si us agrada l'app, deixeu una valoració a l'App Store — ens ajuda molt. Teniu comentaris o un problema? Escriviu-nos a **support@everappz.com**. Llegim cada missatge.

## Preguntes freqüents

{{% ls-details title="Què hi ha de nou a Evertag 4.2?" closed="true" %}}
Evertag 4.2 afegeix més de 6 noves connexions al núvol i a servidors (Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, FTP, SFTP, NFS), un Wi-Fi Drive renovat amb selecció múltiple i cua de pujada més intel·ligent, actualitzacions de la interfície Liquid Glass, biblioteques de connexió actualitzades, correccions clau en l'edició d'etiquetes i millores en la traducció.
{{% /ls-details %}}

{{% ls-details title="He d'usar ID3v2.4 o ID3v2.3 a Evertag?" closed="true" %}}
Utilitzeu **ID3v2.4** per a reproductors moderns (Evermusic, Plex, Jellyfin, Apple Music, foobar2000, VLC, apps Android modernes) i per a biblioteques amb caràcters no llatins — el suport UTF-8 implica etiquetes més netes en xinès, coreà, japonès, rus, àrab i hebreu. Utilitzeu **ID3v2.3** si les vostres etiquetes es veuen incorrectament en algunes apps, si apunteu a equips de cotxe antics o si una canonada de distribuïdor de streaming rebutja v2.4. Sempre podeu canviar i tornar a desar.
{{% /ls-details %}}

{{% ls-details title="Per què les meves etiquetes són incorrectes a Spotify després d'editar?" closed="true" %}}
Spotify mostra principalment metadades del seu propi catàleg — les vostres etiquetes locals només s'usen per a «Local Files» o per a contingut que heu pujat com a artista. Si etiqueteu fitxers per a Fitxers locals de Spotify i no apareixen correctament, proveu de desactivar ID3v2.4 a Evertag i desar com a ID3v2.3 — l'analitzador de Spotify ha estat històricament conservador amb v2.4.
{{% /ls-details %}}

{{% ls-details title="Quina mida de coberta hauria de triar a Evertag?" closed="true" %}}
Per a la majoria d'usuaris: **Gran**. Es veu fantàstic en telèfons, iPads, Macs i pantalles de cotxe modernes sense inflar massa els fitxers. Utilitzeu **Mitjana** si teniu una biblioteca enorme i voleu estalviar disc. Utilitzeu **Original** (sense escalat) només per a màsters d'arxiu o quan necessiteu màxima qualitat — però tingueu en compte que alguns reproductors antics tenen problemes amb cobertes incrustades molt grans. **Original** forma part de la millora de personalització premium d'Evertag.
{{% /ls-details %}}

{{% ls-details title="Les cobertes més grans faran els meus fitxers més grans?" closed="true" %}}
Sí. Incrustar una coberta de 3.000 × 3.000 px pot afegir diversos megabytes a un sol fitxer d'àudio. Sobre una biblioteca de 1.000 pistes, això suma gigabytes. Si aneu justos d'emmagatzematge, utilitzeu Mitjana o Gran; si reproduïu des d'un NAS on la mida no importa, Extra gran o Original van bé.
{{% /ls-details %}}

{{% ls-details title="Què són les etiquetes duplicades i hauria d'activar-les?" closed="true" %}}
Les etiquetes duplicades escriuen les metadades centrals a les seccions ID3v1 (llegat de 128 bytes) i ID3v2 (moderna) del fitxer. Activeu-les només si apunteu a reproductors molt antics o maquinari que llegeix ID3v1. Per a tot allò modern (smartphones, ordinadors, equips de cotxe recents), deixeu-les desactivades.
{{% /ls-details %}}

{{% ls-details title="Evertag edita les etiquetes directament en fitxers al núvol?" closed="true" %}}
Sí. Connecteu-vos al vostre núvol (Google Drive, Dropbox, OneDrive, iCloud Drive, Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, etc.) o via FTP/SFTP/NFS, obriu un fitxer i editeu les etiquetes com si fos local. Evertag descarrega el fitxer, aplica els vostres canvis i torna a pujar la versió actualitzada. Podeu triar entre «Mostrar missatge de confirmació», «Actualitzar automàticament les metadades del fitxer» o «No actualitzar les metadades del fitxer» a la configuració.
{{% /ls-details %}}

{{% ls-details title="Puc editar etiquetes FLAC a iPhone amb Evertag?" closed="true" %}}
Sí. Evertag admet FLAC, MP3, M4A/MP4, AIFF, WAV, OGG, APE i altres formats importants amb suport complet de lectura/escriptura d'etiquetes, incloent coberta incrustada.
{{% /ls-details %}}

{{% ls-details title="Com edito etiquetes de manera segura al meu servidor domèstic amb SFTP?" closed="true" %}}
Obriu Evertag, aneu a Connexions, trieu SFTP i introduïu el nom d'amfitrió o IP del servidor, el port (normalment 22), el nom d'usuari i, o bé una contrasenya, o una clau SSH privada. Evertag mostrarà les vostres carpetes remotes i editarà les etiquetes directament amb xifratge d'extrem a extrem sobre SSH.
{{% /ls-details %}}

{{% ls-details title="Puc editar etiquetes en diversos fitxers alhora?" closed="true" %}}
Sí. Activeu **Editar fitxers simultàniament** a la configuració. Seleccioneu diversos fitxers, obriu l'editor d'etiquetes i qualsevol camp que canvieu s'aplicarà a tots els fitxers seleccionats. És la manera més ràpida de fixar el mateix album artist, any o gènere en tot un àlbum.
{{% /ls-details %}}

{{% ls-details title="L'actualització a Evertag 4.2 és gratuïta?" closed="true" %}}
Sí. Evertag és una descàrrega gratuïta a l'App Store i la 4.2 és una actualització gratis per a tots els usuaris actuals. Les noves integracions al núvol, les millores de Wi-Fi Drive i la interfície Liquid Glass formen part de l'actualització base.
{{% /ls-details %}}

{{% ls-details title="En quins dispositius està disponible Evertag 4.2?" closed="true" %}}
Evertag 4.2 funciona a iPhone, iPad i Mac. La sincronització amb iCloud Drive manté els vostres ajustaments d'edició d'etiquetes consistents entre dispositius.
{{% /ls-details %}}
