---
title: "Evermusic 8.7: verdadeira reprodução sem intervalos, efeitos de áudio, normalização de volume e equalizador redesenhado"
date: 2026-07-05
description: "O Evermusic 8.7 para iPhone, iPad e Mac adiciona verdadeira reprodução sem intervalos, cinco efeitos de áudio de estúdio (reverb, delay, distorção, compressor, crossfeed), normalização de volume EBU R128, um equalizador de 10 bandas redesenhado com importação/exportação de predefinições, um motor de streaming AVAudioEngine reconstruído com suporte para FLAC e Ogg Vorbis, além de CarPlay e A reproduzir mais rápidos e precisos."
keywords: ["Evermusic 8.7", "atualização Evermusic", "reprodução sem intervalos real iPhone", "leitor de música sem intervalos iOS", "reprodução sem intervalos CarPlay", "efeitos de áudio leitor de música iPhone", "reverb delay distorção compressor crossfeed iOS", "crossfeed auscultadores iOS", "normalização de volume iPhone", "normalização de loudness leitor de música", "normalização EBU R128 iOS", "alternativa ao replay gain iPhone", "equalizador de 10 bandas iPhone", "equalizador gráfico app iOS", "importar exportar predefinições do equalizador", "leitor FLAC iPhone", "leitor Ogg Vorbis iOS", "leitor de música lossless iPhone 2026", "leitor de música AVAudioEngine", "leitor de música CarPlay iPhone", "precisão A reproduzir ecrã bloqueado", "leitor de música na nuvem iOS 2026"]
tags: ["Evermusic", "Evermusic 8.7", "Reprodução sem intervalos", "Efeitos de áudio", "Reverb", "Delay", "Distorção", "Compressor", "Crossfeed", "Normalização de volume", "EBU R128", "Equalizador", "FLAC", "Ogg Vorbis", "CarPlay", "A reproduzir", "Liquid Glass", "Novidades"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**Resumo:** O [Evermusic 8.7](/products/evermusic) é uma versão centrada na qualidade do som para iPhone, iPad e Mac. Traz **verdadeira reprodução sem intervalos** (sem pausas, cliques ou estalidos entre as faixas), um conjunto completo de **efeitos de áudio de estúdio** — Reverb, Delay, Distortion, Compressor e Crossfeed — e **normalização de volume EBU R128**, que mantém o loudness consistente de música para música sem etiquetas ReplayGain. O **equalizador de 10 bandas** foi redesenhado com novos controlos de deslize, troca de predefinições mais rápida, predefinições personalizadas que pode importar e exportar, e um esquema melhor no modo horizontal e no iPad. Internamente, um **motor de streaming AVAudioEngine reconstruído** melhora a fiabilidade e o suporte de formatos, incluindo **FLAC** e **Ogg Vorbis**. O **CarPlay** e o ecrã **A reproduzir** estão mais rápidos e precisos no ecrã bloqueado, no carro e nos comandos remotos dos auscultadores.

---

## Olá a todos!

O Evermusic 8.7 está disponível para transferência. Esta atualização é inteiramente sobre a forma como a sua música *soa*. Reconstruímos o motor de reprodução para uma verdadeira reprodução sem intervalos, adicionámos um conjunto de efeitos de áudio de nível de estúdio, introduzimos a normalização de loudness e redesenhámos o equalizador a partir dos controlos de deslize. Tudo está envolto no novo design **Liquid Glass** da Apple.

[Transfira o Evermusic 8.7 na App Store](https://apps.apple.com/app/evermusic-offline-music-player/id885367198) ou atualize a partir da sua versão existente. O Evermusic é de transferência gratuita, com atualizações opcionais na aplicação.

## Verdadeira reprodução sem intervalos

Reprodução sem intervalos significa que o silêncio entre duas faixas desapareceu. Sem pausa, sem clique, sem estalido — a música atual flui diretamente para a seguinte. Isto é importante sobretudo para música pensada para ser ouvida como um todo: **gravações ao vivo, misturas de DJ, obras clássicas e álbuns conceptuais** em que uma faixa se funde diretamente na seguinte.

Eis o que mudou tecnicamente. O motor de áudio do Evermusic mantém duas faixas em execução ao mesmo tempo: a que está a ouvir e a seguinte na fila. Enquanto a faixa atual toca, a seguinte já está a ser **obtida, descodificada e pré-armazenada em buffer** em segundo plano. Quando a faixa atual chega ao fim, o motor faz a transição para a faixa seguinte **dentro do leitor, e não dentro do fluxo de áudio**. O ciclo de renderização de saída continua a retirar amostras de áudio de um buffer circular contínuo sem nunca parar, pelo que o ouvinte nunca se apercebe de uma transição. A troca acontece entre amostras, e é exatamente por isso que não há intervalo audível.

Isto funciona da mesma forma quer o ficheiro esteja no seu dispositivo, na nuvem ou num servidor multimédia — o pré-buffer apenas começa um pouco mais cedo para fontes remotas.

## Efeitos de áudio de estúdio

O Evermusic 8.7 adiciona cinco efeitos de áudio em tempo real que pode empilhar sobre a sua música. Cada um funciona como um nó nativo de processamento de áudio no motor de reprodução, pelo que se aplica a tudo o que reproduz — ficheiros locais, streams na nuvem e rádio pela internet — sem recodificação.

Cada efeito inclui uma **biblioteca selecionada de predefinições** para obter um ótimo som com um toque, e o Evermusic **memoriza as suas definições exatas** entre sessões. Ajuste qualquer controlo e o efeito muda para um estado **Manual**, para que saiba sempre quando se afastou de uma predefinição.

### Reverb

Adiciona uma sensação de espaço, de uma sala fechada a uma catedral. Construído sobre o `AVAudioUnitReverb` da Apple, oferece **13 predefinições de ambiente** (Small Room, Medium Hall, Plate, Cathedral e outras), além de um controlo de **mistura wet/dry** de 0 a 100%, para que decida quanto espaço adicionar.

### Delay (eco)

Um eco clássico com **10 predefinições** — Slapback, Tape Echo, Dub, Ambient e outras. Pode ajustar o **tempo de delay** (até 2 segundos), o **feedback** (quantas repetições), um **corte passa-baixo** para aquecer as repetições e a **mistura wet/dry**.

### Distortion

De uma aspereza subtil à destruição lo-fi completa, alimentada pelo `AVAudioUnitDistortion` com **22 predefinições de carácter** (Bit Brush, Cellphone Concert, Radio Tower e outras), um controlo de drive **Pre-gain** (pré-ganho) e uma mistura wet/dry para voltar a misturar o efeito com o sinal limpo.

### Compressor

Um processador de dinâmica (o `AUDynamicsProcessor` da Apple) que equilibra passagens altas e baixas. Disponibiliza o conjunto completo de controlos profissionais — **limiar, rácio/margem, ataque, libertação, expansão e ganho de compensação** — com **10 predefinições** ajustadas para situações reais: Voice / Podcast, Late Night, Movie Dialog, Streaming Match e Maximum Loudness, entre outras.

### Crossfeed

O crossfeed torna a audição com auscultadores mais natural ao misturar um pouco do canal esquerdo no direito e vice-versa, tal como os seus ouvidos ouvem colunas reais. Baseia-se no conhecido algoritmo **Bauer stereophonic-to-binaural (bs2b)**, com controlo sobre o **nível de crossfeed** e a **frequência de corte**, e **6 predefinições**, incluindo as definições favoritas dos audiófilos *Chu Moy* e *Jan Meier*. É especialmente bom em misturas estéreo antigas das décadas de 1960 e 1970 com panorâmica extrema.

## Normalização de volume

Já criou uma lista de reprodução em que uma faixa rebenta os ouvidos e a seguinte é um sussurro? A normalização de volume resolve isso. O Evermusic 8.7 utiliza a **medição de loudness EBU R128** (a mesma norma ITU-R BS.1770 utilizada na radiodifusão e pelos serviços de streaming) para medir o loudness percebido real de cada faixa e conduzi-lo suavemente para um alvo consistente.

Ao contrário do ReplayGain, **não** exige quaisquer etiquetas nos seus ficheiros e **não** modifica o seu áudio. Funciona em tempo real em tudo o que reproduz, incluindo streams na nuvem e rádio ao vivo, e reinicia-se de forma limpa quando avança ou muda de faixa.

Quatro predefinições cobrem os casos comuns:

- **Light** — nivelamento suave (alvo −20 LUFS).
- **Standard** — a predefinição, loudness ao estilo do streaming (alvo −16 LUFS, até +12 dB de reforço para faixas silenciosas).
- **Strong** — correspondência agressiva para bibliotecas muito variadas (alvo −14 LUFS).
- **Night** — mais silencioso e consistente para audição noturna em volume baixo (alvo −23 LUFS).

Já não precisa de mexer no volume entre as músicas.

## Equalizador redesenhado

O **equalizador gráfico de 10 bandas** do Evermusic foi totalmente redesenhado. As bandas cobrem de **32 Hz a 16 kHz** (32, 64, 125, 250, 500 Hz, 1, 2, 4, 8, 16 kHz), cada uma ajustável de **−12 dB a +12 dB** em passos finos de 0,1 dB, com um **pré-amplificador** de −24 dB a +24 dB para evitar clipping ao reforçar.

O que há de novo no 8.7:

- **Novos controlos de deslize** — controlos precisos e reativos que adotam o aspeto do controlo de deslize nativo do sistema iOS 26 e o material **Liquid Glass**.
- **Troca de predefinições mais rápida e suave** — salte entre predefinições instantaneamente, com uma barra de predefinições horizontal redesenhada no modo vertical e uma coluna de predefinições vertical no modo horizontal.
- **Melhor esquema no modo horizontal e no iPad** — os controlos de deslize e o seletor de predefinições reorganizam-se para aproveitar a largura extra, em vez de se comprimirem numa coluna do tamanho de um telemóvel.
- **Predefinições personalizadas** — crie e guarde as suas próprias curvas, reordene-as e **importe e exporte** predefinições como ficheiros `.eqp` para as mover entre dispositivos ou partilhar.

O equalizador funciona nativamente no motor (`AVAudioUnitEQ`), pelo que se aplica a todas as fontes, e também funciona através de AirPlay, Chromecast e CarPlay, quando suportado.

## Motor de reprodução reconstruído

Internamente, o Evermusic 8.7 funciona sobre um **motor de streaming reconstruído**, baseado no `AVAudioEngine` da Apple, com um pipeline de renderização personalizado. É isto que torna possível a transição sem intervalos, a cadeia de efeitos e o equalizador, e também torna a reprodução do dia a dia mais fiável.

- **Suporte de formatos melhorado** — incluindo **FLAC** (via Core Audio) e **Ogg Vorbis** (via `libvorbisfile`), a par de MP3, AAC, Apple Lossless (ALAC), WAV, AIFF, AC-3, CAF e outros.
- **Buffer mais inteligente** — um pré-buffer adaptativo ajusta-se à sua ligação, com um buffer circular contínuo a alimentar a saída para que pequenas oscilações da rede não se transformem em cortes.
- **Recuperação automática** — uma máquina de estados de rebuffer e uma lógica de nova tentativa com recuo retomam a reprodução de forma limpa após um momento de sinal fraco, em vez de pararem a faixa.
- **Menos interrupções** — o mesmo motor gere ficheiros locais, streams na nuvem, servidores multimédia e rádio pela internet, pelo que o comportamento é consistente em todo o lado.

## A reproduzir e CarPlay

Os ecrãs que realmente consulta enquanto ouve — o **ecrã bloqueado**, o **CarPlay** e os botões de comando remoto do carro ou dos auscultadores — estão mais precisos e rápidos no 8.7.

- **Informações do A reproduzir mais precisas.** O Evermusic captura o estado do leitor sob um bloqueio antes de o publicar, pelo que o título, o tempo decorrido, a duração e o estado de reprodução/pausa nunca podem divergir entre si no ecrã bloqueado ou no carro. Os estados de buffer e de carregamento são agora comunicados corretamente, em vez de mostrar "a reproduzir" enquanto uma faixa ainda está a ser obtida.
- **Comandos remotos fiáveis.** Reproduzir, pausar, seguinte, anterior, avançar, saltar, aleatório, repetir e velocidade de reprodução respondem de forma consistente através dos botões dos auscultadores, dos comandos do carro e do ecrã bloqueado, com base no `MPRemoteCommandCenter`.
- **Capas mais rápidas no CarPlay.** As capas de álbum carregam agora várias vezes mais rápido em listas longas (ritmo de lote reduzido de 1,0 s para 0,25 s, com o primeiro ecrã visível a carregar imediatamente), e aparecem agora nas linhas compactas da lista do CarPlay no iOS 26, que antes não mostravam capa.
- **Correções de ordenação e estabilidade no CarPlay.** Ordenação mais rápida em bibliotecas grandes e proteção contra falhas em casos extremos ao deslocar listas longas.
- **Atualizações de metadados limitadas.** As atualizações do A reproduzir e dos comandos remotos são limitadas para que alterações rápidas não sobrecarreguem o sistema, o que mantém os controlos do ecrã bloqueado e do CarPlay reativos.

## Outras melhorias

- **Refinamentos do design Liquid Glass** em toda a aplicação — superfícies translúcidas, animações mais suaves e controlos refinados no iOS, iPadOS e macOS.
- **Novos widgets do ecrã principal** com uma lógica de atualização melhorada que os mantém sincronizados sem gastar bateria extra.
- Correções para versões recentes do iOS.
- Correções de localização em vários idiomas.
- Muitas melhorias menores baseadas nos seus e-mails e avaliações na App Store.

## Porque é que esta atualização é importante

O Evermusic 8.7 foi construído em torno de uma ideia: **a sua música deve soar o melhor possível, em qualquer fonte.**

1. **Álbuns inteiros, tal como foram concebidos.** A verdadeira reprodução sem intervalos significa que sets ao vivo, misturas de DJ e álbuns conceptuais são finalmente reproduzidos tal como o artista os masterizou.
2. **Um estúdio no seu bolso.** Reverb, Delay, Distortion, Compressor, Crossfeed, um equalizador redesenhado e normalização de loudness dão-lhe controlo real sobre o seu som, não apenas um interruptor de ligar/desligar.
3. **A mesma experiência em todo o lado.** Ficheiros locais, unidades na nuvem, servidores multimédia e rádio pela internet passam todos pelo mesmo motor reconstruído, com um A reproduzir preciso e um CarPlay mais rápido por cima.

## Obtenha o Evermusic 8.7

[**Transfira o Evermusic na App Store**](https://apps.apple.com/app/evermusic-offline-music-player/id885367198) ou atualize dentro da App Store. O Evermusic é de transferência gratuita, com atualizações opcionais na aplicação para funcionalidades avançadas.

Se gosta da aplicação, deixe uma avaliação na App Store — ajuda mesmo. Tem um comentário ou encontrou um problema? Escreva-nos para **support@everappz.com**. Lemos todas as mensagens.

## Perguntas frequentes

{{% ls-details title="O que há de novo no Evermusic 8.7?" closed="true" %}}
O Evermusic 8.7 adiciona verdadeira reprodução sem intervalos, cinco efeitos de áudio de estúdio (Reverb, Delay, Distortion, Compressor e Crossfeed), normalização de volume EBU R128, um equalizador de 10 bandas redesenhado com predefinições personalizadas e importação/exportação, um motor de streaming AVAudioEngine reconstruído com suporte de formatos melhorado (incluindo FLAC e Ogg Vorbis), CarPlay e A reproduzir mais rápidos e precisos, atualizações do design Liquid Glass, widgets do ecrã principal renovados e correções de erros e de localização.
{{% /ls-details %}}

{{% ls-details title="O Evermusic tem verdadeira reprodução sem intervalos?" closed="true" %}}
Sim. A partir do Evermusic 8.7, a reprodução é verdadeiramente sem intervalos: não há pausa, clique ou estalido entre as faixas. O motor faz o pré-buffer e descodifica a faixa seguinte enquanto a atual toca, e faz a transição entre amostras de áudio num buffer circular contínuo, de modo que a passagem é inaudível. Funciona com ficheiros locais, streams na nuvem e servidores multimédia, e é ideal para álbuns ao vivo, misturas de DJ e álbuns conceptuais.
{{% /ls-details %}}

{{% ls-details title="Que efeitos de áudio inclui o Evermusic 8.7?" closed="true" %}}
Cinco efeitos em tempo real: **Reverb** (13 predefinições de ambiente, mistura wet/dry), **Delay/Echo** (10 predefinições com tempo de delay, feedback, passa-baixo e mistura), **Distortion** (22 predefinições de carácter com pré-ganho e mistura), **Compressor** (um processador de dinâmica completo com limiar, rácio, ataque, libertação, expansão e ganho de compensação, além de 10 predefinições) e **Crossfeed** (crossfeed para auscultadores Bauer bs2b com controlos de nível e corte e 6 predefinições). Cada efeito inclui predefinições selecionadas, e as suas definições personalizadas são memorizadas entre sessões.
{{% /ls-details %}}

{{% ls-details title="O que é o crossfeed e porque o utilizaria?" closed="true" %}}
O crossfeed mistura uma pequena quantidade filtrada de cada canal estéreo no outro, tal como os seus ouvidos ouvem naturalmente colunas reais numa sala. Com auscultadores, isto reduz a separação exagerada "dentro da cabeça" de gravações com panorâmica extrema e torna as audições longas mais confortáveis. O Evermusic utiliza o conhecido algoritmo Bauer stereophonic-to-binaural (bs2b) e inclui predefinições como Chu Moy e Jan Meier. É especialmente eficaz em misturas estéreo antigas das décadas de 1960 e 1970.
{{% /ls-details %}}

{{% ls-details title="Como funciona a normalização de volume no Evermusic?" closed="true" %}}
O Evermusic 8.7 mede o loudness percebido de cada faixa com a norma EBU R128 (ITU-R BS.1770) em tempo real e ajusta suavemente o nível em direção a um alvo consistente, para que as faixas não deem saltos de volume. Não exige etiquetas ReplayGain e não altera os seus ficheiros. Há quatro predefinições disponíveis — Light (−20 LUFS), Standard (−16 LUFS), Strong (−14 LUFS) e Night (−23 LUFS) — e a normalização reinicia-se de forma limpa quando avança ou muda de faixa.
{{% /ls-details %}}

{{% ls-details title="A normalização de volume do Evermusic é a mesma coisa que o ReplayGain?" closed="true" %}}
Alcança o mesmo objetivo — loudness consistente entre as faixas — mas funciona de forma diferente. O ReplayGain depende de etiquetas de loudness guardadas dentro dos seus ficheiros. O normalizador do Evermusic mede o loudness em tempo real com a EBU R128, pelo que funciona em qualquer fonte, incluindo streams na nuvem e rádio pela internet, mesmo quando os ficheiros não têm qualquer etiqueta.
{{% /ls-details %}}

{{% ls-details title="Quantas bandas tem o equalizador do Evermusic e posso criar as minhas próprias predefinições?" closed="true" %}}
O equalizador do Evermusic é um equalizador gráfico de 10 bandas que cobre de 32 Hz a 16 kHz, com cada banda ajustável de −12 dB a +12 dB em passos de 0,1 dB e um pré-amplificador de −24 dB a +24 dB. Inclui predefinições integradas, permite criar e guardar predefinições personalizadas e suporta a importação e exportação de predefinições como ficheiros .eqp, para que as possa mover ou partilhar entre dispositivos.
{{% /ls-details %}}

{{% ls-details title="O que mudou no equalizador do Evermusic 8.7?" closed="true" %}}
O equalizador foi redesenhado com novos controlos de deslize mais precisos que adotam o aspeto do controlo de deslize do sistema iOS 26 e do Liquid Glass, troca de predefinições mais rápida e suave, e um esquema melhor no modo horizontal e no iPad (uma barra de predefinições horizontal no modo vertical e uma coluna de predefinições vertical no modo horizontal). São suportadas predefinições personalizadas e a importação/exportação de .eqp.
{{% /ls-details %}}

{{% ls-details title="O Evermusic 8.7 suporta FLAC e Ogg Vorbis?" closed="true" %}}
Sim. O motor reconstruído reproduz FLAC (via Core Audio) e Ogg Vorbis (via libvorbisfile), a par de MP3, AAC, Apple Lossless (ALAC), WAV, AIFF, AC-3, CAF e outros, a partir de ficheiros locais, unidades na nuvem e servidores multimédia.
{{% /ls-details %}}

{{% ls-details title="O que melhorou no CarPlay e no ecrã bloqueado?" closed="true" %}}
As capas de álbum do CarPlay carregam várias vezes mais rápido em listas longas e aparecem agora nas linhas compactas da lista do iOS 26, que antes não mostravam nenhuma. As informações do A reproduzir no ecrã bloqueado e no CarPlay estão mais precisas — o título, o tempo decorrido, a duração e o estado de reprodução/pausa são capturados em conjunto para que não possam divergir, e os estados de buffer são comunicados corretamente. Os comandos remotos (reproduzir, pausar, seguinte, anterior, avançar, aleatório, repetir, velocidade) respondem de forma fiável através dos auscultadores e do carro, e a ordenação do CarPlay em bibliotecas grandes está mais rápida.
{{% /ls-details %}}

{{% ls-details title="Os efeitos de áudio e o equalizador funcionam com streaming na nuvem e CarPlay?" closed="true" %}}
Sim. Os efeitos, o equalizador e a normalização de volume funcionam nativamente dentro do motor de reprodução, pelo que se aplicam a tudo o que o Evermusic reproduz — ficheiros locais, unidades na nuvem, servidores multimédia e rádio pela internet — e continuam a funcionar durante a reprodução no CarPlay e, quando suportado, através de AirPlay e Chromecast.
{{% /ls-details %}}

{{% ls-details title="A atualização para o Evermusic 8.7 é gratuita e que dispositivos suporta?" closed="true" %}}
Sim. O Evermusic é de transferência gratuita na App Store, e o 8.7 é uma atualização gratuita para os utilizadores existentes, com atualizações opcionais na aplicação para funcionalidades avançadas. Funciona em iPhone, iPad e Mac. O CarPlay requer um veículo ou sistema multimédia compatível com CarPlay.
{{% /ls-details %}}
