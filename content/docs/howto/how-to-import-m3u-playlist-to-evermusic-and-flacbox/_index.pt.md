---
title: "Como importar uma lista de reprodução M3U para o Evermusic e o Flacbox"
date: 2024-01-31
description: "Saiba como importar ficheiros de listas de reprodução M3U, M3U8 e CUE da nuvem, do armazenamento local ou do dispositivo para o Evermusic e o Flacbox."
keywords: ["evermusic", "flacbox", "lista de reprodução", "m3u", "m3u8", "cue", "importar", "aplicação de música"]
tags: ["evermusic", "importar", "listas de reprodução", "m3u", "cue"]
readingTime: 3
---

{{< ls-author-byline >}}


**Resumo:** O Evermusic e o Flacbox suportam a importação de ficheiros de listas de reprodução M3U, M3U8 e CUE a partir do armazenamento na nuvem, dos ficheiros locais da aplicação ou do seu dispositivo. Vá a Listas de reprodução > Mais > Importar lista de reprodução, selecione uma fonte, escolha o seu ficheiro e a aplicação cria a lista de reprodução automaticamente.

M3U, que significa MP3 URL ou Moving Picture Experts Group Audio Layer 3 Uniform Resource Locator, é um formato de ficheiro informático utilizado para listas de reprodução multimédia. Uma das suas principais utilizações é criar ficheiros de listas de reprodução de entrada única que apontam para streams na Internet. Estes ficheiros oferecem acesso prático a conteúdo de streaming e são frequentemente utilizados para transferências, e-mails e para ouvir rádio pela Internet.

Apesar da sua utilização generalizada, não existe uma especificação formal para o formato M3U; tornou-se uma norma de facto. Um ficheiro M3U é essencialmente um ficheiro de texto simples que especifica as localizações de um ou mais ficheiros multimédia. Dependendo da codificação, é guardado com a extensão "m3u" ou "m3u8". Cada entrada no ficheiro especifica a localização de um ficheiro multimédia, que pode ser um caminho local absoluto, um caminho local relativo à localização do ficheiro M3U ou um URL. As entradas são separadas por quebras de linha, sendo que alguns dispositivos exigem quebras de linha representadas como CR LF.

Além disso, os ficheiros M3U podem incluir comentários prefixados pelo carácter "#". No M3U estendido, "#" introduz diretivas M3U estendidas, que podem suportar parâmetros terminados com dois pontos ":".

Nas nossas aplicações Evermusic e Flacbox, implementámos a funcionalidade de importação de ficheiros M3U, eliminando a necessidade de criar listas de reprodução manualmente. Este guia orienta-o na importação das suas listas de reprodução do armazenamento na nuvem, dos ficheiros locais ou dos ficheiros do seu dispositivo diretamente para a aplicação.

Primeiro, navegue até à secção 'Listas de reprodução'. Em seguida, toque no botão 'Mais' localizado no canto superior direito. No menu que aparece, selecione a opção 'Importar lista de reprodução'.

![ação de importar lista de reprodução](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/21260c_fd95e0ec2f6a49bfb98fc33005b2f70a~mv2.png)

No ecrã seguinte, escolha a localização do ficheiro. As opções suportadas incluem:

- Armazenamento na nuvem ligado;
- Ficheiros na aplicação;
- Ficheiros no seu dispositivo;

![selecionar localização do ficheiro](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/21260c_1a9066303ba74a0980957ced63536683~mv2.png)

Vamos selecionar o armazenamento na nuvem ligado e abrir a pasta que contém o ficheiro da lista de reprodução. As extensões de ficheiro de lista de reprodução suportadas incluem M3U, M3U8 e CUE. Selecione o ficheiro da lista de reprodução e toque em 'Concluído' para confirmar a sua seleção.

![selecionar ficheiro M3U](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/21260c_4024ea3ad6d24efdb40f62e599da198a~mv2.png)

A aplicação analisa o ficheiro da lista de reprodução e cria uma lista de faixas. Em seguida, localiza esses ficheiros no armazenamento e compila uma lista de reprodução final que será importada para a biblioteca de música. É fundamental que o seu ficheiro M3U/CUE contenha os caminhos corretos para os ficheiros multimédia e que os ficheiros estejam localizados nesses caminhos no seu armazenamento.

![lista de reprodução importada](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox/21260c_2b56a04c305f496c84ce025769e2ed5c~mv2.png)

A aplicação suporta tanto caminhos relativos como URLs de ficheiro absolutos.

Por exemplo:

Lista de reprodução com caminhos relativos:

```plaintext
#EXTM3U

#EXTINF:199, Kenny Rogers & The First Edition
080 - Kenny Rogers & The First Edition.mp3

#EXTINF:205, Kenny Rogers & The Second Edition
../tracks/050 - Kenny Rogers & The Second Edition.mp3

#EXTINF:173, Kenny Rogers & The Third Edition
/music/049 - Kenny Rogers & The Third Edition.mp3
```

Lista de reprodução com URLs absolutos:

```plaintext
#EXTM3U

#EXTINF:199, Kenny Rogers & The First Edition
http://mywebdavserver.com/music/track1.mp3

#EXTINF:205, Kenny Rogers & The Second Edition
http://mywebdavserver.com/music/track2.mp3

#EXTINF:173, Kenny Rogers & The Third Edition
http://mywebdavserver.com/music/track3.mp3
```

Se importar um ficheiro de lista de reprodução localizado dentro da aplicação (secção Ficheiros locais), não são necessários passos adicionais.

No entanto, se quiser importar uma lista de reprodução localizada no seu dispositivo através do seletor de ficheiros do sistema, há um aspeto importante a ter em conta.

Devido às políticas de segurança, a aplicação só pode aceder ao ficheiro que selecionar no seletor de ficheiros do sistema. No entanto, o ficheiro da lista de reprodução pode incluir ligações para outros ficheiros multimédia no seu dispositivo. Para importar uma lista de reprodução do seu dispositivo, deve selecionar uma pasta que contenha tanto o ficheiro da lista de reprodução como todos os ficheiros multimédia a que este faz referência. Neste caso, a aplicação analisa a pasta selecionada, encontra o ficheiro da lista de reprodução, constrói a lista de faixas e importa-a para a biblioteca de música.

Além disso, pode importar várias listas de reprodução de uma só vez: toque no botão "Mais ações", selecione "Importar lista de reprodução" e escolha vários ficheiros de listas de reprodução. A aplicação importa então todas as listas de reprodução selecionadas para a biblioteca.

## Perguntas frequentes

{{% ls-details title="Que formatos de lista de reprodução o Evermusic e o Flacbox suportam?" closed="true" %}}
Ambas as aplicações suportam os formatos de ficheiro de lista de reprodução M3U, M3U8 e CUE. Estes abrangem as normas de lista de reprodução mais comuns utilizadas por leitores de música e software multimédia.
{{% /ls-details %}}

{{% ls-details title="Posso importar listas de reprodução do armazenamento na nuvem?" closed="true" %}}
Sim. Pode importar ficheiros de listas de reprodução de qualquer serviço de armazenamento na nuvem ligado, incluindo Google Drive, Dropbox, OneDrive e servidores WebDAV.
{{% /ls-details %}}

{{% ls-details title="Porque é que faltam algumas faixas após a importação?" closed="true" %}}
O ficheiro da lista de reprodução deve conter os caminhos corretos para os seus ficheiros multimédia, e esses ficheiros devem existir nas localizações especificadas no seu armazenamento. Verifique se os caminhos no seu ficheiro M3U ou CUE correspondem às localizações reais dos ficheiros.
{{% /ls-details %}}

{{% ls-details title="Posso importar várias listas de reprodução de uma só vez?" closed="true" %}}
Sim. Utilize o botão Mais ações, selecione "Importar lista de reprodução" e selecione vários ficheiros de listas de reprodução. A aplicação importa-os todos num único passo.
{{% /ls-details %}}

{{% ls-details title="Preciso de criar listas de reprodução manualmente?" closed="true" %}}
Não. A funcionalidade de importação elimina a criação manual de listas de reprodução. Basta indicar à aplicação o seu ficheiro M3U, M3U8 ou CUE existente e esta cria a lista de reprodução automaticamente.
{{% /ls-details %}}
