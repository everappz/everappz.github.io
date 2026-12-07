---
title: "Reproductor multimèdia"
date: 2020-02-01
lastmod: 2026-06-01
description: "Apreneu a usar el reproductor multimèdia d'Evervideo a iPhone, iPad i Mac. Imatge en imatge, descodificació H.264/HEVC accelerada per maquinari, equalitzadors d'àudio i vídeo, subtítols integrats i externs, selecció de pistes d'àudio i vídeo, escalat i rotació de vídeo, velocitat de reproducció, temporitzador de son, AirPlay 2, Google Chromecast, transmissions RTSP i el reproductor compacte sempre visible."
keywords: [
  "guia reproductor Evervideo", "configuració reproductor de vídeo", "equalitzador Evervideo",
  "Picture-in-Picture iPhone", "PiP vídeo iPad", "PiP vídeo Mac",
  "AirPlay 2 vídeo", "Google Chromecast vídeo",
  "subtítols vídeo iPhone", "subtítols SRT externs",
  "reproductor subtítols ASS SSA", "libass iOS",
  "subtítols dobles aprenentatge d'idiomes",
  "equalitzador vídeo brillantor contrast", "equalitzador àudio reproductor vídeo",
  "bloqueig rotació reproductor vídeo", "mode escalat vídeo iOS",
  "descodificador H.264 per maquinari iPhone", "descodificador HEVC per maquinari iPad",
  "velocitat reproducció vídeo", "reproductor vídeo FFmpeg iOS",
  "reproductor RTSP iPhone", "reproductor vídeo compacte",
  "reproductor vídeo VR 360 iPhone"
]
tags: ["guia", "evervideo", "reproductor", "PiP", "subtítols", "equalitzador de vídeo"]
readingTime: 14
---


El reproductor multimèdia és la pantalla principal de l'app on controleu la reproducció i la majoria de funcions d'Evervideo. Reprodueix fitxers de vídeo i àudio i està construït sobre un reproductor personalitzat basat en FFmpeg amb descodificació H.264 i HEVC accelerada per maquinari que fa el treball pesat. Explorem com usar-lo.

## Accedir al reproductor multimèdia

Podeu arribar al reproductor a pantalla completa des de la barra del reproductor compacte. A l'iPhone, el reproductor compacte es troba a la part superior de la pantalla principal. A l'iPad i al Mac, es troba al costat esquerre (o a la part superior del panell principal). Per plegar el reproductor a pantalla completa de nou a la vista compacta, toqueu el botó de tancament a la cantonada inferior dreta o llisqueu cap avall. Per amagar completament el reproductor compacte, toqueu i llisqueu cap avall una vegada més.

El reproductor compacte es manté visible mentre navegueu per la biblioteca, el gestor de fitxers o la configuració, de manera que mai perdeu el vídeo mentre busqueu el pròxim.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Reproductor multimèdia a pantalla completa d'Evervideo" image="/docs/guide/evervideo/img/evervideo-media-player-fullscreen.webp" >}}
{{< /cards >}}

## Formats de vídeo i àudio compatibles

Evervideo reprodueix pràcticament tots els contenidors i còdecs moderns a través del motor FFmpeg inclòs, amb descodificació H.264 i HEVC accelerada per maquinari als dispositius compatibles.

- **Contenidors de vídeo:** MP4, M4V, MKV, MOV, AVI, FLV, WMV, ASF, WebM, TS, M2TS, MTS, MPG, MPEG, OGV, 3GP, 3G2, F4V, RM, RMVB, VOB, DAT — i molts més.
- **Còdecs de vídeo:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1, MPEG-2, MPEG-4, MJPEG, ProRes, Theora, WMV — a més de pràcticament qualsevol altre còdec que FFmpeg admet.
- **Còdecs d'àudio:** AAC, MP3, FLAC, ALAC, OGG/Vorbis, OPUS, AC-3, EAC-3, DTS, AMR, WMA, APE, TTA, MPC, WV — i molts més.
- **Formats de subtítols:** SRT, VTT (WebVTT), ASS/SSA i pistes de subtítols de text o imatge incrustades.
- **Protocols de transmissió:** HTTP/HTTPS, HLS (m3u8), RTSP (càmeres IP i IPTV) i transmissió directa de fitxers via SMB/WebDAV/FTP/SFTP/NFS/DLNA.

Això cobreix pràcticament qualsevol fitxer de vídeo que pugueu trobar — incloent còpies MKV, transmissions RTSP de càmeres de seguretat i descàrregues web AV1 webm.

## Controls de reproducció

A la part inferior de la pantalla del reproductor, veureu botons de Reproduir, Pausar, Següent i Anterior. També hi ha botons opcionals com Saltar endavant i Saltar enrere (10 segons per defecte) que podeu activar a la configuració de l'app. Manteniu premuts els botons Següent/Anterior per avançar o retrocedir ràpidament. Arrossegueu el lliscador de reproducció per saltar a qualsevol posició.

## Repetició i aleatori

Toqueu el botó de repetició per ciclar pels modes de repetició:

- **Repetir: Tot** — repeteix tots els vídeos de la cua.
- **Repetir: Un** — repeteix només el vídeo actual.
- **Repetir: Aturar** — la reproducció s'atura quan acaba la cua.
- **Repetir: Desactivat** — cap vídeo de la cua es repeteix.

Useu el botó **Barrejar** per aleatoritzar l'ordre dels vídeos a la cua.

## Imatge en imatge (PiP)

A iPhone i iPad, Evervideo és compatible amb Imatge en imatge (PiP). Toqueu la icona PiP a la pantalla del reproductor o simplement envieu Evervideo al segon pla — el vídeo continua reproduint-se en una finestra flotant per sobre de qualsevol altra app. Arrossegueu la finestra flotant a qualsevol cantonada; apropeu els dits per canviar la mida; toqueu una vegada per mostrar els controls bàsics de reproduir/pausar/saltar; toqueu el petit botó d'expandir per tornar a Evervideo complet.

PiP funciona amb tots els formats de vídeo que reprodueix Evervideo, incloent fitxers transmesos des del núvol i transmissions RTSP. PiP també continua funcionant mentre el telèfon està bloquejat (depenent de la configuració de bloqueig automàtic).

## Reproductor compacte

El reproductor compacte és un mini reproductor persistent que es manté visible a la part superior de cada pantalla de l'app mentre navegueu per la biblioteca, el gestor de fitxers o la configuració. Toqueu-lo per expandir-lo al reproductor a pantalla completa; llisqueu cap avall per plegar-lo de nou.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Configuració de vídeo des del reproductor compacte a la pantalla principal d'Evervideo" image="/docs/guide/evervideo/img/evervideo-video-settings-from-compact-player-view-on-the-main-screen.webp" >}}
{{< /cards >}}

## AirPlay 2

Per a AirPlay, toqueu el botó AirPlay al reproductor. Evervideo admet AirPlay 2, de manera que podeu transmetre vídeo a Apple TV, HomePod o qualsevol altaveu o televisió intel·ligent compatible amb AirPlay 2. En una configuració amb múltiples dispositius AirPlay, podeu enviar l'àudio a múltiples receptors simultàniament.

## Google Chromecast

Per als usuaris de Google Cast, la icona Cast apareix al reproductor. Toqueu-la per triar un dispositiu i iniciar la retransmissió. Assegureu-vos que el telèfon i el receptor Cast estiguin a la mateixa xarxa Wi-Fi. No tots els còdecs estan suportats pel maquinari Chromecast — alguns fitxers poden necessitar transcodificació.

## Transmissions RTSP en directe

Evervideo pot reproduir fonts RTSP directament — càmeres IP, càmeres de timbre, transmissions IPTV, feeds de difusió i qualsevol URL `rtsp://`. Afegiu la transmissió com una connexió RTSP a Fitxers → Enllaços en línia → Afegir enllaç i toqueu-la per començar a veure. Les transmissions RTSP funcionen en mode Imatge en imatge, el reproductor compacte, i es retransmeten via AirPlay 2 i Chromecast com un vídeo normal.

## Selecció de pista d'àudio

Per a vídeos amb múltiples pistes d'àudio (comentaris, doblatges en idiomes alternatius, pistes del director), toqueu el botó Configuració d'àudio i vídeo al reproductor, obriu la pestanya Àudio i trieu Pista d'àudio — i trieu la pista que voleu. Essencial per a pel·lícules en idiomes estrangers, fitxers BDMV/MKV amb múltiples doblatges i contingut d'instrucció amb pistes de comentaris.

## Selecció de pista de vídeo

Alguns fitxers de vídeo inclouen múltiples fluxos de vídeo (Blu-rays de múltiples angles, talls alternatius). Trieu Pista de vídeo a Configuració d'àudio i vídeo → Vídeo per canviar entre ells durant la reproducció.

## Subtítols — interns i externs

Evervideo us dóna un control precís sobre els subtítols:

- **Pista de subtítols** — trieu de les pistes incrustades al fitxer.
- **Fitxer de subtítols** — carregueu fitxers `.srt`, `.vtt`, `.ass` o `.ssa` del dispositiu, iCloud Drive o qualsevol servei al núvol connectat.
- **Renderització Libass** — l'estil avançat ASS/SSA (fonts, colors, posicions, efectes de karaoke) es renderitza correctament gràcies a la biblioteca libass inclosa.
- **Mida de la font dels subtítols** — trieu la mida de la font usada per mostrar els subtítols.

Podeu configurar tot això a Configuració → Reproductor multimèdia → Subtítols abans de la reproducció, o usar Configuració d'àudio i vídeo → Subtítols des del reproductor per canviar sobre la marxa.

## Equalitzador d’àudio

Evervideo inclou un equalitzador d'àudio complet per ajustar les bandes sonores de vídeo per als vostres auriculars, altaveus o equip de so. Toqueu la icona de l'equalitzador a la vista de volum (o Configuració d'àudio i vídeo → Àudio → Equalitzador d’àudio), activeu l'equalitzador amb el commutador a la cantonada superior dreta, i trieu un preset o arrossegueu els lliscadors de banda per crear el vostre propi preset. Els presets personalitzats es poden exportar i importar per compartir-los entre dispositius o fer-ne una còpia de seguretat.

## Equalitzador de vídeo

Per ajustar la imatge, Evervideo proporciona un equalitzador de vídeo dedicat — ajusteu la brillantor, el contrast, la saturació i el to en temps real durant la reproducció. Com l'equalitzador d'àudio, els presets de vídeo personalitzats es poden exportar i importar per a compartir o fer còpia de seguretat. Useu-lo per aclarir una escena fosca en un dia assolellat, potenciar la saturació de contingut esblaimat o escalfar una dominanta de color freda.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Equalitzador de vídeo d'Evervideo" image="/docs/guide/evervideo/img/evervideo-video-equalizer.webp" >}}
{{< /cards >}}

## Mode d'escalat de vídeo

Trieu com el vídeo omple la pantalla:

- **Ajustar a la pantalla** — conserva la relació d'aspecte original; barres negres on calgui.
- **Omplir pantalla** — omple tota la pantalla, retallant el vídeo si cal.
- **Estirar per omplir** — estira el vídeo per omplir la pantalla, distorsionant si cal.
- **Original** — manté la resolució nativa a 1:1.

## Rotació de vídeo

Per a vídeos gravats amb l'orientació incorrecta, trieu **Configuració d'àudio i vídeo → Vídeo → Mode de rotació de vídeo** i seleccioneu **0°**, **90°**, **180°** o **270°** per girar la imatge sense sortir del reproductor.

## Descodificació per maquinari (H.264 i HEVC)

Evervideo descodifica H.264 i HEVC per maquinari als dispositius compatibles i usa la descodificació per programari FFmpeg per a tota la resta. La descodificació per maquinari és més ràpida, usa menys bateria i funciona més fresca. No hi ha cap opció per canviar-ho — Evervideo tria el descodificador automàticament segons el fitxer i el dispositiu.

## Vista VR 360°

Per veure vídeos esfèrics de 360°, obriu **Configuració d'àudio i vídeo → Vídeo → Mode de visualització de vídeo** al reproductor i trieu **Mode VR** — girar el dispositiu canvia l'angle de visió. Trieu **Mode VR Box** per dividir la pantalla per a unes ulleres de realitat virtual, o **Mode estàndard** per tornar a la vista plana habitual. La mateixa opció està disponible a **Configuració → Reproductor multimèdia → Vídeo**.

## Velocitat de reproducció

Toqueu el control de Velocitat a la barra d'eines del reproductor per canviar la velocitat de reproducció — alentiu-la per a anàlisi (0,25× o 0,5×) o accelereu-la per a tutorials i classes (1,25×, 1,5×, 2× i fins a 3×). Toqueu la icona de configuració a la cantonada superior dreta de la pantalla de Velocitat per canviar al mode precís amb ajustos més fins. La correcció de to per pista també és disponible.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Velocitat de reproducció d'Evervideo a la barra d'eines principal" image="/docs/guide/evervideo/img/evervideo-media-player-playback-speed-on-main-toolbar.webp" >}}
{{< /cards >}}

## Cua del reproductor

Per veure la cua del reproductor, toqueu el botó de cua al reproductor. Cada vídeo a la cua té més accions — toqueu els tres punts per veure'ls. Per reordenar un vídeo a la cua, useu l'indicador de reordenació a prop del títol i arrossegueu-lo a una nova posició.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Cua de reproducció d'Evervideo" image="/docs/guide/evervideo/img/evervideo-playback-queue.webp" >}}
{{< /cards >}}

## Temporitzador de son

Obriu Configuració → Reproductor multimèdia → Temporitzador de son, activeu-lo i trieu quant de temps voleu que continuï la reproducció abans d'aturar-se automàticament. També podeu afegir el botó del Temporitzador de son directament a la pantalla principal del reproductor via Configuració → Reproductor multimèdia → Personalització → Accions a la pantalla principal.

## Marcadors del reproductor

Deseu el lloc en vídeos llargs — classes, audiolibres en vídeo, tutorials, descàrregues de YouTube d'una hora — tocant Afegir marcador al menú Més accions. Els marcadors apareixen a la llista Més accions → Marcadors del vídeo i persisteixen entre sessions.

## Menú Més accions

Toqueu el botó **Més accions "..."** al reproductor per accedir a funcions addicionals.

- **Continuar reproducció** — reprèn la cua des de l'última posició.
- **Cercar** — troba un vídeo específic a la cua.
- **Marcadors** — mostra i salta als marcadors.
- **Velocitat** — ajusta la velocitat de reproducció.
- **Recents** — vídeos reproduïts recentment.
- **Favorits** — vídeos preferits.
- **Equalitzador d’àudio** — activa l'equalitzador d'àudio.
- **Configuració d'àudio i vídeo** — un botó a la pantalla principal del reproductor per defecte (passa a Més accions si el traieu de la pantalla principal). Les seves pestanyes **Vídeo**, **Àudio**, **Subtítols**, **Dispositius** i **General** contenen l'equalitzador de vídeo, la selecció de pistes d'àudio, vídeo i subtítols, el fitxer i la mida de la font dels subtítols, el mode de rotació de vídeo i el mode d'escalat de vídeo.
- **Activar Imatge en imatge** — entra al mode PiP.
- **AirPlay** / **Chromecast** — envia a un dispositiu.
- **Temporitzador de son** — estableix un temporitzador per aturar la reproducció.
- **Desar la cua com a llista de reproducció** — desa la cua actual com una nova llista de reproducció.
- **Eliminar la cua** — neteja la cua i atura la reproducció.
- **Configuració** — salta directament a la configuració del reproductor.
- **Ajuda** — obre l'orientació.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla Més accions del reproductor d'Evervideo" image="/docs/guide/evervideo/img/evervideo-media-player-more-actions.webp" >}}
{{< /cards >}}

## Configuració del reproductor

L'arbre complet de configuració del reproductor està documentat a la [guia de Configuració](/docs/guide/evervideo/evervideo-guide-settings/). Les seccions més usades:

- **General** — Repetir, Barrejar, Càrrega del fitxer, Desar la posició de reproducció, Desar la cua de reproducció.
- **Vídeo** — Pista de vídeo, equalitzador de vídeo, mode d'escalat de vídeo, mode de rotació de vídeo, mode de visualització de vídeo, fotogrames per segon preferits.
- **Àudio** — equalitzador d'àudio, freqüència de mostreig, canals, durada del buffer IO, mode mixt.
- **Subtítols** — Pista de subtítols, Fitxer de subtítols, Mida de la font dels subtítols.
- **Dispositius** (iOS) — AirPlay/Chromecast.
- **Personalització** — Estil de pantalla del reproductor multimèdia (alineat a la part superior / al centre / a la part inferior / minimalista), accions a la pantalla principal, controls de reproducció a la pantalla de bloqueig, saltar endavant / enrere en el temps.
- **Memòria cau de reproducció** — memòria cau de disc per a una transmissió més fluida.
- **Temporitzador de son** — aturada automàtica.

## Accessibilitat

Evervideo és totalment accessible amb VoiceOver. Cada component té una etiqueta i descripció ben dissenyades. Quan VoiceOver està actiu, l'app canvia al Mode de text perquè només es mostrin els elements significatius — millorant la velocitat de navegació i la claredat. També podeu activar el Mode de text a Configuració → Accessibilitat → Mode de text.

### Ajustar lliscadors amb VoiceOver

1. **Seleccioneu el lliscador** — llisqueu a l'esquerra o dreta fins que VoiceOver l'anunciï.
2. **Ajusteu el valor** — toqueu dues vegades i manteniu el lliscador, i després arrossegueu amunt o avall per canviar el valor ràpidament. VoiceOver anuncia el nou valor mentre aneu ajustant.

Els altres components funcionen com s'espera, usant els patrons VoiceOver proporcionats pel sistema.
