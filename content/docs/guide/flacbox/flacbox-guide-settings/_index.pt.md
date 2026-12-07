---
title: "Definições"
date: 2020-02-01
description: "Explore cada definição do Flacbox — desde preferências de reprodução, motor de áudio FFmpeg / sistema, saída de áudio Hi-Res, ajustes de equalizador, correção de tom, duração do buffer IO, sincronização de metadados, gestão de listas de reprodução, transferências de ficheiros, widgets do ecrã principal, Apple CarPlay, personalização da interface, idioma, código de acesso, cópia de segurança e restauro, e atualização Premium."
keywords: [
  "definições Flacbox", "configuração leitor áudio", "atualização Premium Flacbox",
  "WiFi Drive", "sincronização metadados", "equalizador", "velocidade reprodução",
  "duplicados lista reprodução", "definições gestor ficheiros", "sincronização música offline",
  "editor etiquetas áudio", "modo escuro", "restaurar compras", "cópia segurança definições",
  "definições widgets Flacbox", "definições CarPlay Flacbox",
  "Flacbox FFmpeg definições", "Flacbox definições taxa amostragem",
  "Flacbox definições correção tom", "Flacbox buffer IO",
  "Flacbox código acesso", "idioma Flacbox", "personalização Flacbox",
  "Flacbox análise"
]
tags: ["guia", "flacbox", "definicoes"]
readingTime: 16
---


O ecrã de Definições é o centro de controlo do Flacbox. A partir daqui pode atualizar para Premium, escolher o motor de reprodução (Padrão, Universal ou Efeitos sonoros), gerir a sua biblioteca musical, configurar o gestor de ficheiros, personalizar o editor de etiquetas de áudio, ativar widgets do ecrã principal e Apple CarPlay, fazer cópias de segurança dos seus dados, e aceder a ajuda e informações legais. As secções estão agrupadas sob cabeçalhos: Compras e atualizações, Preferências da aplicação, Ajuda, Feedback e mais e Informações legais e privacidade.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Settings Main Screen" image="/docs/guide/flacbox/img/settings-main.webp" >}}
{{< /cards >}}

## Atualizar para Premium

Atualize a aplicação para a versão Premium para remover todos os limites. A versão gratuita da aplicação oferece uma compra única vitalícia dentro da aplicação e duas opções de subscrição (1 mês e 1 ano) para remover todas as restrições e atualizar para Premium.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Upgrade to Premium" image="/docs/guide/flacbox/img/upgrade-to-premium.webp" >}}
{{< /cards >}}

A **Partilha em Família** está ativada para todas as compras e planos, pelo que pode partilhar a versão Premium com até cinco membros da sua família sem custos adicionais.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Select a Premium Plan" image="/docs/guide/flacbox/img/select-premium-plan.webp" >}}
{{< /cards >}}

Pode ler mais sobre compras e a versão Premium aqui: [Qual é a diferença entre Flacbox e Flacbox Premium](/docs/faq/flacbox/what-is-the-difference-between-flacbox-and-flacbox-premium/).

## Partilhar Compras entre iOS e Mac

As compras vitalícias e subscrições são partilhadas entre iOS e Mac através do iCloud, que sincroniza esta informação. Se tiver a versão Premium no seu dispositivo iOS, certifique-se de que tem a versão mais recente instalada e que o iCloud está ativado. Inicie a aplicação no iOS e aguarde um minuto para que as informações de compra sejam enviadas para o iCloud.

Também pode tentar tocar no botão Restaurar Compras nas definições da aplicação. Depois, instale a versão mais recente da aplicação a partir da App Store no seu Mac e inicie a aplicação. Certifique-se de que tem uma ligação à internet e está a usar a mesma conta iCloud e App Store no Mac que usou no iOS. Aguarde um minuto para que a aplicação transfira as informações de compra do iCloud — a versão Premium deve ativar-se no seu Mac automaticamente.

## Restaurar Compras num Novo Dispositivo

Para restaurar a sua compra num novo dispositivo, use o menu Compras → Restaurar Compras. Verá a lista das suas compras. Se não as vir todas, confirme que o dispositivo está ligado ao mesmo Apple ID que foi usado para fazer as compras e certifique-se de que o iCloud está ativado.

## Compras

Pode restaurar compras anteriores a partir deste menu. Se encontrar erros de ativação, tente ativar a opção Restaurar Compras ao Iniciar a Aplicação.

## Atualização de Software

Toque em Atualização de Software para verificar se está disponível uma versão mais recente do Flacbox. A aplicação irá comparar a sua versão instalada com a versão mais recente na App Store e informá-lo se uma atualização é recomendada.

## Novidades

Este menu está disponível depois de uma nova versão ser lançada. Mostra um resumo das alterações e novas funcionalidades na atualização mais recente.

## Leitor de Áudio

Esta secção configura o leitor de áudio e o motor de áudio subjacente, incluindo a escolha do motor de reprodução e as opções de saída de áudio Hi-Res.

### Geral

Estas definições cobrem os aspetos fundamentais do leitor de áudio — fila de reprodução, saída de áudio e guardar a fila de reprodução e a posição de reprodução.

- **Repetir** — escolha como o leitor de áudio se comporta quando uma faixa termina:
  - **Todos** — repete todas as faixas na sua fila.
  - **Um** — repete apenas a faixa atual.
  - **Parar** — pausa a reprodução quando a faixa atual termina.
  - **Desativado** — permite que a sua fila seja reproduzida sem repetir.
- **Aleatório** — aleatoriza a ordem das faixas na sua fila. Pode defini-lo como **Desativado** ou **Ativado**.
- **Motor de reprodução** — escolha o motor de áudio utilizado para reprodução:
  - **Padrão** — utiliza o descodificador integrado do sistema (AVPlayer) com aceleração por hardware e menor consumo de bateria. A correção de tom e a taxa de amostragem de saída de áudio não estão disponíveis.
  - **Universal** — utiliza o FFmpeg para todos os ficheiros de áudio, com suporte para uma vasta gama de formatos, correção de tom e taxa de amostragem de saída de áudio.
  - **Efeitos sonoros** — utiliza o motor BASS™, acrescentando efeitos de áudio e processamento digital de sinal à correção de tom e à taxa de amostragem de saída de áudio.
- **Taxa de Amostragem de Saída de Áudio** — ajuste a taxa de amostragem de saída. Valores disponíveis: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** e **384 kHz**.
- **Número de Canais de Saída de Áudio** — para sistemas multicanal com um DAC externo: Mono, Stereo, Center / Left / Right, Center / Left / Right / Surround, ITU BS.775-1, 5.1 Surround e SDDS.
- **Duração do Buffer IO de Saída de Áudio** — configure a duração do buffer. Um valor típico para minimizar a latência é cerca de **5 milissegundos (0,005 segundos)**. Teste diferentes durações no seu dispositivo.
- **Modo de Saída de Áudio (apenas iOS)** — configure o modo de saída de áudio misto. Instruções detalhadas [aqui](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Guardar Posição de Reprodução** — guarda e restaura a posição de reprodução para músicas na sua biblioteca musical.
- **Guardar fila de reprodução** — guarda a fila de reprodução antes de fechar a aplicação. Toque no botão de reprodução para restaurar a última fila de reprodução guardada e retomar de onde ficou.

Depois de ter ativado tanto **Guardar Posição de Reprodução** como **Guardar fila de reprodução**, abra qualquer pasta, álbum, artista ou género e verá um botão **Continuar Reprodução** no topo do ecrã.

### Personalização

A personalização permite-lhe personalizar o aspeto do ecrã do leitor de áudio, alterar os controlos disponíveis no ecrã principal, no ecrã bloqueado e na barra de estado, e configurar os controlos de salto de tempo.

- **Estilo do Ecrã do Leitor de Áudio** — configure o posicionamento dos elementos no ecrã do leitor de áudio.
- **Estilo de Deslocamento das Capas dos Álbuns** — configure o estilo de deslocamento preferido para as capas dos álbuns.
- **Elementos Adicionais** — ative elementos extra no ecrã do leitor de áudio. Informações do Formato de Áudio mostra as informações de áudio da faixa em reprodução acima da capa; Cursor de Volume de Áudio mostra o cursor de saída de áudio abaixo dos controlos de reprodução.
- **Ações no ecrã principal** — configure quais botões devem estar visíveis por predefinição: Modo de Repetição e Aleatório, Faixa seguinte, Faixa anterior, Saltar para trás, Saltar para a frente, Temporizador de Sono, Google Chromecast, AirPlay e Bluetooth, Equalizador de Áudio, Pesquisar, Marcadores, Letra, Velocidade, Adicionar Marcador, Adicionar aos Favoritos e mais.
- **Controlos de Reprodução no Ecrã Bloqueado** — escolha que controlos aparecem no ecrã bloqueado. Valores possíveis: Saltar para trás, Saltar para a frente, Adicionar Marcador, Adicionar aos Favoritos.
- **Saltar para a frente** e **Saltar para trás** — escolha o intervalo de tempo para cada botão de salto de tempo.

### Carregamento de Ficheiros

Durante o carregamento de ficheiros, pode alterar o tipo de rede. Opções disponíveis: **Wi-Fi**, **Wi-Fi e Dados Móveis**.

- **Tempo de Pré-carregamento** — defina o intervalo de tempo de buffering. Aumente se tiver uma ligação de rede fraca.
- **Usar URL Direto** — quando ativado, é usado um URL direto para carregar a música se o servidor suportar. Pode acelerar o carregamento mas pode afetar a estabilidade.

### Equalizador de Áudio

Configure o equalizador de áudio de 10 bandas, predefinições e pré-amplificador. Pode ler mais sobre como configurar o equalizador de áudio [aqui](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Velocidade de Reprodução

Ajuste a velocidade de reprodução de **0,02× a 3,00×**. Toque no ícone de definições no canto superior direito para mudar para **modo preciso**.

### Correção de Tom

Altere as definições de correção de tom ou mude para **modo preciso** com o botão no canto superior direito. Disponível com os motores de reprodução Universal e Efeitos sonoros, com um intervalo de **-1000 a +1000**.

### Cache de Reprodução

As músicas na fila são automaticamente transferidas para garantir uma reprodução suave. Se transferir manualmente ficheiros de áudio, pode desativar esta opção para evitar duplicados. Também pode configurar o tamanho da cache aqui.

### Temporizador de Sono

Ative um temporizador para parar automaticamente a reprodução após um período especificado. Toque no ícone de definições no canto superior direito para o **modo preciso** com granularidade minuto a minuto.

## Biblioteca

As definições da sua biblioteca musical — sincronização automática, leitura de metadados, carregamento de capas de álbuns, listas de reprodução, recentes e favoritos — estão aqui.

### Análise de metadados

Quando adiciona faixas à biblioteca, o **leitor de metadados** entra em ação. Este processo em segundo plano lê todos os metadados das suas faixas e organiza-as por Artista, Álbum, Género e Compositor. Pode ajustar a velocidade de leitura de metadados para carregar dados mais rapidamente (com custos de bateria). Também pode desativar o leitor de metadados e exibir nomes de ficheiros em vez de informações de tags.

O leitor de metadados **apenas atualiza metadados na sua biblioteca musical** e não altera os ficheiros armazenados na sua conta na nuvem ou no armazenamento local. Para editar metadados nos próprios ficheiros de áudio, use o **editor de etiquetas** integrado através da ação correspondente no menu de opções.

Quando **Análise em segundo plano** está ativa, o leitor continua a trabalhar em modo de segundo plano. Se a aplicação usar demasiada energia durante a reprodução de áudio, o iOS pode suspendê-la.

Se tiver uma grande coleção musical, execute a sincronização de metadados na versão desktop da aplicação e transfira a biblioteca musical sincronizada para iOS através de **Cópia de Segurança e Restauro**.

Quando **Normalizar a codificação de metadados** está ativado, a aplicação normaliza automaticamente a codificação de metadados para todas as músicas. Isto corrige codificações de tags corrompidas (por exemplo após editar ficheiros num PC Windows) e evita que caracteres incorretos apareçam nas informações das faixas.

**Recarregar Metadados** marca todos os ficheiros na sua biblioteca musical como tendo metadados em falta, o que faz com que o leitor de metadados atualize todos os registos.

**Iniciar análise de metadados** aciona manualmente o leitor de metadados. O progresso é mostrado abaixo da ação.

### Análise do armazenamento na nuvem

A sincronização online automática de música adiciona faixas de serviços na nuvem ligados à biblioteca musical automaticamente. Para a ativar, abra **Definições → Biblioteca → Análise do armazenamento na nuvem** e selecione **Pastas na nuvem**.

Com esta opção ativada, a aplicação analisa as pastas selecionadas, identifica ficheiros de áudio suportados e adiciona-os à sua biblioteca. Inicie ou pare a análise com a ação **Iniciar análise** / **Parar análise**.

A sincronização online funciona apenas quando a aplicação está em primeiro plano, por isso sincronizar uma biblioteca grande pode demorar algum tempo. Para acelerar, mantenha o Flacbox aberto, ligue o dispositivo à corrente e ative **Definições → Janela → Impedir o bloqueio do ecrã**.

Também pode escolher com que frequência a análise é executada com **Intervalo de análise**. Definir o intervalo para **Imediatamente** aciona uma sincronização sempre que abre a aplicação.

### Análise do armazenamento local

Configure a análise do armazenamento local e a sincronização de música offline.

#### Pastas Offline Sincronizadas

Quando marca uma pasta online no seu servidor na nuvem como disponível offline (com **Ativar modo offline** no menu **Mais Ações**), ela aparece aqui. O conteúdo da pasta é transferido para **Ficheiros Locais → Pastas Offline**. Quando a pasta online muda (ficheiros adicionados, removidos ou atualizados), a aplicação verifica as alterações e atualiza a cópia local no seu dispositivo. A lista de pastas offline encontra-se em **Definições → Gestor de ficheiros → Pastas offline sincronizadas**.

Neste ecrã pode iniciar manualmente a sincronização de pastas offline, revelar a pasta offline na pasta que a contém e desativar o modo offline para a pasta. Desativar o modo offline remove todas as cópias locais de ficheiros do seu dispositivo.

#### Intervalo de Tempo

Escolha com que frequência a aplicação verifica as pastas offline para modificações. Esta opção encontra-se em **Definições → Gestor de ficheiros → Intervalo de sincronização de pastas offline**.

#### Análise de pastas locais

Toque em **Iniciar análise** para pesquisar todas as pastas locais no diretório **Documentos** da aplicação para ficheiros de áudio suportados. Os ficheiros encontrados são adicionados à biblioteca musical automaticamente. Os ficheiros localizados no seu dispositivo mas fora do diretório Documentos da aplicação devem ser adicionados à biblioteca musical manualmente, pois a aplicação não pode aceder a eles devido a restrições de segurança do iOS / macOS.

**Importante:** É aconselhável iniciar periodicamente a sincronização de música offline para manter a sua biblioteca musical atualizada com os seus ficheiros locais.

### Personalização

Configure o estilo do ecrã da biblioteca musical. Duas opções disponíveis: **Menu simples** e **Menu com separadores**. Também pode ativar ou desativar capas de álbuns no ecrã de detalhes do álbum.

### Capas de Álbuns

Configure como a aplicação carrega e armazena as capas dos álbuns.

- **Tipo de Rede** — escolha **Wi-Fi** ou **Wi-Fi e Dados Móveis** para transferir capas.
- **Carregar capas de álbuns de ficheiros online** — quando ativado, as capas incorporadas são carregadas para ficheiros armazenados no armazenamento na nuvem. Pode usar dados de rede adicionais.
- **Pesquisar na Pasta** — quando ativado, se uma faixa não tiver capa incorporada, a aplicação procura imagens JPEG ou PNG na mesma pasta.
- **Qualidade** — selecione a qualidade das capas de álbuns armazenadas no seu dispositivo.
- **Mostrar na Pasta** — abra a pasta onde as capas de álbuns estão em cache.
- **Eliminar tudo** — elimine as capas de álbuns em cache para libertar espaço de armazenamento e forçar a aplicação a recarregá-las a pedido.

### Listas de Reprodução

Ative a opção para adicionar a mesma música a uma lista de reprodução duas vezes. Por predefinição, esta opção está desativada.

### Recentes

Gira a sua lista de músicas reproduzidas recentemente.

- **Eliminar Lista** — elimine toda a lista de músicas reproduzidas recentemente.
- **Número de itens na lista** — defina o número de itens que aparecem na lista.
- **Exportar lista** — exporte a sua lista de músicas reproduzidas recentemente como M3U, CSV ou TXT. Instruções detalhadas disponíveis [aqui](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favoritos

Gira a lista das suas músicas favoritas.

- **Edição Simultânea** — quando ativado, adicionar uma música aos favoritos adiciona-a tanto na biblioteca musical como na secção de ficheiros em simultâneo.
- **Eliminar Lista** — elimine toda a lista de músicas favoritas.
- **Exportar lista** — tal como Recentes, exporte favoritos como M3U, CSV ou TXT.

### Eliminar biblioteca

Apague a base de dados da biblioteca musical. Os seus ficheiros de música no armazenamento ficam intactos.

## Código de Acesso

Ative o ecrã de código de acesso para proteger os dados da sua aplicação com um código numérico de 4 dígitos. Quando ativado, ser-lhe-á pedido que introduza o código de acesso sempre que a aplicação for iniciada. Combine com iOS Face ID / Touch ID no dispositivo para proteção extra.

## Gestor de Ficheiros

A secção do Gestor de Ficheiros controla como os ficheiros são transferidos, armazenados e pré-visualizados.

### Tipo de rede para transferências de ficheiros

Escolha as suas preferências de rede para transferir ficheiros para o seu dispositivo.

### Limite de transferências de ficheiros em paralelo

Defina o número de fios de transferência paralelos. Um número maior acelera as transferências mas usa mais bateria.

### Tarefas de Transferência de Ficheiros

Exibe as tarefas de carregamento e transferência atualmente ativas.

### Transferências em Segundo Plano

Permita transferências enquanto a aplicação está em segundo plano. Se as transferências em segundo plano consumirem muita energia, o iOS pode suspender a aplicação.

### Guardar Ficheiros Transferidos Em

Escolha o diretório de transferências predefinido, ou peça à aplicação para perguntar sempre.

### Pastas Offline Sincronizadas

Gira a sincronização offline para pastas selecionadas. Para ativar a sincronização offline, toque no botão de três pontos ao lado de uma pasta e selecione **Ativar modo offline**. Os novos ficheiros adicionados à pasta na nuvem são transferidos para o seu dispositivo automaticamente. Leia mais sobre modos offline [aqui](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Intervalo de sincronização de pastas offline

Escolha com que frequência as pastas offline são sincronizadas. **Imediatamente** aciona uma sincronização sempre que abre a aplicação.

### Mostrar todas as extensões de nome de ficheiro

Mostrar nomes de ficheiros completos, incluindo extensões, no gestor de ficheiros.

### Editar Ficheiros Online

Desative a edição de ficheiros online para mudar para o modo só de leitura para os serviços na nuvem ligados e prevenir eliminações acidentais. Esta ação remove operações de edição de ficheiros da interface de utilizador.

### Ao abrir ficheiros externos nesta aplicação

Especifique como a aplicação trata os ficheiros importados de outras aplicações.

### Armazenamento de miniaturas

Gira e elimine miniaturas de ficheiros geradas para libertar espaço de armazenamento.

### Ficheiros temporários

Limpe a pasta de cache da aplicação para recuperar espaço de armazenamento.

## Editor de Tags de Áudio

Configure o editor de etiquetas de áudio integrado — útil para correção em lote de problemas de artista / álbum / ano / género / capa de álbum em ficheiros na nuvem e locais.

### Redimensionamento da Capa do Álbum

Escolha o método de redimensionamento usado quando uma capa de álbum é guardada nas etiquetas de áudio.

### Atualizar Ficheiros Online

Quando ativado, a aplicação atualiza automaticamente os metadados de um ficheiro no servidor na nuvem depois de terminar a edição.

### Editar ficheiros online

Escolha se a aplicação deve eliminar a cópia transferida depois de terminar a edição de um ficheiro online num servidor na nuvem: **Eliminar sempre o ficheiro transferido** ou **Não eliminar o ficheiro transferido**.

### Botões no ecrã principal

Escolha que botões são visíveis no ecrã principal do editor de etiquetas de áudio.

Para uma edição em lote mais profunda de muitos ficheiros de uma vez, instale a nossa aplicação companheira **Evertag**.

## Widgets

Ative os widgets para que a aplicação atualize os dados dos widgets durante a reprodução. As atualizações de widgets requerem energia adicional, por isso o interruptor está desativado por predefinição — ative-o apenas se realmente usar widgets no seu Ecrã principal ou Ecrã bloqueado.

Para adicionar widgets do Flacbox, mantenha premido o Ecrã principal ou o Ecrã bloqueado, toque em **+**, pesquise **Flacbox** e escolha um tamanho de widget. Os widgets mostram a capa atual, título da faixa e artista, e tocam diretamente para o leitor em ecrã completo. Os widgets também funcionam no macOS no Centro de Notificações.

## CarPlay

Altere as definições do CarPlay aqui. Este menu também está disponível dentro da interface CarPlay para poder ajustar a experiência enquanto conduz.

### Ordenar

Configure as opções de ordenação para todos os ecrãs do CarPlay.

### Itens por página

Escolha se a aplicação usa paginação no ecrã CarPlay. A paginação mantém os menus responsivos em bibliotecas grandes.

### Esquema de cores

Selecione o esquema de cores para o ecrã inicial do CarPlay.

### Mostrar Imagens

Desative imagens no ecrã CarPlay para otimizar a velocidade de carregamento e reduzir o uso de memória em bibliotecas grandes.

## Wi-Fi Drive

Ative o **Wi-Fi Drive** para transferir ficheiros de um computador para o seu dispositivo com um navegador web de desktop, Finder ou Explorador de Ficheiros. Instruções detalhadas sobre como usar o Wi-Fi Drive estão disponíveis [aqui](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalização

Personalize a interface de utilizador de acordo com as suas preferências.

### Esquema de Cores

Escolha o tema da interface de utilizador e ative o modo escuro. Quando **Automático** está selecionado, a aplicação segue as definições de aparência do dispositivo.

### Estilo de Fundo

Modifique o estilo de fundo da aplicação. Atualmente a única opção é **Capa de Álbum Desfocada**, que usa a capa da faixa em reprodução como fundo desfocado da aplicação.

### Aparência dos Itens na Lista

Ajuste como os itens são exibidos nas listas. Útil em ecrãs pequenos — pode deixar a aplicação ajustar automaticamente a altura da linha com base no conteúdo, ou mostrar ícones menores nas células da lista.

### Itens por página

Por predefinição, a aplicação usa paginação para acelerar o carregamento de conteúdo. Pode desativar a paginação para carregar tudo de uma vez.

### Estilo do Ecrã de Ficheiros Locais

Altere o estilo de apresentação da secção **Ficheiros Locais**.

### Estilo do ecrã da biblioteca

Personalize o aspeto do ecrã da **Biblioteca**. Esta opção encontra-se em **Definições → Biblioteca → Personalização**.

### Estilo do Ecrã do Leitor de Áudio

Configure o aspeto do ecrã do **Leitor de Áudio**. Esta opção encontra-se em **Definições → Leitor de áudio → Personalização**.

### Estilo do Menu de Contexto

Escolha o estilo do menu de contexto mostrado quando toca no botão **Mais Ações**.

## Janela

Configure preferências relacionadas com a janela.

### Nova janela

Abra uma janela adicional da aplicação para trabalhar em várias vistas lado a lado (disponível em dispositivos que suportam várias janelas).

### Impedir o bloqueio do ecrã

Escolha se o ecrã deve permanecer ativo enquanto estiver a usar a aplicação. Útil ao analisar bibliotecas grandes ou ao fazer trabalho prolongado de edição de tags.

## Acessibilidade

Ative o **Modo de Texto** para ocultar todas as imagens na interface de utilizador. O Modo de Texto é ativado automaticamente quando o VoiceOver está ativo e também é útil para configurações muito pequenas ou apenas de texto.

## Idioma

Altere o idioma da aplicação e substitua o predefinido do sistema. A alteração aplica-se depois de fechar completamente e reabrir o Flacbox. As localizações atualmente suportadas incluem: Africâner, Akan, Albanês, Amárico, Árabe, Arménio, Assamês, Aimará, Azerbaijano, Bambara, Bengali, Basco, Bielorrusso, Bósnio, Búlgaro, Birmanês, Catalão, Cebuano, Chinês (Simplificado), Chinês (Tradicional), Corso, Croata, Checo, Dinamarquês, Dhivehi, Dogri, Holandês, Inglês, Esperanto, Estónico, Ewe, Filipino, Finlandês, Francês, Galego, Ganda, Georgiano, Alemão, Grego, Guarani, Gujarati, Crioulo Haitiano, Hausa, Havaiano, Hebraico, Hindi, Hmong, Húngaro, Islandês, Igbo, Iloko, Indonésio, Irlandês, Italiano, Japonês, Javanês, Canarês, Cazaque, Khmer, Kinyarwanda, Coreano, Krio, Curdo, Curdo Sorani, Quirguiz, Laociano, Latim, Letão, Lingala, Lituano, Luxemburguês, Macedónico, Maithili, Malgaxe, Malaio, Malaiala, Maltês, Maori, Marata, Mizo, Mongol, Nepalês, Sotho do Norte, Norueguês Bokmål, Nyanja, Odia, Oromo, Pashto, Persa, Polaco, Português, Punjabi, Romeno, Russo, Samoano, Sânscrito, Gaélico Escocês, Sérvio, Shona, Sindhi, Cingalês, Eslovaco, Esloveno, Somali, Sotho do Sul, Espanhol, Sundanês, Suaíli, Sueco, Tajique, Tâmil, Tatar, Telugu, Tailandês, Tsonga, Turco, Turcomano, Ucraniano, Urdu, Uigur, Uzbeque, Vietnamita, Galês, Xhosa, Iídiche, Ioruba, Zulu.

## Cópia de segurança e restauro

Use esta funcionalidade para fazer cópia de segurança de todos os dados da sua aplicação ou migrá-los para outro dispositivo. Pode escolher o que incluir:

- **Base de Dados** — todas as suas faixas na biblioteca musical, incluindo listas de reprodução. As faixas offline não estão incluídas para manter o tamanho do ficheiro de cópia de segurança gerível.
- **Capas de Álbuns** — todas as capas de álbuns em cache.
- **Definições** — todas as definições da sua aplicação.

Toque em **Fazer Cópia de Segurança dos Dados da Aplicação** para iniciar a cópia de segurança. Os dados da aplicação são escritos num único ficheiro que pode usar mais tarde para restaurar o estado da aplicação num novo dispositivo ou depois de reinstalar a aplicação.

Para restaurar dados da aplicação num novo dispositivo, mova o ficheiro de cópia de segurança para o novo dispositivo através de um serviço na nuvem ligado ou iCloud e abra-o no novo dispositivo.

Instruções detalhadas passo a passo: [Como Transferir a Sua Biblioteca Musical Entre Dispositivos: Guia Passo a Passo](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Guia do utilizador

Aceda ao guia da aplicação para assistência e orientação sobre como usar a aplicação de forma eficaz.

## Perguntas Frequentes

Encontre respostas a perguntas comuns na secção FAQ.

## Enviar Comentários

Tem comentários ou precisa de assistência? Envie os seus comentários diretamente da aplicação para a nossa equipa de suporte.

## Partilhar Esta Aplicação

Partilhe a aplicação com os seus amigos para divulgar a palavra.

## Obter mais aplicações

Explore outras aplicações da Everappz.

## Termos e Condições

Descreve os termos e condições para usar a aplicação. Por favor leia-os antes de usar a aplicação.

## Política de Privacidade

Visite a página da política de privacidade para compreender as nossas práticas de tratamento de dados. Por favor leia-a antes de usar a aplicação.

## Análise e Recolha de Dados

Verifique quais serviços estão ativados para análise e recolha de dados e desative os que não quer.

## Avisos Legais

Contém informações sobre cada biblioteca usada na aplicação juntamente com o número de versão da aplicação e informações de compilação.
