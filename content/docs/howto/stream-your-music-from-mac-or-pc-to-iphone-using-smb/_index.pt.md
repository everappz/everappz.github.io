---
title: "Transmita a sua música do Mac ou PC para o iPhone através de SMB"
description: "Saiba como transmitir a sua coleção de música do Mac ou PC Windows para o seu iPhone ou iPad com o Evermusic e o protocolo SMB. Um guia simples, passo a passo, para estabelecer ligação e desfrutar do áudio sem sincronização."
date: 2016-05-29
readingTime: 3
tags: ["cloud", "streaming", "computer", "mp3", "file", "downloader", "manager", "pc", "mac", "sharing", "windows", "smb"]
keywords: ["transmitir música do Mac para iPhone", "SMB streaming de áudio iOS", "configuração Evermusic SMB", "ligar música PC iPhone", "partilhar música Mac iOS", "SMB Windows streaming de ficheiros", "acesso Evermusic pastas PC"]
---

{{< ls-author-byline >}}


**Resumo:** Utilize a aplicação Evermusic para iPhone ou iPad para transmitir música do seu Mac ou PC Windows através da rede local com SMB. Sem sincronização, sem cópias -- basta ativar a partilha de ficheiros no seu computador, estabelecer ligação na app e reproduzir. A configuração demora menos de 5 minutos.

Está a afogar-se num mar de música no seu MAC ou PC e quer desfrutar dela sem complicações no seu iPhone ou iPad? Não procure mais: o Evermusic é a solução. Com o Evermusic, é incrivelmente simples ligar o seu computador através do protocolo SMB e transmitir as suas músicas favoritas sem se preocupar em ocupar espaço extra no dispositivo ou lidar com problemas de sincronização. Eis um guia passo a passo para começar:

## Passo 1: Ative o protocolo SMB no seu computador

![Evermusic - Suporte SMB - Ecrã de partilha do Mac](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_4c8f67e6cad0498080909244213f84af~mv2.png)

### Se utiliza um MAC

- Abra Preferências do Sistema -> Partilha.
- Ative o serviço Partilha de ficheiros.
- Na secção "Pastas partilhadas", adicione a sua pasta de música, selecione um utilizador e defina os níveis de permissão (Leitura e escrita ou Só de leitura).
- Para maior comodidade, pode selecionar "Todos: Só de leitura" para a pasta de música, tornando-a facilmente acessível no Evermusic.
- Não se esqueça de tomar nota do URL do seu computador (smb://192.168.xx.xx) para os próximos passos.

![Evermusic - Suporte SMB - Ecrã de partilha de ficheiros](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_32c05fd0930a4ec28256afe40c0ba8a5~mv2.png)

- Toque em "Opções" e ative "Partilhar ficheiros e pastas através de SMB".
- Ative "Partilha de ficheiros do Windows" para as contas disponíveis.

![Evermusic - Suporte SMB - Ecrã de partilha de ficheiros e pastas](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_26acaa067aae40788465c1698b0458dc~mv2.png)

### Se utiliza um PC Windows

![Evermusic - Suporte SMB - Partilhar ficheiros no Windows](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_c503c5d0d1f44daeb14d5a4cadfe9ac2~mv2.png)

- Clique com o botão direito do rato na sua pasta de música.
- Selecione "Propriedades".
- Abra o separador "Partilha".
- Clique em "Partilhar..."
- Escolha as pessoas com quem pretende partilhar e defina os respetivos níveis de permissão.
- Tal como no MAC, pode optar por "Todos: Leitura" para a pasta de música selecionada.
- Clique em "Concluído" para guardar as suas definições.

![Evermusic - Suporte SMB - Pasta partilhada no Windows](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_350e2dca694b41bcade8f455acc4e481~mv2.png)

## Passo 2: Adicione o seu computador automaticamente

- Agora, abra o Evermusic e vá ao separador "Ligações" ("Rede" se estiver a utilizar uma versão antiga da app).
- Se vir o seu computador depois de tocar em "Dispositivos disponíveis" na secção "Rede local" ("Partilhas disponíveis" se estiver a utilizar uma versão antiga da app) e tiver selecionado "Todos: Só de leitura" no passo anterior, basta tocar no seu computador e a ligação será estabelecida automaticamente.
- Se isso não acontecer, pode adicionar o seu computador manualmente.

![Evermusic - Suporte SMB - Ecrã de ligação de conta](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_b1a1b89d7756458c952957fc2dd05582~mv2.jpg)

## Passo 3: Adicione o seu computador manualmente

- Toque em "Ligar um armazenamento na nuvem" ("Adicionar conta" se estiver a utilizar uma versão antiga da app)
- Selecione "SMB" na lista de servidores disponíveis no ecrã seguinte.
- No ecrã de definições "SMB":
  - Introduza o URL do servidor com o caminho da pasta partilhada. Pode introduzir o nome do servidor ou o IP do servidor. Por exemplo:
  
    ```
    smb://ameleshko.local/Music/
    smb://192.168.0.102/Music/
    smb://192.168.0.102/
    ```
  
  - Introduza o seu nome de utilizador e palavra-passe ou deixe esses campos em branco se tiver selecionado "Todos: Só de leitura" no passo anterior.
  - O campo "WORKGROUP" é opcional e deve ser utilizado se tiver um domínio Active Directory.

![Evermusic - Suporte SMB - Ecrã de introdução de credenciais](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_9e043c2fa28d4932a7e7fb7e01df6923~mv2.jpg)

Depois de ligar a sua conta SMB, esta aparecerá na secção "Armazenamento na nuvem" ("Contas"). Toque na conta ligada para a abrir, navegue até à pasta de música e toque em qualquer ficheiro de áudio para iniciar o leitor.

![Evermusic - Suporte SMB - Ecrã da pasta ligada aberta](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_d517e0d9a8ae4d5d973f0b42e396dc71~mv2.jpg)

Desfrute da sua coleção de música sem complicações no seu iPhone ou iPad com o Evermusic.

![Evermusic - Suporte SMB - Ecrã do leitor de áudio](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_fa2058e0ed9d48e0921b7229e5747f02~mv2.jpg)

## Passo 4: Solução alternativa para SMB2

Se tiver problemas ao navegar pelas pastas ou ao reproduzir ficheiros que contêm símbolos especiais (como ü, ö, é), isso pode estar relacionado com o protocolo SMB2. Estamos a trabalhar ativamente para resolver este problema.

Como solução temporária, experimente ativar o SMB 1 no seu servidor e nas definições da app. Em alternativa, pode ligar-se ao seu servidor SMB através do menu de abertura de ficheiros do sistema. Veja como:

1. Navegue até "Ficheiros locais".
2. Percorra para baixo até à secção "Ficheiros neste dispositivo" e toque em "Abrir os ficheiros..." ou "Abrir as pastas..."
3. Localize o seu servidor e selecione os ficheiros ou pastas de que precisa.
4. Toque em "Abrir" para confirmar a sua seleção.

## Passo 5: Solução alternativa com WebDAV

Além disso, pode tentar ligar-se ao seu NAS através dos protocolos WebDAV ou DLNA, se forem suportados.

Seguindo estes passos, pode contornar os problemas relacionados com símbolos especiais nos nomes dos ficheiros e continuar a desfrutar dos seus ficheiros multimédia.

P.S. Também pode transferir ficheiros de áudio do seu MAC/PC para o iPhone através da Partilha de Ficheiros do iTunes e reproduzir ficheiros de áudio locais. Saiba mais sobre esta funcionalidade no nosso guia: [Como reproduzir ficheiros do iTunes no iPhone](/docs/howto/how-to-play-local-itunes-files-on-my-iphone).

## Perguntas frequentes

{{% ls-details title="Posso transmitir música do meu PC para o meu iPhone sem o iTunes?" closed="true" %}}
Sim. O Evermusic liga-se ao seu PC via SMB na sua rede Wi-Fi local. O iTunes não é necessário. Basta ativar a partilha de ficheiros no seu PC e estabelecer ligação na app.
{{% /ls-details %}}

{{% ls-details title="O streaming SMB utiliza dados móveis?" closed="true" %}}
Não. O SMB funciona através da sua rede Wi-Fi local. Não é necessária ligação à internet nem dados móveis.
{{% /ls-details %}}

{{% ls-details title="Que formatos de áudio o Evermusic suporta via SMB?" closed="true" %}}
O Evermusic suporta MP3, FLAC, AAC, WAV, AIFF, OGG, WMA, ALAC e outros formatos de áudio comuns. Os ficheiros são reproduzidos diretamente a partir da partilha SMB.
{{% /ls-details %}}

{{% ls-details title="Posso transmitir música de um NAS para o meu iPhone?" closed="true" %}}
Sim. Se o seu NAS suportar SMB (a maioria suporta, incluindo Synology, QNAP e WD My Cloud), pode ligar-se a ele seguindo os mesmos passos deste guia.
{{% /ls-details %}}

{{% ls-details title="Preciso de manter o meu computador ligado durante o streaming?" closed="true" %}}
Sim. Como o Evermusic transmite ficheiros diretamente do seu computador, este tem de estar ligado e na mesma rede que o seu iPhone.
{{% /ls-details %}}

{{% ls-details title="Existe um limite de tamanho de ficheiro para o streaming SMB?" closed="true" %}}
Não. O Evermusic transmite ficheiros de qualquer tamanho via SMB. Ficheiros lossless de grande dimensão (FLAC, WAV) funcionam sem problemas.
{{% /ls-details %}}
