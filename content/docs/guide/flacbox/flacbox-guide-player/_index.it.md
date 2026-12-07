---
title: "Lettore Audio"
date: 2020-02-01
description: "Scopri come usare il lettore audio Flacbox su iPhone, iPad e Mac. Controlla la riproduzione, gestisci le code, configura il motore audio FFmpeg / sistema, cambia sample rate, correzione tonalità, durata buffer IO, equalizzatore, segnalibri audio, AirPlay 2, Google Cast, CarPlay, widget e scorciatoie da tastiera Mac."
keywords: [
  "guida lettore Flacbox", "impostazioni lettore audio", "equalizzatore Flacbox",
  "streaming musica AirPlay", "musica Google Cast", "segnalibri audio",
  "coda riproduzione Flacbox", "ripetizione shuffle Flacbox", "controllo volume Flacbox",
  "mini player macOS", "app musicale voiceover",
  "Flacbox FFmpeg", "correzione tonalità Flacbox", "sample rate Flacbox",
  "DAC esterno Flacbox", "surround sound Flacbox", "buffer IO Flacbox",
  "velocità riproduzione Flacbox", "sleep timer Flacbox"
]
tags: ["guida", "flacbox", "lettore"]
readingTime: 14
---


Il Lettore audio è la schermata principale dell'app, in cui controlli la musica e la maggior parte delle funzioni di riproduzione. È anche qui che il motore audio hi-res di Flacbox, basato sui codec di sistema più la libreria **FFmpeg** inclusa, fa il lavoro pesante. Vediamo come usarlo.

## Accedere al Lettore Audio

Puoi accedere al lettore a schermo intero dalla barra del mini player. Su iPhone, il mini player si trova nella parte inferiore della schermata principale. Su iPad e Mac, è sul lato sinistro. Per nascondere il mini player su iPhone, toccalo una volta e scorri verso il basso. Per chiudere completamente il lettore a schermo intero, tocca il pulsante di chiusura nell'angolo in basso a destra.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Schermata Principale del Lettore Audio Flacbox" image="/docs/guide/flacbox/img/audio-player-main-screen.webp" >}}
{{< /cards >}}

## Formati Audio Supportati

Flacbox riproduce i formati audio più diffusi, sia quelli dei codec di sistema di Apple sia molti formati aggiuntivi gestiti dal motore FFmpeg incluso:

3g2, 3gp, 3gp2, 3gpp, 8svx, aa, aac, aax, ac3, act, adt, adts, aif, aifc, aiff, alac, amr, amv, ape, asf, au, avi, awb, caf, cavs, cdda, cue, dct, dff, drc, dsf, dss, dvf, dvr-ms, ec3, f4a, f4b, f4p, f4v, flac, flv, gif, gifv, gsm, gxf, h261, h263, h264, ifv, iklax, ivf, ivs, l16, latm, loas, m2t, m2ts, m2v, m3u, m3u8, m4a, m4b, m4p, m4r, m4v, mka, mkv, mmf, mng, mod, mogg, mov, mp1, mp2, mp3, mp4, mp4v, mpa, mpc, mpe, mpeg, mpg, mpv, msv, mts, mxf, nsf, nsv, nut, oga, ogg, ogv, opus, pcm, pls, qt, ra, raw, rm, rmvb, roq, rv, sln, snd, svi, tod, tta, vob, voc, vox, vtt, w64, wav, wave, webm, wma, wmv, wv, xhe, xmv, y4m, yuv.

In pratica copre tutti i formati moderni, con e senza perdita, che probabilmente hai in una collezione musicale personale.

## Controlli di Riproduzione

Nella parte inferiore della schermata del lettore trovi i pulsanti Riproduci, Pausa, Traccia successiva e Traccia precedente. Ci sono anche pulsanti opzionali come Saltare in avanti nel tempo e Saltare indietro nel tempo, che puoi abilitare nelle impostazioni dell'app (comodi per gli audiolibri). Puoi andare avanti o indietro velocemente tenendo premuti i pulsanti Successiva / Precedente. Per passare a un punto specifico di una traccia, trascina il cursore di riproduzione.

## Ripeti e Mescola

Tocca il pulsante di ripetizione per passare da una modalità di ripetizione all'altra:

- **Ripetere: Tutti** — riproduce in loop tutte le tracce nella coda.
- **Ripetere: Uno** — ripete solo la traccia corrente.
- **Ripetere: Fermare** — mette in pausa quando la traccia corrente finisce.
- **Ripetere: Disattivato** — riproduce la coda una sola volta senza ripetere.

Usa il pulsante **Riproduzione casuale** per rendere casuale l'ordine delle tracce nella coda.

## Controllo Volume

Apri la schermata delle impostazioni audio toccando l'icona dell'audio sotto i controlli di riproduzione per accedere al cursore del volume. Qui trovi anche i pulsanti **Google Cast** e **AirPlay**, per passare rapidamente la riproduzione a un altro dispositivo.

## Google Cast (Chromecast)

Se usi Google Cast, l'icona **Cast** compare nella parte inferiore del lettore. Toccala per scegliere un dispositivo e avviare lo streaming. Assicurati che il tuo dispositivo e il ricevitore Google Cast siano sulla stessa rete Wi-Fi. Nota: non tutti i formati audio sono compatibili con Google Cast; alcuni formati hi-res potrebbero dover essere transcodificati.

## AirPlay

Per AirPlay, cerca il pulsante **AirPlay** nella parte inferiore del lettore. Toccalo e seleziona un dispositivo per lo streaming. Flacbox supporta **AirPlay 2**, quindi puoi riprodurre contemporaneamente su più HomePod, Apple TV o altoparlanti compatibili con AirPlay 2.

## Equalizzatore audio

Flacbox include un **equalizzatore a 10 bande** con preset in stile iPod. Tocca Equalizzatore audio nella vista del volume, poi attivalo nell'angolo in alto a destra. Puoi usare preset come Acoustic e Bass Booster, oppure regolare ogni banda di frequenza con i cursori. Crea i tuoi preset, salvali con il nome che preferisci e aumenta il volume complessivo con il preamplificatore. Trovi istruzioni più dettagliate su come usare l'equalizzatore [qui](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Equalizzatore del Lettore Audio Flacbox" image="/docs/guide/flacbox/img/audio-player-equalizer.webp" >}}
{{< /cards >}}

## Barra degli Strumenti Modalità Lettore

Per alcuni stili del lettore, nella parte superiore del lettore a schermo intero c'è una barra degli strumenti dedicata. Questa barra contiene tre pulsanti utili:

- **Cercare** — trova rapidamente una traccia specifica nella coda del lettore.
- **Velocità** — regola la velocità di riproduzione da 0,02× a 3,00×. Perfetta per audiolibri, podcast e lezioni. Tocca Velocità normale per tornare alla velocità predefinita.
- **Segnalibri** — crea più segnalibri per ogni traccia. Trovi le istruzioni complete su come usare i segnalibri [qui](/docs/howto/how-to-listen-to-audiobooks-on-iphone-ipad-mac-using-evermusic).

## Coda del Lettore

Per vedere la coda del lettore, tocca il pulsante della coda a destra del brano corrente. Ogni brano nella coda ha altre azioni: tocca i tre puntini per vederle. Per spostare un brano nella coda, usa l'indicatore di riordino accanto al titolo e trascinalo in una nuova posizione.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Coda di Riproduzione Flacbox" image="/docs/guide/flacbox/img/playback_queue.webp" >}}
{{< /cards >}}

## Commenti / Testi

Per visualizzare i commenti delle tracce e i testi incorporati, oltre ai file LRC, segui questi passaggi:

1. Apri **Impostazioni**.
2. Vai a **Lettore audio**.
3. Seleziona **Personalizzazione**.
4. Tocca **Azioni sulla schermata principale**.
5. Abilita **Testi**.

Dopodiché, tocca più volte il pulsante della coda del lettore nella parte inferiore dello schermo per passare dalla vista copertina / coda alla vista dei commenti. Nella schermata dei commenti, scorri verso destra per passare tra **Commenti**, **Testi incorporati** e **File LRC**. Le istruzioni complete sono disponibili [qui](/docs/howto/how-to-add-and-view-comments-to-your-audio-tracks-on-iphone-ipad-and-mac-with-evermusic-and-flacbox).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Schermata Testi e Commenti Flacbox" image="/docs/guide/flacbox/img/lyrics-screen.webp" >}}
{{< /cards >}}

## Menu Opzioni

Ogni brano nella coda del lettore audio ha un menu con altre azioni, a cui accedi toccando il pulsante con i tre puntini accanto al titolo del brano.

- **Riprodurre dopo** — aggiunge il brano in cima alla coda del lettore.
- **Aggiungere alla playlist** — inserisce il brano in una playlist, con la possibilità di crearne una nuova.
- **Aggiungere ai preferiti** — contrassegna il brano come preferito per un accesso rapido.
- **Scaricare** — salva il brano nei file locali; compare nella scheda **File locali** e nella sezione **File in questa applicazione**.
- **Modificare i tag audio** — apre l'editor dei tag audio integrato per correggere i metadati mancanti, modificando il brano nella tua archiviazione.
- **Mostrare nella cartella** — mostra la cartella in cui è archiviato il file audio.
- **Mostra nel Finder** — per i file importati dal tuo Mac, mostra la cartella in cui si trova il file audio sul Mac.
- **Aprire in** — esporta il file audio in un'altra app.
- **Eliminare dalla coda** — rimuove il brano selezionato dalla coda del lettore audio.
- **Eliminare dallo spazio di archiviazione cloud** — elimina il brano sia dalla libreria musicale sia dall'archiviazione cloud. **Questa azione è irreversibile.**
- **Eliminare dai file locali** — elimina il brano sia dalla libreria musicale sia dall'archiviazione locale. **Questa azione è irreversibile.**
- **Eliminare dalla libreria** — elimina il brano dalla tua libreria musicale, mantenendo il file nell'archiviazione.

Le stesse opzioni sono disponibili per l'elemento in riproduzione nella coda del lettore audio, a cui accedi toccando l'icona **Altre azioni** accanto al titolo della traccia.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Opzioni per un Elemento nella Coda di Riproduzione" image="/docs/guide/flacbox/img/options-for-item-in-playback-queue.webp" >}}
{{< /cards >}}

## Azioni Aggiuntive del Lettore

Tocca il pulsante **Altre azioni** «...» a sinistra del titolo del brano in riproduzione per vedere altre azioni.

- **Continuare la riproduzione** — riprendi da dove avevi interrotto, coda e posizione comprese. Particolarmente utile per gli audiolibri. Si attiva nelle impostazioni dell'app.
- **Cercare** — trova rapidamente una traccia specifica nella coda del lettore audio.
- **Segnalibri** — visualizza l'elenco dei segnalibri audio che hai creato.
- **Testi** — visualizza i commenti delle tracce e i testi incorporati, oltre ai file LRC. Istruzioni complete [qui](/docs/howto/how-to-add-and-view-comments-to-your-audio-tracks-on-iphone-ipad-and-mac-with-evermusic-and-flacbox).
- **Velocità** — regola la velocità di riproduzione come preferisci.
- **Recenti** — accedi all'elenco dei brani riprodotti di recente.
- **Preferiti** — visualizza la tua raccolta di brani preferiti.
- **Equalizzatore audio** — attiva l'equalizzatore audio.
- **Timer di sospensione** — imposta un timer per interrompere la riproduzione dopo un intervallo specificato. Ottimo per quando vuoi addormentarti con la tua musica.
- **Salva coda come playlist** — salva la coda attuale del lettore audio come nuova playlist.
- **Elimina coda** — svuota la coda del lettore e interrompe la riproduzione.
- **Impostazioni** — accedi alle impostazioni del lettore audio.
- **Aiuto** — trova assistenza e indicazioni.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Schermata Altre azioni del Lettore Audio Flacbox" image="/docs/guide/flacbox/img/audio-player-more-actions-screen.webp" >}}
{{< /cards >}}

## Segnalibri Audio

Questa funzione ti permette di creare più segnalibri per le tracce della tua libreria musicale: perfetta per audiolibri, lezioni, lunghi mix DJ o per segnare il ritornello di una traccia preferita.

Per creare un nuovo segnalibro:

- Avvia la riproduzione del brano desiderato.
- Apri la schermata del lettore.
- Tocca il pulsante **Segnalibri** sulla barra degli strumenti della modalità lettore.
- Seleziona **Aggiungere segnalibro**.
- Scegli il momento del segnalibro e tocca **Fatto** nell'angolo in alto a destra.

Modificare i segnalibri della traccia corrente è facile: tocca Modificare nell'angolo in alto a destra per entrare in modalità di modifica. In questa modalità puoi riordinare i segnalibri, eliminarli, regolarne il momento e cambiarne il titolo. Istruzioni più dettagliate sui segnalibri audio sono disponibili [qui](/docs/howto/how-to-listen-to-audiobooks-on-iphone-ipad-mac-using-evermusic).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Schermata Segnalibri Audio Flacbox" image="/docs/guide/flacbox/img/audio-bookmarks.webp" >}}
{{< /cards >}}

## Recenti e Preferiti

Nella schermata del lettore, tocca i tre puntini per accedere a Recenti e Preferiti. In entrambe le sezioni puoi cercare brani, riprodurre tutto, riprodurre tutto in ordine casuale, esportare l'elenco e svuotarlo. Le istruzioni dettagliate su come esportare gli elenchi di brani sono disponibili [qui](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

## Apple CarPlay (iPhone)

Collega il tuo iPhone all'auto tramite USB o Apple CarPlay wireless e Flacbox compare nella schermata Home di CarPlay, pronto a riprodurre musica in sicurezza mentre guidi. L'interfaccia CarPlay include schede dedicate per Libreria, Connessioni, File locali e Impostazioni, con controlli di riproduzione, riproduzione casuale, ripetizione, gestione della coda ed equalizzatore audio, tutti disponibili senza prendere in mano il telefono. Puoi configurare ulteriormente l'esperienza CarPlay in Impostazioni → CarPlay: opzioni di ordinamento, paginazione, combinazione di colori, caricamento delle immagini e un'opzione per mettere in pausa automaticamente la riproduzione quando CarPlay si connette.

[Leggi la guida completa CarPlay](/docs/howto/how-to-play-your-own-music-on-iphone-using-carplay/).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox su Apple CarPlay" image="/docs/guide/flacbox/img/carplay-main.webp" >}}
{{< /cards >}}

## Widget della Schermata Home (iPhone & iPad)

Flacbox supporta i widget della Schermata Home e della schermata di blocco di iOS, così puoi vedere e controllare la riproduzione a colpo d'occhio. Assicurati che i widget siano abilitati in Impostazioni → Widget → Abilitare i widget, poi tieni premuto sulla Schermata Home o sulla schermata di blocco, tocca **+**, cerca **Flacbox** e aggiungi un widget. Il widget si aggiorna durante la riproduzione per mostrare la copertina, il titolo e l'artista della traccia in riproduzione.

## Finestra Mini Player (Solo Mac)

Su Mac puoi usare un mini player compatto, sempre in primo piano. Sposta il cursore sul bordo in basso a destra della finestra di Flacbox, riducila alla dimensione minima e tocca il pulsante di compressione. Per tenerla sopra tutte le altre finestre, seleziona Finestra → Mostrare le finestre sempre in primo piano nella barra dei menu: perfetto per avere i controlli della musica sempre visibili mentre lavori in un'altra app.

## Scorciatoie da Tastiera (Solo Mac)

Su Mac, nella barra di stato è disponibile un menu di riproduzione di sistema con scorciatoie da tastiera. Per esempio, premi la barra spaziatrice per Riproduci / Pausa. Sono disponibili anche scorciatoie per Stop, Brano successivo, Brano precedente, Salto nel tempo, Ripetizione, Riproduzione casuale e Velocità di riproduzione.

## Impostazioni del Lettore Audio

Per accedere alle impostazioni, tocca il pulsante Altro nella schermata del lettore e scegli Impostazioni. Qui trovi diverse sezioni, elencate di seguito.

### Generale

Queste impostazioni riguardano gli aspetti fondamentali del lettore audio, tra cui la coda di riproduzione, l'uscita audio e il salvataggio dello stato del lettore.

- **Ripetere** — scegli come si comporta il lettore audio quando una traccia finisce:
  - **Tutti** — riproduce di nuovo tutte le tracce nella coda.
  - **Uno** — ripete solo la traccia corrente.
  - **Fermare** — mette in pausa la riproduzione quando la traccia corrente finisce.
  - **Disattivato** — lascia che la coda venga riprodotta senza ripetere.
- **Riproduzione casuale** — rendi casuale l'ordine delle tracce nella coda. Attiva l'interruttore (**Attivato**) o disattivalo (**Disattivato**).
- **Motore di riproduzione** — scegli il motore audio usato per la riproduzione:
  - **Standard** — usa il decoder di sistema integrato (AVPlayer) con accelerazione hardware e un minore consumo della batteria. Con questo motore non sono disponibili la correzione dell'intonazione e la regolazione della frequenza di campionamento dell'uscita audio.
  - **Universale** — usa FFmpeg per supportare un'ampia gamma di formati multimediali e ti permette di regolare la correzione dell'intonazione e la frequenza di campionamento dell'uscita audio.
  - **Effetti sonori** — usa il motore BASS™, aggiungendo effetti audio, elaborazione digitale del segnale, correzione dell'intonazione e impostazioni di riproduzione avanzate.
- **Frequenza di campionamento dell'uscita audio** — regola la frequenza di campionamento dell'uscita audio per ottimizzare la qualità del suono, particolarmente utile con un DAC esterno. Valori disponibili: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** e **384 kHz**.
- **Numero di canali di uscita audio** — per sistemi audio multicanale con un DAC esterno, specifica il numero di canali: **Mono, Stereo, Center / Left / Right, Center / Left / Right / Surround, ITU BS.775-1, 5.1 Surround** e **SDDS**.
- **Durata del buffer IO preferita per l'uscita audio** — configura la durata del buffer di ingresso / uscita per la riproduzione audio. Un valore tipico per ridurre al minimo la latenza durante la riproduzione di audio ad alta risoluzione è circa **5 millisecondi (0,005 secondi)**. La dimensione accettabile del buffer dipende dal tuo ambiente hardware e software, quindi prova diverse durate sul tuo dispositivo e scegli quella che offre il miglior equilibrio tra bassa latenza e riproduzione senza interruzioni.
- **Modalità di uscita audio (solo iOS)** — configura la modalità di uscita audio mista in modo che l'audio di Flacbox si mescoli con quello di altre applicazioni. Le istruzioni dettagliate sono [qui](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Salvare la posizione di riproduzione** — fa sì che l'applicazione salvi e ripristini la posizione di riproduzione dei brani nella tua libreria musicale.
- **Salvare la coda di riproduzione** — salva la coda di riproduzione prima che tu chiuda l'app. Per continuare la riproduzione quando riapri l'app, tocca **Continuare la riproduzione** in cima a qualsiasi cartella, album, artista o genere. Puoi anche ripristinare la riproduzione di singoli file toccando la traccia specifica.

Dopo aver abilitato sia **Salvare la posizione di riproduzione** sia **Salvare la coda di riproduzione**, apri qualsiasi cartella, album, artista o genere e vedrai in cima allo schermo il pulsante **Continuare la riproduzione**, insieme all'ultima traccia e posizione salvate. Toccalo per riprendere esattamente da dove avevi interrotto.

### Personalizzazione

La personalizzazione ti permette di modificare l'aspetto della schermata del lettore audio, cambiare i controlli disponibili nella schermata principale, nella schermata di blocco e nella barra di stato, e configurare i controlli per saltare nel tempo.

- **Stile della schermata del lettore audio** — configura la posizione degli elementi nella schermata del lettore audio.
- **Stile di scorrimento delle copertine degli album** — configura lo stile di scorrimento preferito per le copertine degli album.
- **Elementi aggiuntivi** — abilita elementi extra nella schermata del lettore audio. **Informazioni sul formato audio** mostra le informazioni audio della traccia in riproduzione sopra la copertina; **Cursore del volume audio** mostra il cursore dell'uscita audio sotto i controlli di riproduzione.
- **Azioni sulla schermata principale** — configura quali pulsanti sono visibili per impostazione predefinita nella schermata principale del lettore audio: **modalità Ripetere e Riproduzione casuale, Traccia successiva, Traccia precedente, Saltare indietro nel tempo, Saltare in avanti nel tempo, Timer di sospensione, Google Chromecast, AirPlay e Bluetooth, Equalizzatore audio, Cercare, Segnalibri, Testi, Velocità, Aggiungere segnalibro, Aggiungere ai preferiti** e altro.
- **Controlli di riproduzione sulla schermata di blocco** — scegli quali controlli appaiono sulla schermata di blocco. Valori possibili: **Saltare indietro nel tempo, Saltare in avanti nel tempo, Aggiungere segnalibro, Aggiungere ai preferiti**.
- **Saltare in avanti nel tempo** / **Saltare indietro nel tempo** — scegli l'intervallo di tempo per ciascun pulsante di salto.

### Caricamento File

Durante il caricamento dei file puoi cambiare il tipo di rete usato per caricare i brani. Opzioni disponibili: **Wi-Fi**, **Wi-Fi e dati cellulari**.

- **Tempo di pre-caricamento** — imposta l'intervallo di tempo del buffering. Aumentalo se hai una connessione di rete scarsa.
- **Utilizzare URL diretto** — se abilitato, viene usato un URL diretto per caricare il brano, se il server lo supporta. Questo può velocizzare il caricamento dei brani, ma può influire sulla stabilità della riproduzione.

### Equalizzatore audio

Personalizza le impostazioni dell'equalizzatore audio. Puoi leggere di più sulla configurazione dell'equalizzatore audio [qui](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Velocità di Riproduzione

Regola la velocità di riproduzione del lettore audio da **0,02× a 3,00×**. Tocca l'icona di configurazione nell'angolo in alto a destra per passare alla **modalità precisa** e fare regolazioni più fini.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Schermata Velocità di Riproduzione Flacbox" image="/docs/guide/flacbox/img/playback-speed.webp" >}}
{{< /cards >}}

### Correzione Tonalità

Cambia le impostazioni di correzione dell'intonazione usando i valori predefiniti. Puoi anche passare dai valori predefiniti alla modalità precisa toccando il pulsante nell'angolo in alto a destra. La correzione dell'intonazione è disponibile con i motori di riproduzione **Universale** ed **Effetti sonori**, con un intervallo da **-1000 a +1000**.

### Cache di Riproduzione

I brani nella coda del lettore audio vengono scaricati automaticamente per garantire una riproduzione fluida. Se scarichi manualmente i file audio, puoi disattivare questa opzione per evitare duplicati. Qui puoi anche configurare la dimensione della cache del lettore audio.

### Timer di sospensione

Attiva un timer per fermare automaticamente la riproduzione dopo un periodo specificato, comodo quando vuoi addormentarti con la musica. Tocca l'icona di configurazione nell'angolo in alto a destra per la **modalità precisa**, con una precisione al minuto.

## Accessibilità

Flacbox è completamente accessibile con **VoiceOver**. Ogni componente ha un'etichetta e una descrizione ben progettate. Quando VoiceOver è attivo, l'app passa alla **Modalità testo**, in modo da mostrare solo gli elementi significativi, migliorando la velocità e la chiarezza della navigazione. Puoi attivare la Modalità testo anche in **Impostazioni → Accessibilità → Modalità testo**.

### Regolare i Cursori con VoiceOver

1. **Seleziona il cursore** — scorri a sinistra o a destra finché VoiceOver non lo annuncia.
2. **Regola il valore** — tocca due volte e tieni premuto il cursore, poi trascina verso l'alto o verso il basso per cambiare rapidamente il valore. VoiceOver annuncia il nuovo valore mentre lo modifichi.

### Regolare la Posizione di un Brano in un Elenco con VoiceOver

1. Tocca l'icona dell'indicatore di riordino accanto al titolo della traccia per selezionarla.
2. Tocca rapidamente due volte l'indicatore di riordino. Al secondo tocco non sollevare il dito: tienilo premuto finché non senti un suono che indica che la cella è pronta per essere spostata.
3. Sposta la cella nella nuova posizione.

Gli altri componenti funzionano come previsto, seguendo gli schemi VoiceOver forniti dal sistema.
