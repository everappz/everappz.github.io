---
title: "Como exportar a coleção de faixas para M3U, CSV e TXT no Evermusic e Flacbox"
date: 2024-01-31
description: "Aprenda a exportar recentes, favoritos, listas de reprodução e álbuns do Evermusic e Flacbox para os formatos M3U, CSV ou TXT. Perfeito para scrobbling no Last.fm e reprodução noutros dispositivos."
keywords: ["evermusic exportar", "flacbox exportar", "exportar para m3u", "exportar lista de reprodução para csv", "m3u txt csv lista de reprodução", "exportação de música"]
tags: ["evermusic", "recents", "favorites", "export", "m3u", "playlist", "csv", "txt", "album"]
---

{{< ls-author-byline >}}


**Resumo:** O Evermusic e o Flacbox permitem exportar qualquer coleção de faixas (recentes, favoritos, listas de reprodução, álbuns) para ficheiros CSV, TXT ou M3U. Utilize estas exportações para fazer scrobbling no Last.fm, criar uma cópia de segurança da sua biblioteca ou reproduzir as suas listas de reprodução noutros dispositivos.

## Introdução

Exportar os seus recentes, favoritos, álbuns e listas de reprodução da aplicação para um ficheiro externo pode ser incrivelmente útil. Pode utilizar estes ficheiros para atualizar o seu histórico de reprodução em serviços de scrobbling como o [Last.fm](http://Last.fm), ou ouvir as suas listas de reprodução em dispositivos externos. Com o Evermusic e o Flacbox, este processo é fácil. Aqui, mostramos como exportar os seus recentes para CSV/TXT e as suas listas de reprodução para M3U. No entanto, esta funcionalidade está disponível para qualquer coleção de faixas dentro da aplicação.

## Escolha o formato

Para exportar os seus recentes, abra a secção «Biblioteca» e selecione o item de menu «Recentes».

![biblioteca de música](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_d7437e96448342ec9a0b2726b10ba1e6~mv2.png)

No ecrã seguinte, toque no botão «Mais» no canto superior direito e escolha «Exportar lista».

![exportar recentes](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_ce62fff9eaf24f20ab1450a4ff62a091~mv2.png)

No ecrã «Selecione o formato do ficheiro», tem várias opções – CSV, TXT, M3U.

- CSV

Significa Comma-Separated Values, perfeito para organizar os seus dados num formato de tabela organizado. No ficheiro de destino, encontrará parâmetros como nome do artista, nome do álbum, nome da faixa, carimbo de data/hora (o momento em que ouviu as faixas), nome do artista do álbum e duração da faixa. Pode utilizar este ficheiro posteriormente para atualizar o seu histórico de reprodução em serviços de scrobbling como o [Last.fm](http://Last.fm), conforme descrito [aqui](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/).

- TXT

Aqui estamos a falar de um ficheiro de texto simples. É direto e objetivo, com parâmetros que incluem nome do artista, nome do álbum, nome da faixa e duração. Útil se precisar apenas de uma lista de faixas em formato de texto.

- M3U

Este formato é essencialmente o padrão para a criação de listas de reprodução. É ótimo porque pode exportar a sua lista de músicas e desfrutar das suas faixas em qualquer dispositivo, mesmo que não tenha os ficheiros originais (se selecionar a opção de URL absoluto para a exportação dos ficheiros multimédia). No ficheiro de saída, encontrará parâmetros como duração, nome do artista, nome da faixa e localização do ficheiro multimédia.

## Formato CSV

Agora, vamos selecionar CSV e ver o que recebemos. Basta escolher CSV e tocar no botão «Exportar».

![selecionar formato de ficheiro](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_001c15e241744c1bab444c64f278b6d8~mv2.png)

Quando a exportação estiver concluída, verá um alerta com duas opções. Tocar em «Mostrar ficheiro» revela o ficheiro resultante no diretório de documentos.

![exportação concluída](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_b46e5019cfaf45d0ad0fff8969b87afa~mv2.png)

Agora pode enviar este ficheiro, abri-lo num editor de texto externo ou utilizá-lo para atualizar o seu progresso de reprodução no [Last.fm](http://Last.fm).

![pasta de exportação com ficheiros resultantes](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_d03e11c2cfce443e8e8e3422040a4e8a~mv2.png)

O ficheiro CSV de saída conterá campos no seguinte formato:

```
{ARTIST_NAME},{ALBUM_NAME},{TRACK_NAME},{TIMESTAMP yyyy-MM-dd HH:mm:ss},{ALBUM_ARTIST_NAME},{TRACK_DURATION HH:mm:ss}
```

Por exemplo:

```
The Everly Brothers,100 Greatest Feel Good,All I Have To Do Is Dream,2024-01-06 23:17:26,The Everly Brothers,00:02:23
```

![ficheiro csv exportado](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_fcfba9a96e3c4db9bd3b227e625b2383~mv2.png)

## Formato TXT

O ficheiro TXT de saída conterá campos no seguinte formato:

```
{ORDER_NUMBER}. {ARTIST_NAME} - {ALBUM_NAME} - {TRACK_NAME} (DURATION HH:mm:ss)
```

Por exemplo:

```
22. Queen Omega - Reggae Hits Vol 30 - All For You (00:03:21)
```

![ficheiro txt exportado](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_f134980fbc2b4443b096e301d7cb6a91~mv2.png)

## Formato M3U

A seguir, vamos guiá-lo pela exportação da sua lista de reprodução para o formato M3U, que é o padrão de facto para ficheiros de listas de reprodução. O principal pré-requisito para uma exportação bem-sucedida é que todos os ficheiros da lista de reprodução estejam localizados no mesmo armazenamento, seja num serviço na nuvem como o Google Drive, ficheiros locais ou ficheiros no seu dispositivo. Para iniciar o processo de exportação, abra qualquer lista de reprodução e toque no botão «Mais» no canto superior direito, depois escolha o item de menu «Exportar lista».

![ecrã da lista de reprodução](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_1371229150d54151ba525addf7e59448~mv2.png)

No ecrã seguinte, selecione o formato de ficheiro «M3U», onde encontrará duas opções para «Formato do caminho dos ficheiros multimédia»:

![ecrã de seleção do formato de exportação](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_57113a1744f94428b75c73ad05462f7f~mv2.png)

1. Se escolher «Caminho relativo», a lista de reprodução será criada com as localizações dos ficheiros multimédia escritas em relação ao ficheiro da lista de reprodução. Por exemplo:

    ```
    my track name.mp3
    tracks/track1.mp3
    ../artist/album/track10.mp3
    ```

   Neste caso, evite alterar a localização do ficheiro M3U após a conclusão da exportação, pois isso irá quebrar os caminhos dos ficheiros multimédia. Para iniciar a reprodução da sua lista de reprodução, basta tocar no ficheiro exportado, e a aplicação localizará automaticamente os ficheiros multimédia no seu armazenamento e iniciará a reprodução. Pode até exportar as suas listas de reprodução para o armazenamento e depois importá-las novamente no seu novo dispositivo.

2. Se escolher «URL absoluto», a aplicação gerará URLs diretos para os seus ficheiros multimédia. Isto permite reproduzir a lista de reprodução em qualquer dispositivo/aplicação sem que todos os ficheiros multimédia tenham de estar no mesmo armazenamento que o ficheiro da lista de reprodução. Esta opção é suportada apenas para armazenamento na nuvem capaz de gerar URLs diretos de ficheiros. No entanto, tenha em conta que, em alguns casos, os URLs gerados podem ter um tempo de vida limitado e podem expirar após algum tempo. Eis a lista de serviços na nuvem suportados: iCloud Drive, pCloud, PanBaidu, MyCloudHome, DLNA, MediaFire, OneDrive, Box, Dropbox, GoogleDrive, WebDav (se em modo convidado)  

O URL do ficheiro multimédia de saída será algo como:

```
https://uc2a69c7b75b6056be42091d92dd.dl.dropboxusercontent.com/cd/0/get/CMVQoDWSpnuUYxuIw0XSjXCzwawE6XnFbao7HggcPFNpHgeiYgVMesITUODm0xY3cbraGWG-ESBiYKmB9alP8W0IyvRqJzQGcjFm8JbnUdxbA3usnJnG0l78HuqUldCw9JnIsBVW3YyyTEDaxnKh9Ee_/file
```

Após selecionar o «Formato do caminho dos ficheiros multimédia», toque em «Exportar». A aplicação pedirá que escolha uma pasta de destino para exportar o ficheiro M3U. Toque em «Concluído» para confirmar a sua seleção.

![selecionar uma pasta](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_b3b006951b754f2f90cb030f7fa50274~mv2.png)

A aplicação gerará um ficheiro M3U e irá carregá-lo/movê-lo para a pasta de destino.

![a enviar ficheiro m3u](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_dea69f019bca45c1aa6ba929d15018b7~mv2.png)

Quando a exportação estiver concluída, aparecerá um alerta do sistema com a opção «Mostrar ficheiro».

![alerta de exportação concluída](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_b46e5019cfaf45d0ad0fff8969b87afa~mv2.png)

Tocar nesta opção revela o ficheiro exportado na aplicação.

![ficheiro m3u exportado na lista de ficheiros](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_59aaa264cfcc494e88ca1683796590ba~mv2.png)

Se selecionou «Caminho relativo» como «Formato do caminho dos ficheiros multimédia» no passo anterior, o ficheiro de saída estará no seguinte formato:

```
#EXTM3U
#EXTINF:199, Kenny Rogers & The First Edition - Just Dropped In (To See What Condition My Condition Was In)
080 - Kenny Rogers & The First Edition - Just Dropped In (To See What Condition My Condition Was In).mp3
```

![exemplo m3u com caminhos relativos](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_6b681b8079154631845f5b6f40653a39~mv2.png)

Para a opção «URL absoluto», a aplicação gerará um ficheiro M3U no formato:

```
#EXTM3U
#EXTINF:151, DownsiiD - Mehia (Lullaby to a Lost Daughter)
https://cloud.com/dfgfdguh45tgkbfgr/filecontent
```

![exemplo m3u com URLs absolutos de ficheiros](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_a64edbada1ef4122bb0d6d92874de34e~mv2.png)

Pode abrir este ficheiro em qualquer dispositivo/aplicação que suporte listas de reprodução M3U.

![lista de reprodução m3u aberta numa aplicação externa](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/21260c_16a6ec3d1ee7483b872e6002fbc0c5e9~mv2.png)

## Considerações finais

Exportar as suas faixas do Evermusic e do Flacbox dá-lhe controlo total sobre os seus dados musicais. Seja para fazer uma cópia de segurança do histórico de reprodução, scrobbling no Last.fm ou desfrutar de listas de reprodução em dispositivos externos, estas opções de exportação – M3U, CSV e TXT – são ferramentas poderosas concebidas para flexibilidade e compatibilidade. Aproveite estas funcionalidades para melhorar a forma como organiza, partilha e revisita a sua coleção musical em diferentes plataformas.

## FAQ

{{% ls-details title="Que formato de exportação devo utilizar para scrobbling no Last.fm?" closed="true" %}}
Utilize CSV. Inclui os carimbos de data/hora e os metadados completos necessários para ferramentas de scrobbling como o Last.fm-Scrubbler-WPF.
{{% /ls-details %}}

{{% ls-details title="Posso exportar qualquer coleção de faixas, não apenas listas de reprodução?" closed="true" %}}
Sim. Pode exportar recentes, favoritos, álbuns, listas de reprodução e qualquer outra coleção de faixas na aplicação seguindo os mesmos passos.
{{% /ls-details %}}

{{% ls-details title="A minha lista de reprodução M3U funcionará noutros dispositivos?" closed="true" %}}
Se escolher a opção URL absoluto durante a exportação, o ficheiro M3U pode ser reproduzido em qualquer dispositivo que suporte listas de reprodução M3U. Note que alguns URLs da nuvem podem expirar com o tempo.
{{% /ls-details %}}

{{% ls-details title="A funcionalidade de exportação é gratuita?" closed="true" %}}
Sim. A exportação de coleções de faixas para M3U, CSV e TXT está disponível nas versões gratuita e premium do Evermusic e do Flacbox.
{{% /ls-details %}}

{{% ls-details title="Que serviços na nuvem suportam a exportação com URL absoluto?" closed="true" %}}
A exportação com URL absoluto é suportada para iCloud Drive, pCloud, PanBaidu, MyCloudHome, DLNA, MediaFire, OneDrive, Box, Dropbox, Google Drive e WebDAV (modo convidado).
{{% /ls-details %}}
