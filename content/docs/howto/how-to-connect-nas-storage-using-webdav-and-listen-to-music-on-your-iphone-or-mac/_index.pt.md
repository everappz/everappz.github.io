---
title: "Como ligar o armazenamento NAS através de WebDAV e ouvir música no seu iPhone ou Mac"
date: 2024-07-28
description: "Saiba como configurar o WebDAV no seu Synology NAS e transmitir música para o seu iPhone ou Mac com o Evermusic ou o Flacbox. Siga o nosso guia passo a passo."
keywords: ["ligar nas", "webdav synology", "transmitir música nas", "evermusic webdav", "flacbox webdav", "webdav iphone", "webdav mac"]
tags: ["música", "streaming", "armazenamento", "nas", "ligar", "webdav"]
readingTime: 2
---

{{< ls-author-byline >}}


**Resumo:** Instale e ative o WebDAV no seu Synology NAS, configure as permissões da pasta partilhada e ligue-se a partir do Evermusic ou do Flacbox com o endereço IP do NAS e a porta WebDAV (predefinição 5005/5006). Pode transmitir e gerir toda a sua biblioteca de música sem copiar ficheiros para o seu dispositivo.

Descubra como ligar o seu armazenamento NAS através de WebDAV e transmitir facilmente a sua biblioteca de música para o seu iPhone ou Mac. O WebDAV (Web-based Distributed Authoring and Versioning) é um protocolo que permite gerir e partilhar ficheiros através da Internet. Ao configurar o WebDAV no seu NAS, pode aceder à sua coleção de música e transmiti-la, garantindo que as suas músicas favoritas estão sempre ao seu alcance.

Neste guia, mostramos como configurar uma ligação WebDAV num dos servidores NAS mais populares, o Synology NAS. Siga os nossos passos simples para configurar o WebDAV no seu Synology NAS e poderá navegar, transmitir e gerir a sua biblioteca de música diretamente a partir do seu iPhone ou Mac.

## Passo 1: Instalar o WebDAV no Synology NAS

1. Inicie sessão no seu Synology NAS e abra o **Centro de Pacotes**.
2. Pesquise "webdav" e instale o pacote WebDAV, se ainda não estiver instalado. Abra o servidor WebDAV para o configurar.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_1d6c299738f34ab6bf6444d0180d7a17~mv2.png" alt="Instalar WebDAV no Synology" width="600" >}}

## Passo 2: Configurar o servidor WebDAV

1. Na página de definições do WebDAV, assinale as caixas **Ativar HTTP**, **Ativar HTTPS**, **Ativar WebDAV anónimo** e **Ativar DavDepthInfinity**.
2. Clique em **Aplicar** para guardar as alterações. Anote os números das portas para as ligações HTTP e HTTPS, que são 5005 e 5006 por predefinição.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_61268a79aab046fdb50bf0e24495958b~mv2.png" alt="Configurar as definições do WebDAV" width="600" >}}

## Passo 3: Configurar as permissões da pasta partilhada

1. Abra o **Painel de Controlo** e aceda à secção **Pasta partilhada**.
2. Selecione a pasta **Música** e clique em **Editar**.
3. No separador **Permissões**, configure as permissões. Ative o acesso de convidado com Só de leitura se apenas precisar de ouvir música, ou Leitura/Escrita se precisar de modificar ficheiros. Guarde as alterações.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_599ebfa896164704ba4497524286ea58~mv2.png" alt="Permissões da pasta partilhada" width="600" >}}

## Passo 4: Encontrar o endereço IP do Synology NAS

1. Abra o **Painel de Controlo** e aceda ao separador **Interface de Rede**, ou utilize o seu navegador para visitar [find.synology.com](http://find.synology.com).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_51839801a6f44035b08b3a4b7d33f142~mv2.png" alt="Encontrar o endereço IP do NAS" width="600" >}}

2. Anote o endereço IP do seu Synology NAS (por exemplo, 192.168.18.137).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_5bfb1db8e04d4eddb8ff5238f8b214da~mv2.png" alt="Endereço IP do Synology NAS" width="600" >}}

## Passo 5: Ligar ao Synology NAS com o Evermusic/Flacbox

1. Abra a aplicação Evermusic ou Flacbox e aceda ao separador **Ligações**.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_d2dedf2cc0614bbe818f89e9d165411c~mv2.png" alt="Separador Ligações no Evermusic" width="600" >}}

2. Para uma ligação automática, toque em **Dispositivos disponíveis** na secção **Rede local**, encontre o seu Synology NAS e toque nele para ligar.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_7536b0b169674a9199784da275b1cf6b~mv2.png" alt="Lista de dispositivos disponíveis" width="600" >}}

3. Para uma ligação manual, escolha **Ligar um armazenamento na nuvem** e selecione **WebDAV**. Introduza o endereço do servidor no formato: PROTOCOL_NAME://IP_ADDRESS:PORT_NUMBER (por exemplo, [https://192.168.18.137:5006](https://192.168.18.137:5006)).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_45ecc52850874ca18d7be50d086365fc~mv2.png" alt="Configuração manual do WebDAV" width="600" >}}

4. Deixe os campos de nome de utilizador e palavra-passe vazios para acesso de convidado, ou introduza as suas credenciais do Synology. Toque em **Iniciar sessão**.

## Passo 6: Navegar e reproduzir música

1. Depois de ligado, o servidor aparece na secção **Armazenamento na nuvem**.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_2cadbe057eed4e0eba098b767014de29~mv2.png" alt="Dispositivos ligados no Evermusic" width="600" >}}

2. Navegue até à pasta **Música** e toque em qualquer ficheiro de áudio para iniciar a reprodução.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_7a9da6bb9cef4585a7cc76839283d3a5~mv2.png" alt="Navegar na pasta de música" width="600" >}}

## Passo 7: Adicionar a pasta na nuvem ligada à biblioteca de música

1. Abra a secção **Biblioteca** na aplicação.
2. Toque no botão **Mais ações**, escolha **Adicionar ficheiros** e selecione **Ligações**.
3. Escolha o servidor NAS ligado e selecione a pasta **Música**. Toque em **Concluído**.
4. A aplicação analisa a pasta de música e adiciona os ficheiros de áudio compatíveis à biblioteca de música. Os metadados são carregados e as suas faixas são agrupadas por álbum, artista e género.

## Conclusão

Seguindo estes passos, pode configurar facilmente uma ligação WebDAV no seu Synology NAS e transmitir a sua biblioteca de música para o iPhone ou Mac com o Evermusic ou o Flacbox. Desfrute de acesso contínuo às suas músicas favoritas a qualquer momento.

## Perguntas frequentes

{{% ls-details title="Que dispositivos NAS suportam WebDAV?" closed="true" %}}
A maioria das marcas populares de NAS suporta WebDAV, incluindo Synology, QNAP, TrueNAS e Western Digital. Consulte a documentação do fabricante do seu NAS para obter instruções de configuração do WebDAV.
{{% /ls-details %}}

{{% ls-details title="Qual é a diferença entre WebDAV e SMB para streaming de música a partir do NAS?" closed="true" %}}
O WebDAV funciona através de HTTP/HTTPS e é mais adequado para acesso remoto pela Internet. O SMB é normalmente mais rápido em redes locais. O Evermusic e o Flacbox suportam ambos os protocolos, pelo que deve escolher com base na necessidade de acesso local ou remoto.
{{% /ls-details %}}

{{% ls-details title="Preciso de nome de utilizador e palavra-passe para o WebDAV no Synology?" closed="true" %}}
Não, se ativar o acesso WebDAV anónimo e configurar permissões de convidado na pasta partilhada. Para maior segurança, pode utilizar as suas credenciais do Synology.
{{% /ls-details %}}

{{% ls-details title="Posso transmitir FLAC e outros formatos de alta resolução a partir do NAS via WebDAV?" closed="true" %}}
Sim. Tanto o Evermusic como o Flacbox suportam FLAC, ALAC, WAV, DSD e outros formatos de alta resolução ao transmitir a partir do armazenamento NAS via WebDAV.
{{% /ls-details %}}

{{% ls-details title="Porque é que a aplicação não consegue encontrar o meu NAS em Dispositivos disponíveis?" closed="true" %}}
Certifique-se de que o seu iPhone/Mac e o NAS estão na mesma rede Wi-Fi. Se a deteção automática não funcionar, utilize a opção de ligação manual e introduza diretamente o endereço IP do NAS e a porta WebDAV.
{{% /ls-details %}}
