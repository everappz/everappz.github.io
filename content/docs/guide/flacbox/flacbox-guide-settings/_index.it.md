---
title: "Impostazioni"
date: 2020-02-01
description: "Esplora ogni impostazione in Flacbox — dalle preferenze di riproduzione, il motore audio FFmpeg / sistema, output audio Hi-Res, regolazioni dell'equalizzatore, correzione intonazione, durata buffer IO, sincronizzazione metadata, controllo playlist, trasferimenti file, widget Schermata Home, Apple CarPlay, personalizzazione UI, lingua, codice d'accesso, backup e ripristino, e aggiornamento Premium."
keywords: [
  "impostazioni Flacbox", "configurazione lettore audio", "aggiornamento premium Flacbox",
  "WiFi Drive", "sincronizzazione metadati", "equalizzatore", "velocità di riproduzione",
  "duplicati playlist", "impostazioni gestore file", "sincronizzazione musica offline",
  "editor tag audio", "modalità scura", "ripristina acquisti", "impostazioni backup",
  "impostazioni widget Flacbox", "impostazioni CarPlay Flacbox",
  "impostazioni FFmpeg Flacbox", "impostazioni sample rate Flacbox",
  "impostazioni correzione intonazione Flacbox", "IO buffer Flacbox",
  "codice accesso Flacbox", "lingua Flacbox", "personalizzazione Flacbox",
  "analitiche Flacbox"
]
tags: ["guida", "flacbox", "impostazioni"]
readingTime: 16
---


La schermata Impostazioni è il centro di controllo di Flacbox. Da qui puoi passare a Premium, scegliere il motore di riproduzione (Standard, Universale o Effetti sonori), gestire la tua libreria musicale, configurare il gestore file, personalizzare l'editor dei tag audio, abilitare i widget della Schermata Home e Apple CarPlay, eseguire il backup dei tuoi dati e accedere all'aiuto e alle informazioni legali. Le sezioni sono raggruppate sotto queste intestazioni: Acquisti e aggiornamenti, Preferenze dell'app, Aiuto, Feedback e altro, Note legali e privacy.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Schermata Principale Impostazioni Flacbox" image="/docs/guide/flacbox/img/settings-main.webp" >}}
{{< /cards >}}

## Aggiorna a Premium

Aggiorna l'applicazione alla versione Premium per rimuovere tutti i limiti. La versione gratuita dell'applicazione offre un acquisto in-app una tantum a vita e due opzioni di abbonamento (1 mese e 1 anno) per rimuovere tutte le restrizioni e passare a Premium.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Aggiorna a Premium" image="/docs/guide/flacbox/img/upgrade-to-premium.webp" >}}
{{< /cards >}}

**La Condivisione in famiglia** è abilitata per tutti gli acquisti e i piani, quindi puoi condividere la versione Premium con fino a cinque membri della tua famiglia senza costi aggiuntivi.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Seleziona un Piano Premium" image="/docs/guide/flacbox/img/select-premium-plan.webp" >}}
{{< /cards >}}

Puoi leggere di più sugli acquisti e sulla versione Premium qui: [Qual è la differenza tra Flacbox e Flacbox Premium](/docs/faq/flacbox/what-is-the-difference-between-flacbox-and-flacbox-premium/).

## Condivisione degli Acquisti tra iOS e Mac

Gli acquisti a vita e gli abbonamenti sono condivisi tra iOS e Mac, usando iCloud per sincronizzare queste informazioni. Se hai la versione Premium sul tuo dispositivo iOS, assicurati di avere installata l'ultima versione e che iCloud sia abilitato. Avvia l'app su iOS e aspetta un minuto affinché le informazioni sul tuo acquisto vengano caricate su iCloud.

Puoi anche provare a toccare il pulsante Ripristinare acquisti nelle impostazioni dell'app. Successivamente, installa l'ultima versione dell'app dall'App Store sul tuo Mac e avvia l'app. Assicurati di avere una connessione a Internet e di usare sul Mac lo stesso account iCloud e App Store che hai usato su iOS. Aspetta un minuto affinché l'app scarichi le informazioni sull'acquisto da iCloud: la versione Premium dovrebbe attivarsi automaticamente sul tuo Mac.

## Ripristinare gli Acquisti su un Nuovo Dispositivo

Per ripristinare il tuo acquisto su un nuovo dispositivo, usa il menu Acquisti → Ripristinare acquisti. Vedrai l'elenco dei tuoi acquisti. Se non li vedi tutti, verifica che il dispositivo sia connesso allo stesso Apple ID utilizzato per effettuare gli acquisti e assicurati che iCloud sia abilitato.

## Acquisti

Puoi ripristinare gli acquisti precedenti da questo menu. Se riscontri errori di attivazione, prova ad abilitare l'opzione Ripristinare acquisti all'avvio dell'app.

## Aggiornamento software

Tocca Aggiornamento software per verificare se è disponibile una versione più recente di Flacbox. L'app confronterà la versione installata con l'ultima versione presente sull'App Store e ti dirà se è consigliato un aggiornamento.

## Novità

Questo menu è disponibile dopo il rilascio di una nuova versione. Mostra un riepilogo delle modifiche e delle nuove funzionalità nell'aggiornamento più recente.

## Lettore audio

Questa sezione configura il lettore audio e il motore audio sottostante, inclusa la scelta del motore di riproduzione e le opzioni di uscita audio Hi-Res.

### Generale

Queste impostazioni riguardano gli aspetti fondamentali del lettore audio: coda di riproduzione, uscita audio e salvataggio della coda e della posizione di riproduzione.

- **Ripetere** — scegli come si comporta il lettore audio quando una traccia finisce:
  - **Tutti** — riproduce di nuovo tutte le tracce nella coda.
  - **Uno** — ripete solo la traccia corrente.
  - **Fermare** — mette in pausa la riproduzione quando la traccia corrente finisce.
  - **Disattivato** — lascia che la coda venga riprodotta senza ripetere.
- **Riproduzione casuale** — rendi casuale l'ordine delle tracce nella coda. Puoi impostarla su **Disattivato** o **Attivato**.
- **Motore di riproduzione** — scegli il motore audio usato per la riproduzione:
  - **Standard** — usa il decoder di sistema integrato (AVPlayer) con accelerazione hardware e un minore consumo della batteria. La correzione dell'intonazione e la frequenza di campionamento dell'uscita audio non sono disponibili.
  - **Universale** — usa FFmpeg per tutti i file audio, con supporto per un'ampia gamma di formati, la correzione dell'intonazione e la frequenza di campionamento dell'uscita audio.
  - **Effetti sonori** — usa il motore BASS™, aggiungendo effetti audio ed elaborazione digitale del segnale oltre alla correzione dell'intonazione e alla frequenza di campionamento dell'uscita audio.
- **Frequenza di campionamento dell'uscita audio** — regola la frequenza di campionamento dell'uscita audio per ottimizzare la qualità del suono, particolarmente utile con un DAC esterno. Valori disponibili: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** e **384 kHz**.
- **Numero di canali di uscita audio** — per sistemi audio multicanale con un DAC esterno, specifica il numero di canali: Mono, Stereo, Center / Left / Right, Center / Left / Right / Surround, ITU BS.775-1, 5.1 Surround e SDDS.
- **Durata del buffer IO preferita per l'uscita audio** — configura la durata del buffer di ingresso / uscita. Un valore tipico per ridurre al minimo la latenza durante la riproduzione di audio ad alta risoluzione è circa **5 millisecondi (0,005 secondi)**. Prova diverse durate sul tuo dispositivo per trovare il miglior equilibrio tra bassa latenza e riproduzione senza interruzioni.
- **Modalità di uscita audio (solo iOS)** — configura l'uscita audio mista in modo che l'audio di Flacbox si mescoli con quello di altre applicazioni. Le istruzioni dettagliate sono [qui](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Salvare la posizione di riproduzione** — salva e ripristina la posizione di riproduzione dei brani nella tua libreria musicale.
- **Salvare la coda di riproduzione** — salva la coda di riproduzione prima che tu chiuda l'app. Tocca il pulsante di riproduzione per ripristinare l'ultima coda salvata e riprendere da dove avevi interrotto.

Dopo aver abilitato sia **Salvare la posizione di riproduzione** sia **Salvare la coda di riproduzione**, apri qualsiasi cartella, album, artista o genere e vedrai il pulsante **Continuare la riproduzione** in cima allo schermo.

### Personalizzazione

La personalizzazione ti permette di modificare l'aspetto della schermata del lettore audio, cambiare i controlli disponibili nella schermata principale, nella schermata di blocco e nella barra di stato, e configurare i controlli per saltare nel tempo.

- **Stile della schermata del lettore audio** — configura la posizione degli elementi nella schermata del lettore audio.
- **Stile di scorrimento delle copertine degli album** — configura lo stile di scorrimento preferito per le copertine degli album.
- **Elementi aggiuntivi** — abilita elementi extra nella schermata del lettore audio. Informazioni sul formato audio mostra le informazioni audio della traccia in riproduzione sopra la copertina; Cursore del volume audio mostra il cursore dell'uscita audio sotto i controlli di riproduzione.
- **Azioni sulla schermata principale** — configura quali pulsanti sono visibili per impostazione predefinita nella schermata principale del lettore audio: modalità Ripetere e Riproduzione casuale, Traccia successiva, Traccia precedente, Saltare indietro nel tempo, Saltare in avanti nel tempo, Timer di sospensione, Google Chromecast, AirPlay e Bluetooth, Equalizzatore audio, Cercare, Segnalibri, Testi, Velocità, Aggiungere segnalibro, Aggiungere ai preferiti e altro.
- **Controlli di riproduzione sulla schermata di blocco** — scegli quali controlli appaiono sulla schermata di blocco. Valori possibili: Saltare indietro nel tempo, Saltare in avanti nel tempo, Aggiungere segnalibro, Aggiungere ai preferiti.
- **Saltare in avanti nel tempo** e **Saltare indietro nel tempo** — scegli l'intervallo di tempo per ciascun pulsante di salto.

### Caricamento file

Durante il caricamento dei file puoi cambiare il tipo di rete usato per caricare i brani. Opzioni disponibili: **Wi-Fi**, **Wi-Fi e dati cellulari**.

- **Tempo di pre-caricamento** — imposta l'intervallo di tempo del buffering. Aumentalo se hai una connessione di rete scarsa.
- **Utilizzare URL diretto** — se abilitato, viene usato un URL diretto per caricare il brano, se il server lo supporta. Questo può velocizzare il caricamento dei brani, ma può influire sulla stabilità della riproduzione.

### Equalizzatore audio

Configura l'equalizzatore audio a 10 bande, i preset e il preamplificatore. Puoi leggere di più sulla configurazione dell'equalizzatore audio [qui](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Velocità di riproduzione

Regola la velocità di riproduzione del lettore audio da **0,02× a 3,00×**. Tocca l'icona di configurazione nell'angolo in alto a destra per passare alla **modalità precisa** e fare regolazioni più fini.

### Correzione dell'intonazione

Cambia le impostazioni di correzione dell'intonazione usando i valori predefiniti, oppure passa alla **modalità precisa** toccando il pulsante nell'angolo in alto a destra. La correzione dell'intonazione è disponibile con i motori di riproduzione Universale ed Effetti sonori, con un intervallo da **-1000 a +1000**.

### Cache di riproduzione

I brani nella coda del lettore audio vengono scaricati automaticamente per garantire una riproduzione fluida. Se scarichi manualmente i file audio, puoi disattivare questa opzione per evitare duplicati. Qui puoi anche configurare la dimensione della cache del lettore audio.

### Timer di sospensione

Attiva un timer per fermare automaticamente la riproduzione dopo un periodo specificato. Tocca l'icona di configurazione nell'angolo in alto a destra per la **modalità precisa**, con una precisione al minuto.

## Libreria

Qui si trovano le impostazioni della tua libreria musicale: sincronizzazione automatica, lettura dei metadati, caricamento delle copertine degli album, playlist, recenti e preferiti.

### Scansione dei metadati

Quando aggiungi tracce alla libreria, entra in azione il **lettore di metadati**. Questo processo in background legge tutti i metadati delle tue tracce e le organizza per Artista, Album, Genere e Compositore. Puoi regolare la velocità di lettura dei metadati per caricare i dati più rapidamente (a costo di un maggiore consumo della batteria). Puoi anche disabilitare il lettore di metadati e visualizzare i nomi dei file al posto delle informazioni dei tag.

Il lettore di metadati **aggiorna i metadati solo nella tua libreria musicale** e non modifica i file archiviati nel tuo account cloud o nell'archiviazione locale. Per modificare i metadati nei file audio stessi, usa l'**editor dei tag** integrato tramite l'azione corrispondente nel menu delle opzioni.

Quando **Scansione in background** è attiva, il lettore continua a lavorare in background. Se l'app consuma troppa energia durante la riproduzione audio, iOS potrebbe sospenderla.

Se hai una grande collezione musicale, esegui la sincronizzazione dei metadati sulla versione desktop dell'applicazione e trasferisci la libreria musicale sincronizzata su iOS usando **Backup e ripristino**.

Quando **Normalizzare la codifica dei metadati** è abilitato, l'app normalizza automaticamente la codifica dei metadati di tutti i brani. Questo corregge le codifiche dei tag danneggiate (per esempio dopo aver modificato i file su un PC Windows) ed evita che nelle informazioni delle tracce compaiano caratteri errati.

**Ricaricare i metadati** contrassegna ogni file della tua libreria musicale come privo di metadati, e questo fa sì che il lettore di metadati aggiorni ogni record.

**Avviare la scansione dei metadati** avvia manualmente il lettore di metadati. L'avanzamento viene mostrato sotto l'azione.

### Scansione dell'archiviazione cloud

La sincronizzazione automatica della musica online aggiunge automaticamente alla libreria musicale le tracce dei servizi cloud connessi. Per abilitarla, apri **Impostazioni → Libreria → Scansione dell'archiviazione cloud** e seleziona **Cartelle cloud**.

Con questa opzione abilitata, l'applicazione analizza le cartelle selezionate, individua i file audio supportati e li aggiunge alla tua libreria. Avvia o interrompi la scansione con l'azione **Avviare scansione** / **Interrompere la scansione**.

La sincronizzazione online funziona solo quando l'app è in primo piano, quindi sincronizzare una libreria grande può richiedere un po' di tempo. Per velocizzare, tieni aperto Flacbox, collega il dispositivo all'alimentazione e abilita **Impostazioni → Finestra → Impedire il blocco dello schermo**.

In alternativa, esegui la sincronizzazione online sulla versione desktop dell'app e trasferisci il risultato su iOS usando **Backup e ripristino**.

Puoi anche scegliere con quale frequenza viene eseguita la scansione con **Intervallo di scansione**. Impostando l'intervallo su **Immediatamente**, la sincronizzazione parte ogni volta che apri l'applicazione.

### Scansione dell'archiviazione locale

Configura la scansione dell'archiviazione locale e la sincronizzazione della musica offline.

#### Cartelle offline sincronizzate

Quando contrassegni una cartella online sul tuo server cloud come disponibile offline (usando **Abilitare la modalità offline** nel menu **Altre azioni**), questa appare qui. Il contenuto della cartella viene scaricato in **File locali → Cartelle offline**. Quando la cartella online cambia (file aggiunti, rimossi o aggiornati), l'app controlla le modifiche e aggiorna la copia locale sul tuo dispositivo. L'elenco delle cartelle offline si trova in **Impostazioni → Gestore file → Cartelle offline sincronizzate**.

In questa schermata puoi avviare manualmente la sincronizzazione delle cartelle offline, mostrare la cartella offline nella cartella che la contiene e disattivare la modalità offline per la cartella. Disattivando la modalità offline, tutte le copie locali dei file vengono rimosse dal tuo dispositivo.

#### Intervallo di tempo

Scegli con quale frequenza l'app controlla le modifiche nelle cartelle offline. Questa opzione si trova in **Impostazioni → Gestore file → Intervallo di sincronizzazione delle cartelle offline**.

#### Scansione delle cartelle locali

Tocca **Avviare scansione** per cercare file audio supportati in tutte le cartelle locali della directory **Documenti** dell'applicazione. I file trovati vengono aggiunti automaticamente alla libreria musicale. I file che si trovano sul tuo dispositivo ma fuori dalla directory Documenti dell'applicazione devono essere aggiunti manualmente alla libreria musicale, perché l'app non può accedervi a causa delle restrizioni di sicurezza di iOS / macOS.

**Importante:** è consigliabile avviare periodicamente la sincronizzazione della musica offline per mantenere la tua libreria musicale aggiornata con i tuoi file locali.

### Personalizzazione

Configura lo stile della schermata della libreria musicale. Sono disponibili due opzioni: **Menu semplice** e **Menu a schede**. Puoi anche abilitare o disabilitare le copertine degli album nella schermata dei dettagli dell'album.

### Copertine degli album

Configura come l'applicazione carica e archivia le copertine degli album.

- **Tipo di rete** — scegli **Wi-Fi** o **Wi-Fi e dati cellulari** per il download delle copertine.
- **Caricare copertine degli album per file online** — se abilitato, vengono caricate le copertine incorporate dei file archiviati nel cloud. Questo può consumare dati di rete aggiuntivi.
- **Cercare nella cartella** — se abilitato e una traccia non ha una copertina incorporata, l'app cerca immagini JPEG o PNG nella stessa cartella e le usa come copertina dell'album.
- **Qualità** — seleziona la qualità delle copertine degli album archiviate sul tuo dispositivo.
- **Mostrare nella cartella** — apri la cartella in cui sono memorizzate nella cache le copertine degli album.
- **Eliminare tutto** — elimina le copertine degli album memorizzate nella cache per liberare spazio e costringere l'app a ricaricarle quando servono.

### Playlist

Abilita l'opzione per aggiungere lo stesso brano due volte a una playlist. Per impostazione predefinita questa opzione è disattivata.

### Recenti

Gestisci l'elenco dei brani riprodotti di recente.

- **Eliminare elenco** — elimina l'intero elenco dei brani riprodotti di recente.
- **Numero di elementi nella lista** — imposta il numero di elementi che appaiono nell'elenco.
- **Esportare elenco** — esporta l'elenco dei brani riprodotti di recente in formato M3U, CSV o TXT. Le istruzioni dettagliate sono disponibili [qui](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Preferiti

Gestisci l'elenco dei tuoi brani preferiti.

- **Modifica simultanea** — se abilitata, aggiungendo un brano ai preferiti questo viene aggiunto contemporaneamente sia nella libreria musicale sia nella sezione dei file.
- **Eliminare elenco** — elimina l'intero elenco dei brani preferiti.
- **Esportare elenco** — come per i Recenti, esporta i preferiti in formato M3U, CSV o TXT.

### Eliminare la libreria

Cancella il database della libreria musicale. I tuoi file musicali nell'archiviazione rimangono intatti.

## Codice di accesso

Attiva la schermata del codice di accesso per proteggere i dati della tua applicazione con un codice numerico di 4 cifre. Se è abilitato, ti verrà chiesto di inserire il codice ogni volta che avvii l'app. Combinalo con Face ID / Touch ID di iOS sul dispositivo per una protezione in più.

## Gestore file

La sezione Gestore file controlla come i file vengono trasferiti, archiviati e visualizzati in anteprima.

### Tipo di rete per i trasferimenti di file

Scegli la tua preferenza di rete per scaricare file sul tuo dispositivo.

### Limite di trasferimenti di file paralleli

Imposta il numero di thread di download paralleli. Un numero più alto velocizza i download, ma consuma più batteria.

### Attività di trasferimento file

Mostra le attività di caricamento e download attualmente attive.

### Trasferimenti in background

Permetti i download mentre l'app è in background. Se i trasferimenti in background consumano molta energia, iOS potrebbe sospendere l'app.

### Salvare i file scaricati in

Scegli la directory di download predefinita, oppure fai in modo che l'app te lo chieda ogni volta.

### Cartelle offline sincronizzate

Gestisci la sincronizzazione offline per le cartelle selezionate. Per abilitare la sincronizzazione offline, tocca il pulsante con i tre puntini accanto a una cartella e seleziona **Abilitare la modalità offline**. I nuovi file aggiunti alla cartella cloud vengono scaricati automaticamente sul tuo dispositivo. Leggi di più sulle modalità offline [qui](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Intervallo di sincronizzazione delle cartelle offline

Scegli con quale frequenza vengono sincronizzate le cartelle offline. **Immediatamente** avvia una sincronizzazione ogni volta che apri l'app.

### Mostrare tutte le estensioni dei nomi file

Mostra i nomi file completi, incluse le estensioni, nel gestore file.

### Modificare file online

Disabilita la modifica dei file online per passare alla modalità di sola lettura per i servizi cloud connessi ed evitare eliminazioni accidentali. Questa azione rimuove le operazioni di modifica dei file dall'interfaccia utente.

### All'apertura di file esterni in questa app

Specifica come l'app gestisce i file importati da altre applicazioni.

### Archiviazione delle miniature

Gestisci ed elimina le miniature dei file generate per liberare spazio di archiviazione.

### File temporanei

Svuota la cartella cache dell'applicazione per recuperare spazio di archiviazione.

## Editor dei tag audio

Configura l'editor dei tag audio integrato, utile per correggere in blocco problemi di artista / album / anno / genere / copertina nei file cloud e locali.

### Ridimensionamento della copertina dell'album

Scegli il metodo di ridimensionamento usato quando una copertina dell'album viene salvata nei tag audio.

### Aggiornare i file online

Se abilitato, l'applicazione aggiorna automaticamente i metadati di un file sul server cloud dopo che hai finito di modificarlo.

### Modificare file online

Scegli se l'applicazione deve eliminare la copia scaricata dopo aver finito di modificare un file online su un server cloud: **Eliminare sempre il file scaricato** o **Non eliminare il file scaricato**.

### Pulsanti sulla schermata principale

Scegli quali pulsanti sono visibili nella schermata principale dell'editor dei tag audio.

Per una modifica in blocco più approfondita su molti file contemporaneamente, installa la nostra app complementare **Evertag**.

## Widget

Abilita i widget in modo che l'app aggiorni i dati dei widget durante la riproduzione. Gli aggiornamenti dei widget richiedono energia aggiuntiva, quindi l'interruttore è disattivato per impostazione predefinita: abilitalo solo se usi davvero i widget nella Schermata Home o nella schermata di blocco.

Puoi aggiungere i widget di Flacbox tenendo premuto sulla Schermata Home o sulla schermata di blocco, toccando **+**, cercando **Flacbox** e scegliendo una dimensione del widget. I widget mostrano la copertina attuale, il titolo della traccia e l'artista, e con un tocco aprono direttamente il lettore a schermo intero. I widget funzionano anche su macOS nel Centro Notifiche.

## CarPlay

Modifica qui le impostazioni di CarPlay. Questo menu è disponibile anche all'interno dell'interfaccia CarPlay, così puoi regolare l'esperienza mentre guidi.

### Ordinare

Configura le opzioni di ordinamento per tutte le schermate CarPlay.

### Elementi per pagina

Scegli se l'app usa la paginazione sulla schermata CarPlay. La paginazione mantiene i menu reattivi con librerie grandi.

### Combinazione di colori

Seleziona la combinazione di colori per la schermata Home di CarPlay.

### Mostrare immagini

Disabilita le immagini sulla schermata CarPlay per ottimizzare la velocità di caricamento e ridurre l'uso di memoria con librerie grandi.

## Wi-Fi Drive

Attiva **Wi-Fi Drive** per trasferire file da un computer al tuo dispositivo usando un browser web desktop, il Finder o Esplora file. Istruzioni dettagliate su come usare Wi-Fi Drive sono disponibili [qui](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalizzazione

Personalizza l'interfaccia utente secondo le tue preferenze.

### Combinazione di colori

Scegli il tema dell'interfaccia utente e abilita la modalità scura. Quando è selezionato **Automatico**, l'applicazione segue le impostazioni di aspetto del dispositivo.

### Stile di sfondo

Modifica lo stile dello sfondo dell'applicazione. Attualmente l'unica opzione è **Copertina dell'album sfocata**, che usa la copertina della traccia in riproduzione come sfondo sfocato dell'app.

### Aspetto degli elementi nella lista

Regola come gli elementi vengono visualizzati nelle liste. È utile sugli schermi piccoli: puoi lasciare che l'app regoli automaticamente l'altezza delle righe in base al contenuto, oppure mostrare icone più piccole nelle celle per lasciare più spazio al testo.

### Elementi per pagina

Per impostazione predefinita l'applicazione usa la paginazione per velocizzare il caricamento dei contenuti. Puoi disabilitare la paginazione per caricare tutto in una volta.

### Stile schermo file locali

Cambia lo stile di presentazione della sezione **File locali**.

### Stile della schermata Libreria

Personalizza l'aspetto della schermata **Libreria**. Questa opzione si trova in **Impostazioni → Libreria → Personalizzazione**.

### Stile della schermata del lettore audio

Configura l'aspetto della schermata **Lettore audio**. Questa opzione si trova in **Impostazioni → Lettore audio → Personalizzazione**.

### Stile del menu contestuale

Scegli lo stile del menu contestuale mostrato quando tocchi il pulsante **Altre azioni**.

## Finestra

Configura le preferenze relative alla finestra.

### Nuova finestra

Apri una finestra aggiuntiva dell'applicazione per lavorare con più viste affiancate (disponibile sui dispositivi che supportano più finestre).

### Impedire il blocco dello schermo

Scegli se lo schermo deve rimanere attivo mentre usi l'applicazione. È utile durante la scansione di librerie grandi o lunghe sessioni di modifica dei tag.

## Accessibilità

Attiva la **Modalità testo** per nascondere tutte le immagini nell'interfaccia utente. La Modalità testo viene abilitata automaticamente quando VoiceOver è attivo ed è utile anche per configurazioni molto piccole o solo testuali.

## Lingua

Cambia la lingua dell'applicazione e sostituisci quella predefinita del sistema. La modifica si applica dopo aver chiuso completamente e riaperto Flacbox. Le localizzazioni attualmente supportate includono: afrikaans, akan, albanese, amarico, arabo, armeno, assamese, aymara, azerbaigiano, bambara, bengalese, basco, bielorusso, bosniaco, bulgaro, birmano, catalano, cebuano, cinese (semplificato), cinese (tradizionale), corso, croato, ceco, danese, divehi, dogri, olandese, inglese, esperanto, estone, ewe, filippino, finlandese, francese, galiziano, ganda, georgiano, tedesco, greco, guaraní, gujarati, creolo haitiano, hausa, hawaiano, ebraico, hindi, hmong, ungherese, islandese, igbo, ilocano, indonesiano, irlandese, italiano, giapponese, giavanese, kannada, kazako, khmer, kinyarwanda, coreano, krio, curdo, curdo sorani, kirghiso, lao, latino, lettone, lingala, lituano, lussemburghese, macedone, maithili, malgascio, malese, malayalam, maltese, maori, marathi, mizo, mongolo, nepalese, sotho del nord, norvegese bokmål, nyanja, odia, oromo, pashto, persiano, polacco, portoghese, punjabi, rumeno, russo, samoano, sanscrito, gaelico scozzese, serbo, shona, sindhi, singalese, slovacco, sloveno, somalo, sotho del sud, spagnolo, sundanese, swahili, svedese, tagico, tamil, tataro, telugu, thailandese, tsonga, turco, turkmeno, ucraino, urdu, uiguro, uzbeco, vietnamita, gallese, xhosa, yiddish, yoruba, zulu.

## Backup e ripristino

Usa questa funzione per eseguire il backup di tutti i dati dell'applicazione o per trasferirli su un altro dispositivo. Puoi scegliere cosa includere:

- **Database** — tutte le tue tracce nella libreria musicale, incluse le playlist. Le tracce offline non sono incluse, per mantenere gestibili le dimensioni del file di backup.
- **Copertine degli album** — tutte le copertine degli album memorizzate nella cache.
- **Impostazioni** — tutte le impostazioni dell'applicazione.

Tocca **Eseguire il backup dei dati dell'applicazione** per avviare il backup. I dati dell'applicazione vengono scritti in un unico file che potrai usare in seguito per ripristinare lo stato dell'applicazione su un nuovo dispositivo o dopo averla reinstallata.

Per ripristinare i dati dell'applicazione su un nuovo dispositivo, sposta il file di backup sul nuovo dispositivo usando un servizio cloud connesso o iCloud e aprilo sul nuovo dispositivo.

Istruzioni dettagliate passo dopo passo: [Come trasferire la tua libreria musicale tra dispositivi: guida passo dopo passo](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Guida dell'utente

Accedi alla guida dell'applicazione per ricevere assistenza e indicazioni su come usare l'app in modo efficace.

## Domande frequenti

Trova le risposte alle domande più comuni nella sezione FAQ.

## Inviare feedback

Hai un feedback o hai bisogno di assistenza? Invia il tuo feedback al nostro team di supporto direttamente dall'app.

## Condividere questa app

Condividi l'applicazione con i tuoi amici per farla conoscere.

## Scopri altre app

Esplora le altre app di Everappz.

## Termini e condizioni

Descrive i termini e le condizioni per l'utilizzo dell'applicazione. Leggili prima di usare l'applicazione.

## Informativa sulla privacy

Visita la pagina dell'informativa sulla privacy per capire come gestiamo i dati. Leggila prima di usare l'applicazione.

## Analisi e raccolta dati

Controlla quali servizi sono abilitati per l'analisi e la raccolta dei dati e disattiva quelli che non vuoi.

## Avvisi legali

Contiene informazioni su ogni libreria utilizzata nell'applicazione, insieme al numero di versione dell'app e alle informazioni sulla build.
