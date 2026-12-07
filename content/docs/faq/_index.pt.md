---
date: '2025-06-12T17:00:00+00:00'
title: 'Perguntas frequentes'
description: 'Encontre respostas para perguntas comuns sobre o Evermusic, Flacbox, Evervideo e Evertag. Explore funcionalidades como streaming na nuvem, gestão de ficheiros, opções de reprodução, edição de metadados e muito mais.'
keywords: [
  "Evermusic FAQ", "suporte Flacbox", "ajuda Evervideo", "perguntas Evertag",
  "como utilizar o Evermusic", "resolução de problemas do leitor de música na nuvem", "guia de reprodução offline",
  "suporte editor de etiquetas de áudio", "problemas de streaming de vídeo", "tutorial de transferência de ficheiros"
]
tags: [
  "FAQ", "ajuda", "suporte", "evermusic", "flacbox", "evervideo", "evertag",
  "configuração na nuvem", "problemas de reprodução", "gestão de ficheiros", "edição de metadados",
  "resolução de problemas", "modo offline", "leitor de música", "leitor de vídeo"
]
---


{{< ls-lottie src="/images/juicy-json/juicy-woman-focused-on-online-learning.json" width="85%" >}}

## Aprenda a utilizar as nossas aplicações

Procura respostas ou ajuda para utilizar uma das nossas aplicações? Está no sítio certo.

As nossas páginas de FAQ vão ajudá-lo a ligar armazenamento na nuvem, gerir ficheiros de música e vídeo, configurar a reprodução offline, ajustar as definições do equalizador, corrigir metadados e muito mais.

Explore abaixo as FAQ da sua aplicação para começar, ou consulte as perguntas e respostas comuns que recebemos por e-mail dos utilizadores.

## Escolha a sua aplicação

{{< ls-product-doc-cards section="faq" >}}

## Problemas comuns e respostas

<div class="hx:mt-6"></div>

<div class="hx:w-full">

{{% ls-details title="Porque é que não consigo iniciar sessão no pCloud numa versão mais antiga do iOS (15.8.4)?" closed="true" %}}
A página web de início de sessão do pCloud pode não ser apresentada corretamente em versões mais antigas do iOS, como a 15.8.4, o que impede a introdução do e-mail e da palavra-passe no ecrã de ligação à nuvem.<br><br>

Como solução alternativa, pode utilizar o protocolo **WebDAV**, que é suportado pelo pCloud e funciona de forma fiável em todas as versões do iOS.

**Configuração WebDAV:**<br>
- **Servidores dos EUA:** `https://webdav.pcloud.com`  
- **Servidores europeus:** `https://ewebdav.pcloud.com`  
- **Nome de utilizador:** O seu endereço de e-mail do pCloud  
- **Palavra-passe:** A palavra-passe da sua conta pCloud  

Abra a aplicação → Ligações → Ligar um armazenamento na nuvem → Escolha **WebDAV** → Introduza as suas credenciais e o URL do servidor.

Este método permite-lhe ligar-se ao seu armazenamento pCloud e aceder aos seus ficheiros sem problemas em dispositivos mais antigos.
{{% /ls-details %}}

{{% ls-details title="Como reproduzir música por AirPlay no Mac (macOS)?" closed="true" %}}
A versão para macOS da aplicação não inclui botões de ligação AirPlay, Chromecast ou Bluetooth integrados como no iOS.<br><br>

Para utilizar o **AirPlay** no seu MacBook Pro, siga estes passos:

1. Vá ao **canto superior direito** do ecrã e abra o **Centro de controlo** (junto ao relógio).  
2. Clique no ícone **Som/Volume**.  
3. No ecrã seguinte, clique em **AirPlay** para ver a lista de todos os dispositivos AirPlay disponíveis.  
4. Selecione o dispositivo pretendido para começar a transmitir a sua música.  

Isto encaminha todo o áudio do sistema (incluindo o do Evermusic ou Flacbox) para o dispositivo AirPlay escolhido.
{{% /ls-details %}}

{{% ls-details title="Porque é que a minha compra Premium não está ativada no Mac se a fiz no iPhone?" closed="true" %}}
As compras vitalícias e as subscrições são sincronizadas entre o iOS e o Mac através do **iCloud**.<br><br>

Para ativar o Premium no seu Mac:<br>
- Certifique-se de que tem a versão mais recente da aplicação instalada em ambos os dispositivos<br>
- Ative o **iCloud** em ambos os dispositivos<br>
- Inicie a aplicação no seu dispositivo iOS e aguarde 1 minuto para que as informações de compra sejam enviadas<br>
- No seu Mac, instale a aplicação a partir da App Store com o mesmo **Apple ID**<br>
- Inicie a aplicação e aguarde alguns segundos para que as informações sejam sincronizadas<br>
- Em alternativa, toque em **Restaurar compras** nas definições da aplicação em ambos os dispositivos<br><br>

As suas funcionalidades Premium deverão então ser ativadas automaticamente no Mac.
{{% /ls-details %}}

{{% ls-details title="Como posso sincronizar listas de reprodução automaticamente entre dispositivos?" closed="true" %}}
Atualmente **não existe sincronização automática** de listas de reprodução.<br><br>

Pode utilizar uma das seguintes opções:<br>
- **Cópia de segurança e restauro** das definições da aplicação: [Como transferir a sua biblioteca de música entre dispositivos no Evermusic: guia passo a passo](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/)<br>
- **Exportar a lista de reprodução para M3U** e depois importá-la noutro dispositivo:<br>
  - [Como exportar listas de reprodução](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/)<br>
  - [Como importar listas de reprodução](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/)<br>
- **Arquivar a lista de reprodução ou os álbuns** e transferi-los em ZIP:<br>
  - [Guia de arquivo de listas de reprodução](/docs/howto/how-to-archive-zip-playlists-albums-artists-and-genres-in-evermusic-flacbox-and-transfer-to/)
{{% /ls-details %}}

{{% ls-details title="É seguro utilizar as vossas aplicações? Posso desativar a análise?" closed="true" %}}
Sim, a sua privacidade é a nossa principal prioridade.<br><br>

- Todos os dados — ficheiros de música, definições, inícios de sessão na nuvem — permanecem no seu dispositivo<br>
- As credenciais de início de sessão são armazenadas em segurança no **iOS Keychain**<br>
- Recolhemos apenas relatórios anónimos de falhas e de utilização<br>
- Pode optar por não participar em **Definições da aplicação → Análise e recolha de dados**<br><br>

Mais informações:<br>
- [Política de privacidade](/legal/privacy-policy/)<br>
- [Segurança Apple Keychain](https://support.apple.com/guide/security/keychain-data-protection-secb0694df1a/web)<br><br>

Se utilizar anúncios personalizados, o Google Mobile Ads exige que as definições de consentimento sejam apresentadas.<br>
Os utilizadores Premium não veem anúncios e o SDK de anúncios fica completamente desativado.
{{% /ls-details %}}

{{% ls-details title="As vossas aplicações suportam a Partilha com a família?" closed="true" %}}
Sim, a Partilha com a família é suportada.<br><br>

Para partilhar compras dentro da aplicação:<br>
- Certifique-se de que a compra está configurada para ser partilhada com o seu grupo familiar<br>
- No dispositivo do membro da família, vá a **Definições > Compras > Restaurar compras**<br>
- Isto pede os dados de compra aos servidores da Apple e ativa-os no dispositivo desse membro
{{% /ls-details %}}

{{% ls-details title="Como acelerar a sincronização de metadados e da nuvem?" closed="true" %}}
Para melhorar a velocidade de sincronização, ative as tarefas em segundo plano:<br><br>

- **Definições → Biblioteca → Análise de metadados → Análise em segundo plano**<br>
- **Definições → Biblioteca → Análise do armazenamento na nuvem → Análise em segundo plano**<br><br>

Além disso, no macOS, aumente a velocidade de leitura de metadados em **Definições → Biblioteca → Análise de metadados → Velocidade de leitura de metadados**.<br>
Se o leitor estiver ativo (áudio a tocar), o iOS não suspende a aplicação, o que permite uma sincronização contínua.
{{% /ls-details %}}

{{% ls-details title="Como posso cancelar a minha subscrição?" closed="true" %}}
Pode cancelar a sua subscrição seguindo as instruções oficiais da Apple:<br>
👉 [Como cancelar uma subscrição](https://support.apple.com/en-us/118428)
{{% /ls-details %}}

{{% ls-details title="Como ligar e transmitir áudio a partir do WD MyCloud EX2 Ultra?" closed="true" %}}

Quando adiciona uma ligação na aplicação através de **Ligações > Ligar um armazenamento na nuvem > My Cloud Home**, esta foi oficialmente concebida para suportar dispositivos **WD MyCloud Home**.<br>
O WD MyCloud EX2 Ultra utiliza acesso restrito para aplicações.<br><br>

No entanto, se conseguiu ligar-se com êxito a um **WD MyCloud EX2 Ultra**, **WD MyCloud Mirror** ou outro modelo de armazenamento **WD MyCloud**, pode continuar a utilizá-lo com a seguinte solução alternativa:<br><br>

1. Abra **Ligações → Ligar um armazenamento na nuvem → My Cloud Home**<br>
2. Crie uma pasta com o gestor de ficheiros integrado<br>
3. Carregue ficheiros de música para esta pasta<br>
4. Estes ficarão armazenados numa "sandbox" acessível apenas pela aplicação<br>
5. Agora pode transmiti-los ou transferi-los diretamente<br><br>

⚠️ Apenas as pastas criadas pela aplicação serão acessíveis a partir do NAS.
{{% /ls-details %}}

{{% ls-details title="Como me ligo ao Koofr.eu?" closed="true" %}}
Pode ligar o Koofr através de **WebDAV**.<br><br>

- Guia de configuração do Koofr WebDAV: [blog koofr.eu](https://koofr.eu/blog/posts/3-ways-to-map-koofr-as-a-network-drive-explained)<br>
- Guia WebDAV do Evermusic/Flacbox: [Como ligar armazenamento NAS através de WebDAV e ouvir música no iPhone ou Mac](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/)
{{% /ls-details %}}

{{% ls-details title="Quais são os esquemas de URL da aplicação?" closed="true" %}}
Estes são os esquemas suportados:<br><br>

**Evermusic**<br>
- iOS (ícone azul): `lsevermusic://`<br>
- macOS: `lsevermusicmac://`<br>
- iOS (ícone vermelho): `lsevermusicpro://`<br><br>

**Flacbox**<br>
- iOS: `lsflap://`<br>
- macOS: `lsflapmac://`<br><br>

**Evertag**<br>
- iOS: `lsevertag://`<br>
- macOS: `lsevertagmac://`<br><br>

**Evervideo**<br>
- iOS: `lsevervideo://`<br>
- macOS: `lsevervideomac://`
{{% /ls-details %}}

{{% ls-details title="A música deixa de tocar quando a aplicação está em segundo plano — como corrigir?" closed="true" %}}
Se a aplicação bloquear ou entrar em pausa em segundo plano:<br>
- Vá a **Definições > Biblioteca > Análise do armazenamento na nuvem > Análise em segundo plano → Desativar**<br>
- **Definições > Biblioteca > Análise de metadados > Análise em segundo plano → Desativar**<br>
- **Definições > Gestor de ficheiros > Transferências em segundo plano → Desativar**
{{% /ls-details %}}

{{% ls-details title="A reprodução sem intervalos não está a funcionar — como corrigir?" closed="true" %}}
A reprodução sem intervalos depende da versão do iOS e do motor de áudio.<br>
Experimente mudar o motor de áudio:<br>
- Vá a **Definições → Leitor de áudio → Geral → Motor de reprodução**<br>
- Selecione **Efeitos sonoros** — a reprodução sem intervalos só funciona com este motor
{{% /ls-details %}}

{{% ls-details title="Porque é que a aplicação mostra apenas 100 itens numa lista?" closed="true" %}}
A aplicação utiliza paginação por motivos de desempenho.<br>
Para a desativar:<br>
- Vá a **Definições → Personalização → Itens por página → Todos os itens**<br>
Agora todos os itens serão carregados de uma só vez.
{{% /ls-details %}}

{{% ls-details title="Porque é que aparecem caracteres estranhos nos metadados?" closed="true" %}}
Experimente ativar a normalização de metadados:<br>
- **Definições → Biblioteca → Análise de metadados → Normalizar a codificação de metadados**
{{% /ls-details %}}

{{% ls-details title="Porque é que a aplicação não consegue ler nomes de pastas com caracteres especiais?" closed="true" %}}
Este é um problema conhecido do **protocolo SMB2**.<br><br>

Experimente as seguintes soluções:<br>
- Ative o **SMB1** no servidor e nas definições da aplicação<br>
- Utilize o **seletor de ficheiros do sistema**:<br>
  - Vá a **Ficheiros locais > Ficheiros neste iPhone/iPad/Mac > Abrir os ficheiros...**<br>
  - Selecione pastas/ficheiros através do menu nativo da Apple<br><br>

Em alternativa, ligue-se através de **WebDAV** ou **DLNA** se o seu NAS os suportar.
{{% /ls-details %}}

{{% ls-details title="Como carregar e gerir música no iCloud?" closed="true" %}}
– **Como carrego música para o iCloud?**  <br>
Aceda a [https://www.icloud.com](https://www.icloud.com) no seu navegador, crie uma pasta e carregue os seus ficheiros de música diretamente a partir do seu Mac ou PC.<br>

– **Como giro o armazenamento do iCloud?**  <br>
Tem duas opções:  <br>
1. Utilize [https://www.icloud.com](https://www.icloud.com) no seu navegador para organizar, carregar ou eliminar ficheiros.<br>  
2. Na aplicação, depois de se ligar ao iCloud através de **Ligações → Ligar um armazenamento na nuvem → iCloud Drive**, utilize o gestor de ficheiros integrado para carregar, transferir, mudar o nome de pastas ou eliminar ficheiros diretamente no seu armazenamento iCloud — sem os guardar no dispositivo.<br>

⚠️ Tenha cuidado ao eliminar ficheiros. A aplicação elimina-os permanentemente (não vão para o lixo e não podem ser recuperados).<br>

Saiba mais aqui: [Como transmitir música do iCloud Drive no iPhone ou Mac](/docs/howto/how-to-listen-to-music-from-icloud-drive-on-your-iphone-or-mac/)

{{% /ls-details %}}

{{% ls-details title="Como transferir a minha biblioteca de música de 10 GB do Windows 11 para o iPhone para reprodução offline?" closed="true" %}}

Tem várias opções fiáveis para mover a sua biblioteca de música do PC com Windows 11 para o iPhone e utilizá-la offline na aplicação. Escolha o método que melhor se adequa a si:

1. **Através de ligação por cabo (recomendado para bibliotecas grandes)**  <br>
   Utilize a aplicação **Apple Devices** no Windows 11 para transferir ficheiros diretamente para o iPhone por USB.  
   Siga o guia da Apple aqui:  
   https://support.apple.com/en-ph/120402 <br>

2. **Sem fios através do Wi-Fi Drive**  <br>
   Ative a funcionalidade **Wi-Fi Drive** na aplicação e carregue a sua música através de um navegador no computador.  
   Instruções passo a passo aqui:  
   [Como transferir ficheiros de música de um computador para o iPhone sem iTunes com o WiFi-Drive](/docs/howto/how-to-transfer-music-from-computer-to-iphone-without-itunes/) <br>

3. **Sem fios através de um servidor DLNA**  <br>
   Ative o servidor multimédia DLNA no seu computador Windows e transmita ou transfira a sua biblioteca diretamente para a aplicação.  
   Guia:  
   [Como ativar o servidor multimédia DLNA no Windows 10 e reproduzir música no iPhone](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone/) <br>

4. **Sem fios através da partilha de ficheiros SMB**  <br>
   Ative a **partilha de ficheiros SMB** no PC e ligue-se a ela na aplicação para navegar, transferir ou copiar ficheiros pasta a pasta.  
   Instruções:  
   [Transferir ficheiros do computador para o iPhone através do protocolo SMB](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/) <br>

⚠️ Ao transferir bibliotecas grandes (10 GB+), uma transferência USB por cabo é geralmente a opção mais rápida e estável.

{{% /ls-details %}}

</div>
