---
title: "Evertag 4.2: novas ligações na nuvem e opções do editor de tags"
date: 2026-05-09
description: "O Evertag 4.2 acrescenta ligações a Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, FTP, SFTP e NFS, renova o Wi-Fi Drive e atualiza a interface para o Liquid Glass. Este artigo explica também todas as definições do editor de tags — incluindo ID3v2.4 vs ID3v2.3, escala da capa, tags duplicadas, modos de envio para a nuvem e as opções certas para o Spotify e outros serviços de streaming."
keywords: ["Evertag 4.2", "atualização Evertag", "editor de tags ID3 iPhone", "ID3v2.4 vs ID3v2.3", "editar tags FLAC iOS", "editar tags MP3 iPhone", "editar capa do álbum iOS", "editor de tags para Spotify", "editor de tags Plex", "editor de tags Apple Music", "editor de tags na nuvem Evertag", "editor de tags Internxt", "editor de tags Proton Drive", "editor de tags QNAP", "editor de tags Nextcloud", "editor de tags Amazon S3", "editor de tags SFTP iPhone", "editor de tags FTP áudio", "editor de tags NFS iPhone", "Wi-Fi Drive editor de tags", "tags ID3 duplicadas", "escala da capa", "design Liquid Glass", "editor de metadados de áudio iOS 2026"]
tags: ["Evertag", "Evertag 4.2", "Editor de tags", "ID3", "ID3v2.4", "ID3v2.3", "Tags FLAC", "Tags MP3", "Capa de álbum", "Internxt", "Proton Drive", "QNAP", "Nextcloud", "Amazon S3", "SFTP", "FTP", "NFS", "Wi-Fi Drive", "Liquid Glass", "Novidades"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**Resumo:** O [Evertag 4.2](/products/evertag) é uma atualização importante do editor de tags de áudio para iPhone, iPad e Mac. Eliminámos bugs-chave de edição de tags e adicionámos mais de 6 novas ligações à nuvem e a servidores — **Internxt**, **Proton Drive**, **QNAP**, **Nextcloud**, **Amazon S3**, além dos protocolos **FTP**, **SFTP** e **NFS**. O Wi-Fi Drive ganhou uma interface renovada, modo de seleção múltipla, fila de envio mais inteligente e transferências mais rápidas. Toda a app está afinada para o design **Liquid Glass**. Este artigo aprofunda também as definições do editor de tags do Evertag — explicando **ID3v2.4 vs ID3v2.3**, **escala da capa**, **tags duplicadas**, **modos de envio para a nuvem**, **eliminação do ficheiro transferido** e exatamente que opções escolher se estiver a preparar áudio para **Spotify**, **Apple Music**, **Plex**, **Jellyfin** ou qualquer outro serviço de streaming.

---

## Olá a todos!

Chegou uma grande atualização do Evertag. Eliminámos bugs-chave de edição de tags e acrescentámos **mais de 6 novas ligações à nuvem e a servidores** para tornar a gestão dos metadados de áudio mais simples do que nunca — quer a sua biblioteca viva numa nuvem focada em privacidade, num NAS auto-alojado ou num servidor genérico FTP/SFTP/NFS.

[Transfira o Evertag 4.2 da App Store](https://apps.apple.com/app/evertag-audio-files-tag-editor/id1498082611) ou atualize a partir da sua versão atual.

## Suporte alargado a nuvem e servidores

O Evertag liga-se agora nativamente a uma gama mais ampla de opções de nuvem e armazenamento auto-alojado. Pode editar tags ID3, MP4, FLAC, OGG e APE em ficheiros que vivam em qualquer lado.

### Armazenamento na nuvem focado em privacidade: Internxt e Proton Drive

Se se preocupa com a encriptação ponto-a-ponto e o armazenamento de conhecimento zero, duas das nuvens mais respeitadas com foco em privacidade são agora nativas no Evertag:

- **Internxt** — nuvem espanhola open-source, com encriptação pós-quântica e em conformidade com o RGPD. Plano gratuito disponível.
- **Proton Drive** — armazenamento com encriptação ponto-a-ponto dos criadores do Proton Mail e do Proton VPN, com sede na Suíça. Plano gratuito disponível, com planos pagos para bibliotecas maiores.

Pode agora editar metadados diretamente em ficheiros de áudio guardados em qualquer um dos serviços — o ficheiro permanece encriptado em trânsito e apenas as novas tags são reescritas.

### Soluções auto-alojadas: QNAP, Nextcloud, Amazon S3

Para utilizadores que gerem a própria infraestrutura:

- **QNAP** — ligação API nativa a dispositivos QNAP NAS. Edite tags em ficheiros guardados no seu QNAP por Wi-Fi local ou acesso remoto.
- **Nextcloud** — ligue-se a qualquer instância Nextcloud auto-alojada ou gerida.
- **Amazon S3** — aponte o Evertag para qualquer bucket S3 (ou armazenamento compatível com S3 como Backblaze B2, Wasabi, MinIO, Cloudflare R2) e edite os metadados no local.

### Novos protocolos de rede: FTP, SFTP, NFS

O Evertag 4.2 acrescenta três protocolos clássicos para utilizadores com servidores próprios, homelabs ou NAS genéricos:

- **SFTP (SSH File Transfer Protocol)** — a resposta certa para **edição remota e segura de tags no seu próprio servidor**. O SFTP corre sobre SSH, por isso toda a transferência (autenticação e dados de áudio) é encriptada. Se tiver um VPS, servidor dedicado ou uma máquina Linux em casa com acesso SSH, pode editar tags em ficheiros remotos sem expor mais nada. Suporta autenticação por palavra-passe e por chave.
- **FTP** — o padrão histórico para transferência de ficheiros. Útil para NAS domésticos mais antigos que expõem FTP mas não têm uma API nativa.
- **NFS (Network File System)** — o protocolo de partilha de facto em Linux e na maioria dos NAS. Menor sobrecarga do que SMB no mesmo hardware.

> **Dica:** o SFTP é o protocolo a escolher para edição remota pela Internet aberta. O FTP e o NFS funcionam melhor na rede local — não os exponha à Internet a menos que os encapsule numa VPN.

## Melhorias do Wi-Fi Drive

O [**Wi-Fi Drive**](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/) é a funcionalidade integrada no Evertag para transferir ficheiros de áudio sem fios entre o computador e o iPhone ou iPad — sem iTunes, sem cabos, sem conta na nuvem. Ambos os dispositivos têm de estar na mesma rede Wi-Fi.

No Evertag 4.2, o Wi-Fi Drive recebe:

- **Interface renovada e moderna** — mais limpa, mais fácil de ler num relance e atualizada para o Liquid Glass.
- **Modo de seleção múltipla** — escolha vários ficheiros ou pastas e atua sobre eles em lote.
- **Fila de envio mais inteligente** — feedback de progresso mais claro e maior resistência a quebras de rede.
- **Velocidade e fiabilidade globais melhoradas** — transferências mais rápidas para bibliotecas grandes.

É a forma mais rápida de mover um lote de ficheiros de áudio do computador para o telemóvel, editar as tags e devolvê-los — sem qualquer serviço de terceiros.

## Definições do editor de tags: análise aprofundada

Esta é a parte que a maioria dos utilizadores nunca lê — e a parte que decide se as suas tags funcionam em todo o lado ou só em algumas apps. Abra o Evertag e entre na secção **definições do editor de etiquetas de áudio**. Eis o que cada opção realmente faz e qual escolher consoante o que pretende alcançar.

### Escala da capa

Quando guarda a capa do álbum dentro de um ficheiro de áudio, o Evertag pode redimensionar a imagem antes de a embeber. As opções disponíveis são:

- **Pequeno** — menor impacto no tamanho do ficheiro, qualidade de imagem mais baixa.
- **Médio** — escolha equilibrada para a maioria dos utilizadores.
- **Grande** — alta qualidade, adequada a leitores com ecrãs grandes e ao CarPlay.
- **Extra grande** — qualidade muito alta, aumento notório do tamanho do ficheiro.
- **Original (Desativado)** — embebe a capa na resolução original. **Sem qualquer redimensionamento.**

**Porque é que isto importa:**

- **Mais qualidade = ficheiro maior.** Uma capa de 3.000 × 3.000 píxeis pode acrescentar vários MB a cada faixa. Multiplicado por um álbum inteiro, o custo em disco soma-se rapidamente.
- **Alguns leitores não lidam bem com imagens embebidas muito grandes.** Aparelhos antigos, alguns sistemas de auto e certos leitores desktop legados podem encravar com capas acima de ~1.500 px ou recusar-se a mostrá-las.
- **Para a maioria dos fluxos de nuvem e streaming**, **Médio** ou **Grande** é o ponto certo. Utilize **Original** apenas quando precisar de qualidade de arquivo ou estiver a preparar ficheiros para um leitor em que confia.

> A opção **Original** faz parte da atualização de personalização premium do Evertag. Os tamanhos padrão (Pequeno/Médio/Grande/Extra grande) são gratuitos.

### Opções de gravação de tags: ID3v2.4 vs ID3v2.3

É a definição mais importante para a compatibilidade. ID3v2 é o formato de metadados utilizado dentro dos ficheiros MP3. Existem duas versões muito utilizadas, e diferem em pormenores subtis mas importantes.

#### ID3v2.4

- Mais recente, suporta a **codificação de texto UTF-8** — manipulação correta de escritas não latinas (chinês, russo, japonês, árabe, hebraico, etc.).
- Mais tipos de frame (volume relativo, predefinições de equalizador, etc.).
- **Recomendado para leitores modernos** que o suportem.

#### ID3v2.3

- Mais antigo mas **a versão de ID3 com maior compatibilidade universal**.
- Não suporta UTF-8 diretamente (usa UTF-16 para texto Unicode).
- **Recomendado quando precisa da máxima compatibilidade** com leitores antigos, sistemas de auto e algumas apps de desktop.

#### Quando ativar o ID3v2.4 no Evertag

- Utiliza **leitores de áudio modernos** como Evermusic, Plex, Jellyfin, Navidrome, foobar2000, VLC, Apple Music (versões atuais) ou leitores Android modernos. ✅ **Ative o ID3v2.4.**
- A sua biblioteca contém **caracteres não latinos** (chinês, coreano, japonês, russo, árabe, grego, hebraico). ✅ **Ative o ID3v2.4** — o UTF-8 trata-os de forma muito mais limpa.

#### Quando desativar o ID3v2.4 no Evertag (utilizar ID3v2.3)

- Está a preparar ficheiros para um **rádio de auto ou unidade central mais antigos** que não leem tags v2.4.
- Vê **texto ilegível ou tags em falta** em algumas apps após a edição — é um sinal claro de que aí não há suporte para v2.4. Volte para v2.3.
- Destina os ficheiros a **leitores desktop legados** ou leitores portáteis antigos (primeiros iPods, certos leitores MP3 dos anos 2000–2010).

> **Regra prática:** se as suas tags aparecem corretamente em todo o lado com v2.4, deixe ligado. Se mesmo um leitor importante mostrar caracteres errados, em branco ou não ler as tags, desative v2.4 e volte a guardar.

#### Duplicar etiquetas

Quando ativa **Duplicar etiquetas**, o Evertag escreve campos de metadados comuns (título, artista, álbum, etc.) em **ambas as secções ID3v1 e ID3v2** do ficheiro. Melhora a compatibilidade com leitores muito antigos que só leem ID3v1 (a tag original de 128 bytes no fim do ficheiro).

- **A maioria dos utilizadores não precisa.** Os leitores modernos leem primeiro o ID3v2.
- **Ative apenas se** lidar com hardware vintage ou software específico que ignora o ID3v2.

### Atualizar ficheiros online: como o Evertag gere edições na nuvem

Quando edita tags num ficheiro guardado numa nuvem ligada (Google Drive, Dropbox, OneDrive, iCloud, Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, SFTP, etc.), o Evertag tem de voltar a enviar o ficheiro modificado. O utilizador controla como:

- **Mostrar mensagem de confirmação** *(predefinição, recomendado)* — o Evertag pergunta antes de enviar. Melhor para utilizadores cautelosos e bibliotecas partilhadas.
- **Atualizar automaticamente os metadados do ficheiro** — envia em silêncio depois de cada edição. Melhor para utilizadores solo com ligações rápidas e fiáveis que editam muito.
- **Não atualizar os metadados do ficheiro** — o Evertag edita apenas a cópia local. Útil para pré-visualizar alterações sem enviar para a nuvem.

### Editar ficheiros online: limpeza do ficheiro local

Para editar um ficheiro remoto, o Evertag transfere-o primeiro para o dispositivo. Depois da edição, escolhe o que acontece a essa cópia local:

- **Eliminar sempre o ficheiro transferido** — o Evertag remove o ficheiro temporário após a edição. **Recomendado** se tiver pouco armazenamento ou trabalhar em ficheiros de outras pessoas.
- **Não eliminar o ficheiro transferido** — mantém o ficheiro editado no dispositivo. Útil se quiser uma cópia offline e uma cópia atualizada na nuvem.

### Botões no ecrã principal

O ecrã principal do editor de tags do Evertag pode mostrar ou esconder botões para operações individuais. Ative apenas os que realmente utiliza para manter a interface focada:

- **Pesquisar etiquetas de áudio automaticamente** — encontra metadados em falta online a partir da impressão de áudio do ficheiro.
- **Pesquisa manual de etiquetas de áudio** — pesquisa por título/artista quando a pesquisa automática falha.
- **Pesquisar capa de álbum** — encontra e embebe capas de alta qualidade.
- **Guardar capa do álbum** — exporta a capa embebida para a sua biblioteca de fotografias ou ficheiros.
- **Normalizar codificação** — corrige texto não latino mal codificado por codificações antigas (muito útil para faixas em cirílico, chinês e japonês ripadas com software legado).
- **Eliminar etiquetas de áudio** — remove todas as tags de um ficheiro. Útil antes de uma reetiquetagem limpa.

### Mostrar etiquetas estendidas

Ative esta opção para mostrar o conjunto completo de campos de metadados além do básico título/artista/álbum/ano — incluindo BPM, maestro, artista original, ambiente, copyright, codificador, comentários, letras e mais. Funcionalidade para utilizadores avançados; a maioria dos casuais não precisa.

### Editar ficheiros em simultâneo

Quando ativado, o Evertag permite editar metadados em **vários ficheiros selecionados ao mesmo tempo** — define o mesmo artista do álbum, ano ou género para um álbum inteiro numa única operação. É a forma mais rápida de organizar uma biblioteca grande e desorganizada.

## Editar tags para Spotify, Apple Music e plataformas de streaming

Uma pergunta comum: «editei as minhas tags no Evertag, enviei os ficheiros e o serviço de streaming mostra metadados errados. O que se passa?»

Resposta curta: **os serviços de streaming nem sempre respeitam as suas tags locais**. O Apple Music e o Spotify têm bases de dados internas próprias — quando reconhecem uma faixa, sobrescrevem os metadados apresentados com os deles. Mas para **ficheiros enviados**, os seus ficheiros locais (a função «Biblioteca» do Apple Music, os Ficheiros locais do Spotify) e os **envios de distribuidor para plataformas de streaming**, as suas tags importam mesmo. Aqui fica como configurar o Evertag em cada cenário:

### Preparar ficheiros para o Apple Music (Cloud Music Library / iTunes Match)

- **ID3v2.4: ON** — o Apple Music lida corretamente com UTF-8.
- **Capa: Grande** — as apps da Apple mostram bem capas grandes; Original é demasiado.
- **Duplicar etiquetas: OFF** — não são necessárias.
- Certifique-se de que **Artista do álbum** está corretamente preenchido — o Apple Music utiliza-o para agrupar.

### Preparar ficheiros para os Ficheiros locais do Spotify

Os Ficheiros locais do Spotify só mostram ficheiros bem etiquetados. As tags que o Spotify lê são limitadas.

- **ID3v2.4: ON** na maioria dos casos. Se uma faixa não aparecer corretamente no Spotify após a edição, **experimente guardar com ID3v2.4 OFF** (ou seja, como ID3v2.3) — o parser do Spotify tem sido historicamente conservador com v2.4.
- **Capa: Médio ou Grande** — o Spotify redimensiona-a de qualquer forma.
- Preencha pelo menos **Título**, **Artista**, **Álbum** e **Número da faixa**.

### Preparar ficheiros para envio por distribuidor (DistroKid, TuneCore, CD Baby, etc.)

Se for um artista a enviar trabalho próprio para plataformas de streaming, o seu distribuidor lê normalmente as tags mas também pede metadados na sua interface. De qualquer forma:

- **ID3v2.3** é muitas vezes a opção mais segura — muitas pipelines de distribuidor foram construídas há anos e preferem o formato antigo.
- Embeba uma capa **Grande** (a maioria dos distribuidores exige ≥ 1.400 × 1.400 px — verifique as respetivas diretrizes).
- Não dependa de tags estendidas — os distribuidores leem só os campos principais.

### Preparar ficheiros para Plex, Jellyfin, Navidrome, Subsonic, Emby

Estes servidores multimédia auto-alojados são muito tolerantes. Leem v2.3 e v2.4 sem problemas e lidam bem com UTF-8.

- **ID3v2.4: ON** está bem.
- **Capa: Grande** ou **Extra grande** — estes servidores servem capa a clientes móveis e ecrãs CarPlay, por isso a qualidade conta.
- **Artista do álbum** fortemente recomendado — é o que o Plex/Jellyfin utilizam para agrupar álbuns por artista corretamente.

### Preparar ficheiros para sistemas de auto e hardware antigo

- **ID3v2.4: OFF** (utilize ID3v2.3) — as unidades mais antigas não suportam v2.4, na maioria dos casos.
- **Capa: Médio** — muitos ecrãs de auto encravam com capas grandes embebidas.
- **Duplicar etiquetas: ON** — alguns sistemas de auto antigos só leem o fallback ID3v1.

## Outras melhorias

### Design Liquid Glass

A interface do Evertag 4.2 está afinada ao novo material **Liquid Glass** da Apple em toda a app — superfícies translúcidas, animações mais suaves e controlos refinados que se integram naturalmente em iOS, iPadOS e macOS.

### Bibliotecas de ligação atualizadas

Atualizámos as bibliotecas internas que o Evertag utiliza para falar com **WebDAV**, **SMB**, **DLNA**, **Dropbox**, **Google Drive**, **OneDrive** e outros serviços. Resultado: menos falhas de ligação em casos limite, melhor compatibilidade com versões mais recentes de servidor e maior fiabilidade na edição de tags em ficheiros remotos.

### Correções de tradução e localização

Várias correções de idioma na interface a partir do feedback direto dos utilizadores. Melhor encaixe do texto em botões mais pequenos em várias línguas.

### Pequenas melhorias inspiradas no vosso feedback

Muitas pequenas melhorias com base nas avaliações da App Store e nos e-mails para support@everappz.com. Lemos cada mensagem.

## Obtenha o Evertag 4.2

[**Transfira o Evertag na App Store**](https://apps.apple.com/app/evertag-audio-files-tag-editor/id1498082611) ou atualize através da App Store. O Evertag é uma transferência gratuita com atualizações opcionais dentro da app para funcionalidades avançadas. As novas ligações na nuvem, os protocolos de rede, as melhorias do Wi-Fi Drive e a UI Liquid Glass fazem parte da atualização base.

Se gosta da app, deixe uma avaliação na App Store — ajuda imenso. Tem feedback ou um problema? Escreva-nos para **support@everappz.com**. Lemos todas as mensagens.

## Perguntas frequentes

{{% ls-details title="O que há de novo no Evertag 4.2?" closed="true" %}}
O Evertag 4.2 acrescenta mais de 6 novas ligações à nuvem e a servidores (Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, FTP, SFTP, NFS), um Wi-Fi Drive renovado com seleção múltipla e fila de envio mais inteligente, atualizações de UI Liquid Glass, bibliotecas de ligação atualizadas, correções-chave de edição de tags e melhorias de tradução.
{{% /ls-details %}}

{{% ls-details title="Devo utilizar ID3v2.4 ou ID3v2.3 no Evertag?" closed="true" %}}
Utilize **ID3v2.4** para leitores modernos (Evermusic, Plex, Jellyfin, Apple Music, foobar2000, VLC, apps Android modernas) e para bibliotecas com caracteres não latinos — o suporte de UTF-8 dá tags mais limpas em chinês, coreano, japonês, russo, árabe e hebraico. Utilize **ID3v2.3** se as suas tags aparecerem incorretamente em algumas apps, se se destinarem a sistemas de auto antigos ou se uma pipeline de distribuidor de streaming rejeitar v2.4. Pode sempre alternar e voltar a guardar.
{{% /ls-details %}}

{{% ls-details title="Porque é que as minhas tags ficam erradas no Spotify depois de editar?" closed="true" %}}
O Spotify mostra sobretudo metadados do seu próprio catálogo — as suas tags locais só são utilizadas para «Ficheiros locais» ou para conteúdo que enviou como artista. Se estiver a etiquetar ficheiros para os Ficheiros locais do Spotify e não aparecerem corretamente, experimente desativar o ID3v2.4 no Evertag e guardar como ID3v2.3 — o parser do Spotify tem sido historicamente conservador com v2.4.
{{% /ls-details %}}

{{% ls-details title="Que tamanho de capa devo escolher no Evertag?" closed="true" %}}
Para a maioria dos utilizadores: **Grande**. Fica ótimo em telemóveis, iPads, Macs e ecrãs de auto modernos sem inflacionar demasiado os ficheiros. Utilize **Médio** se tiver uma biblioteca enorme e quiser poupar espaço em disco. Utilize **Original** (sem redimensionamento) só para masters de arquivo ou quando precisar mesmo de qualidade máxima — mas atenção, alguns leitores antigos têm dificuldade com capas embebidas muito grandes. **Original** faz parte da atualização de personalização premium do Evertag.
{{% /ls-details %}}

{{% ls-details title="Capas maiores tornam os meus ficheiros maiores?" closed="true" %}}
Sim. Embeber uma capa de 3.000 × 3.000 px pode acrescentar vários megabytes a um único ficheiro de áudio. Numa biblioteca de 1.000 faixas, dá gigabytes. Se tiver pouco armazenamento, utilize Médio ou Grande; se transmitir a partir de um NAS onde o tamanho não importa, Extra grande ou Original servem.
{{% /ls-details %}}

{{% ls-details title="O que é a opção Duplicar etiquetas e devo ativá-la?" closed="true" %}}
A opção Duplicar etiquetas escreve os metadados centrais nas secções ID3v1 (legacy 128 bytes) e ID3v2 (moderna) do ficheiro. Ative-a só se os ficheiros se destinarem a leitores muito antigos ou a hardware que lê ID3v1. Para tudo o que é moderno (smartphones, computadores, sistemas de auto recentes), deixe-a desativada.
{{% /ls-details %}}

{{% ls-details title="O Evertag edita tags diretamente em ficheiros na nuvem?" closed="true" %}}
Sim. Ligue-se à sua nuvem (Google Drive, Dropbox, OneDrive, iCloud Drive, Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, etc.) ou através de FTP/SFTP/NFS, abra um ficheiro e edite tags como se fosse local. O Evertag transfere o ficheiro, aplica as alterações e volta a enviar a versão atualizada. Pode escolher entre os modos «Mostrar mensagem de confirmação», «Atualizar automaticamente os metadados do ficheiro» ou «Não atualizar os metadados do ficheiro» nas definições.
{{% /ls-details %}}

{{% ls-details title="Posso editar tags FLAC no iPhone com o Evertag?" closed="true" %}}
Sim. O Evertag suporta FLAC, MP3, M4A/MP4, AIFF, WAV, OGG, APE e outros formatos importantes com pleno suporte de leitura/escrita de tags, incluindo capa embebida.
{{% /ls-details %}}

{{% ls-details title="Como edito tags em segurança no meu servidor doméstico com SFTP?" closed="true" %}}
Abra o Evertag, vá a Ligações, escolha SFTP e introduza o nome do anfitrião ou IP do servidor, a porta (normalmente 22), o nome de utilizador e uma palavra-passe ou uma chave SSH privada. O Evertag percorre as suas pastas remotas e edita tags diretamente com encriptação ponto a ponto sobre SSH.
{{% /ls-details %}}

{{% ls-details title="Posso editar tags em vários ficheiros ao mesmo tempo?" closed="true" %}}
Sim. Ative **Editar ficheiros em simultâneo** nas definições. Selecione vários ficheiros, abra o editor de tags e qualquer campo que altere aplica-se a todos os ficheiros selecionados. É a forma mais rápida de definir o mesmo artista do álbum, ano ou género num álbum inteiro.
{{% /ls-details %}}

{{% ls-details title="A atualização para o Evertag 4.2 é gratuita?" closed="true" %}}
Sim. O Evertag é uma transferência gratuita da App Store, e a 4.2 é uma atualização gratuita para todos os utilizadores existentes. As novas integrações na nuvem, as melhorias do Wi-Fi Drive e a UI Liquid Glass fazem parte da atualização base.
{{% /ls-details %}}

{{% ls-details title="Em que dispositivos está disponível o Evertag 4.2?" closed="true" %}}
O Evertag 4.2 corre em iPhone, iPad e Mac. A sincronização do iCloud Drive mantém as suas definições do editor de tags consistentes entre dispositivos.
{{% /ls-details %}}
