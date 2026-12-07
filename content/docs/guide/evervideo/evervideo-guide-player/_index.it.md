---
title: "Lettore Media"
date: 2020-02-01
lastmod: 2026-06-01
description: "Scopri come usare il lettore media di Evervideo su iPhone, iPad e Mac. Picture in Picture, decodifica hardware H.264 / HEVC, equalizzatori audio e video, sottotitoli incorporati ed esterni, selezione delle tracce audio e video, ridimensionamento e rotazione del video, velocità di riproduzione, sleep timer, AirPlay 2, Google Chromecast, stream RTSP e il lettore compatto sempre visibile sullo schermo."
keywords: [
  "guida lettore Evervideo", "impostazioni lettore video", "equalizzatore Evervideo",
  "Picture-in-Picture iPhone", "video PiP iPad", "video PiP Mac",
  "AirPlay 2 video", "Google Chromecast video",
  "sottotitoli video iPhone", "sottotitoli SRT esterni",
  "lettore sottotitoli ASS SSA", "libass iOS",
  "doppi sottotitoli apprendimento lingue",
  "luminosità contrasto equalizzatore video", "equalizzatore audio lettore video",
  "blocco rotazione lettore video", "modalità ridimensionamento video iOS",
  "decoder H.264 hardware iPhone", "decoder HEVC hardware iPad",
  "velocità riproduzione video", "lettore video FFmpeg iOS",
  "lettore RTSP iPhone", "lettore video compatto",
  "lettore video VR 360 iPhone"
]
tags: ["guida", "evervideo", "lettore", "PiP", "sottotitoli", "equalizzatore video"]
readingTime: 14
---


Il Lettore Media è la schermata principale dell'app dove controlli la riproduzione e la maggior parte delle funzionalità di Evervideo. Riproduce sia file video che audio ed è costruito su un lettore personalizzato basato su FFmpeg con decodifica H.264 e HEVC con accelerazione hardware. Scopriamo come usarlo.

## Accedere al Lettore Media

Puoi arrivare al lettore a schermo intero dalla barra del lettore compatto. Su iPhone, il lettore compatto si trova in cima alla schermata principale. Su iPad e Mac, si trova sul lato sinistro (o in cima al pannello principale). Per chiudere il lettore a schermo intero nella vista compatta, tocca il pulsante di chiusura nell'angolo in basso a destra o scorri verso il basso. Per nascondere completamente il lettore compatto, tocca e scorri verso il basso un'altra volta.

Il lettore compatto rimane visibile mentre sfoglie la libreria, il gestore file o le impostazioni, così non perdi mai il video mentre cerchi il prossimo.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Lettore Media a Schermo Intero di Evervideo" image="/docs/guide/evervideo/img/evervideo-media-player-fullscreen.webp" >}}
{{< /cards >}}

## Formati Video e Audio Supportati

Evervideo riproduce praticamente ogni contenitore e codec moderno attraverso il motore FFmpeg incluso, con decodifica H.264 e HEVC con accelerazione hardware sui dispositivi supportati.

- **Contenitori video:** MP4, M4V, MKV, MOV, AVI, FLV, WMV, ASF, WebM, TS, M2TS, MTS, MPG, MPEG, OGV, 3GP, 3G2, F4V, RM, RMVB, VOB, DAT — e molti altri.
- **Codec video:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1, MPEG-2, MPEG-4, MJPEG, ProRes, Theora, WMV — più praticamente ogni altro codec supportato da FFmpeg.
- **Codec audio:** AAC, MP3, FLAC, ALAC, OGG / Vorbis, OPUS, AC-3, EAC-3, DTS, AMR, WMA, APE, TTA, MPC, WV — e molti altri.
- **Formati sottotitoli:** SRT, VTT (WebVTT), ASS / SSA e tracce di sottotitoli di testo o immagini incorporate.
- **Protocolli streaming:** HTTP / HTTPS, HLS (m3u8), RTSP (telecamere IP e IPTV) e streaming di file diretto tramite SMB / WebDAV / FTP / SFTP / NFS / DLNA.

Questo copre praticamente ogni file video che potresti incontrare — inclusi i rip MKV, gli stream RTSP delle telecamere di sicurezza e i download web AV1 webm.

## Controlli di Riproduzione

In fondo alla schermata del lettore, vedrai i pulsanti Riproduci, Pausa, Avanti e Indietro. Ci sono anche pulsanti opzionali come Salta Avanti e Salta Indietro (predefiniti 10 secondi) che puoi abilitare nelle impostazioni dell'app. Tieni premuto i pulsanti Avanti / Indietro per avanzare o riavvolgere velocemente. Trascina lo slider di riproduzione per saltare a qualsiasi posizione.

## Ripeti e Casuale

Tocca il pulsante di ripetizione per scorrere le modalità di ripetizione:

- **Ripetere: Tutti** — riproduce in loop ogni video nella coda.
- **Ripetere: Uno** — ripete solo il video corrente.
- **Ripetere: Fermare** — la riproduzione si ferma quando la coda termina.
- **Ripetere: Disattivato** — nessun video nella coda viene ripetuto.

Usa il pulsante **Riproduzione casuale** per randomizzare l'ordine dei video nella coda.

## Picture in Picture (PiP)

Su iPhone e iPad, Evervideo supporta pienamente Picture in Picture (PiP). Tocca l'icona PiP sulla schermata del lettore o semplicemente porta Evervideo in background — il video continua a essere riprodotto in una finestra fluttuante sopra ogni altra app. Trascina la finestra fluttuante in qualsiasi angolo; avvicina le dita per ridimensionare; tocca una volta per visualizzare i controlli di base riproduzione / pausa / salta; tocca il piccolo pulsante di espansione per tornare all'Evervideo completo.

PiP funziona con ogni formato video riprodotto da Evervideo, inclusi i file in streaming cloud e gli stream RTSP. PiP continua anche quando il telefono è bloccato (a seconda delle impostazioni di Auto-Lock).

## Lettore Compatto

Il lettore compatto è un mini lettore persistente che rimane visibile in cima a ogni schermata dell'app mentre sfoglie la libreria, il gestore file o le impostazioni. Toccalo per espanderlo nel lettore a schermo intero; scorri verso il basso per ridurlo di nuovo.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Impostazioni Video Evervideo dalla Vista Lettore Compatto nella Schermata Principale" image="/docs/guide/evervideo/img/evervideo-video-settings-from-compact-player-view-on-the-main-screen.webp" >}}
{{< /cards >}}

## AirPlay 2

Per AirPlay, tocca il pulsante AirPlay sul lettore. Evervideo supporta AirPlay 2, così puoi fare streaming di video su Apple TV, HomePod o qualsiasi speaker o smart TV compatibile con AirPlay 2. Su un impianto con più dispositivi AirPlay, puoi instradare l'audio a più ricevitori contemporaneamente.

## Google Chromecast

Per gli utenti Google Cast, l'icona Cast appare sul lettore. Toccala per scegliere un dispositivo e iniziare il casting. Assicurati che il telefono e il ricevitore Cast siano sulla stessa rete Wi-Fi. Non ogni codec è supportato dall'hardware Chromecast — alcuni file potrebbero necessitare di transcoding.

## Stream RTSP Live

Evervideo può riprodurre sorgenti RTSP direttamente — telecamere IP, telecamere citofoniche, stream IPTV, trasmissioni live e qualsiasi URL `rtsp://`. Aggiungi lo stream come connessione RTSP in File → Link Online → Aggiungi link, poi toccalo per iniziare a guardare. Gli stream RTSP funzionano in Picture in Picture, nel lettore compatto e possono essere trasmessi tramite AirPlay 2 e Chromecast come un normale video.

## Selezione della Traccia Audio

Per video con più tracce audio (commento, doppiaggi in lingua alternativa, tracce del regista), tocca il pulsante Impostazioni audio e video sul lettore, apri la scheda Audio e scegli Traccia audio — poi seleziona la traccia desiderata. Questo è essenziale per film in lingua straniera, file BDMV / MKV con più doppiaggi e contenuti istruttivi con tracce di commento.

## Selezione della Traccia Video

Alcuni file video includono più flussi video (Blu-ray multi-angolo, tagli alternativi). Scegli Traccia video in Impostazioni audio e video → Video per passare tra di loro durante la riproduzione.

## Sottotitoli — Interni ed Esterni

Evervideo ti offre un controllo granulare sui sottotitoli:

- **Traccia dei sottotitoli** — scegli dalle tracce incorporate nel file.
- **File dei sottotitoli** — carica file `.srt`, `.vtt`, `.ass` o `.ssa` dal dispositivo, iCloud Drive o qualsiasi servizio cloud connesso.
- **Rendering Libass** — la stilizzazione avanzata ASS / SSA (font, colori, posizioni, effetti karaoke) viene renderizzata correttamente grazie alla libass inclusa.
- **Dimensione del carattere dei sottotitoli** — scegli la dimensione del carattere usata per visualizzare i sottotitoli.

Puoi configurare tutto questo in Impostazioni → Lettore multimediale → Sottotitoli prima della riproduzione, oppure usa Impostazioni audio e video → Sottotitoli dal lettore per cambiare al volo.

## Equalizzatore audio

Evervideo include un equalizzatore audio completo per sintonizzare le colonne sonore video per le tue cuffie, altoparlanti o impianto hi-fi. Tocca l'icona dell'equalizzatore sulla vista volume (o Impostazioni audio e video → Audio → Equalizzatore audio), attiva l'equalizzatore con l'interruttore nell'angolo in alto a destra, e poi scegli un preset o trascina gli slider delle bande per creare il tuo preset. I preset personalizzati possono essere esportati e importati così puoi condividerli tra i dispositivi o fare un backup.

## Equalizzatore Video

Per sintonizzare l'immagine, Evervideo fornisce un equalizzatore video dedicato — regola luminosità, contrasto, saturazione e tonalità in tempo reale durante la riproduzione. Come l'equalizzatore audio, i preset video personalizzati possono essere esportati e importati per la condivisione o il backup. Usalo per illuminare una scena buia in una giornata di sole, aumentare la saturazione su contenuti sbiaditi o riscaldare una tonalità di colore fredda.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Equalizzatore Video di Evervideo" image="/docs/guide/evervideo/img/evervideo-video-equalizer.webp" >}}
{{< /cards >}}

## Modalità di Ridimensionamento Video

Scegli come il video riempie lo schermo:

- **Adattare allo schermo** — conserva il rapporto aspetto originale; barre nere dove necessario.
- **Riempire schermo** — riempi l'intero schermo, ritagliando il video se necessario.
- **Espandere per riempire** — allunga il video per riempire lo schermo, distorcendolo se necessario.
- **Originale** — mantieni la risoluzione nativa a 1:1.

## Rotazione Video

Per video registrati con l'orientamento sbagliato, scegli **Impostazioni audio e video → Video → Modalità di rotazione video** e scegli **0°**, **90°**, **180°** o **270°** per ruotare l'immagine senza lasciare il lettore.

## Decodifica Hardware (H.264 e HEVC)

Evervideo decodifica H.264 e HEVC in hardware sui dispositivi supportati e usa la decodifica software FFmpeg per tutto il resto. La decodifica hardware è più veloce, usa meno batteria e funziona più fredda. Non esiste un'impostazione per cambiarla — Evervideo sceglie automaticamente il decoder in base al file e al dispositivo.

## Viewport VR 360°

Per guardare video sferici a 360°, apri **Impostazioni audio e video → Video → Modalità di visualizzazione video** sul lettore e scegli **Modalità VR** — ruotando il dispositivo cambia l'angolo di visione. Scegli **Modalità VR Box** per dividere lo schermo per un visore VR, oppure **Modalità standard** per tornare alla normale vista piatta. La stessa opzione è disponibile in **Impostazioni → Lettore multimediale → Video**.

## Velocità di Riproduzione

Tocca il controllo Velocità sulla barra degli strumenti del lettore per cambiare la velocità di riproduzione — rallentala per l'analisi (0,25× o 0,5×) o accelerala per tutorial e lezioni (1,25×, 1,5×, 2× e fino a 3×). Tocca l'icona di configurazione nell'angolo in alto a destra della schermata Velocità per passare alla modalità precisa con regolazioni più fini. La correzione del tono per traccia è anche disponibile.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Velocità di Riproduzione Evervideo sulla Barra degli Strumenti Principale" image="/docs/guide/evervideo/img/evervideo-media-player-playback-speed-on-main-toolbar.webp" >}}
{{< /cards >}}

## Coda del Lettore

Per vedere la coda del lettore, tocca il pulsante coda sul lettore. Ogni video nella coda ha più azioni — tocca i tre puntini per visualizzarle. Per riordinare un video nella coda, usa l'indicatore di riordino vicino al titolo e trascinalo in una nuova posizione.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Coda di Riproduzione di Evervideo" image="/docs/guide/evervideo/img/evervideo-playback-queue.webp" >}}
{{< /cards >}}

## Sleep Timer

Apri Impostazioni → Lettore multimediale → Timer di sospensione, attivalo e scegli per quanto tempo vuoi che la riproduzione continui prima di fermarsi automaticamente. Puoi anche aggiungere il pulsante Timer di sospensione direttamente alla schermata principale del lettore tramite Impostazioni → Lettore multimediale → Personalizzazione → Azioni sulla schermata principale.

## Segnalibri del Lettore

Salva il tuo posto nei video lunghi — lezioni, audiobook-su-video, tutorial, download YouTube di un'ora — toccando Aggiungi Segnalibro dal menu Altre azioni. I segnalibri appaiono nella lista Altre azioni → Segnalibri del video e persistono tra le sessioni.

## Menu Altre azioni

Tocca il pulsante **Altre azioni "..."** sul lettore per accedere a funzioni aggiuntive.

- **Continuare la riproduzione** — riprendi la coda dall'ultima posizione.
- **Cercare** — trova un video specifico nella coda.
- **Segnalibri** — visualizza e salta ai segnalibri.
- **Velocità** — regola la velocità di riproduzione.
- **Recenti** — video riprodotti di recente.
- **Preferiti** — video preferiti.
- **Equalizzatore audio** — attiva l'equalizzatore audio.
- **Impostazioni audio e video** — un pulsante sulla schermata principale del lettore per impostazione predefinita (passa in Altre azioni se lo rimuovi dalla schermata principale). Le sue schede **Video**, **Audio**, **Sottotitoli**, **Dispositivi** e **Generale** contengono l'equalizzatore video, la selezione delle tracce audio / video / dei sottotitoli, il file e la dimensione del carattere dei sottotitoli, la modalità di rotazione video e la modalità di ridimensionamento video.
- **Attivare Picture in Picture** — entra in modalità PiP.
- **AirPlay** / **Chromecast** — invia a un dispositivo.
- **Timer di sospensione** — imposta un timer per fermare la riproduzione.
- **Salva Coda in Playlist** — salva la coda corrente come nuova playlist.
- **Elimina Coda** — svuota la coda e ferma la riproduzione.
- **Impostazioni** — vai direttamente alle impostazioni del lettore.
- **Aiuto** — apri la guida.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Schermata Altre Azioni del Lettore Evervideo" image="/docs/guide/evervideo/img/evervideo-media-player-more-actions.webp" >}}
{{< /cards >}}

## Impostazioni del Lettore

L'albero completo delle impostazioni del Lettore è documentato nella [guida alle Impostazioni](/docs/guide/evervideo/evervideo-guide-settings/). Le sezioni più usate:

- **Generale** — Ripetere, Riproduzione casuale, Caricamento file, Salvare la posizione di riproduzione, Salvare la coda di riproduzione.
- **Video** — Traccia video, equalizzatore video, modalità di ridimensionamento video, modalità di rotazione video, modalità di visualizzazione video, frequenza fotogrammi preferita.
- **Audio** — Equalizzatore audio, frequenza di campionamento, canali, durata buffer IO, modalità mista.
- **Sottotitoli** — Traccia dei sottotitoli, file dei sottotitoli, dimensione del carattere dei sottotitoli.
- **Dispositivi** (iOS) — AirPlay / Chromecast.
- **Personalizzazione** — Stile dello schermo del lettore multimediale (allineato in alto / centrato / allineato in basso / minimale), azioni sulla schermata principale, controlli di riproduzione sulla schermata di blocco, saltare in avanti / indietro nel tempo.
- **Cache di Riproduzione** — cache su disco per uno streaming più fluido.
- **Timer di sospensione** — stop automatico.

## Accessibilità

Evervideo è completamente accessibile con VoiceOver. Ogni componente ha un'etichetta e una descrizione ben progettate. Quando VoiceOver è attivo, l'app passa alla Modalità Testo in modo che vengano mostrati solo gli elementi significativi — migliorando la velocità di navigazione e la chiarezza. Puoi anche attivare la Modalità Testo in Impostazioni → Accessibilità → Modalità Testo.

### Regolazione degli Slider con VoiceOver

1. **Seleziona lo slider** — scorri a sinistra o a destra finché VoiceOver non lo annuncia.
2. **Regola il valore** — tocca due volte e tieni premuto lo slider, poi trascina su o giù per cambiare il valore rapidamente. VoiceOver annuncia il nuovo valore man mano che procedi.

Gli altri componenti funzionano come previsto, utilizzando i pattern VoiceOver forniti dal sistema.
