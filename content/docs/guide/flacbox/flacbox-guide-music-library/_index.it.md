---
title: "Libreria Musicale"
date: 2020-02-01
description: "Scopri come creare, organizzare e sincronizzare la libreria musicale in Flacbox su iPhone, iPad e Mac. Aggiungi tracce manualmente o sincronizza da servizi cloud, gestisci metadati, copertine degli album, playlist, preferiti, recenti e segnalibri. Include supporto audio Hi-Res, editor tag MusicBrainz, sincronizzazione online e offline e opzioni di personalizzazione."
keywords: [
  "libreria musicale Flacbox", "sincronizza musica dal cloud", "organizza metadati musicali",
  "modifica tag audio Flacbox", "sincronizzazione musica offline", "importa musica locale",
  "gestione playlist Flacbox", "ricerca artwork album Flacbox",
  "metadati musica iPhone", "guida app Flacbox",
  "Flacbox MusicBrainz", "normalizza tag Flacbox",
  "libreria musicale hi-res Flacbox", "libreria FFmpeg Flacbox",
  "album solo Flacbox", "vista compositore Flacbox"
]
tags: ["musica", "guida", "flacbox", "libreria"]
readingTime: 11
---


Gestire la libreria musicale è semplicissimo con Flacbox, dove puoi organizzare facilmente tutte le tue tracce (FLAC locali, ALAC, DSD, MP3, M4A, OGG, WMA, APE e decine di altri formati) in un'unica collezione in cui puoi cercare. Hai due opzioni per costruire la tua libreria musicale: l'aggiunta manuale (scegli esattamente cosa aggiungere) o la sincronizzazione automatica (Flacbox analizza le cartelle cloud indicate e aggiunge automaticamente i nuovi file man mano che compaiono).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Vista Album della Libreria Musicale di Flacbox" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Aggiunta Manuale

Per aggiungere tracce manualmente, tocca l'icona **Aggiungere musica** nell'angolo in alto a sinistra e scegli cartelle o file da un servizio di archiviazione cloud connesso o file presenti sul tuo dispositivo. Quando aggiungi tracce alla libreria, vengono creati solo dei link a quelle tracce: i file veri e propri restano nelle loro posizioni originali per risparmiare prezioso spazio su disco. Se vuoi rendere le tracce disponibili offline, puoi usare l'azione Scaricare dal menu delle opzioni oppure abilitare la Modalità offline per playlist e raccolte di tracce.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Aggiungi Brani alla Libreria Musicale" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

Puoi anche trascinare e rilasciare i file nella libreria nella versione Mac, oppure usare **Aprire i file…** / **Aprire una cartella…** dal selettore file di sistema su iPhone e iPad.

## Continuare la riproduzione

Ripristina la coda del lettore audio dall'ultima posizione salvata, se questa funzione è abilitata nelle impostazioni dell'applicazione. Per un'esperienza migliore, abilita sia **Salvare la coda di riproduzione** sia **Salvare la posizione di riproduzione** in Impostazioni → Lettore audio → Generale. Una volta abilitate, in cima a ogni schermata di cartella, album, artista, genere e playlist compare il pulsante **Continuare la riproduzione**: toccalo per tornare direttamente alla traccia e alla posizione esatte in cui avevi interrotto.

## Posizioni

Tutte le tracce della tua libreria sono raggruppate con cura per tipo di sorgente e tag musicali. Puoi filtrare i brani per posizione usando il pulsante **Altre azioni** nell'angolo in alto a destra e selezionando **Filtrare**.

### File online

Questa sezione mostra la musica dei tuoi servizi di archiviazione cloud connessi. Queste tracce vengono riprodotte in streaming su richiesta: nulla occupa spazio locale finché non scarichi esplicitamente i file o abiliti la modalità offline.

### File in questa applicazione

Qui trovi la musica disponibile per la riproduzione offline, proveniente dai tuoi file locali. Sono inclusi i file nella directory Documenti dell'app: tutto ciò che hai scaricato, trasferito tramite Wi-Fi Drive o importato tramite la condivisione file del Finder.

### File su questo iPhone / iPad / Mac

Questa categoria include la musica importata nell'applicazione dal tuo dispositivo, aggiunta tramite la finestra di sistema **Aprire i file…**. I file originali restano nella loro posizione originale; Flacbox conserva solo un link a essi.

## Categorie

Quando aggiungi tracce alla tua libreria musicale, l'app legge automaticamente i loro tag audio e le organizza in categorie come Canzoni, Brani non riprodotti, Album, Artisti dell'album, Artisti, Generi e Compositori.

## Raggruppamento per Tag

Queste categorie ti aiutano a organizzare le tracce per tag musicali. Quando aggiungi tracce alla libreria musicale, l'app legge i loro metadati e le raggruppa in queste categorie. Se non vedi tutti i tuoi album, assicurati che l'app abbia analizzato ogni traccia. Puoi controllare l'avanzamento della scansione in Impostazioni → Libreria → Scansione dei metadati → File elaborati nella libreria. Per i file locali puoi anche rianalizzare le cartelle offline in Impostazioni → Libreria → Scansione dell'archiviazione locale → Scansione delle cartelle locali → Avviare scansione. Quando il lettore di metadati ha completato tutte le operazioni, nella tua libreria musicale vedrai le seguenti categorie:

- **Canzoni** — tutti i brani raggruppati per il tag TRACK_TITLE. Puoi controllare l'ordinamento usando il menu Altre azioni nell'angolo in alto a destra.
- **Brani non riprodotti** — tutti i brani che non sono mai stati riprodotti.
- **Album** — brani raggruppati per il tag ALBUM_NAME, ignorando i tag artista, artista dell'album e compositore. Se hai più album con lo stesso nome ma artisti diversi, valuta l'ordinamento Album esclusivi descritto più avanti.
- **Artisti dell'album** — brani raggruppati solo per ALBUM_ARTIST_TAG. Utile per tenere compilation e collaborazioni ben separate dai lavori da solista.
- **Artisti** — brani raggruppati solo per ARTIST_TAG.
- **Generi** — brani raggruppati per il tag GENRE.
- **Compositori** — brani raggruppati per il tag COMPOSER, preziosissimo per le librerie di musica classica, dove il «compositore» è il criterio di navigazione principale.

## Preferiti

Puoi contrassegnare i brani come preferiti nella schermata del lettore audio o usando il menu delle opzioni. I preferiti compaiono in una sezione dedicata, così puoi trovarli con un tocco.

## Recenti

Questa sezione mostra tutte le tracce riprodotte di recente. Puoi personalizzare quanti elementi conserva l'elenco dei recenti in Impostazioni → Libreria → Recenti → Numero di elementi nella lista, ed esportare l'elenco in M3U / CSV / TXT per fare il backup della tua cronologia di ascolto.

## Segnalibri

Puoi creare segnalibri audio mentre un brano è in riproduzione e gestirli in questa schermata: perfetto per audiolibri, mix lunghi, lezioni o semplicemente per segnare il ritornello di una traccia preferita. Le istruzioni dettagliate su come lavorare con i segnalibri audio sono disponibili [qui](/docs/guide/evermusic/evermusic-guide-music-library).

## Barra degli Strumenti Superiore

Situata appena sotto la barra di navigazione, la barra degli strumenti superiore offre diverse azioni comode: Cercare, Riprodurre tutto, Riprodurre tutto in ordine casuale e Continuare la riproduzione. Puoi mostrare o nascondere questa barra con un semplice gesto di scorrimento verso il basso.

## Ricerca

La funzione di ricerca ti permette di trovare una traccia, un artista, un album o un genere specifico nella tua libreria musicale. Nella schermata di ricerca hai a disposizione le azioni Ordinare, Filtrare e vista Griglia / Elenco. La ricerca viene eseguita localmente sul database della libreria musicale, quindi funziona completamente offline e restituisce i risultati mentre digiti.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Ricerca nella Libreria Musicale di Flacbox" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Menu Opzioni

Ogni brano della tua libreria musicale ha un menu con altre azioni, a cui accedi toccando il pulsante con i tre puntini accanto al titolo del brano. Le azioni variano a seconda che si tratti di un singolo brano o di una raccolta.

### Per Brani Singoli

- **Riprodurre dopo** — aggiunge il brano in cima alla coda del lettore.
- **Riprodurre più tardi** — aggiunge il brano in fondo alla coda del lettore.
- **Aggiungere alla playlist** — aggiunge il brano a una playlist.
- **Aggiungere ai preferiti** — contrassegna il brano come preferito per un accesso rapido.
- **Scaricare** — salva il brano nei file locali. Compare nella scheda **File locali** e nella sezione **File in questa applicazione**.
- **Modificare i tag audio** — apre l'editor dei tag audio integrato per correggere i metadati mancanti; tieni presente che questo modificherà il brano nella tua archiviazione.
- **Mostrare nella cartella** — mostra la cartella in cui è archiviato il file audio.
- **Mostra nel Finder** — per i file importati dal tuo Mac, questa azione mostra la cartella in cui si trova il file audio sul Mac.
- **Aprire in** — esporta il file audio in un'altra app.
- **Eliminare dallo spazio di archiviazione cloud** — rimuove il file sia dalla libreria musicale sia dall'archiviazione cloud. **Questa azione è irreversibile.**
- **Eliminare dalla libreria** — elimina il brano dalla tua libreria musicale, ma il file resta nell'archiviazione. Se la sincronizzazione automatica è abilitata e il file esiste nell'archiviazione remota, ricomparirà nella libreria dopo una sincronizzazione.

### Per Collezioni di Brani

Per le raccolte di brani come Album, Artisti, Generi o Compositori, il menu delle opzioni include le seguenti azioni.

- **Riprodurre tutto** — sostituisce la coda del lettore con i brani della raccolta selezionata.
- **Riprodurre dopo** — aggiunge i brani di questa raccolta in cima alla coda del lettore.
- **Riprodurre più tardi** — aggiunge i brani di questa raccolta in fondo alla coda del lettore.
- **Aggiungere alla playlist** — inserisce i brani di questa raccolta in una playlist, con la possibilità di crearne una nuova.
- **Abilitare la modalità offline** — scarica i brani di questa raccolta nei file locali. I file compaiono nella scheda **File locali** e nella sezione **File in questa applicazione**. Se nella raccolta sul server vengono aggiunti nuovi elementi, verranno scaricati automaticamente.
- **Modificare immagine** — cambia la copertina dell'album della raccolta di brani.
- **Aggiungere all'archivio** — raggruppa l'intera raccolta in un unico file ZIP per un backup o un trasferimento facile (funzione Premium).
- **Esportare elenco** — esporta la raccolta in M3U, CSV o TXT da usare in altri lettori o per l'archiviazione.
- **Eliminare dalla libreria** — rimuove la raccolta di brani dalla tua libreria musicale. Questa azione non elimina i file veri e propri dall'archiviazione. Se la sincronizzazione automatica è abilitata e i file esistono nell'archiviazione remota, ricompariranno nella libreria dopo una sincronizzazione.

## Modalità Selezione

Puoi attivare la modalità di selezione usando il pulsante Altre azioni nell'angolo in alto a destra. In questa modalità puoi selezionare più tracce contemporaneamente ed eseguire azioni in blocco: aggiungere a una playlist, contrassegnare come preferite, eliminare dalla libreria, scaricare e altro ancora.

## Dettaglio Album

Quando apri le sezioni Artista, Artista dell'album o Compositore, vedi un selettore Canzoni / Tutti gli album / Album esclusivi / Album da solista.

- **Canzoni** — mostra tutti i brani in cui questo Artista / Artista dell'album / Compositore compare nei tag audio.
- **Tutti gli album** — mostra le compilation e tutti gli album in cui l'artista è presente.
- **Album esclusivi** — mostra gli album in cui l'artista indicato è l'unico artista con quel nome di album.
- **Album da solista** — mostra gli album in cui compaiono solo le tracce dell'artista indicato, anche se altri artisti hanno album con lo stesso nome.

È particolarmente utile per mettere ordine nelle compilation «Various Artists» disordinate delle librerie grandi.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Schermata Dettaglio Album di Flacbox" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Impostazioni

Tocca Altre azioni → Impostazioni per configurare le preferenze della tua libreria musicale.

### Scansione dei metadati

Quando aggiungi tracce alla libreria, il lettore di metadati si mette al lavoro. Questo processo in background legge tutti i metadati delle tue tracce e le organizza per Artista, Album, Genere e Compositore. Puoi regolare la velocità di lettura dei metadati per caricare i dati più rapidamente; tieni presente che una lettura più veloce consuma più energia. Puoi anche disabilitare completamente il lettore di metadati e visualizzare i nomi dei file al posto delle informazioni dei tag.

È importante sapere che il lettore di metadati aggiorna i metadati solo nella tua libreria musicale e non modifica i file archiviati nel tuo account cloud o nell'archiviazione locale. Se vuoi modificare i metadati dei file audio, puoi farlo con l'editor dei tag integrato, che puoi aprire dall'azione corrispondente nel menu delle opzioni.

### Modalità disponibili per il lettore di metadati

- **Disattivato** — il lettore di metadati è spento e al posto dei dati dei tag audio vengono mostrati i nomi dei file.
- **Canzone attuale** — l'applicazione legge i metadati solo del brano in riproduzione. Usa questa opzione se hai una connessione di rete lenta, per evitare che il lettore di metadati invii molte richieste al server cloud, il che potrebbe causare interruzioni della riproduzione.
- **Coda di riproduzione** — l'app legge i metadati di tutti i brani nella coda del lettore audio.
- **Libreria** — l'app legge i metadati di tutti i brani della libreria musicale.

Quando l'interruttore **Scansione in background** è attivo, il lettore di metadati continua a lavorare in background. Tieni presente che, se l'app consuma molta energia durante la riproduzione audio, il sistema operativo iOS potrebbe sospenderla.

Quindi, se hai una grande collezione musicale, è consigliabile usare la versione desktop dell'applicazione per la sincronizzazione dei metadati. Poi puoi usare la funzione Backup e ripristino nelle impostazioni dell'app per trasferire la libreria sincronizzata dal desktop al dispositivo mobile.

Quando l'opzione **Normalizzare la codifica dei metadati** è abilitata, l'app normalizza automaticamente la codifica dei metadati di tutti i brani della libreria musicale. Questo risolve i problemi di codifica dei tag audio danneggiata (per esempio dopo aver modificato i file su un PC Windows) ed evita che nelle informazioni delle tracce compaiano caratteri errati.

L'azione **Ricaricare i metadati** contrassegna ogni file della tua libreria musicale come privo di metadati, facendo sì che il lettore di metadati aggiorni ogni record.

Tocca **Avviare la scansione dei metadati** per avviare manualmente il lettore. L'avanzamento dell'operazione viene mostrato sotto.

### Scansione dell'archiviazione cloud

La sincronizzazione automatica della musica online ti permette di aggiungere automaticamente alla libreria musicale le tracce dei servizi cloud connessi. Per attivare questa funzione, vai su Impostazioni → Libreria → Scansione dell'archiviazione cloud e seleziona **Cartelle cloud**.

Con questa opzione abilitata, l'applicazione analizza tutte le cartelle selezionate, individua i file audio supportati e li integra senza problemi nella tua libreria. Puoi avviare o interrompere la scansione toccando **Avviare scansione** o **Interrompere la scansione**.

La sincronizzazione della musica online funziona solo quando l'app è in primo piano, quindi sincronizzare una libreria grande può richiedere un po' di tempo. Per velocizzare il processo, lascia l'app aperta, collegala a una fonte di alimentazione e abilita Finestra → Impedire il blocco dello schermo nelle impostazioni dell'applicazione.

In alternativa, puoi eseguire la sincronizzazione della musica online sulla versione desktop dell'app e trasferire la libreria musicale alla versione iOS usando la funzione Backup e ripristino.

Puoi anche impostare con quale frequenza analizzare le cartelle cloud con **Intervallo di scansione**. Se imposti l'intervallo su Immediatamente, la sincronizzazione online partirà ogni volta che apri l'applicazione.

### Sincronizzazione Offline

Le cartelle offline sincronizzate si configurano in Impostazioni → Gestore file, mentre le cartelle locali vengono analizzate in Impostazioni → Libreria → Scansione dell'archiviazione locale.

#### Cartelle offline sincronizzate

Quando rendi disponibile offline una cartella cloud (tramite il menu Altre azioni), questa compare nella sezione File locali → Cartelle offline. L'app scarica il suo contenuto sul tuo dispositivo. Se modifichi la cartella nel cloud, per esempio aggiungendo, rimuovendo o aggiornando file, l'app rileva le modifiche e aggiorna automaticamente la copia locale.

In questa schermata puoi avviare manualmente la sincronizzazione delle cartelle offline, mostrare la cartella offline nella cartella che la contiene e disattivare la modalità offline per la cartella. Disattivando la modalità offline, tutte le copie locali dei file vengono rimosse dal tuo dispositivo.

#### Intervallo di sincronizzazione delle cartelle offline

Puoi impostare l'intervallo di tempo con cui l'app deve controllare le modifiche nelle cartelle offline.

#### Scansione delle cartelle locali

Tocca **Avviare scansione** per analizzare tutte le cartelle locali nella directory Documenti dell'applicazione alla ricerca di file audio supportati. Tutti questi file locali vengono aggiunti automaticamente alla tua libreria musicale. I file locali che si trovano sul tuo dispositivo ma fuori da questa applicazione devono essere aggiunti manualmente alla libreria musicale, perché l'app non ha accesso ai file al di fuori della directory Documenti dell'applicazione a causa delle restrizioni di sicurezza di iOS / macOS.

#### Importante

È consigliabile avviare periodicamente la sincronizzazione della musica offline per mantenere la tua libreria musicale aggiornata con i tuoi file locali.

### Personalizzazione

In questa sezione puoi configurare lo stile della schermata della libreria musicale secondo le tue preferenze. Sono disponibili due opzioni: Menu semplice e Menu a schede. Puoi anche abilitare o disabilitare la visualizzazione delle copertine degli album nelle schermate dei dettagli dell'album.

### Copertine degli album

Qui puoi configurare come l'applicazione carica e archivia le copertine degli album.

- **Tipo di rete** — scegli Wi-Fi o Wi-Fi e dati cellulari per il download delle copertine.
- **Caricare copertine degli album per file online** — se abilitato, vengono caricate le copertine incorporate dei file archiviati nel cloud. Questo può consumare dati di rete aggiuntivi.
- **Cercare nella cartella** — se abilitato e una traccia non ha una copertina incorporata, l'app cerca immagini JPEG o PNG nella stessa cartella e le usa come copertina dell'album.
- **Qualità** — scegli la qualità delle copertine degli album archiviate sul tuo dispositivo.
- **Mostrare nella cartella** — apri la cartella in cui sono memorizzate nella cache le copertine degli album, per gestirle o farne il backup.
- **Eliminare tutto** — elimina le copertine degli album memorizzate nella cache per liberare spazio e costringere l'app a ricaricarle quando servono.

Per impostazione predefinita, l'app cerca le copertine incorporate nelle tue tracce e le mostra se disponibili. Se non ci sono copertine incorporate e l'opzione **Cercare nella cartella** è abilitata, l'app cerca immagini JPEG o PNG nella cartella che contiene le tracce e le usa come copertina per tutte le tracce di quella cartella.

### Playlist

Puoi abilitare l'opzione per aggiungere lo stesso brano due volte a una playlist. Per impostazione predefinita questa opzione è disattivata.

### Recenti

Puoi gestire l'elenco dei brani riprodotti di recente.

- **Eliminare elenco** — elimina l'intero elenco dei brani riprodotti di recente.
- **Numero di elementi nella lista** — imposta il numero di elementi che appaiono nell'elenco.
- **Esportare elenco** — esporta l'elenco dei brani riprodotti di recente in M3U, CSV o TXT. Le istruzioni dettagliate sono disponibili [qui](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Preferiti

Puoi gestire l'elenco dei tuoi brani preferiti.

- **Modifica simultanea** — se abilitata, aggiungendo un brano ai preferiti questo viene aggiunto contemporaneamente sia nella libreria musicale sia nella sezione dei file.
- **Eliminare elenco** — elimina l'intero elenco dei brani preferiti.
- **Esportare elenco** — come per i Recenti, esporta l'elenco dei preferiti in M3U, CSV o TXT.

### Eliminare la libreria

Questa azione cancella il database della libreria musicale, ma lascia intatti i tuoi file musicali nell'archiviazione.

### Elementi per pagina

Per impostazione predefinita, l'applicazione usa la paginazione per ridurre i tempi di caricamento dei contenuti e mantenere reattive le librerie grandi. Tuttavia, puoi disabilitare questa opzione e lasciare che l'applicazione carichi tutti i dati disponibili in una volta. Per farlo, apri le impostazioni dell'applicazione, scorri fino a Personalizzazione → Elementi per pagina e scegli Tutti gli elementi.
