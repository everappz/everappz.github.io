---
title: "Exporte o seu histórico completo de audição do Evermusic e Flacbox para o Last.fm"
date: 2024-01-30
description: "Saiba como exportar o seu histórico de músicas do Evermusic e Flacbox e enviá-lo para o Last.fm através de ficheiros CSV e da ferramenta Last.fm Scrubbler para Windows."
keywords: ["evermusic", "flacbox", "lastfm", "histórico de músicas", "scrobbling", "exportar faixas", "csv", "scrubbler"]
tags: ["evermusic", "flacbox", "recentes", "lastfm", "exportar", "scrobbler"]
readingTime: 5
---

{{< ls-author-byline >}}


**Resumo:** Exporte o seu histórico de audição do Evermusic ou Flacbox como um ficheiro CSV e depois envie-o para o Last.fm com a ferramenta gratuita Last.fm-Scrubbler-WPF no Windows. O scrobbling automático também está disponível nativamente em ambas as aplicações.

**Atualização:** O scrobbling automático já está disponível! Saiba mais aqui: [/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm)

O scrobbling é uma forma simples de guardar automaticamente num serviço online detalhes básicos, como o título e o artista da música que está a ouvir. Depois, pode rever o seu histórico de audição.

O [Last.fm](https://www.last.fm/home), alimentado por um sistema de recomendação musical chamado Audioscrobbler, oferece este serviço gratuitamente. Cria um perfil detalhado do seu gosto musical ao registar as faixas que ouve, seja de estações de rádio pela internet, do seu computador ou de diversos dispositivos de música portáteis. Pode visitar o site posteriormente para receber recomendações de novos artistas ou álbuns que combinem com o seu gosto musical.

Pode enviar o seu histórico de audição para o [Last.fm](http://Last.fm) a partir das aplicações Evermusic e Flacbox com uma ferramenta gratuita, e vamos mostrar-lhe como fazê-lo.

Abra a secção 'Biblioteca' da aplicação e desloque-se até à secção 'Acesso rápido'. Toque no item de menu 'Recentes'.

![ecrã da biblioteca de música](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_515ff6fa1fa447d29da56f0998302e4e~mv2.png)

No ecrã 'Recentes', toque no botão 'Mais' no canto superior direito para ativar o menu 'Mais ações'. Toque no item de menu 'Exportar lista'.

![ecrã de recentes](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_762ce17498ed43d2a4402ef0d1fd250b~mv2.png)

No ecrã 'Selecione o formato do ficheiro', tem a possibilidade de selecionar o formato do ficheiro de destino. Opções disponíveis - CSV, TXT, M3U.

![ecrã de seleção do formato do ficheiro](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_589bfdb833c24877a1c8e3f13d6830fa~mv2.png)

CSV: Significa Comma-Separated Values, perfeito para organizar os seus dados num formato de tabela organizado. No ficheiro de destino, encontrará parâmetros como Nome do Artista, Nome do Álbum, Nome da Faixa, Carimbo de Data/Hora (o momento em que ouviu as faixas), Nome do Artista do Álbum e Duração da Faixa.

TXT: Aqui estamos a falar de um ficheiro de texto simples. É simples e direto, com parâmetros que incluem Nome do Artista, Nome do Álbum, Nome da Faixa e Duração.

M3U: Este formato é essencialmente a escolha padrão para criar listas de reprodução. É ótimo porque pode exportar a sua lista de músicas e desfrutar das suas faixas em qualquer dispositivo, mesmo que não tenha os ficheiros originais (desde que selecione a opção de URL absoluto para os ficheiros multimédia). No ficheiro de saída, encontrará parâmetros como Duração, Nome do Artista, Nome da Faixa e Localização do Ficheiro Multimédia.

Para a nossa tarefa, selecionar CSV é a escolha certa. Vamos utilizar este ficheiro com o software gratuito Last.fm-Scrubbler-WPF para enviar o nosso histórico de audição para o serviço [Last.fm](http://Last.fm). Basta escolher CSV e premir o botão 'Exportar'.

![ecrã de exportação concluída](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_fb3fcd41b94b468c955283c9e64a5ccd~mv2.png)

Depois de a exportação estar concluída, basta tocar no botão 'Mostrar ficheiro' e a aplicação revelará o ficheiro criado na sua pasta de documentos. Em seguida, toque no botão 'Mais ações' junto ao nome do ficheiro e selecione a opção 'Abrir em' no menu. O nosso próximo passo é copiar o ficheiro exportado para o seu computador. Pode fazê-lo facilmente com a opção AirDrop no menu 'Abrir em'.

![mais ações para o ficheiro exportado](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_f536f740deec4cefbcd90fa5c2c3a492~mv2.png)

A seguir, vamos utilizar um cliente gratuito de código aberto do [Last.FM](http://Last.FM) que só está disponível na plataforma Windows. Este cliente permite-lhe atualizar de forma eficiente o seu histórico de audição no [Last.FM](http://Last.FM) com o ficheiro CSV que acabámos de exportar.

Agora, se não estiver a utilizar um computador Windows de momento, não se preocupe. Pode na mesma aceder a este cliente se instalar o VirtualBox no seu Mac e utilizar o ficheiro de imagem oficial do ambiente de desenvolvimento do Windows.

Eis o que tem de fazer:

- Instale o VirtualBox a partir da seguinte ligação: [Transferir VirtualBox](https://www.virtualbox.org/wiki/Downloads)

- Transfira e instale o ambiente de desenvolvimento do Windows a partir desta ligação: [Ambiente de Desenvolvimento Windows](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)

No seu computador Windows (ou na aplicação VirtualBox com a imagem Windows Development) transfira e instale o [Last.fm-Scrubbler-WPF](https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF) - software gratuito de código aberto disponível no GitHub. Testámos na versão 1.28, que pode transferir aqui: [https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF/releases/tag/B1.28](https://github.com/SHOEGAZEssb/Last.fm-Scrubbler-WPF/releases/tag/B1.28)

![Página de transferência do Last.fm-Scrubbler-WPF](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_5d6c84d8bdee485f897aa22586a57f55~mv2.png)

Na secção 'Assets', clique em [Last.fm-Scrubbler-WPF-Beta-1.28.zip](http://Last.fm-Scrubbler-WPF-Beta-1.28.zip) para transferir o ficheiro de instalação. Descomprima o ficheiro transferido e abra a pasta descomprimida.

- IMPORTANTE

Esta aplicação ainda está em beta. Os criadores da aplicação não fizeram muitos testes. Recomendam que experimente primeiro fazer scrobble numa conta de teste e que verifique se as coisas de que quer fazer scrobble funcionam corretamente. Especialmente se fizer scrobble de muitas faixas de uma vez. Por favor, tenha cuidado com as suas contas.

Execute o Last.fm-Scrubbler-WPF.exe

![Last.fm-Scrubbler-WPF](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_a6d8eb1310c34e19a51479af6687e010~mv2.png)

No ecrã principal da aplicação, basta clicar em 'Não conectado', no canto inferior esquerdo, para ativar o ecrã 'Adicionar conta'.

![Ecrã de adicionar conta](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_131ab8d5992246e2b34e52e9524123e2~mv2.png)

Introduza as suas credenciais de início de sessão.

![ecrã de introdução das credenciais de início de sessão](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_6886c14a62e5476f8119c7402d45ec0c~mv2.png)

Clique no botão 'Login' para adicionar a sua conta.

![Clique no botão Login para adicionar a sua conta.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_df441de5f5724852bf19fdbfa8642db4~mv2.png)

Abra o separador 'File Parse Scrobbler' para começar a importar o ficheiro CSV da aplicação Evermusic.

![Abra o separador File Parse Scrobbler para começar a importar o ficheiro CSV da aplicação Evermusic.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_ed50cac3149741c59ebccf65dc03843a~mv2.png)

Escolha 'Parser: CSV' e clique no botão 'Settings'.

No ecrã seguinte, pode escolher a ordem dos parâmetros no seu ficheiro CSV.

Os campos individuais podem ser delimitados por aspas e TÊM de ser delimitados por aspas se o campo contiver qualquer um dos delimitadores definidos. Por exemplo:

"ArtistWith, CommaInTheName", Album, Track, 06/13/2016 19:54, AlbumArtist, 00:02:33

Portanto, mantenha todas as definições predefinidas; a única coisa que precisa de alterar é ativar a caixa de verificação no campo 'Has Fields Enclosed In Quotes'.

Clique em 'Save & Close' para aplicar as alterações.

![escolha a ordem dos parâmetros no seu ficheiro CSV.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_fd30ebaa4ef547b08e5314c6d44c9fc7~mv2.png)

O scrobbling por análise de ficheiro tem dois modos. Podem ser alterados com a ComboBox 'Scrobbling Mode'.

Modo Normal: Neste modo, as faixas serão scrobbladas com o carimbo de data/hora do scrobble analisado. Apenas scrobbles mais recentes que 14 dias podem ser scrobblados.

Modo Importação: Neste modo, as faixas serão scrobbladas com o carimbo de data/hora calculado a partir do 'Finish Time' e da duração selecionada entre cada faixa. Isto permite o scrobbling das faixas mesmo que o carimbo de data/hora do scrobble analisado seja mais antigo que 14 dias. Portanto, a primeira faixa (a de cima) no ficheiro CSV será scrobblada com o 'Finish Time'.

Escolha um ficheiro CSV gerado anteriormente pela aplicação Evermusic no campo 'File:' e clique em 'Parse'. Em alguns casos, poderá ver um alerta de erro a indicar que alguns scrobbles não puderam ser analisados. Não há problema se tiver algumas faixas sem metadados completos, como o Nome do Artista.

![alguns scrobbles não puderam ser analisados](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_7b7b485f106c4fbe8287c82b65b0cf32~mv2.png)

Clique no botão 'Check All' para selecionar todas as faixas analisadas.

![Clique no botão Check All para selecionar todas as faixas analisadas.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_8364b0734ea44375a1906de2a6a5391f~mv2.png)

Clique no botão 'Preview' para verificar todas as alterações que serão enviadas ao servidor.

![Clique no botão Preview para verificar todas as alterações que serão enviadas ao servidor.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_c02268681c6e4b51aa7e48e178d34be0~mv2.png)

Clique no botão 'Scrobble' para enviar todas as alterações ao servidor.

![Clique no botão Scrobble para enviar todas as alterações ao servidor.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_5e1aeac472344d1899c8103b04922a7e~mv2.png)

Anteriormente, o Last.fm-Scrubbler-WPF não tinha um limite de scrobbles por dia. Isso mudou entretanto, porque algumas pessoas utilizaram o Scrubbler para fazer scrobble de tantas faixas que causaram problemas à página do Last.fm. O limite de scrobbles é atualmente de 2800 scrobbles por dia. Quando tentar fazer scrobble de mais do que isso, receberá uma mensagem de erro. Há planos para adicionar uma 'fila de scrobbles', para que, se precisar de fazer scrobble de mais de 2800 faixas, estas sejam adicionadas a uma fila e scrobbladas automaticamente após algum tempo. Pode verificar quantos scrobbles restam na vista de seleção de utilizador.

Quando todos os registos forem enviados com sucesso para o servidor, verá uma mensagem na parte inferior da janela da aplicação a confirmar: 'Successfully scrobbled selected tracks.'

![Successfully scrobbled selected tracks.](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_c7c943f9994741eabbbab49de8ed6380~mv2.png)

Agora pode abrir o seu perfil na página do [Last.fm](http://Last.fm) e verificar todas as alterações.

![o seu perfil na página do Last.fm](/docs/howto/exporting-complete-listen-history-from-evermusic-flacbox-to-last-fm/21260c_1c065f759f624deea69a814e1b72c8bf~mv2.png)

## Perguntas frequentes

{{% ls-details title="Posso fazer scrobble automaticamente sem exportar ficheiros CSV?" closed="true" %}}
Sim. Tanto o Evermusic como o Flacbox suportam agora o scrobbling automático para o Last.fm. Consulte o guia: [Como fazer scrobble para o Last.fm](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm).
{{% /ls-details %}}

{{% ls-details title="E se o meu CSV tiver faixas com mais de 14 dias?" closed="true" %}}
Utilize o Modo Importação no Last.fm-Scrubbler-WPF. Este recalcula os carimbos de data/hora a partir do Finish Time, o que lhe permite fazer scrobble de faixas independentemente da data original.
{{% /ls-details %}}

{{% ls-details title="Não tenho um computador Windows. Posso utilizar o Last.fm-Scrubbler mesmo assim?" closed="true" %}}
Sim. Instale o VirtualBox no seu Mac e transfira a imagem gratuita do Ambiente de Desenvolvimento Windows da Microsoft. Execute o Last.fm-Scrubbler-WPF dentro da máquina virtual.
{{% /ls-details %}}

{{% ls-details title="Porque é que alguns scrobbles não foram analisados?" closed="true" %}}
As faixas sem metadados essenciais (como o nome do artista) não podem ser analisadas. Isto é esperado e não afeta as outras faixas no ficheiro.
{{% /ls-details %}}

{{% ls-details title="Existe um limite diário de scrobbles?" closed="true" %}}
Sim. O Last.fm-Scrubbler-WPF permite até 2800 scrobbles por dia. Se precisar de fazer mais scrobbles, divida o processo por vários dias.
{{% /ls-details %}}
