---
title: "Como reproduzir música do Mac / PC / Linux / NAS no iPhone com o servidor DLNA do Kodi"
date: 2025-07-25
description: "Transmita música do seu computador ou NAS para o iPhone por Wi-Fi com o DLNA do Kodi e a aplicação Evermusic."
keywords: ["servidor kodi dlna", "transmitir música para iphone", "reproduzir música do nas", "evermusic dlna", "música do mac para iphone", "música do windows para iphone", "kodi dlna iphone", "streaming de áudio dlna"]
tags: ["dlna", "kodi", "evermusic", "iphone", "streaming de música", "mac", "nas", "linux", "rede local"]
readingTime: 5
---

{{< ls-author-byline >}}

**TL;DR:** Instale o Kodi no seu Mac, PC, Linux ou NAS, ative o servidor DLNA/UPnP e transmita toda a sua biblioteca musical para o iPhone ou iPad por Wi-Fi com a aplicação gratuita Evermusic ou Flacbox. Sem subscrições.

## Introdução

Se tem um **Mac, PC com Windows, máquina Linux ou dispositivo NAS**, pode facilmente transformá-lo num **servidor de música pessoal** em casa com o [Kodi](https://kodi.tv/), uma plataforma multimédia gratuita e de código aberto. Com o servidor **DLNA/UPnP** integrado do Kodi, pode transmitir toda a sua biblioteca musical para qualquer cliente compatível com DLNA — incluindo o seu iPhone ou iPad.

Neste guia, mostraremos passo a passo como:

- Instalar o Kodi no Mac ou PC
- Configurar pastas de música para partilha
- Ativar o servidor de música DLNA
- Aceder a essa música com a aplicação **Evermusic** ou **Flacbox** para iOS

Esta configuração é 100% gratuita — sem subscrições, apenas a sua própria música transmitida pela sua rede Wi-Fi. Seja para organizar a sua grande coleção de MP3, ouvir FLAC por Wi-Fi ou simplesmente desfrutar da sua música local sem sincronizar através do iTunes, esta configuração é perfeita para si.

## Transfira e instale o Kodi no seu Mac / PC / Linux / NAS

Primeiro, visite o site oficial do Kodi:

🔗 https://kodi.tv/

{{< cards cols="1">}}
{{< ls-card subtitle="Página principal do Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/1_kodi_main_page.webp" >}}
{{< /cards >}}

Clique em **Downloads** e desloque-se até encontrar a versão para o seu computador.
Escolha o seu sistema operativo. Neste exemplo, vamos utilizar o **macOS**.

{{< cards cols="1">}}
{{< ls-card subtitle="Página de transferências do Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/2_kodi_downloads_page.webp" >}}
{{< /cards >}}

Clique em **Intel (x86/64)** se tiver um Mac Intel ou em **Apple Silicon** para Macs M1, M2, M3 para iniciar a transferência.

{{< cards cols="1">}}
{{< ls-card subtitle="Escolha o instalador do macOS" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/3_kodi_macos_downloads.webp" >}}
{{< /cards >}}

Aguarde um momento enquanto o instalador é transferido.

{{< cards cols="1">}}
{{< ls-card subtitle="Kodi transferido" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/4_kodi_downloaded.webp" >}}
{{< /cards >}}

Após a transferência, localize o ficheiro `.dmg` na pasta **Transferências**.

{{< cards cols="1">}}
{{< ls-card subtitle="Instalar o Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/5_kodi_installer_in_downloads_folder.webp" >}}
{{< /cards >}}

Faça duplo clique no ficheiro transferido para iniciar o instalador.
Arraste o Kodi para a pasta **Aplicações** para o instalar.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Instale o Kodi: arraste-o para Aplicações" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/6_install_kodi_mac.webp" >}}
{{< /cards >}}

Abra o Kodi. Poderá ser necessário permiti-lo em **Preferências do Sistema → Segurança e privacidade → Abrir mesmo assim**.

{{< cards cols="1">}}
{{< ls-card subtitle="Ecrã principal do Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/7_kodi_main_screen.webp" >}}
{{< /cards >}}

## Adicione música à biblioteca do Kodi

Clique no **ícone de roda dentada** (Definições) no ecrã inicial.

{{< cards cols="1">}}
{{< ls-card subtitle="Definições do Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/8_kodi_settings.webp" >}}
{{< /cards >}}

Navegue até **Definições multimédia → Biblioteca**. Ative **Atualizar biblioteca ao iniciar** para a biblioteca de vídeo e a de música, para uma indexação automática.

{{< cards cols="1">}}
{{< ls-card subtitle="Definições da biblioteca" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/9_kodi_library_settings.webp" >}}
{{< /cards >}}

Depois vá à secção **Música** e clique em **Adicionar música**.

{{< cards cols="1">}}
{{< ls-card subtitle="Adicionar pasta de música" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/12_kodi_add_music_folder.webp" >}}
{{< /cards >}}

Navegue e selecione a pasta onde a sua música está armazenada.

{{< cards cols="1">}}
{{< ls-card subtitle="Escolher fonte de música" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/13_kodi_add_music_source.webp" >}}
{{< /cards >}}

Adicione a fonte de música ao Kodi.

{{< cards cols="1">}}
{{< ls-card subtitle="Adicionar fonte de música" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/14_kodi_music_source_added.webp" >}}
{{< /cards >}}

Confirme e deixe o Kodi analisar a sua biblioteca musical.

{{< cards cols="1">}}
{{< ls-card subtitle="Confirmar fontes de música" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/15_kodi_add_media_to_library_confirmation.webp" >}}
{{< /cards >}}

Aguarde um momento enquanto a sua biblioteca é analisada e totalmente construída.

{{< cards cols="1">}}
{{< ls-card subtitle="A analisar a biblioteca musical" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/16_kodi_scanning_library.webp" >}}
{{< /cards >}}

## Ative o servidor DLNA do Kodi

Vá a **Definições → Serviços → UPnP/DLNA**.

Ative a opção: **Partilhar as minhas bibliotecas**.

O Kodi agora funciona como um servidor DLNA na sua rede Wi-Fi local.

{{< cards cols="1">}}
{{< ls-card subtitle="Ativar DLNA no Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/21_kodi_enable_dlna_server.webp" >}}
{{< /cards >}}

## Abrir biblioteca do Kodi

Clique com o botão direito para fechar a janela de definições e abrir a biblioteca principal do Kodi.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Clique com o botão direito para aceder à biblioteca do Kodi" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/17_right_mouse_click_move_to_settings_and_main_library_showing_music.webp" >}}
{{< /cards >}}

## Transfira a aplicação de streaming de música para iOS

Obtenha uma aplicação cliente DLNA gratuita para iOS que lhe permite transmitir música de diversos serviços de armazenamento na nuvem e servidores DLNA.

- Utilize o **Evermusic** se a sua coleção for principalmente MP3 e outros formatos de áudio padrão.
- Escolha o **Flacbox** se tiver uma biblioteca de música hi-res em formatos como FLAC, ALAC ou DSD.

Ambas as aplicações estão disponíveis para **iOS** e **macOS**, e são gratuitas.

{{< ls-app-details ids="885367198, 1097564256" notes="false" >}}

## Adicionar fonte DLNA

Depois de transferir a aplicação iOS, abra a secção **Todas as ligações**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Barra lateral principal da aplicação Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/18_evermusic_app_main_sidebar.webp" >}}
{{< /cards >}}

Desloque-se para baixo e toque em **Rede local - Dispositivos disponíveis** para detetar servidores DLNA.
Nesta secção, verá todos os dispositivos disponíveis na sua rede local. O seu **servidor DLNA do Kodi** deverá aparecer aqui. Toque no servidor Kodi para estabelecer ligação.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Dispositivos DLNA disponíveis no Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/19_evermusic_app_available_devices.webp" >}}
{{< /cards >}}

O Evermusic apresentará as pastas da biblioteca partilhadas pelo Kodi.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Biblioteca musical do Kodi no Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/22_evermusic_app_kodi_dlna_music_library.webp" >}}
{{< /cards >}}

Navegue até à pasta **Músicas** para ver todos os ficheiros de áudio disponíveis no seu servidor DLNA.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Músicas listadas da pasta remota" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/23_evermusic_app_songs_on_remote_folder.webp" >}}
{{< /cards >}}

Toque em qualquer ficheiro de áudio para começar a transmiti-lo de imediato.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Ficheiro MP3 a reproduzir no Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/24_evermusic_app_playing_mp3.webp" >}}
{{< /cards >}}

Volte à secção **Ligações**. O servidor DLNA adicionado aparecerá agora aqui. Toque no respetivo ícone para voltar a ligar-se a qualquer momento. Também pode ligar outros serviços na nuvem a partir deste ecrã, seguindo os mesmos passos.

Também pode ativar o **scrobbling do Last.fm** aqui. As estatísticas de reprodução serão guardadas na sua conta Last.fm, fornecendo-lhe mais tarde recomendações musicais personalizadas.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Ligações no Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/25_evermusic_app_connections_with_dlna.webp" >}}
{{< /cards >}}

## Construir biblioteca musical

Tanto o **Evermusic** como o **Flacbox** permitem-lhe adicionar música à sua biblioteca e organizá-la por **etiquetas de metadados**, como artistas, álbuns, géneros e compositores.

Para começar, abra a secção **Biblioteca**. Toque no botão **Mais ações** no canto superior direito e escolha **Adicionar ficheiros**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Biblioteca musical do Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/26_evermusic_library_music.webp" >}}
{{< /cards >}}

Selecione a fonte de música — neste caso, escolha **Ligações**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Adicionar nova música no Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/27_evermusic_add_music.webp" >}}
{{< /cards >}}

Encontre o **servidor DLNA do Kodi** nas Ligações e toque para ver pastas e ficheiros.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Escolher servidor DLNA para importar música" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/28_evermusic_select_dlna_server.webp" >}}
{{< /cards >}}

Escolha as pastas ou ficheiros que pretende adicionar e toque em **Concluído**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Selecionar pasta de música para adicionar" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/29_evermusic_select_music_folder.webp" >}}
{{< /cards >}}

A aplicação analisará os ficheiros selecionados e organizá-los-á com base nos metadados em secções como Artistas, Álbuns, Géneros e Compositores.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Biblioteca musical com categorias" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/30_evermusic_library_with_categories.webp" >}}
{{< /cards >}}

## Criar listas de reprodução

Também pode criar as suas próprias listas de reprodução.

Primeiro, abra o separador **Listas de reprodução**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Separador Listas de reprodução no Evermusic" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/31_evermusic_playlists_tab.webp" >}}
{{< /cards >}}

Toque no botão **mais (+)** e escolha **Nova lista de reprodução**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Criar uma nova lista de reprodução" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/32_evermusic_create_playlist.webp" >}}
{{< /cards >}}

Introduza um nome para a sua lista de reprodução e toque em **Guardar**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Introduza o nome da lista de reprodução" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/33_evermusic_enter_playlist_name.webp" >}}
{{< /cards >}}

Em seguida, escolha uma fonte para adicionar músicas — aqui, selecionamos a **Biblioteca**.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Adicionar músicas à nova lista de reprodução" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/34_evermusic_add_songs_to_playlist.webp" >}}
{{< /cards >}}

Selecione as músicas pretendidas e toque em **Concluído** para as adicionar.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Adicionar música da biblioteca à lista de reprodução" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/35_evermusic_add_songs_from_library_to_playlist.webp" >}}
{{< /cards >}}

As faixas selecionadas aparecerão agora na lista de reprodução criada.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Lista de reprodução criada apresentada na lista" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/36_evermusic_created_playlist.webp" >}}
{{< /cards >}}

Por predefinição, as músicas estão disponíveis para streaming. Para ouvir offline, ative o **Modo offline** — a aplicação transferirá todas as faixas da lista.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Modo offline ativado para a lista de reprodução" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/37_evermusic_offline_mode_enabled_playlist.webp" >}}
{{< /cards >}}

Toque no botão **Mais ações** para explorar opções adicionais. Pode:

- Arquivar a lista de reprodução
- Alterar a capa do álbum
- Reordenar faixas
- E outras funcionalidades úteis

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Mais ações de lista de reprodução disponíveis" image="/docs/howto/how_to_play_your_music_from_mac_pc_on_iphone_using_kodi_dlna_server/38_evermusic_more_actions_for_playlist.webp" >}}
{{< /cards >}}


## Conclusão

Com o **Evermusic** e o **Flacbox**, transformar o seu iPhone, iPad ou Mac num poderoso leitor de música DLNA é fácil. Quer armazene música na nuvem, num NAS ou num servidor multimédia doméstico como o **Kodi**, estas aplicações permitem-lhe transmitir, organizar e desfrutar da sua coleção sem limites.

- Transmita MP3 ou FLAC hi-res diretamente do seu **servidor DLNA do Kodi**
- Construa uma biblioteca musical pessoal agrupada por metadados (álbuns, géneros, compositores)
- Crie e faça a gestão de **listas de reprodução personalizadas**
- Ative o **modo offline** para ouvir em qualquer lugar
- Ligue-se a **vários serviços na nuvem** e **dispositivos da rede local**
- Acompanhe os seus hábitos de audição com a **integração do Last.fm**

Quer seja um audiófilo ou um ouvinte casual, o Evermusic e o Flacbox oferecem tudo o que precisa para streaming e organização musical sem interrupções.

{{< ls-app-details ids="885367198, 1097564256" notes="false" >}}

Comece hoje a construir a sua experiência musical pessoal.

## Perguntas frequentes

{{% ls-details title="O Kodi é gratuito como servidor DLNA?" closed="true" %}}
Sim. O Kodi é completamente gratuito e de código aberto. Funciona em macOS, Windows, Linux e muitos dispositivos NAS.
{{% /ls-details %}}

{{% ls-details title="O Evermusic e o Flacbox suportam streaming de FLAC através de DLNA?" closed="true" %}}
Sim. O Flacbox está otimizado para formatos hi-res como FLAC, ALAC e DSD. O Evermusic também suporta a reprodução de FLAC, a par de MP3 e outros formatos padrão.
{{% /ls-details %}}

{{% ls-details title="Posso ouvir offline após fazer streaming a partir do Kodi?" closed="true" %}}
Sim. Ative o Modo offline em qualquer lista de reprodução e a aplicação transferirá todas as faixas para o seu dispositivo, para ouvir sem ligação à rede.
{{% /ls-details %}}

{{% ls-details title="Preciso de uma subscrição premium para utilizar DLNA?" closed="true" %}}
A versão gratuita suporta até 3 ligações à nuvem ou à rede. O Premium remove esse limite e permite ligar serviços e servidores DLNA ilimitados.
{{% /ls-details %}}

{{% ls-details title="O meu iPhone tem de estar na mesma rede Wi-Fi que o Kodi?" closed="true" %}}
Sim. O streaming DLNA funciona através da sua rede local. Tanto o servidor Kodi como o seu dispositivo iOS devem estar ligados à mesma rede Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="Posso utilizar esta configuração com um NAS em vez de um Mac ou PC?" closed="true" %}}
Sim. Muitos dispositivos NAS (Synology, QNAP, etc.) suportam o Kodi ou têm o seu próprio servidor DLNA integrado. O Evermusic e o Flacbox podem ligar-se a qualquer servidor DLNA/UPnP padrão.
{{% /ls-details %}}
