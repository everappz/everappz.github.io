---
title: "Como utilizar efeitos sonoros e DSP no Flacbox: Compressor, Freeverb, Crossfeed, Echo, normalização de volume e muito mais"
date: 2026-07-24
description: "O guia completo do áudio do Flacbox no iPhone, iPad e Mac. Saiba como funciona o motor BASS, que formatos extra reproduz (incluindo música MOD e de tracker e DSD) e exatamente o que cada efeito, cada slider e cada predefinição faz ao seu som, além do equalizador de 10 bandas e da cadeia DSP personalizada."
keywords: ["efeitos de áudio Flacbox", "predefinições do Flacbox explicadas", "motor BASS do Flacbox", "biblioteca de áudio BASS iOS", "leitor de música MOD iPhone", "leitor de música tracker iOS", "reproduzir MOD XM IT S3M iPhone", "leitor DSD iOS", "leitor FLAC iPhone", "leitor de música lossless iOS", "predefinições de equalizador Flacbox", "equalizador de 10 bandas iPhone", "normalização de volume iPhone", "EBU R128 iOS", "normalização de loudness leitor de música", "crossfeed auscultadores iOS", "bs2b crossfeed", "predefinições de compressor leitor de música", "reverb freeverb iOS", "echo delay leitor de música", "cadeia DSP leitor de música", "reforço de graves iPhone", "como adicionar efeitos à música Flacbox", "melhores definições de equalizador iPhone"]
tags: ["Flacbox", "Efeitos de áudio", "Como fazer", "BASS", "Equalizador", "Reforço de graves", "Compressor", "Freeverb", "Crossfeed", "Echo", "Normalização de volume", "EBU R128", "Música MOD", "Música tracker", "DSD", "FLAC", "DSP", "Auscultadores", "Predefinições"]
readingTime: 30
---

{{< ls-author-byline >}}

{{< ls-full-width-tables >}}

**Resposta curta:** No Flacbox escolhe um **Motor de reprodução** em **Definições > Leitor de áudio > Geral**: **Padrão** (o motor de sistema da Apple), **Universal** (o motor FFmpeg) ou **Efeitos sonoros** (o **motor BASS™**). O motor que escolher decide que formatos de ficheiro são reproduzidos, por isso a escolha é importante. O motor **Efeitos sonoros** reproduz formatos extra que a maioria das apps de iPhone ignora (FLAC, DSD, WavPack, APE, Musepack, TrueAudio, Opus e antigas **músicas MOD e de tracker** como MOD, XM, IT e S3M), e é o único motor que alimenta os efeitos de áudio e a cadeia DSP: **Normalização de volume**, **Compressor**, **Freeverb**, **Auto Wah**, **Phaser**, **Flanger**, **Echo**, **Chorus**, **Distortion**, **Rotate**, **Crossfeed** e uma **cadeia DSP** montada por si. Portanto, para utilizar os efeitos deste guia, defina primeiro o Motor de reprodução como **Efeitos sonoros**. O **equalizador de 10 bandas** funciona com todos os motores. Cada ferramenta tem **predefinições** prontas. Abra-as em **Definições > Leitor de áudio** (Efeitos de áudio, Equalizador de áudio, Processamento de sinais), ou toque no botão **⋯ (Mais)** no leitor e escolha **Efeitos de áudio**. Nada do que fizer aqui altera os seus ficheiros.

> As explicações de sliders e predefinições abaixo são as mesmas descrições curtas que o Flacbox mostra dentro da app, misturadas com um pouco de contexto extra para que tenha o panorama completo antes de tocar.

## Como ler este guia

Todas as ferramentas funcionam da mesma maneira:

1. **Ligue-a.** Cada efeito tem o seu próprio botão de ligar/desligar. Todos começam desligados. Pode ligar quantos quiser ao mesmo tempo.
2. **Escolha uma predefinição.** Uma predefinição é um ajuste pronto. Toque numa e o som muda imediatamente. Este guia indica o que faz **cada** predefinição.
3. **Ajuste fino (opcional).** Abra os sliders para ajustar manualmente. Assim que move um slider, o efeito mostra **Manual**, para que saiba que saiu da predefinição. Cada slider tem um botão de reposição.

Nada é guardado nos seus ficheiros. Estes são efeitos em tempo real. Desligue um efeito e o som original volta imediatamente.

## Escolha o seu motor de reprodução (o motor Efeitos sonoros tem os efeitos)

O Flacbox não mistura motores. Escolha **um** em **Definições > Leitor de áudio > Geral > Motor de reprodução**, e o motor escolhido decide que formatos de ficheiro pode reproduzir e se os efeitos estão disponíveis. Há três opções, mostradas na app com estes nomes exatos:

1. **Padrão.** O motor de sistema integrado da Apple. Utiliza descodificação por hardware para um menor consumo de bateria.
2. **Universal.** O motor FFmpeg, que abre uma gama muito ampla de formatos.
3. **Efeitos sonoros.** O **motor BASS™**. Reproduz ficheiros lossless e de alta resolução com total precisão, acrescenta música de módulo (tracker) e alimenta todos os efeitos e a cadeia DSP deste guia.

Como cada motor suporta o seu próprio conjunto de formatos, os ficheiros que pode reproduzir mudam consoante o motor que selecionar. Mais importante ainda, os efeitos e a cadeia DSP funcionam **apenas** com o motor **Efeitos sonoros**, por isso escolha-o primeiro se os quiser utilizar. O equalizador funciona com os três motores.

O motor Efeitos sonoros é construído sobre o **BASS™**, uma biblioteca de áudio profissional da Un4seen Developments. Pode ler mais sobre ela na sua página inicial em [un4seen.com](https://www.un4seen.com/).

## Formatos de música: o que o motor Efeitos sonoros (BASS™) acrescenta (incluindo música MOD e de tracker)

Com o motor **Efeitos sonoros (BASS™)** selecionado, o Flacbox reproduz os formatos especializados abaixo, além dos comuns do dia a dia. O mais especial é a **música de módulo**, também chamada **música de tracker**. Um ficheiro de módulo não é uma gravação normal. Contém pequenos sons de instrumentos mais uma «partitura» que diz como tocá-los, e o Flacbox reconstrói a música em tempo real a partir dessa partitura, da forma como esses ficheiros foram feitos para ser tocados. Os leitores normais não conseguem fazer isto.

| Tipo de música | Formatos | Bom saber |
|---|---|---|
| **Música de módulo / tracker** | MOD, XM, IT, S3M, MTM, UMX, MO3 | Reconstruída em tempo real pelo leitor de módulos BASS™. Ótima para chiptunes e antigas músicas de demoscene ou Amiga. |
| **Lossless moderno** | FLAC | Qualidade total, mais pequeno que WAV. |
| **Outro lossless** | WavPack (WV), Monkey's Audio (APE), TrueAudio (TTA), Musepack (MPC) | Tipos lossless menos comuns, todos suportados. |
| **DSD de alta resolução** | DSF, DFF | Reproduz em hardware normal através de DSD sobre PCM. |
| **Lossy moderno** | Opus, Ogg Vorbis, MP3 | Os tipos habituais de streaming e download. |

O motor Efeitos sonoros também reproduz os formatos Apple habituais (AAC, ALAC, M4A, WAV, AIFF) e transmissões em direto, por isso os efeitos e o equalizador também funcionam nesses.

**Porque é que isto o ajuda:** se tem uma mistura de álbuns FLAC, ficheiros DSD de alta resolução e uma pasta de antigas músicas de tracker MOD ou XM, o Flacbox reproduz todos, e o equalizador e os efeitos funcionam em cada um deles.

## Os três menus que vai utilizar

O Flacbox guarda as suas ferramentas de som em três sítios, todos dentro das definições do leitor de áudio. Primeiro, certifique-se de que o seu **Motor de reprodução** está definido como **Efeitos sonoros** (Definições > Leitor de áudio > Geral > Motor de reprodução), porque os efeitos e a cadeia DSP só estão disponíveis com esse motor (o equalizador funciona com qualquer motor).

- **Efeitos de áudio** (o rack de efeitos): abra o leitor, toque em **⋯ (Mais)**, toque em **Efeitos de áudio**. Ou vá a **Definições > Leitor de áudio > Efeitos de áudio**.
- **Equalizador de áudio** (10 bandas e predefinições): **Definições > Leitor de áudio > Equalizador de áudio**.
- **Processamento de sinais** (a sua própria cadeia DSP): **Definições > Leitor de áudio > Processamento de sinais**.

Também pode definir a **taxa de amostragem de saída**, os **canais** e o **tamanho do buffer** em **Definições > Leitor de áudio > Geral**.

## O equalizador de 10 bandas

**O que faz:** Muda o timbre da música, dos graves profundos aos agudos brilhantes. Esta é a melhor ferramenta para um **reforço de graves** limpo ou para agudos mais brilhantes e nítidos. Pense nele como dez botões de volume, cada um para uma gama diferente do som. Aumente uma banda para trazer essa parte para a frente, diminua-a para a recuar. Pequenas alterações de alguns dB costumam soar melhor, e funciona em tudo o que reproduzir.

**Como funciona:** Dez sliders em **32, 64, 125, 250, 500 Hz e 1, 2, 4, 8, 16 kHz**. Cada um vai de **-12 dB (corte)** a **+12 dB (reforço)**. Há também um **Pré-amplificador** de **-24 a +24 dB** para o nível geral. Pode guardar as suas próprias predefinições e **exportá-las ou importá-las** entre dispositivos.

**O que faz cada predefinição integrada (22 predefinições):**

| Predefinição | O que faz ao seu som |
|---|---|
| **Flat** | Sem alterações. Todas as bandas a zero. Um ponto de partida limpo. |
| **Acoustic** | Graves quentes e agudos nítidos e presentes. Faz com que guitarras acústicas e vozes soem naturais e vivas. |
| **Bass Booster** | Forte elevação nos graves, médios e agudos intactos. Mais impacto e peso. |
| **Bass Reducer** | Corta os graves. Útil para salas com muita ressonância, auscultadores baratos ou faixas pesadas. |
| **Treble Booster** | Eleva apenas os agudos. Acrescenta brilho e ar, mais detalhe. |
| **Treble Reducer** | Suaviza os agudos. Doma gravações ásperas ou estridentes. |
| **Classical** | Graves cheios e agudos suaves com uma leve queda nos médios. Suave e espaçoso para música orquestral. |
| **Dance** | Graves fortes e agudos brilhantes com médios rebaixados. Enérgico e com impacto para faixas de discoteca. |
| **Deep** | Graves quentes e densos com agudos mais suaves. Um som acolhedor e descontraído. |
| **Electronic** | Graves fortes e agudos brilhantes para sintetizadores e batidas. Amplo e moderno. |
| **Hip-Hop** | Graves pesados e agudos nítidos com médios controlados. Encorpado e com impacto. |
| **Jazz** | Quente e suave, com uma pequena queda nos médios. Fácil e natural para jazz acústico. |
| **Latin** | Graves e agudos reforçados com médios limpos. Brilhante e vivo. |
| **Loudness** | Reforça fortemente graves e agudos (uma curva em «sorriso»). Soa mais cheio a volume baixo. |
| **Lounge** | Médios à frente com extremos suaves. Descontraído e favorável às vozes. |
| **Piano** | Médios e agudos nítidos para que as notas de piano soem com clareza. |
| **Pop** | Médios elevados para vocais, com graves e agudos recuados. As vozes ficam à frente. |
| **R&B** | Calor de médios-graves muito forte e agudos nítidos. Suave e rico. |
| **Rock** | Graves e agudos reforçados para guitarras e baterias. Enérgico e cheio. |
| **Small Speakers** | Reforça os graves e corta os agudos para ajudar altifalantes pequenos a soar mais cheios. |
| **Spoken Word** | Eleva a faixa da voz e corta os graves profundos. Torna a fala clara. |
| **Vocal Booster** | Realça os médios onde vivem as vozes, cortando à volta delas. As vozes destacam-se. |

**Dica para graves:** Comece com **Bass Booster** e, se soar embolado, baixe o Pré-amplificador 1 a 2 dB para que nada distorça.

## Normalização de volume (loudness uniforme)

**O que faz:** Algumas músicas tocam mais alto do que outras, o que obriga a ajustar o volume constantemente. Esta opção faz com que todas as músicas sejam reproduzidas automaticamente com aproximadamente o mesmo volume, para que não tenha de o fazer. É perfeita para listas de reprodução aleatórias que misturam gravações antigas e novas, álbuns diferentes ou fontes diferentes, onde uma faixa pode ser muito mais alta do que a seguinte.

**Como funciona:** Mede o volume real de cada faixa com a norma **EBU R128** (medido em **LUFS**, a mesma ideia que os serviços de streaming utilizam) e depois ajusta cada faixa em direção ao seu alvo. Não precisa de nenhuma etiqueta nos seus ficheiros e nunca altera o áudio. A EBU R128 mede o volume que os seus ouvidos realmente sentem ao longo de toda a música, não apenas o pico mais alto, e é por isso que corresponde à intensidade com que as faixas realmente lhe soam. O Flacbox calcula isto em tempo real enquanto a música toca (e verifica o volume antecipadamente quando pode) e depois aplica uma única alteração de volume estável à faixa. O limite **Max boost** impede que gravações muito baixas sejam elevadas com tanta força que distorçam. Como lê o próprio som, funciona em qualquer fonte, incluindo ficheiros na nuvem, transmissões em direto e música de módulo, mesmo quando os ficheiros não têm nenhuma etiqueta de volume.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Target loudness** | Define o volume para o qual cada faixa é nivelada. Valores mais altos fazem com que tudo seja reproduzido mais alto no geral. | -30 a -6 LUFS (-16) |
| **Max boost** | Limita o quanto as faixas mais baixas podem ser amplificadas. Valores mais altos aproximam as gravações mais baixas do alvo. | 0 a 24 dB (12) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Light** | Nivelamento suave para audição casual. Uniformiza saltos de volume evidentes sem aumentar demasiado as faixas mais baixas. |
| **Standard** | A predefinição versátil. Um alvo de volume ao estilo do streaming, adequado à maioria das músicas. Comece por aqui. |
| **Strong** | Correspondência agressiva que eleva firmemente as faixas de volume baixo. Ideal para bibliotecas variadas com grandes diferenças de nível. |
| **Night** | Um objetivo global mais baixo que continua a elevar as passagens suaves, para que a audição noturna se mantenha consistente e a volume baixo. |

## Compressor (nivele partes altas e baixas)

**O que faz:** Numa música, as partes calmas podem ficar demasiado baixas e as partes fortes demasiado altas. Isto aproxima-as, para que a música inteira se ouça bem, mesmo no carro ou num local ruidoso. Baixa suavemente os momentos mais altos e eleva os mais suaves, para que deixe de mexer no volume durante uma única faixa. Isto é diferente da Normalização de volume: o Compressor nivela as coisas **dentro** de uma música, enquanto a Normalização de volume iguala o volume **entre** músicas. Os dois funcionam bem em conjunto. Comece com uma predefinição e só abra os sliders se quiser mais controlo.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Threshold** | O nível em que a compressão começa. Valores mais baixos comprimem mais o som, mantendo as partes silenciosas e altas mais próximas entre si. | -60 a 0 dB (-20) |
| **Ratio** | O quanto as partes mais altas são contidas após ultrapassarem o limiar. Valores mais altos comprimem com mais intensidade, mantendo o som mais uniforme. | 1:1 a 30:1 (4:1) |
| **Attack** | A rapidez com que o efeito responde a um pico alto repentino. Valores curtos capturam transientes; valores mais longos permitem a sua passagem. | 0,1 a 1000 ms (10 ms) |
| **Release** | A rapidez com que o efeito deixa de atuar após a passagem da parte alta. Valores curtos podem causar pumping; valores mais longos soam mais suaves. | 10 ms a 5 s (100 ms) |
| **Master gain** | Ganho final aplicado à saída após o processamento. Aumente-o para elevar o volume geral depois de a dinâmica ser uniformizada. | -30 a +30 dB (0) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Transparent** | Rede de segurança quase impercetível. Preserva quase totalmente a dinâmica e só apanha os picos mais altos. |
| **Soft** | Nivelamento leve para audição hi-fi em casa. Suavização subtil sem esmagar a música. |
| **Standard** | Uma predefinição equilibrada para a reprodução de música no dia a dia. A primeira a experimentar. |
| **Heavy** | Modo noturno agressivo para ambientes ruidosos. Carro, sala cheia, audição a volume baixo. |
| **Voice / Podcast** | Ajustado para fala. Ataque mais lento permite a passagem de sibilantes, ganho de compensação generoso eleva os vocais. |
| **Old Recordings** | Álbuns vintage e vinil restaurado, em que o nível médio está abaixo dos lançamentos modernos. |
| **Late Night** | Compressão intensa com um grande reforço para ouvir em volume baixo quando é preciso respeitar os vizinhos ou a família a dormir. |
| **Movie Dialog** | Realça a voz falada face à música e aos efeitos sonoros numa banda sonora variada. |
| **Streaming Match** | Aproxima-se da normalização de volume dos serviços de streaming modernos, de cerca de -14 LUFS. |
| **Maximum Loudness** | Tudo no máximo. Atinge o limitador; espere um sinal esmagado e muito nivelado. A predefinição de volume máximo, literalmente. |

## Freeverb (reverb, uma sensação de espaço)

**O que faz:** Acrescenta à música uma sensação de espaço, desde uma sala pequena até uma grande sala de concertos. Selecione uma predefinição ou ajuste manualmente a mistura entre sinal original e processado, o tamanho da sala, o amortecimento e a largura. A reverberação é o eco natural que ouve em qualquer espaço real, e o Freeverb recria-a em software. Um pouco faz com que gravações planas ou de microfone próximo pareçam mais abertas e vivas. Muito coloca a música num espaço grande e distante. É um efeito criativo, por isso mantenha a mistura processada moderada para resultados naturais.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Dry mix** | Quanto do som original, sem alterações, é mantido. Valores mais altos preservam mais do sinal seco na mistura. | 0 a 1 (0,0) |
| **Wet mix** | Quantidade de som reverberado adicionada. Valores mais altos tornam a reverberação mais alta e mais evidente. | 0 a 3 (1,0) |
| **Room size** | O tamanho do espaço imaginado. Valores mais altos proporcionam uma cauda de reverberação mais longa e ampla, desde uma sala pequena até uma catedral. | 0 a 1 (0,5) |
| **Damp** | A rapidez com que as altas frequências desaparecem na cauda. Valores mais altos tornam a reverberação mais escura e mais quente. | 0 a 1 (0,5) |
| **Width** | A abertura estéreo do reverb. Valores mais altos fazem o espaço parecer mais amplo entre os canais esquerdo e direito. | 0 a 1 (1,0) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Room** | Um espaço pequeno e compacto. Ambiência subtil que acrescenta uma sensação de lugar sem esbater o som. |
| **Studio** | Uma sala de gravação seca e controlada. Reflexão suficiente para soar natural. |
| **Hall** | Uma grande sala de concertos. Uma reverberação longa e rica, adequada a música orquestral e acústica. |
| **Cathedral** | Um espaço de pedra enorme e reverberante. A cauda de reverberação mais longa e mais dramática. |
| **Plate** | Uma reverberação de placa de estúdio brilhante e densa. Clássica para vocais e bateria. |
| **Ambience** | Uma ambiência curta e arejada. Acrescenta uma leve sensação de espaço, mantendo o som maioritariamente seco. |

## Auto Wah (varrimento de filtro funky)

**O que faz:** Um filtro que sobe e desce sozinho pelas frequências para um som wah funky, semelhante a uma voz. Selecione uma predefinição ou ajuste manualmente a mistura do efeito, o feedback, a taxa, o intervalo e a frequência. É o mesmo varrimento «wah» que um pedal wah de guitarra faz, mas aqui move-se sozinho ao ritmo da música. Soa ótimo em faixas de funk, disco e eletrónicas. É um efeito ousado e evidente, por isso um pouco já é muito na audição do dia a dia.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Wet mix** | Intensidade do efeito wah na mistura. Valores mais altos tornam o filtro de varrimento mais evidente. | -2 a +2 (1,5) |
| **Feedback** | Quanto da saída é realimentado no efeito. Valores mais altos tornam o wah mais ressonante e pronunciado. | -1 a +1 (0,5) |
| **Rate** | A rapidez com que o filtro varre para cima e para baixo. Valores mais altos dão um wah mais rápido e mais rítmico. | 0,1 a 9 Hz (2,0) |
| **Range** | Até onde o filtro varre, em oitavas. Valores mais altos proporcionam um varrimento mais amplo e mais dramático. | 0,1 a 9 oitavas (4,3) |
| **Frequency** | A frequência base em torno da qual o filtro faz o varrimento. Valores mais baixos soam mais graves; valores mais altos soam mais brilhantes. | 1 a 1000 Hz (50) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Classic Wah** | Um varrimento de wah equilibrado e clássico. Um bom ponto de partida para funk e rock. |
| **Slow Sweep** | Um varrimento lento e amplo que oscila suavemente para cima e para baixo. Ideal para pads e notas longas. |
| **Funky** | Um varrimento rápido e marcante, com bastante movimento. Acrescenta impacto rítmico a guitarras e sintetizadores. |
| **Deep** | Um varrimento profundo e amplo, a partir de uma frequência baixa. Grande e dramático. |
| **Subtle** | Um movimento suave e discreto. Acrescenta caráter sem dominar o som. |
| **Resonant** | Um wah incisivo e ressonante com feedback elevado. Expressivo e semelhante à voz humana. |

## Phaser (varrimento rodopiante)

**O que faz:** Um filtro de varrimento que acrescenta ao som um movimento rodopiante e sibilante. Selecione uma predefinição ou defina manualmente o feedback, a taxa, o intervalo e a frequência. Acrescenta movimento suave e brilho sem mudar as notas. É subtil em vozes e pads, e dramático em sintetizadores e guitarras. Experimente Slow para uma sensação de sonho ou Jet para um rodopio forte.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Feedback** | Quanto da saída é realimentado no efeito. Valores mais altos tornam o phaser mais ressonante e pronunciado. | -1 a +1 (0,0) |
| **Rate** | Velocidade de varrimento ascendente e descendente do filtro. Valores mais altos proporcionam um phasing mais rápido e mais rítmico. | 0,1 a 9 Hz (1,0) |
| **Range** | Até onde o filtro varre, em oitavas. Valores mais altos proporcionam um varrimento mais amplo e mais dramático. | 0,1 a 9 oitavas (4,0) |
| **Frequency** | A frequência base em torno da qual o filtro faz o varrimento. Valores mais baixos soam mais graves; valores mais altos soam mais brilhantes. | 1 a 1000 Hz (100) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Classic** | Um varrimento de phaser equilibrado e clássico. Um bom ponto de partida para guitarras e teclados. |
| **Slow** | Um varrimento lento e amplo que oscila suavemente para cima e para baixo. Ideal para pads e notas longas. |
| **Fast** | Um varrimento rápido e cintilante, com bastante movimento. Acrescenta movimento e energia. |
| **Deep** | Um varrimento profundo e amplo, a partir de uma frequência baixa. Grande e dramático. |
| **Subtle** | Um movimento suave e discreto. Acrescenta caráter sem dominar o som. |
| **Jet** | Um varrimento intenso e ressonante com feedback elevado, o clássico sopro de avião a jato. |

## Flanger (varrimento de avião a jato)

**O que faz:** Um atraso curto e variável que dá ao som um sopro envolvente, semelhante ao de um avião a jato. Selecione uma predefinição ou defina manualmente a profundidade, o feedback, a taxa e o atraso. É um primo mais forte e metálico do phaser, famoso pelo sopro varrido no rock clássico e na música eletrónica. Ajustes subtis acrescentam movimento suave, enquanto ajustes profundos são dramáticos e evidentes. É melhor utilizá-lo com moderação, para efeito.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Depth** | A intensidade do efeito de varrimento. Valores mais altos tornam o flanging mais evidente. | 0 a 100% (25) |
| **Feedback** | Quanto da saída é realimentado no efeito. Valores mais altos tornam o flanger mais ressonante e metálico. | -99 a +99% (-50) |
| **Rate** | Velocidade do movimento de varrimento para cima e para baixo. Valores mais altos proporcionam um movimento mais rápido e mais cintilante. | 0 a 10 Hz (0,25) |
| **Delay** | O tempo de atraso base sobre o qual o varrimento é construído. Valores mais altos dão um carácter mais profundo e oco. | 0 a 4 ms (2,0) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Classic** | Um flanger equilibrado e clássico. Um bom ponto de partida para guitarras e teclados. |
| **Subtle** | Um varrimento suave e discreto. Acrescenta movimento sem dominar o som. |
| **Deep** | Um varrimento profundo e pesado, com feedback forte. Amplo e dramático. |
| **Jet** | Um varrimento intenso com feedback positivo, o clássico sopro de avião a jato. |
| **Fast** | Um varrimento rápido e cintilante, com bastante movimento e energia. |
| **Wide** | Um varrimento lento e amplo com um atraso longo. Rico e espaçoso. |

## Echo (repetições)

**O que faz:** Repete o som em ecos que se desvanecem, para dar uma sensação de espaço e profundidade. Escolha uma predefinição ou ajuste a mistura, a realimentação e o delay. É como gritar num desfiladeiro: o som volta uma ou mais vezes depois de uma breve pausa. Uma única repetição curta acrescenta corpo e uma sensação retro, enquanto repetições mais longas com mais feedback criam caudas espaçosas e prolongadas. A predefinição Ping Pong faz as repetições saltar entre os ouvidos esquerdo e direito, o que é divertido com auscultadores. Mantenha a mistura processada moderada para que os ecos apoiem a música em vez de a cobrirem.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Wet mix** | Quão altos os ecos são em comparação com o som original. Valores mais altos fazem com que as repetições se destaquem mais. | -2 a +2 (0,6) |
| **Feedback** | Quantas vezes o eco se repete. Valores mais altos dão mais repetições, que demoram mais a desaparecer. | -1 a +1 (0,5) |
| **Delay** | O tempo entre os ecos. Valores mais curtos proporcionam um slap-back mais fechado; valores mais longos proporcionam repetições mais espaçadas. | 0,01 a 2 s (0,4) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Slapback** | Uma única repetição curta logo atrás do som. Slap-back clássico de rockabilly. |
| **Room** | Um eco curto e natural, como uma sala pequena. Acrescenta espaço sem borrar o som. |
| **Tape** | Repetições médias e quentes que desaparecem gradualmente, como um delay de fita antigo. |
| **Dub** | Repetições longas e intensas com forte realimentação. Som amplo, com caráter dub e espaçoso. |
| **Ping-Pong** | Os ecos saltam entre os altifalantes esquerdo e direito para um efeito estéreo amplo. |
| **Long** | Repetições lentas e amplamente espaçadas que se prolongam muito atrás do som. |

## Chorus (som mais espesso e amplo)

**O que faz:** Engrossa e alarga o som ao sobrepor ao original uma cópia em variação. Escolha uma predefinição ou ajuste manualmente a proporção entre sinal processado e original, a profundidade, a velocidade e o feedback. Faz um instrumento ou uma voz soar como vários a tocar em conjunto, acrescentando cópias ligeiramente desafinadas e em movimento. Isto acrescenta riqueza e um brilho suave. Ajustes subtis aquecem o som, enquanto ajustes fortes soam exuberantes e oníricos. É popular em guitarras, teclados e vozes.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Wet/Dry** | Quanto do chorus é ouvido em comparação com o som original. Valores mais altos tornam o efeito mais evidente. | 0 a 100% (50) |
| **Depth** | O quanto a afinação oscila para cima e para baixo. Valores mais altos proporcionam um som mais encorpado e cintilante. | 0 a 100% (25) |
| **Rate** | Velocidade do movimento cintilante. Taxas mais lentas soam suaves e ricas; taxas mais rápidas soam mais a vibrato. | 0 a 10 Hz (1,1) |
| **Feedback** | Quanto do efeito é realimentado em si mesmo. Valores mais altos tornam o chorus mais ressonante e intenso. | -99 a +99% (25) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Subtle** | Um espessamento suave que adiciona calor sem chamar atenção para si. |
| **Lush** | Um chorus rico e clássico. Uma excelente opção versátil para guitarras e teclados. |
| **Ensemble** | Um brilho cheio e em camadas que faz um único instrumento soar como vários. |
| **Vibrato** | Totalmente processado com uma taxa rápida, para um vibrato oscilante em vez de um chorus subtil. |
| **Wide** | Um brilho lento e amplo que amplia a imagem estéreo. Espaçoso e onírico. |
| **12-String** | Um brilho intenso e ressonante, que lembra uma guitarra de doze cordas. |

## Distortion (aspereza e agressividade)

**O que faz:** Acrescenta aspereza e agressividade ao som através de saturação. Selecione uma predefinição ou ajuste manualmente a intensidade, a saída e o timbre. Torna deliberadamente o som mais áspero, de uma aspereza quente a um tom partido e difuso. É um efeito criativo e para diversão, não uma forma de melhorar a qualidade, por isso utilize-o em pequenas quantidades. É divertido em faixas eletrónicas, de rock e experimentais. Baixe o Output se uma predefinição pesada ficar demasiado alta.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Drive** | Intensidade da distorção do som. Valores mais altos resultam num som mais áspero e agressivo. | 0 a 100% (15) |
| **Output** | O nível de saída após a distorção. Baixe-o se uma definição intensa ficar demasiado alta. | -60 a 0 dB (-18) |
| **Tone** | Atenua os agudos antes da distorção. Valores mais baixos soam mais escuros e quentes. | 100 a 8000 Hz (8000) |
| **Center** | A frequência em torno da qual a distorção se concentra. Torna o carácter mais brilhante ou mais escuro. | 100 a 8000 Hz (2400) |
| **Width** | A amplitude desse foco. Estreito soa agudo e nasal; amplo soa cheio e aberto. | 100 a 8000 Hz (2400) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Warm Drive** | Uma aspereza leve e quente que acrescenta agressividade sem mudar muito o caráter. |
| **Crunch** | Um overdrive crocante clássico, com impacto e rítmico. |
| **Overdrive** | Um tom brilhante e saturado com bastante agressividade. Ótimo para sons de solo. |
| **Fuzz** | Um fuzz espesso e saturado. Pesado e cheio de harmónicos. |
| **Metal** | Um tom de alto ganho, compacto e focado nos médios, para sons agressivos e pesados. |
| **Screamer** | Um overdrive com médios reforçados que sobressai, como um tube screamer. |
| **Lo-Fi** | Uma distorção de banda estreita e esmagada para um caráter lo-fi áspero. |

## Rotate (estéreo rotativo)

**O que faz:** Faz girar o som pelo campo estéreo, para um efeito rotativo e envolvente. Escolha uma predefinição ou defina a taxa manualmente. Move lentamente o som pelos canais esquerdo e direito, um pouco como um altifalante rotativo, o que acrescenta uma sensação rodopiante e hipnótica. Ajustes lentos são suaves e amplos, enquanto ajustes rápidos são vertiginosos e evidentes. É um efeito estéreo, por isso nota-se mais com auscultadores ou altifalantes bem posicionados.

**Slider:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Rate** | A rapidez com que o som gira ao redor do campo estéreo. Valores negativos fazem a rotação ocorrer na direção oposta; zero mantém o som imóvel. | -5 a +5 Hz (1,0) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Slow Pan** | Um movimento lento e suave de um lado para o outro. Subtil e amplo. |
| **Sway** | Um balanço constante da esquerda para a direita. Acrescenta um movimento suave à imagem estéreo. |
| **Rotary** | Uma rotação média que lembra um altifalante rotativo. |
| **Fast Spin** | Uma rotação rápida ao redor do campo estéreo para um efeito vertiginoso e envolvente. |
| **Reverse** | Uma rotação média no sentido oposto. |
| **Whirl** | Um giro muito rápido. Intenso e desorientador. |

## Crossfeed (som natural nos auscultadores)

Com altifalantes, cada um dos seus ouvidos ouve tanto o altifalante esquerdo como o direito, apenas com tempos e volumes ligeiramente diferentes. Com auscultadores, essa mistura natural desaparece: o ouvido esquerdo ouve apenas o canal esquerdo e o ouvido direito apenas o direito. Esse «super estéreo» pode fazer a música parecer dividida dentro da sua cabeça, e gravações com panorâmica extrema, em que um instrumento fica totalmente de um lado, podem parecer pouco naturais ou cansativas em audições longas.

O Crossfeed corrige isto misturando uma pequena quantidade filtrada de cada canal no outro, com um pequeno atraso e uma suave redução das frequências altas. Isto aproxima-se da forma como o som de altifalantes reais chega aos seus dois ouvidos, incluindo a maneira como a sua cabeça faz uma ligeira sombra ao ouvido mais distante. O resultado é uma imagem mais natural, semelhante à de altifalantes, que fica um pouco à sua frente em vez de dentro da sua cabeça, e reduz a fadiga auditiva em sessões longas. O Flacbox utiliza o conhecido método **bs2b (Bauer stereophonic-to-binaural)**, um crossfeed de código aberto respeitado, utilizado por muitos leitores audiófilos. Pode ler sobre o algoritmo na [página do projeto bs2b](https://bs2b.sourceforge.net/).

O **Cutoff** controla o quão quente soa a mistura, e o **Feed level** controla a sua intensidade. As predefinições cobrem os níveis clássicos do bs2b, de um toque quase impercetível a uma mistura firme, semelhante a altifalantes. O Crossfeed é um efeito para auscultadores, por isso deixe-o desligado quando ouvir com altifalantes.

**Sliders:**

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Cutoff** | Define o ponto em que o vazamento entre canais começa a ser atenuado. Valores mais baixos dão um efeito mais quente e pronunciado. | 300 a 2000 Hz (700) |
| **Feed level** | Controla quanto de um canal passa para o outro. Valores mais altos produzem um som mais próximo do de altifalantes. | 1 a 15 dB (4,5) |

**Predefinições:**

| Predefinição | O que faz |
|---|---|
| **Subtle** | Crossfeed quase impercetível para audição casual. Suaviza o estéreo com panorâmica extrema sem alterar o equilíbrio tonal. |
| **Chu Moy** | O clássico versátil. Equilibrado e ligeiramente quente, funciona em praticamente qualquer material. Comece por aqui. |
| **Strong** | Maior vazamento para misturas com panorâmica mais acentuada. Estreitamento estéreo mais evidente. |
| **Jan Meier** | Popular entre os entusiastas de auscultadores. Mistura cruzada mais ampla, apresentação mais próxima de colunas, ligeiro reforço dos graves. |
| **Speaker-like** | Afinado para a reprodução mais natural, ao estilo de altifalantes, em auscultadores. |
| **Vintage Stereo** | Crossfeed agressivo ajustado para misturas das décadas de 1960 e 1970, com bateria e voz em panorâmica extrema. |

## Processamento de sinais: monte a sua própria cadeia DSP

Além dos efeitos prontos, o Flacbox permite-lhe montar a sua própria cadeia em **Definições > Leitor de áudio > Processamento de sinais**. Como a app explica quando a cadeia está vazia: *«Toque em + para adicionar um efeito. Ative ou desative cada um com o respetivo interruptor, arraste para reordenar, toque para editar os respetivos parâmetros e prima continuamente para duplicar ou eliminar.»*

A **ordem é importante**: um filtro antes de uma distorção soa diferente do mesmo filtro depois dela. Também pode aplicar toda a cadeia a **Todos os canais**, **Canal esquerdo** ou **Canal direito**.

Abaixo estão os blocos mais utilizados, com o próprio texto da app para cada slider e cada predefinição. A app tem mais alguns blocos do que os abordados neste guia.

### Gain (ajuste de nível)

Aumenta ou diminui o nível num ponto da cadeia.

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Gain** | Reforça ou corta o nível neste ponto da cadeia. Utilize-o para recuperar nível após outros efeitos, ou para levar mais ao limite os efeitos seguintes. | -24 a +24 dB (0) |

| Predefinição | O que faz |
|---|---|
| **Unity** | Nenhuma alteração no nível. Um ponto de partida neutro. |
| **Cut** | Um corte forte. Atenua uma fonte demasiado alta ou abre espaço antes dos efeitos seguintes. |
| **Trim** | Um corte suave para reduzir um pouco o nível. |
| **Lift** | Um aumento moderado para elevar uma fonte de volume baixo. |
| **Boost** | Um aumento significativo para material de volume baixo ou para levar os efeitos seguintes mais ao limite. |
| **Max** | Reforço máximo. Alto, cuidado com o clipping mais adiante na cadeia. |

### Low Pass (remove agudos)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Cutoff** | Define o ponto em que o filtro começa a atenuar os agudos. Diminua-o para escurecer e suavizar o som; aumente-o até ao máximo para abrir totalmente. | 20 Hz a 20 kHz (20 kHz) |
| **Resonance** | Realça as frequências exatamente no ponto de corte. Mantenha um valor baixo para uma atenuação limpa; aumente-o para um extremo acentuado e sibilante. | 0,1 a 10 (0,707) |

| Predefinição | O que faz |
|---|---|
| **Air** | Corta apenas os agudos mais altos. Suaviza ligeiramente a aspereza sem abafar o som. |
| **Warm** | Atenuação suave dos agudos para um timbre mais quente e encorpado. |
| **Mellow** | Claramente suavizado. Reduz o brilho para uma sensação mais descontraída. |
| **Muffled** | Escuro e abafado, como se fosse ouvido através de uma parede. |
| **Telephone** | Um pico estreito e ressonante nas frequências baixas. Uma voz fina, semelhante à de telefone. |

### High Pass (remove graves)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Cutoff** | Define o ponto em que o filtro começa a atenuar os graves. Aumente-o para reduzir os graves e eliminar o ruído de baixa frequência; diminua-o até ao mínimo para abrir totalmente. | 20 Hz a 20 kHz (20 Hz) |
| **Resonance** | Realça as frequências exatamente no ponto de corte. Mantenha um valor baixo para uma atenuação limpa; aumente-o para um extremo acentuado e sibilante. | 0,1 a 10 (0,707) |

| Predefinição | O que faz |
|---|---|
| **Rumble Cut** | Remove o ruído subsónico e o desvio DC sem afetar os graves audíveis. |
| **Tighten** | Reduz as baixas frequências retumbantes para um grave mais firme e limpo. |
| **Thin** | Reduz o calor e o corpo, deixando um som mais leve e fino. |
| **Radio** | Apenas os médios e os agudos permanecem, como num pequeno altifalante de rádio. |
| **Telephone** | Um pico estreito e ressonante numa zona alta da gama. Uma voz fina, semelhante à de um telefone. |

### Band Pass (mantém uma banda central)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Center** | Define a frequência que o filtro deixa passar. Tudo o que está acima e abaixo dela é atenuado. Desloque-a para destacar os graves, os médios ou os agudos. | 20 Hz a 20 kHz (1 kHz) |
| **Resonance** | Controla a largura da banda. Valores baixos deixam passar uma gama ampla; aumente-o para estreitar em torno do centro e obter um timbre nítido e ressonante. | 0,1 a 10 (0,707) |

| Predefinição | O que faz |
|---|---|
| **Voice** | Uma faixa ampla em torno da gama média, onde se situa a maior parte dos vocais. Um ponto de partida neutro. |
| **Bass** | Isola as frequências graves, deixando apenas o baixo e o bombo. |
| **Body** | Foca-se nos médios-graves para um corpo quente e abafado. |
| **Presence** | Eleva os médios-agudos para mais clareza e presença. |
| **Telephone** | Uma faixa estreita de médios. Um som fino, semelhante ao de um telefone. |
| **Wah** | Um pico ressonante muito estreito. Desloque o centro para obter um efeito wah. |

### Notch (remove uma banda estreita)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Frequency** | Define a frequência que o filtro remove. Tudo o que está acima e abaixo dela passa. Ajuste-a sobre um zumbido ou ressonância para o eliminar. | 20 Hz a 20 kHz (60 Hz) |
| **Resonance** | Controla a largura do corte. Valores baixos removem uma gama ampla; aumente-o para remover apenas uma banda muito estreita e deixar o resto intacto. | 0,1 a 10 (8,0) |

| Predefinição | O que faz |
|---|---|
| **Hum 60 Hz** | Remove o zumbido elétrico de 60 Hz (rede elétrica norte-americana). Um ponto de partida neutro. |
| **Hum 50 Hz** | Remove o zumbido elétrico de 50 Hz (rede elétrica europeia e outras). |
| **Rumble** | Reduz um ronco ou uma ressonância de baixa frequência sem enfraquecer toda a gama de graves. |
| **Mud** | Remove o excesso de médios-graves que embacia o som, para um resultado mais limpo e claro. |
| **Boxy** | Remove um som anasalado e fechado nos médios. |
| **Harsh** | Atenua um pico áspero e penetrante nos médios-agudos. |

### Parametric EQ (banda Peaking)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Frequency** | O centro da banda a aumentar ou atenuar. Desloque-o para encontrar a frequência que pretende ajustar. | 20 Hz a 20 kHz (1 kHz) |
| **Gain** | Quanto reforçar ou atenuar no centro. Valores positivos elevam a banda; valores negativos cavam-na. | -15 a +15 dB (0) |
| **Q factor** | Define a largura da banda. Valores baixos moldam uma área ampla; valores altos restringem para ajustes cirúrgicos e precisos. | 0,1 a 10 (1,0) |

| Predefinição | O que faz |
|---|---|
| **Presence** | Um realce amplo nos médios-agudos para clareza e presença. Um ponto de partida neutro. |
| **Warmth** | Um amplo reforço de médios-graves que adiciona corpo e calor. |
| **Vocal Boost** | Eleva a gama vocal principal para destacar as vozes. |
| **Cut Mud** | Remove a sonoridade abafada dos médios-graves para um som mais limpo. |
| **Tame Harsh** | Um corte estreito para atenuar um pico áspero e estridente. |
| **Punch** | Um reforço nos graves que acrescenta presença e impacto às baixas frequências. |
| **Sub Boost** | Um reforço acentuado na faixa mais baixa para peso adicional de subgraves. |
| **Air** | Uma elevação ampla nos agudos para um brilho aberto e arejado. |
| **Clarity** | Eleva os médios-altos para acrescentar definição e presença. |
| **De-Ess** | Um corte estreito na faixa de sibilância para atenuar sons de S agressivos. |
| **De-Boom** | Reduz a acumulação excessiva de baixas frequências para graves mais definidos. |
| **Scoop** | Uma ampla atenuação nos médios para um timbre moderno e cavado. |

### Low Shelf (controlo de graves e reforço de graves)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Frequency** | Define a frequência de corte abaixo da qual o filtro shelf atua. Tudo o que estiver abaixo dela é reforçado ou atenuado em conjunto. | 20 a 2000 Hz (200) |
| **Gain** | Quanto elevar ou reduzir as frequências graves. Valores positivos adicionam peso e calor; valores negativos tornam o som mais fino. | -15 a +15 dB (0) |

| Predefinição | O que faz |
|---|---|
| **Warmth** | Um leve reforço nas baixas frequências para proporcionar calor e corpo. Um ponto de partida neutro. |
| **Bass Boost** | Um reforço sólido dos graves para proporcionar peso e impacto. |
| **Fullness** | Preenche os médios-graves para um som mais encorpado e redondo. |
| **Trim Bass** | Um corte moderado para aligeirar uma mistura com excesso de graves. |
| **Cut Lows** | Um corte acentuado para atenuar ou reduzir o excesso de graves. |
| **Big Bottom** | Um grande reforço de graves para máximo peso e vibração. |

### High Shelf (controlo de agudos)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Frequency** | Define a frequência de corte acima da qual o filtro shelf atua. Tudo o que estiver acima dela é reforçado ou atenuado em conjunto. | 1 a 20 kHz (8 kHz) |
| **Gain** | Quanto elevar ou reduzir as altas frequências. Valor positivo adiciona brilho e ar; valor negativo suaviza e escurece. | -15 a +15 dB (0) |

| Predefinição | O que faz |
|---|---|
| **Presence** | Uma elevação suave nas altas frequências para maior clareza e detalhe. Um ponto de partida neutro. |
| **Air** | Abre totalmente os agudos mais altos para um som arejado e aberto. |
| **Bright** | Um reforço intenso para um timbre nítido, brilhante e projetado. |
| **Soften** | Um corte moderado para atenuar os agudos excessivamente intensos. |
| **Tame Highs** | Um corte acentuado para escurecer e suavizar um som excessivamente brilhante. |
| **Sparkle** | Um grande realce nas altas frequências para máximo brilho e cintilação. |

### Soft Clip (saturação quente)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Drive** | Empurra o sinal com mais força para o modelador de onda. Valores baixos acrescentam um calor suave; valores altos arredondam os picos numa saturação espessa e com grão. | 0 a 40 dB (0) |

| Predefinição | O que faz |
|---|---|
| **Warm** | Um toque de saturação para um calor suave, em estilo analógico. |
| **Drive** | Saturação percetível que encorpa e dá cor ao som. |
| **Crunch** | Saturação intensa com uma aspereza granulada audível. |
| **Fuzz** | Distorção espessa, tipo fuzz. Os picos são fortemente comprimidos. |
| **Destroy** | Distorção no máximo. Saturação agressiva e total, com muito grão. |

### Bit Crusher (lo-fi retro)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Bit depth** | Define quantos bits descrevem cada amostra. Menos bits significam degraus mais grosseiros e mais ruído de quantização, para um som digital áspero e granulado. | 1 a 16 bits (16) |
| **Taxa de amostragem** | Reduz a taxa de amostragem do áudio. A cem por cento, a taxa fica inalterada; baixe-a para manter cada amostra durante mais tempo, atenuando os agudos e acrescentando uma aspereza com aliasing. | 1% a 100% (100%) |

| Predefinição | O que faz |
|---|---|
| **Vintage** | Uma ligeira perda de qualidade, como num dos primeiros samplers digitais. |
| **Lo-Fi** | Clássico de 8 bits, lo-fi a meia taxa. Granulado e retro. |
| **Crunch** | Redução mais intensa, com uma aspereza granulada audível. |
| **Gritty** | Grosseiro e áspero. Os degraus entre os níveis são evidentes. |
| **Destroy** | Redução extrema. Som áspero, partido, quase irreconhecível. |

### Ring Modulator (tons metálicos e robóticos)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Carrier** | Define a frequência do tom pelo qual o sinal é multiplicado. Alguns hertz proporcionam uma oscilação de tremolo; frequências mais altas adicionam sobretons metálicos, semelhantes a sino e robóticos. | 1 a 4000 Hz (440) |
| **Mix** | Mistura o som modulado com o original. A zero por cento ouve apenas o sinal seco; a cem por cento, apenas o tom totalmente modulado. | 0% a 100% (0%) |

| Predefinição | O que faz |
|---|---|
| **Tremolo** | Uma portadora muito baixa transforma-o num tremolo de amplitude, fazendo oscilar o volume. |
| **Robot** | Uma portadora média adiciona sobretons metálicos para um efeito clássico de voz robótica. |
| **Metallic** | Sobretons densos e inarmónicos para um timbre áspero e metálico. |
| **Bell** | Uma portadora mais alta produz um som brilhante e ressonante, semelhante a um sino. |
| **Alien** | Totalmente processado com uma portadora alta. Extremo, alienígena, quase irreconhecível. |

### Tremolo (oscilação de volume)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Rate** | Define a rapidez com que o volume pulsa. Taxas mais lentas dão uma oscilação suave; taxas mais rápidas, um efeito rápido e entrecortado. | 0,1 a 20 Hz (5) |
| **Depth** | Define quanto o volume desce em cada pulso. A zero por cento, o nível mantém-se constante; a cem por cento, desce até ao silêncio total. | 0% a 100% (0%) |

| Predefinição | O que faz |
|---|---|
| **Gentle** | Um balanço lento e suave. Movimento subtil sem chamar a atenção. |
| **Classic** | O tremolo clássico de amplificador: uma taxa média e uma profundidade moderada. |
| **Deep** | Um pulso forte e profundo que quase cai para o silêncio a cada ciclo. |
| **Fast** | Uma vibração rápida para uma sensação cintilante e nervosa. |
| **Chop** | Rápido e com profundidade total. Um corte brusco e entrecortado. |

### Delay (echo)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Tempo** | Define o intervalo antes de cada eco. Tempos curtos proporcionam um slapback compacto; tempos mais longos espaçam mais as repetições. | 0,01 a 2 s (0,25) |
| **Feedback** | Define quanto de cada eco é realimentado. Valores baixos proporcionam uma única repetição; valores mais altos criam uma longa sequência de ecos prolongados. | 0 a 0,95 (0,4) |
| **Mix** | Mistura os ecos com o original. A zero por cento ouve apenas o sinal seco; a cem por cento, apenas os ecos. | 0% a 100% (0%) |

| Predefinição | O que faz |
|---|---|
| **Slapback** | Um único eco curto, bem próximo do original. Rockabilly e duplicação vocal. |
| **Echo** | O eco clássico: uma repetição nítida com algumas caudas residuais. |
| **Ping** | Uma repetição rápida e pulsante que adiciona movimento rítmico. |
| **Ambient** | Repetições mais longas e suaves que se dissipam numa cauda espaçosa. |
| **Dub** | Feedback elevado para cascatas longas de eco com estilo dub. |
| **Cavern** | Repetições longas e profundas, como o som a ecoar num espaço enorme. |

### Stereo Width (estreite ou alargue)

| Controlo | O que faz | Intervalo (predefinido) |
|---|---|---|
| **Width** | Estreita ou alarga a imagem estéreo. Zero por cento reduz o som a mono, cem por cento mantém-no inalterado e valores mais altos alargam mais os lados. Afeta apenas faixas estéreo no destino Todos os canais. | 0% a 200% (100%) |

| Predefinição | O que faz |
|---|---|
| **Wide** | Um alargamento suave que amplia a imagem estéreo. Um ponto de partida neutro. |
| **Wider** | Uma distribuição mais ampla para um campo estéreo grande e imersivo. |
| **Max** | Largura máxima. Muito ampla, mas atenção a problemas de compatibilidade com mono. |
| **Narrow** | Aproxima os lados para uma imagem mais compacta e centrada. |
| **Focused** | Quase centrado, com apenas um leve toque de estéreo. |
| **Mono** | Totalmente reduzido a mono. Ambos os altifalantes reproduzem o mesmo sinal. |

## Como tudo funciona nos bastidores (versão simples)

- **Motores:** escolhe um em Definições > Leitor de áudio > Geral > Motor de reprodução: **Padrão** (sistema), **Universal** (FFmpeg) ou **Efeitos sonoros** (o **motor BASS™** da [Un4seen Developments](https://www.un4seen.com/)). O motor escolhido decide que formatos são reproduzidos, e os efeitos e a cadeia DSP funcionam apenas no motor Efeitos sonoros. O equalizador funciona em todos os motores.
- **Formatos:** o motor BASS™ acrescenta FLAC, DSD, WavPack, APE, Musepack, TrueAudio, Opus e música de módulo (tracker) aos formatos do sistema e do FFmpeg.
- **Efeitos:** o equalizador, o compressor e a maioria dos efeitos utilizam os add-ons de efeitos do BASS™. O Freeverb é o reverb Freeverb. Chorus, Flanger e Distortion utilizam efeitos clássicos ao estilo DirectX com os seus próprios controlos.
- **Normalização de volume:** um nivelador de volume **EBU R128** em tempo real (a norma de loudness utilizada em broadcast e streaming).
- **Crossfeed:** o crossfeed **bs2b (Bauer)**, executado dentro do motor BASS™.
- **Cadeia DSP:** os seus blocos personalizados, aplicados na ordem exata que definir, em todos os canais ou apenas num lado.
- **Saída:** pode definir a taxa de amostragem, o número de canais e o tamanho do buffer de acordo com o seu equipamento.

Como tudo isto é executado em tempo real enquanto a música toca, os efeitos:

- Funcionam em **tempo real** em tudo, incluindo ficheiros na nuvem, transmissões e música de módulo.
- **Nunca alteram nem voltam a guardar** os seus ficheiros. Desligue um efeito e o original regressa.
- **Memorizam as suas definições** de cada efeito.
- Podem ser **combinados livremente**, já que cada um é independente.

## Receitas simples para experimentar

**Audição do dia a dia**

- **Mais graves, com limpeza:** Equalizador > Bass Booster, depois baixe o Pré-amplificador 1 a 2 dB. Ou adicione um Low Shelf DSP em Bass Boost.
- **Volume uniforme numa lista de reprodução variada:** Normalização de volume > Standard, mais Compressor > Soft.
- **Polimento geral suave:** Compressor > Transparent, mais Normalização de volume > Light.
- **Vozes mais claras:** Equalizador > Vocal Booster, ou um bloco Parametric EQ DSP em Vocal Boost.
- **Som mais cheio nos pequenos altifalantes do telemóvel:** Equalizador > Small Speakers.

**Auscultadores**

- **Mais agradável e menos cansativo com auscultadores:** Crossfeed > Chu Moy ou Jan Meier.
- **Som mais amplo nos auscultadores:** Stereo Width DSP > Wide, mais Crossfeed > Chu Moy.
- **Corrigir discos dos anos 1960 e 1970 com panorâmica extrema:** Crossfeed > Vintage Stereo.
- **Um pouco de ar e espaço:** Freeverb > Ambience, em nível baixo, mais Crossfeed > Subtle.

**Momentos calmos e áudio falado**

- **Audição noturna e silenciosa:** Normalização de volume > Night, mais Compressor > Late Night.
- **Podcasts e audiolivros:** Compressor > Voice / Podcast, mais Equalizador > Spoken Word.
- **Som mais alto e mais uniforme num carro barulhento:** Normalização de volume > Strong, mais Compressor > Heavy.

**Corrigir problemas**

- **Domar uma gravação áspera e brilhante:** Equalizador > Treble Reducer, ou um bloco Parametric EQ DSP em Tame Harsh.
- **Remover zumbido elétrico:** cadeia DSP > Notch > Hum 60 Hz (ou Hum 50 Hz na Europa).
- **Graves mais firmes e limpos:** DSP High Pass > Tighten, para cortar os graves com muita ressonância.
- **Menos ressonância numa mistura com excesso de graves:** DSP Low Shelf > Trim Bass, ou Parametric EQ > De-Boom.

**Criativo e divertido**

- **Sensação quente e espaçosa:** Freeverb > Hall, em nível baixo.
- **Guitarras oníricas e espaçosas:** Chorus > Wide, mais Echo > Long.
- **Lo-fi retro:** cadeia DSP > Bit Crusher (Lo-Fi) em Soft Clip (Warm).
- **Movimento funky em faixas eletrônicas:** Auto Wah > Funky, ou Phaser > Fast.
- **Clássico sopro de avião a jato:** Flanger > Jet.

## Perguntas frequentes

{{% ls-details title="Que motor de som o Flacbox usa?" closed="true" %}}
Escolha um Motor de reprodução em Definições > Leitor de áudio > Geral: Padrão (o motor de sistema da Apple), Universal (o motor FFmpeg) ou Efeitos sonoros (o motor BASS™ da Un4seen Developments, un4seen.com). O motor que escolher decide que formatos de ficheiro são reproduzidos. O Efeitos sonoros é o que reproduz formatos extra como FLAC, DSD, WavPack, APE, Musepack, TrueAudio, Opus e música MOD ou de tracker, e é o único motor que fornece os efeitos em tempo real e a cadeia DSP. O equalizador de 10 bandas funciona com todos os motores. Para utilizar os efeitos, defina o Motor de reprodução como Efeitos sonoros.
{{% /ls-details %}}

{{% ls-details title="O Flacbox pode reproduzir MOD, XM, IT e outras músicas de tracker ou módulo?" closed="true" %}}
Sim. O motor BASS™ tem um leitor de módulos integrado que carrega ficheiros MOD, XM, IT, S3M, MTM, UMX e MO3 e reconstrói a música em tempo real a partir dos seus padrões e sons de instrumentos, da forma como a música de tracker deve ser tocada. Os leitores comuns de iPhone não conseguem fazer isto. Os efeitos e o equalizador também funcionam na música de módulo.
{{% /ls-details %}}

{{% ls-details title="O Flacbox suporta ficheiros DSD e de alta resolução?" closed="true" %}}
Sim. O Flacbox reproduz ficheiros DSD (DSF e DFF) através do motor BASS™ com DSD sobre PCM, para que funcionem em hardware de saída normal, além de FLAC, WavPack, Monkey's Audio (APE), Musepack e TrueAudio para reprodução lossless.
{{% /ls-details %}}

{{% ls-details title="Que efeitos sonoros o Flacbox tem?" closed="true" %}}
Um equalizador de 10 bandas, Normalização de volume, Compressor, Freeverb, Auto Wah, Phaser, Flanger, Echo, Chorus, Distortion, Rotate e Crossfeed, além de uma cadeia DSP montada por si, com filtros, shelves, gain, soft clip, bit crusher, ring modulator, tremolo, delay e stereo width. Cada um é independente e pode ser combinado com os outros.
{{% /ls-details %}}

{{% ls-details title="O que é uma predefinição?" closed="true" %}}
Uma predefinição é um ajuste pronto para um efeito. Em vez de mover os sliders, toca numa predefinição e o som muda em conformidade. Todos os efeitos do Flacbox têm várias predefinições, e este guia indica o que cada uma faz. Se mover um slider depois de escolher uma predefinição, o efeito mostra «Manual» para indicar que agora está a utilizar os seus próprios valores.
{{% /ls-details %}}

{{% ls-details title="Como abro os efeitos de áudio no Flacbox?" closed="true" %}}
Abra o leitor A reproduzir, toque no botão ⋯ (Mais) e escolha Efeitos de áudio. Ou vá a Definições > Leitor de áudio > Efeitos de áudio. Toque num efeito, ative o respetivo botão e escolha uma predefinição, ou abra os sliders para o ajuste fino.
{{% /ls-details %}}

{{% ls-details title="Onde está o equalizador e quais são as melhores definições?" closed="true" %}}
Vá a Definições > Leitor de áudio > Equalizador de áudio. Tem 10 bandas de 32 Hz a 16 kHz, cada uma de -12 a +12 dB, mais um Pré-amplificador de -24 a +24 dB e 22 predefinições. Para mais graves, utilize Bass Booster. Para vozes mais claras, utilize Vocal Booster ou Pop. Para um som mais brilhante, utilize Treble Booster. Depois ajuste as bandas individuais a seu gosto.
{{% /ls-details %}}

{{% ls-details title="Como reforço os graves no Flacbox?" closed="true" %}}
Duas formas fáceis. No Equalizador de áudio, escolha Bass Booster (ou eleve as bandas de 32 Hz e 64 Hz alguns dB). Ou, no Processamento de sinais, adicione um bloco Low Shelf definido para Bass Boost. Em ambos os casos, baixe o Pré-amplificador ou adicione um bloco Gain de 1 a 2 dB para que os graves fiquem limpos e não distorçam.
{{% /ls-details %}}

{{% ls-details title="Que predefinição de equalizador é melhor para a minha música?" closed="true" %}}
Rock e Electronic acrescentam energia com graves e agudos fortes. Acoustic, Jazz e Classical mantêm-se quentes e naturais. Pop e Vocal Booster trazem as vozes para a frente. Bass Booster e Hip-Hop acrescentam peso. Deep e Loudness soam mais cheios a volume baixo. Comece com a que combina com o seu género e depois faça o ajuste fino.
{{% /ls-details %}}

{{% ls-details title="O que é a Normalização de volume e em que difere do ReplayGain?" closed="true" %}}
Faz com que cada faixa toque aproximadamente com o mesmo volume. Mede o volume real com a norma EBU R128 (em LUFS, como os serviços de streaming) e ajusta cada faixa em direção ao seu alvo, com um limite de max boost. Ao contrário do ReplayGain, não precisa de etiquetas nos seus ficheiros e funciona em qualquer fonte, em tempo real, sem alterar o áudio. Predefinições: Light, Standard, Strong e Night.
{{% /ls-details %}}

{{% ls-details title="O que é o Crossfeed e devo utilizá-lo?" closed="true" %}}
O Crossfeed mistura um pouco dos canais esquerdo e direito para que os auscultadores soem mais como altifalantes reais e menos como se o som estivesse preso na sua cabeça. É só para auscultadores, por isso desligue-o quando utilizar altifalantes. O Flacbox utiliza o método bs2b (Bauer), com predefinições como Chu Moy e Jan Meier.
{{% /ls-details %}}

{{% ls-details title="Qual é a diferença entre o Compressor e a Normalização de volume?" closed="true" %}}
A Normalização de volume iguala o volume entre músicas diferentes. O Compressor nivela as partes altas e baixas dentro de uma única música. Resolvem problemas diferentes e funcionam bem em conjunto, especialmente num carro ou num local barulhento.
{{% /ls-details %}}

{{% ls-details title="O que é a cadeia de Processamento de sinais (DSP)?" closed="true" %}}
É um rack montado por si em Definições > Leitor de áudio > Processamento de sinais. Adicione blocos como filtros, shelves, gain, soft clip, bit crusher, ring modulator, tremolo, delay e stereo width, coloque-os por qualquer ordem, ligue ou desligue cada um e aplique a cadeia a todos os canais, ao esquerdo ou ao direito. Como a ordem é importante, pode criar exatamente o som que pretende.
{{% /ls-details %}}

{{% ls-details title="Qual é a diferença entre o Equalizador, os efeitos e a cadeia DSP?" closed="true" %}}
O Equalizador é um controlo de tom simples de 10 bandas. Os Efeitos de áudio são ferramentas prontas (compressor, reverb, echo, etc.) com predefinições. A cadeia DSP é onde monta a sua própria ordem de efeitos a partir de blocos individuais. Pode utilizar os três ao mesmo tempo.
{{% /ls-details %}}

{{% ls-details title="Os efeitos alteram ou danificam os meus ficheiros de música?" closed="true" %}}
Não. Tudo é aplicado em tempo real enquanto a música toca. Os seus ficheiros nunca são alterados nem voltam a ser guardados. Desligue um efeito e o som original regressa imediatamente.
{{% /ls-details %}}

{{% ls-details title="Posso usar mais de um efeito ao mesmo tempo?" closed="true" %}}
Sim. Cada efeito tem o seu próprio botão e não há um botão principal, por isso qualquer combinação funciona. Por exemplo, Normalização de volume mais Compressor para uma audição uniforme, ou Freeverb mais Crossfeed com auscultadores, com o equalizador por cima.
{{% /ls-details %}}

{{% ls-details title="Porque é que os controlos do efeito estão esbatidos?" closed="true" %}}
O efeito está desligado. Ative o respetivo botão no topo do editor para utilizar os controlos. Todos os efeitos começam desligados por predefinição.
{{% /ls-details %}}

{{% ls-details title="O que significa a etiqueta Manual?" closed="true" %}}
Significa que moveu um slider para fora de uma predefinição, por isso o efeito está agora a utilizar os seus próprios valores personalizados em vez de uma predefinição com nome. Cada slider tem um botão de reposição, e escolher novamente uma predefinição substitui os seus valores manuais.
{{% /ls-details %}}

{{% ls-details title="Posso guardar e partilhar as minhas predefinições de equalizador?" closed="true" %}}
Sim. Além das 22 predefinições integradas, pode criar as suas, reordená-las e exportá-las ou importá-las para levar as suas definições para outro dispositivo.
{{% /ls-details %}}

{{% ls-details title="Os efeitos funcionam com CarPlay, streaming e reprodução em segundo plano?" closed="true" %}}
Sim. Os efeitos são executados dentro do motor BASS™, por isso aplicam-se a ficheiros locais, discos na nuvem, servidores multimédia, transmissões e música de módulo, e continuam a funcionar durante o CarPlay e a reprodução em segundo plano.
{{% /ls-details %}}

{{% ls-details title="Posso alterar a qualidade da saída de áudio?" closed="true" %}}
Sim. Em Definições > Leitor de áudio > Geral pode definir a taxa de amostragem de saída, o número de canais e o tamanho do buffer de acordo com os seus auscultadores, altifalantes ou DAC.
{{% /ls-details %}}

{{% ls-details title="Qual é uma boa configuração inicial para auscultadores?" closed="true" %}}
Ative a Normalização de volume (Standard), adicione um Compressor leve (Soft), escolha uma predefinição de equalizador de que goste e ative o Crossfeed (Chu Moy ou Jan Meier). Deixe o reverb, o echo e o distortion desligados, a menos que pretenda um som criativo.
{{% /ls-details %}}

---

*BASS é uma marca registada da Un4seen Developments Ltd. Consulte [un4seen.com](https://www.un4seen.com/). O Crossfeed utiliza o algoritmo bs2b (Bauer stereophonic-to-binaural); consulte a [página do projeto bs2b](https://bs2b.sourceforge.net/).*
