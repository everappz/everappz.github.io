---
title: "Evervideo 1.7: novo Plex, Jellyfin, streaming na nuvem, gestos de reprodução"
date: 2026-05-18
description: "O Evervideo 1.7 adiciona mais de 10 novas ligações — Plex, Jellyfin, Emby, Subsonic, Navidrome, Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, FTP, SFTP, NFS — além de novos gestos de reprodução (duplo toque para avançar, tocar sem soltar para velocidade 2x), um Wi-Fi Drive renovado com carregamento em lote e atualizações de interface Liquid Glass para iPhone, iPad e Mac."
keywords: ["Evervideo 1.7", "atualização Evervideo", "leitor de vídeo HD iPhone", "leitor de vídeo Plex iOS", "Jellyfin iPhone vídeo", "leitor de vídeo Emby iOS", "Subsonic vídeo iOS", "Navidrome vídeo iOS", "streaming de vídeo Internxt", "leitor de vídeo Proton Drive", "leitor de vídeo QNAP iPhone", "leitor de vídeo Nextcloud iOS", "streaming de vídeo Amazon S3", "leitor de vídeo SFTP iPhone", "leitor de vídeo FTP iOS", "streaming de vídeo NFS iPhone", "transmitir vídeo a partir do NAS iPhone", "leitor MKV iPhone", "gestos do leitor de vídeo iOS", "duplo toque para avançar vídeo", "transferência de vídeo Wi-Fi Drive iPhone", "design Liquid Glass", "leitor de vídeo na nuvem iOS 2026", "transmitir filmes da nuvem iPhone"]
tags: ["Evervideo", "Evervideo 1.7", "Plex", "Jellyfin", "Emby", "Subsonic", "Navidrome", "Internxt", "Proton Drive", "QNAP", "Nextcloud", "Amazon S3", "SFTP", "FTP", "NFS", "Wi-Fi Drive", "Gestos de reprodução", "Liquid Glass", "Novidades"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**Resumo:** O [Evervideo 1.7](/products/evervideo) é uma grande atualização do leitor de vídeo HD para iPhone, iPad e Mac. A versão adiciona mais de 10 novas ligações à nuvem, a NAS e a servidores multimédia — **Internxt**, **Proton Drive**, **QNAP**, **Nextcloud**, **Amazon S3**, além dos servidores multimédia mais populares **Plex**, **Subsonic**, **Navidrome**, **Jellyfin** e **Emby**, e três protocolos de rede: **FTP**, **SFTP** e **NFS**. Os novos **gestos de reprodução** permitem tocar duas vezes para avançar ou recuar, tocar sem soltar para reproduzir a 2x e tocar uma vez para alternar os controlos — tudo sem sair do modo de ecrã inteiro. O Wi-Fi Drive ganhou uma interface renovada com modo de seleção e uma fila de carregamento mais inteligente. Toda a aplicação foi ajustada ao novo design **Liquid Glass** da Apple.

---

## Olá a todos!

Chegou uma grande atualização do Evervideo. Esta é uma das maiores versões que já lançámos: **mais de 10 novas ligações à nuvem, a servidores e à rede**, **gestos de reprodução** totalmente novos para um controlo mais rápido em ecrã inteiro, uma experiência **Wi-Fi Drive** renovada e uma interface ajustada ao **Liquid Glass** no iPhone, iPad e Mac.

[Transfira o Evervideo 1.7 na App Store](https://apps.apple.com/app/evervideo-hd-video-player/id6602897336) ou atualize a partir da sua versão atual. Os utilizadores de Mac podem obter a [versão para computador aqui](https://apps.apple.com/app/evervideo/id6743504109).

## Mais de 10 novas ligações à nuvem, a NAS e a servidores multimédia

O Evervideo 1.7 alarga o que conta como a sua «biblioteca de vídeos». Quer os seus filmes, séries ou gravações estejam numa nuvem em que confia, num NAS em casa ou num servidor multimédia auto-alojado, o Evervideo pode agora transmiti-los diretamente — sem transferências, sem conversões, sem recodificação.

### Nuvem focada na privacidade: Internxt e Proton Drive

Se se preocupa com encriptação ponto a ponto e armazenamento zero-knowledge, duas das nuvens focadas na privacidade mais respeitadas estão agora integradas de forma nativa no Evervideo:

- **Internxt** — nuvem espanhola de código aberto, com encriptação pós-quântica, em conformidade com o RGPD. Plano gratuito disponível.
- **Proton Drive** — armazenamento com encriptação ponto a ponto dos criadores do Proton Mail e do Proton VPN, com sede na Suíça. Plano gratuito disponível e planos pagos para bibliotecas maiores.

Ligue-se uma vez e os seus vídeos serão transmitidos através do túnel encriptado — o Evervideo nunca vê os seus dados em texto simples, nem o servidor do fornecedor.

### Armazenamento auto-alojado: QNAP, Nextcloud, Amazon S3

Para utilizadores que mantêm a sua própria infraestrutura:

- **QNAP** — ligação nativa via API a dispositivos NAS QNAP para uma reprodução de vídeo rápida e fiável por Wi-Fi local ou acesso remoto. Transmita ficheiros MKV em 4K diretamente, sem recodificação.
- **Nextcloud** — ligue-se a qualquer instância Nextcloud, auto-alojada ou gerida. Ótimo se já migrou do Google Drive ou do Dropbox por motivos de privacidade.
- **Amazon S3** — aponte o Evervideo para qualquer bucket S3 (ou armazenamento compatível com S3, como Backblaze B2, Wasabi, MinIO, Cloudflare R2) e transmita a sua coleção diretamente.

### <a id="media-servers"></a>Servidores multimédia: Plex, Subsonic, Navidrome, Jellyfin, Emby

Esta é a grande novidade para os fãs de vídeo auto-alojado. O Evervideo 1.7 transforma o seu iPhone, iPad ou Mac num cliente de primeira linha para os servidores multimédia open-source e freemium mais populares:

- **Plex** — o Plex Media Server é **gratuito** para transferir e executar, com uma subscrição **Plex Pass** opcional para funcionalidades como sincronização móvel, transcodificação por hardware e TV em direto. O Evervideo funciona tanto com bibliotecas gratuitas como com Plex Pass — transmita a sua coleção completa de filmes e séries.
- **Subsonic** — o servidor original de streaming auto-alojado. O servidor oficial Subsonic é **pago** (1 USD/mês após 30 dias de avaliação), e o Evervideo também fala a API Subsonic com servidores de vídeo compatíveis.
- **Navidrome** — servidor moderno, leve, **totalmente gratuito e de código aberto**. Implementa a API Subsonic. Funciona num Raspberry Pi, num NAS ou em qualquer máquina Linux.
- **Jellyfin** — servidor multimédia **totalmente gratuito e de código aberto** (um fork comunitário do Emby). Trata de filmes, séries, música, livros e vídeos caseiros. Sem contas, sem telemetria, sem subscrições. A escolha preferida de quem quer streaming auto-alojado sem amarras comerciais.
- **Emby** — servidor multimédia **freemium**. O servidor central é gratuito; o **Emby Premiere** é uma compra única ou anual que desbloqueia apps móveis, sincronização offline, Modo Cinema e mais. O Evervideo liga-se tanto a bibliotecas gratuitas como Premiere.

Seja qual for o servidor que utiliza, o Evervideo transmite a sua biblioteca completa — filmes, séries, vídeos caseiros e faixas de legendas incorporadas — com o equalizador de vídeo, suporte 360°, Imagem em imagem, AirPlay e Chromecast.

### Novos protocolos de rede: FTP, SFTP, NFS

Para utilizadores com servidores personalizados, homelabs ou NAS genéricos que não incluem uma aplicação móvel polida, o Evervideo 1.7 adiciona três protocolos clássicos:

- **SFTP (SSH File Transfer Protocol)** — a resposta certa para **streaming seguro e remoto de vídeo a partir do seu próprio servidor**. O SFTP funciona sobre SSH, por isso toda a transferência (autenticação e dados de vídeo) é encriptada. Se tem um VPS, um servidor dedicado ou uma máquina Linux em casa com acesso SSH, pode colocar lá uma pasta de vídeos e transmiti-los pela Internet pública sem expor mais nada. Suporta autenticação por palavra-passe e por chave.
- **FTP** — o padrão de longa data para transferência de ficheiros. Útil se o seu **NAS doméstico** (Synology mais antigo, ASUS, D-Link, TerraMaster ou dispositivos genéricos) disponibiliza um servidor FTP, mas não tem integração nativa por API. Mais indicado para utilização dentro da sua rede local.
- **NFS (Network File System)** — o protocolo de partilha de facto no Linux e na maioria dos dispositivos NAS. As partilhas NFS são comuns em homelabs e pequenas redes empresariais; o Evervideo monta-as agora e transmite vídeo em 4K e HD com baixa sobrecarga.

> **Dica:** o SFTP é o protocolo indicado para streaming pela Internet aberta. O FTP e o NFS são melhores dentro da sua rede local — mantenha-os fora da Internet pública, a menos que estejam dentro de uma VPN.

## Novos gestos de reprodução

Ver vídeos em ecrã inteiro deve ser fácil. O Evervideo 1.7 introduz um conjunto simples de gestos de toque que permitem controlar a reprodução sem mostrar os controlos no ecrã — perfeito para filmes, palestras ou qualquer coisa que queira ver sem interrupções.

### Duplo toque — avançar ou recuar

Toque duas vezes no **lado direito** do ecrã para **avançar** um número configurável de segundos. Toque duas vezes no **lado esquerdo** para **recuar**. Pode alterar os intervalos (predefinição: 10 segundos) em **Definições → Leitor multimédia → Personalização**, em **Saltar para a frente** e **Saltar para trás** — escolha qualquer valor entre 5 segundos (para uma procura precisa) e 60 segundos (para saltar genéricos).

Este é o gesto que os utilizadores do YouTube e da Netflix reconhecem instantaneamente, e agora é nativo no Evervideo para qualquer vídeo, de qualquer fonte.

### Tocar sem soltar — velocidade 2x temporária

Mantenha o dedo premido em qualquer ponto do ecrã para **acelerar temporariamente a reprodução para 2x**. Solte para voltar à velocidade normal. Perfeito para:

- Saltar cenas lentas sem se comprometer com uma mudança permanente de velocidade.
- Percorrer rapidamente palestras, tutoriais ou podcasts para encontrar a parte relevante.
- Espreitar filmes antes de se comprometer a ver a versão completa.

O gesto de manter premido não altera a velocidade de reprodução guardada — solte e volta ao ponto onde estava.

### Toque único — mostrar / ocultar controlos

Um único toque no ecrã alterna os controlos de reprodução (reproduzir, pausar, barra de procura, legendas, equalizador). Toque uma vez para os mostrar e toque novamente para os ocultar. Combinado com o duplo toque e o toque longo, isto significa que pode passar quase um filme inteiro em modo de ecrã inteiro limpo e, ainda assim, procurar, pausar e avançar rapidamente sempre que precisar.

## Wi-Fi Drive: nova interface e carregamentos mais rápidos

O [**Wi-Fi Drive**](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/) é a funcionalidade integrada do Evervideo para **transferir vídeos sem fios do seu computador para o seu iPhone ou iPad — sem iTunes, sem cabos, sem conta na nuvem**. Ambos os dispositivos têm de estar na mesma rede Wi-Fi. Inicie o servidor na aplicação iOS e, depois:

- Abra o URL em qualquer navegador de computador (Safari, Chrome, Firefox, Edge), arraste os seus ficheiros de vídeo para a página e estes são carregados diretamente para o dispositivo, ou
- Monte o dispositivo como uma partilha de rede através do **Finder do Mac** («Ligar ao servidor…») ou do **Explorador de Ficheiros do Windows** (Mapear unidade de rede) com WebDAV.

É a forma mais rápida de mover uma grande coleção local de vídeos para o seu telemóvel ou tablet sem qualquer serviço de terceiros. Veja o [guia passo a passo aqui](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/).

No Evervideo 1.7, o Wi-Fi Drive ganha:

- **Interface de utilizador redesenhada** — mais limpa, mais fácil de ler à primeira vista e atualizada para Liquid Glass.
- **Novo modo de seleção para ações em lote** — selecione vários ficheiros ou pastas e atue sobre eles em massa (eliminar, mover, copiar).
- **Fila de carregamento de ficheiros melhorada** — melhor feedback de progresso e maior resiliência a falhas de rede, para que uma ligação Wi-Fi instável já não estrague uma transferência de 30 GB.
- **Melhor desempenho geral de transferência** — carregamentos mensuravelmente mais rápidos para bibliotecas grandes, especialmente para ficheiros MKV em 4K e coleções de filmes.

## Outras melhorias

### Atualizações de design Liquid Glass

A interface do Evervideo 1.7 foi atualizada para o novo material **Liquid Glass** da Apple em toda a aplicação — superfícies translúcidas, animações mais suaves e controlos refinados que se integram naturalmente no iOS 26, iPadOS 26 e macOS 26. O ecrã A reproduzir, o navegador de ficheiros e os ecrãs de definições foram todos reajustados para combinar com a nova estética do sistema.

### Bibliotecas de ligação atualizadas

Renovámos as bibliotecas subjacentes que o Evervideo utiliza para comunicar com **WebDAV**, **SMB**, **DLNA**, **Dropbox**, **Google Drive**, **OneDrive**, **iCloud Drive**, **MEGA** e outros serviços. O resultado: menos falhas de ligação em casos extremos, melhor suporte para versões mais recentes de servidores e maior fiabilidade ao transmitir vídeo em ligações mais lentas ou geograficamente distantes.

### Correções de erros de reprodução

- Corrigidos problemas de reprodução em certos servidores auto-alojados, em que as transmissões bloqueavam após uma procura em ficheiros MKV grandes.
- Melhor comportamento de retoma quando a rede falha brevemente a meio da reprodução.
- Sincronização de legendas mais suave em conteúdo de formato longo.

### Correções de localização

Correções de tradução em vários idiomas com base no feedback direto dos utilizadores. Melhor ajuste de texto em botões mais pequenos e em idiomas europeus mais longos (alemão, neerlandês, francês).

### Pequenos aperfeiçoamentos inspirados nos seus comentários

Muitas pequenas melhorias com base em avaliações da App Store e e-mails para support@everappz.com. Lemos todas as mensagens.

## Porque é que esta atualização é importante

O Evervideo 1.7 foi construído em torno de três ideias:

1. **Os seus vídeos, onde quer que os guarde.** Quer a sua biblioteca esteja no iCloud Drive, numa nuvem focada na privacidade como o Proton Drive ou o Internxt, num servidor multimédia como o Plex ou o Jellyfin, num NAS em casa ou num Raspberry Pi a executar o Navidrome — o Evervideo liga-se agora a tudo isso de forma nativa, com a mesma experiência de reprodução em todo o lado.
2. **Vídeo em ecrã inteiro sem esforço.** Os novos gestos de toque (duplo toque, tocar sem soltar, toque único) trazem o tipo de controlo fluido que as apps de streaming como o YouTube e a Netflix habituaram os utilizadores a esperar, aplicado à *sua* coleção de vídeos.
3. **Transferências mais rápidas a partir do seu computador.** Um Wi-Fi Drive renovado com seleção em lote e uma fila de carregamento mais inteligente torna a passagem de grandes coleções de filmes em 4K para o seu iPhone ou iPad genuinamente rápida — sem cabos, sem iTunes, sem compressão.

## Obtenha o Evervideo 1.7

[**Transfira o Evervideo na App Store**](https://apps.apple.com/app/evervideo-hd-video-player/id6602897336) ou atualize-o a partir da App Store. A [versão para Mac](https://apps.apple.com/app/evervideo/id6743504109) está disponível separadamente como app universal para Mac. O Evervideo é uma transferência gratuita com upgrades opcionais na aplicação para funcionalidades avançadas. As novas ligações à nuvem, o suporte de servidores multimédia, os gestos de reprodução, as melhorias do Wi-Fi Drive e a interface Liquid Glass fazem parte da atualização base.

Se gosta da aplicação, deixe uma avaliação na App Store — ajuda muito. Tem comentários ou encontrou um problema? Envie-nos um e-mail para **support@everappz.com**. Lemos todas as mensagens.

## Perguntas frequentes

{{% ls-details title="O que há de novo no Evervideo 1.7?" closed="true" %}}
O Evervideo 1.7 introduz suporte para mais de 10 novas ligações (Plex, Jellyfin, Emby, Subsonic, Navidrome, Internxt, Proton Drive, QNAP, Nextcloud, Amazon S3, FTP, SFTP, NFS), novos gestos de reprodução (duplo toque para avançar, tocar sem soltar para velocidade 2x, toque único para alternar os controlos), um Wi-Fi Drive redesenhado com modo de seleção e uma fila de carregamento mais inteligente, atualizações de design Liquid Glass, bibliotecas de ligação atualizadas e muitas correções de erros.
{{% /ls-details %}}

{{% ls-details title="O Evervideo funciona com o Plex?" closed="true" %}}
Sim. A partir do Evervideo 1.7, pode ligar-se a um Plex Media Server e transmitir a sua biblioteca de vídeo completa — filmes, séries e vídeos caseiros. O Plex Media Server é gratuito para executar; o Plex Pass é opcional. O Evervideo suporta configurações gratuitas e Plex Pass, incluindo reprodução direta de MKV, MP4, AVI, MOV e outros formatos sem recodificação.
{{% /ls-details %}}

{{% ls-details title="O Jellyfin ou o Navidrome são suportados no Evervideo?" closed="true" %}}
Sim. Tanto o Jellyfin como o Navidrome são totalmente suportados no Evervideo 1.7. O Jellyfin é um servidor multimédia gratuito e de código aberto que trata de vídeo e áudio. O Navidrome é um servidor gratuito e de código aberto que implementa a API Subsonic. O Evervideo liga-se a ambos de forma nativa.
{{% /ls-details %}}

{{% ls-details title="O Plex, Jellyfin, Emby, Navidrome e Subsonic são gratuitos?" closed="true" %}}
- **Plex** — o servidor é gratuito; o Plex Pass é um upgrade pago opcional.
- **Jellyfin** — totalmente gratuito e de código aberto.
- **Emby** — o servidor é gratuito; o Emby Premiere é pago e desbloqueia a sincronização móvel e o modo offline.
- **Navidrome** — totalmente gratuito e de código aberto.
- **Subsonic** — o servidor oficial custa 1 USD/mês após uma avaliação de 30 dias, mas a sua API é aberta e muitos servidores gratuitos (incluindo o Navidrome) implementam-na.
{{% /ls-details %}}

{{% ls-details title="Posso transmitir do meu NAS doméstico via SFTP, FTP ou NFS?" closed="true" %}}
Sim. O Evervideo 1.7 adiciona SFTP, FTP e NFS como tipos de ligação nativos. O SFTP é a escolha recomendada para streaming a partir do seu próprio servidor pela Internet pública, porque todo o tráfego é encriptado via SSH. O FTP e o NFS são melhores dentro da sua rede local ou atrás de uma VPN.
{{% /ls-details %}}

{{% ls-details title="Como ligo o Evervideo a um servidor personalizado através de SFTP?" closed="true" %}}
Abra o Evervideo, vá ao separador Ligações, escolha SFTP e introduza o nome do anfitrião ou o IP do servidor, a porta (normalmente 22), o nome de utilizador e uma palavra-passe ou chave SSH privada. O Evervideo navegará pelas suas pastas remotas e transmitirá ficheiros de vídeo diretamente com encriptação ponto a ponto.
{{% /ls-details %}}

{{% ls-details title="O Evervideo suporta Internxt e Proton Drive?" closed="true" %}}
Sim. Ambas as nuvens focadas na privacidade são suportadas a partir do Evervideo 1.7. Juntam-se ao MEGA e a outros serviços focados na privacidade já disponíveis na aplicação.
{{% /ls-details %}}

{{% ls-details title="Como funcionam os novos gestos de reprodução?" closed="true" %}}
Na reprodução de vídeo em ecrã inteiro, **toque duas vezes no lado direito** para avançar e **toque duas vezes no lado esquerdo** para recuar um intervalo configurável (predefinição de 10 segundos — altere-o nas Definições). **Toque sem soltar** em qualquer ponto do ecrã para acelerar temporariamente para 2x; solte para voltar ao normal. Um **toque único** em qualquer ponto alterna os controlos de reprodução (mostrar ou ocultar).
{{% /ls-details %}}

{{% ls-details title="Posso alterar o intervalo de salto do duplo toque?" closed="true" %}}
Sim. Vá a **Definições → Leitor multimédia → Personalização** e defina **Saltar para a frente** e **Saltar para trás** para um valor entre 5 e 60 segundos. A maioria dos utilizadores mantém-no em 10 ou 15 segundos.
{{% /ls-details %}}

{{% ls-details title="O que é o Wi-Fi Drive no Evervideo?" closed="true" %}}
O Wi-Fi Drive é a funcionalidade integrada de transferência de ficheiros sem fios do Evervideo. Permite carregar vídeos do seu computador para o seu iPhone ou iPad através da rede Wi-Fi local — sem iTunes, sem cabos, sem conta na nuvem. Pode utilizar qualquer navegador de computador ou um cliente WebDAV como o Finder do Mac ou o Explorador de Ficheiros do Windows. Veja o [guia completo do Wi-Fi Drive](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive/).
{{% /ls-details %}}

{{% ls-details title="O Evervideo reproduz MKV, AVI e outros formatos do Plex ou Jellyfin?" closed="true" %}}
Sim. O Evervideo reproduz praticamente qualquer formato de vídeo — MKV, AVI, MP4, MOV, FLV, WMV, WEBM, M4V, TS, 3GP — e transmite-os diretamente do Plex, Jellyfin, Emby e outros servidores multimédia sem exigir transcodificação para a maioria dos codecs. Isto significa menor carga de CPU no seu servidor e tempos de início mais rápidos.
{{% /ls-details %}}

{{% ls-details title="A atualização do Evervideo 1.7 é gratuita?" closed="true" %}}
Sim. O Evervideo é uma transferência gratuita na App Store, e a 1.7 é uma atualização gratuita para todos os utilizadores existentes. As novas integrações na nuvem, o suporte de servidores multimédia, os gestos de reprodução, as melhorias do Wi-Fi Drive e a interface Liquid Glass fazem parte da atualização base.
{{% /ls-details %}}

{{% ls-details title="Em que dispositivos está disponível o Evervideo 1.7?" closed="true" %}}
O Evervideo 1.7 funciona em iPhone, iPad e Mac. O AirPlay e o Chromecast permitem transmitir a reprodução para um ecrã maior. A sincronização do iCloud Drive mantém a sua biblioteca e as suas definições consistentes entre dispositivos.
{{% /ls-details %}}
