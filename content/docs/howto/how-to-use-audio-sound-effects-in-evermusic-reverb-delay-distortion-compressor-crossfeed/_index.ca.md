---
title: "Com utilitzar els efectes de so d'Evermusic: reverberació, retard, distorsió, compressor, crossfeed i normalització del volum"
date: 2026-07-05
description: "Una guia completa dels efectes d'àudio en temps real d'Evermusic a l'iPhone, l'iPad i el Mac. Apreneu què fan la reverberació, el retard, la distorsió, el compressor, el crossfeed i la normalització del volum, com estan construïts i com activar, preajustar i afinar cadascun."
keywords: ["efectes d'àudio Evermusic", "efectes de so reproductor de música iPhone", "reverberació reproductor de música iOS", "efecte de retard i eco iPhone", "efecte d'àudio distorsió iOS", "compressor reproductor de música iPhone", "crossfeed auriculars iOS", "normalització de volum iPhone", "normalització de sonoritat reproductor de música", "EBU R128 iOS", "com afegir reverberació a la música iPhone", "efectes d'àudio reproductor de música iOS 2026", "efectes DSP reproductor de música iPhone"]
tags: ["Evermusic", "Efectes d'àudio", "Com fer-ho", "Reverberació", "Retard", "Distorsió", "Compressor", "Crossfeed", "Normalització del volum", "EBU R128", "Equalitzador", "Auriculars"]
readingTime: 8
---

{{< ls-author-byline >}}

**En resum:** Evermusic inclou sis efectes d'àudio en temps real: **Normalització del volum, Compressor, Reverb, Crossfeed, Delay i Distortion**. Obriu-los des del menú **⋯ (Més) > Efectes d’àudio** del reproductor, o des de **Configuració > Reproductor d'àudio > Efectes d’àudio**. Toqueu un efecte, poseu-ne l'interruptor en **ACTIVAT** (a dalt a la dreta), trieu un **preajust** i, opcionalment, obriu el **mode avançat** per afinar els controls lliscants. Cada efecte funciona de manera independent i s'aplica en temps real a tot el que reproduïu: fitxers locals, transmissions al núvol i ràdio per internet, sense recodificar.

## Què són els efectes d'àudio d'Evermusic?

Els efectes d'àudio canvien el caràcter del vostre so mentre sona. Evermusic els executa com a **nodes de processament natius i en temps real** dins del seu motor de reproducció, de manera que s'apliquen a totes les fonts (fitxers locals, discs al núvol, servidors multimèdia i ràdio per internet) sense modificar ni recodificar mai els vostres fitxers. Desactiveu un efecte i el so original torna a l'instant.

Hi ha sis efectes, i cadascun és **independent**: no hi ha cap interruptor mestre únic, així que en podeu executar un, uns quants o tots alhora:

1. **Normalització del volum**: manté cada pista a una sonoritat constant.
2. **Compressor**: iguala les parts fortes i fluixes dins d'una pista.
3. **Reverb** (reverberació): afegeix sensació d'espai, des d'una sala petita fins a una catedral.
4. **Crossfeed**: fa que els auriculars sonin més com altaveus reals.
5. **Delay** (retard): afegeix un eco, des d'un rebot ràpid fins a una cua ambiental llarga.
6. **Distortion** (distorsió): afegeix aspresa i caràcter lo-fi, per divertir-se.

La normalització del volum i el compressor tenen a veure amb la **coherència i la claredat**. La reverberació, el retard i la distorsió són **efectes creatius**. El crossfeed és una eina de **comoditat per als auriculars**. Junts converteixen Evermusic en un petit estudi a la butxaca.

## Com obrir els efectes d'àudio

Hi ha dues maneres d'arribar a la pantalla d'efectes d'àudio.

**Des del reproductor (la més ràpida):**

1. Obriu la pantalla **En reproducció / reproductor**.
2. Toqueu el botó **⋯ (Més)**.
3. Toqueu **Efectes d’àudio**.

**Des de la configuració:**

1. Aneu a la pestanya **Configuració**.
2. Toqueu **Reproductor d'àudio**.
3. Toqueu **Efectes d’àudio**.

Sigui com sigui, arribeu a la llista d'**Efectes d’àudio**, que mostra els sis efectes en aquest ordre: **Normalització del volum, Compressor, Reverb, Crossfeed, Delay, Distortion**. Toqueu-ne qualsevol per obrir-ne l'editor.

## Com funciona l'editor de cada efecte

Cada editor d'efectes segueix el mateix patró senzill, de manera que quan n'apreneu un els coneixeu tots:

- **Interruptor d'activació (a dalt a la dreta).** Posa l'efecte en **ACTIVAT** o **DESACTIVAT**. Cada efecte està desactivat per defecte. Quan està desactivat, els controls apareixen atenuats.
- **Commutador Simple / Avançat (a dalt a la dreta).** El mode *Simple* només mostra una llista de preajustos amb descripcions en llenguatge planer: la manera més fàcil d'aconseguir un bon so amb un sol toc. El mode *Avançat* afegeix controls lliscants d'afinació.
- **Selector de preajustos.** Una fila de "bombolles" de preajustos en vertical, o una columna de preajustos en horitzontal. Trieu un punt de partida i després ajusteu-lo si voleu.
- **Controls lliscants (mode avançat).** Cada control mostra el seu valor actual i té un petit botó de **restabliment** (una fletxa circular) per tornar-lo al valor per defecte. Ajustar qualsevol control passa l'efecte a un estat **Manual**, així sempre sabeu quan us heu allunyat d'un preajust.

Els canvis es desen automàticament. A continuació, què fa cada efecte i com configurar-lo.

## Normalització del volum

**Què fa:** Algunes cançons estan masteritzades més fortes que altres, així que sempre acabeu tocant el volum. La normalització del volum mesura la sonoritat percebuda real de cada pista i la anivella suaument cap a un objectiu constant, de manera que tot sona aproximadament al mateix volum. Utilitza l'estàndard de sonoritat de nivell professional **EBU R128** (ITU-R BS.1770), funciona en temps real amb qualsevol font i, a diferència de ReplayGain, no necessita **cap etiqueta de sonoritat als vostres fitxers** i mai no altera l'àudio.

**Preajustos:** Light, Standard, Strong i Night.

**Controls avançats:**

- **Target loudness** (sonoritat objectiu): la sonoritat cap a la qual s'anivella cada pista, mostrada en LUFS. Més alta (per exemple, −14 LUFS) fa que tot soni més fort en general; més baixa (−23 LUFS) és més tranquil·la i calmada.
- **Max boost** (guany màxim): limita quant es pot amplificar una pista fluixa, en dB. Els valors més alts acosten els enregistraments suaus a l'objectiu.

**Com utilitzar-la:** Activeu-la i trieu **Standard** per a una sonoritat estil transmissió, o **Night** per escoltar de manera constant i tranquil·la al vespre. Perfecta per a llistes aleatòries que barregen enregistraments antics i nous.

## Compressor

**Què fa:** Dins d'una sola cançó, les parts fluixes poden ser massa suaus i les fortes massa altes. El compressor les acosta perquè tota la pista sigui fàcil de sentir: al cotxe, corrent o en qualsevol lloc sorollós. És un processador de dinàmica complet basat en l'`AUDynamicsProcessor` d'Apple.

**Preajustos:** Transparent, Soft, Standard, Heavy, Voice / Podcast, Old Recordings, Late Night, Movie Dialog, Streaming Match i Maximum Loudness.

**Controls avançats (set controls lliscants):**

- **Threshold** (llindar): el nivell on comença la compressió. Més baix, més comprimeix.
- **Headroom** (marge): espai per sobre del llindar abans que s'activi la limitació dura.
- **Expansion ratio** (ràtio d'expansió): com de fort s'abaixen els sons molt fluixos (com el soroll de fons).
- **Expansion threshold** (llindar d'expansió): el nivell per sota del qual comença aquesta obertura de porta.
- **Attack** (atac): com de ràpid reacciona l'efecte a un pic fort sobtat.
- **Release** (alliberament): com de ràpid deixa anar després que passi la part forta.
- **Master gain** (guany mestre): increment de compensació final aplicat després del processament.

**Com utilitzar-lo:** Per a la majoria d'escoltes, activeu-lo i trieu **Standard**. Trieu **Voice / Podcast** o **Movie Dialog** per a contingut parlat, **Late Night** per escoltar tranquil·lament, o **Maximum Loudness** per al resultat més fort i uniforme.

## Reverb (reverberació)

**Què fa:** Fa que la música soni com si es reproduís en un espai real, amb una cua natural d'eco, des d'una sala íntima fins a una gran sala o catedral. Basada en l'`AVAudioUnitReverb` d'Apple.

**Preajustos (13):** Small Room, Medium Room, Large Room, Medium Hall, Large Hall, Plate, Medium Chamber, Large Chamber, Cathedral, i diverses variacions de sales i cambres.

**Control avançat:**

- **Mix** (mescla): quanta reverberació s'hi barreja, des del 0% (sec, so original) fins al 100% (plenament dins de l'espai triat).

**Com utilitzar-la:** Activeu-la, trieu un espai (per exemple, **Medium Hall** per a una sensació càlida i espaiosa) i mantingueu el **Mix** moderat: una mica ja fa molt. Feu-la servir per donar aire a enregistraments amb micròfon de prop o "secs".

## Crossfeed

**Què fa:** Amb auriculars, els canals esquerre i dret queden completament separats, cosa que pot fer que la música sembli encaixonada dins del cap, especialment en mescles estèreo antigues amb panoramitzat extrem. El crossfeed barreja una petita quantitat filtrada de cada canal amb l'altre, tal com les orelles senten de manera natural els altaveus en una sala, així el so sembla més natural i menys cansat en escoltes llargues. Està construït sobre el conegut algorisme **Bauer stereophonic-to-binaural (bs2b)**.

**Preajustos (6):** Subtle, Chu Moy, Strong, Jan Meier, Speaker-like i Vintage Stereo.

**Controls avançats:**

- **Cutoff** (freqüència de tall): on comença a atenuar-se la barreja entre canals. Els valors més baixos donen un efecte més càlid i pronunciat.
- **Feed level** (nivell d'aportació): quant d'un canal es barreja amb l'altre. Els valors més alts sonen més com altaveus.

**Com utilitzar-lo:** És un efecte d'**auriculars**: deixeu-lo desactivat per als altaveus. Activeu-lo i proveu **Chu Moy** o **Jan Meier** (tots dos favorits dels audiòfils), o **Vintage Stereo** per a enregistraments dels anys 60 i 70 amb panoramitzat extrem.

## Delay (eco)

**Què fa:** Repeteix el so com un eco a les muntanyes. Una mica fa que la música sembli més plena; més deixa un eco clar i rítmic després de cada nota. Basat en l'`AVAudioUnitDelay` d'Apple.

**Preajustos (10):** Slapback, Doubler, Short Echo, Standard, Tape Echo, Bright Echo, Long Echo, Dub, Spacious i Ambient.

**Controls avançats:**

- **Delay time** (temps de retard): la pausa entre el so original i el seu eco. Curt és un rebot ràpid; llarg és una repetició clara.
- **Feedback** (retroalimentació): quantes vegades es repeteix l'eco abans d'esvair-se.
- **Tone** (to): filtra la brillantor de l'eco per a un so més càlid, tipus cinta.
- **Mix** (mescla): quant d'eco s'hi barreja.

**Com utilitzar-lo:** Activeu-lo i comenceu amb **Slapback** o **Tape Echo** per a una profunditat subtil, o **Ambient** i **Dub** per a cues llargues i espaioses.

## Distortion (distorsió)

**Què fa:** Fa que la música soni aspra i granulada, com un altaveu trencat o una transmissió lo-fi. És un efecte creatiu i per divertir-se, més que una eina de fidelitat, així que feu-lo servir amb moderació. Basat en l'`AVAudioUnitDistortion` d'Apple.

**Preajustos (22):** inclosos Bit Brush, Broken Speaker, Cellphone Concert, Radio Tower, Alien Chatter, Cosmic Interference i molts més.

**Controls avançats:**

- **Pre-gain** (preguany): com de fort empeny el senyal la distorsió. Més alt és més agressiu.
- **Mix** (mescla): quanta distorsió es barreja amb el so net.

**Com utilitzar-la:** Activeu-la, trieu un preajust de caràcter i mantingueu el **Mix** baix si no voleu un so molt trencat. Divertida en pistes electròniques i experimentals.

## Com estan construïts els efectes

Els efectes d'Evermusic s'executen dins d'una cadena de processament moderna d'**AVAudioEngine**. Cada efecte és un node d'àudio natiu col·locat a la ruta del senyal, i només està actiu quan l'activeu; en cas contrari, s'ometeix amb cost zero. La reverberació, el retard i la distorsió utilitzen les unitats d'àudio integrades d'Apple (`AVAudioUnitReverb`, `AVAudioUnitDelay`, `AVAudioUnitDistortion`); el compressor utilitza l'`AUDynamicsProcessor` d'Apple; el crossfeed és un node personalitzat basat en l'algorisme de codi obert **bs2b**; i la normalització del volum és un node de sonoritat **EBU R128** en temps real.

Com que els efectes formen part del mateix motor de reproducció:

- S'apliquen en **temps real** a tot el que reproduïu, incloses les transmissions al núvol i la ràdio en directe.
- **Mai no modifiquen ni recodifiquen** els vostres fitxers: desactiveu un efecte i el so original torna.
- **Recorden la vostra configuració** entre sessions, per a cada efecte.
- Es poden combinar lliurement, ja que cadascun és independent.

També funcionen juntament amb l'**equalitzador gràfic de 10 bandes** d'Evermusic i la seva **reproducció sense pauses**, així podeu modelar el to, anivellar la sonoritat i mantenir les transicions fluides tot alhora.

## Consells

- **Comenceu en mode Simple.** Trieu primer un preajust; només obriu el mode avançat quan vulgueu afinar.
- **Menys és més** per a la reverberació, el retard i la distorsió: mantingueu el Mix moderat per a resultats musicals.
- **El crossfeed és per a auriculars**, no per a altaveus.
- **La normalització del volum + el compressor** junts donen el resultat més constant i fàcil de sentir per a llistes barrejades i escoltes al cotxe.
- Cada control lliscant té un botó de **restabliment** si voleu tornar al valor per defecte.

## Preguntes freqüents

{{% ls-details title="Com afegeixo reverberació, retard o altres efectes a la meva música a Evermusic?" closed="true" %}}
Obriu el reproductor, toqueu el botó ⋯ (Més) i trieu Efectes d’àudio (o aneu a Configuració > Reproductor d'àudio > Efectes d’àudio). Toqueu l'efecte que vulgueu, poseu-ne l'interruptor en ACTIVAT a dalt a la dreta i trieu un preajust. Obriu el mode avançat per afinar els controls lliscants. L'efecte s'aplica immediatament al que estigui sonant.
{{% /ls-details %}}

{{% ls-details title="Quins efectes d'àudio té Evermusic?" closed="true" %}}
Sis efectes en temps real: Normalització del volum (anivellament de sonoritat EBU R128), Compressor (dinàmica), Reverb (espai i cua d'eco), Crossfeed (imatge natural amb auriculars), Delay (eco) i Distortion (aspresa lo-fi). Cadascun és independent i es pot fer servir sol o combinat.
{{% /ls-details %}}

{{% ls-details title="Els efectes canvien o malmeten els meus fitxers d'àudio?" closed="true" %}}
No. Tots els efectes s'apliquen en temps real només durant la reproducció. Mai no modifiquen ni recodifiquen els vostres fitxers. Desactiveu un efecte i el so original torna a l'instant.
{{% /ls-details %}}

{{% ls-details title="Puc utilitzar més d'un efecte alhora?" closed="true" %}}
Sí. Cada efecte és independent (no hi ha cap interruptor mestre), així que podeu activar qualsevol combinació. Per exemple, normalització del volum més compressor per a una escolta constant i còmoda, o reverberació més crossfeed amb auriculars.
{{% /ls-details %}}

{{% ls-details title="Què és el crossfeed i l'hauria de fer servir?" closed="true" %}}
El crossfeed barreja una petita quantitat filtrada de cada canal estèreo amb l'altre perquè els auriculars sonin més com altaveus reals, reduint la sensació "dins del cap" de les mescles amb panoramitzat extrem. És un efecte per a auriculars (deixeu-lo desactivat per als altaveus). Està construït sobre l'algorisme Bauer stereophonic-to-binaural (bs2b) i inclou preajustos com Chu Moy i Jan Meier.
{{% /ls-details %}}

{{% ls-details title="Què és la normalització del volum i en què es diferencia de ReplayGain?" closed="true" %}}
La normalització del volum manté cada pista a una sonoritat constant mesurant la sonoritat percebuda amb l'estàndard EBU R128 i anivellant cap a un objectiu. A diferència de ReplayGain, no necessita etiquetes de sonoritat als vostres fitxers i no altera l'àudio: funciona en directe amb qualsevol font, incloses les transmissions al núvol i la ràdio per internet. Preajustos: Light, Standard, Strong i Night.
{{% /ls-details %}}

{{% ls-details title="Quina diferència hi ha entre el mode Simple i l'Avançat?" closed="true" %}}
El mode Simple mostra una llista de preajustos amb descripcions planeres, així podeu aconseguir un bon so amb un sol toc. El mode Avançat afegeix els controls lliscants de paràmetres (per exemple, Mix per a Reverb, o els set controls de Compressor) per a un afinament precís. Commuteu entre tots dos amb el botó de mode a dalt a la dreta de cada editor d'efectes.
{{% /ls-details %}}

{{% ls-details title="Per què els controls de l'efecte estan atenuats?" closed="true" %}}
L'efecte està desactivat. Activeu l'interruptor de l'efecte a dalt a la dreta del seu editor per activar els controls. Cada efecte està desactivat per defecte.
{{% /ls-details %}}

{{% ls-details title="Els efectes funcionen amb la transmissió i CarPlay?" closed="true" %}}
Sí. Els efectes s'executen dins del motor de reproducció, així que s'apliquen a fitxers locals, discs al núvol, servidors multimèdia i ràdio per internet, i continuen funcionant durant la reproducció amb CarPlay.
{{% /ls-details %}}
