---
title: "Como ligar o Synology NAS e ouvir música no seu iPhone ou Mac"
date: 2024-09-19
description: "Saiba como ligar o seu Synology NAS através da API nativa ou do QuickConnect e transmitir música de alta qualidade para o seu iPhone ou Mac com o Evermusic e o Flacbox."
keywords: ["synology nas", "transmitir música", "quickconnect", "evermusic synology", "flacbox synology", "leitor de música nas", "música nas iphone"]
tags: ["música", "transmissão", "nas", "synology", "quickconnect"]
readingTime: 4
---

{{< ls-author-byline >}}


**Resumo:** Ligue o seu Synology NAS ao Evermusic ou ao Flacbox através da API nativa do Synology -- manualmente, através do endereço IP, ou automaticamente, através do QuickConnect ID. O QuickConnect permite transmitir música remotamente sem reencaminhamento de portas. Ambas as aplicações suportam FLAC, MP3, WAV e outros formatos de alta resolução.

Se procura uma forma integrada de ligar o seu Synology NAS e desfrutar da sua biblioteca de música no iPhone ou Mac, as aplicações Evermusic e Flacbox são as soluções perfeitas. Estas aplicações suportam uma vasta gama de formatos de áudio, incluindo FLAC, MP3 e WAV, facilitando a transmissão e a audição de música de alta qualidade diretamente a partir do seu Synology NAS.

Neste guia, mostramos como ligar o seu Synology NAS à aplicação Evermusic ou Flacbox através da API nativa do Synology e da funcionalidade QuickConnect. Ao tirar partido da API direta do Synology, pode aceder com segurança à sua biblioteca de música fora da rede doméstica sem precisar de configurar protocolos complicados como WebDAV, SMB, DLNA. Com o QuickConnect, poderá transmitir e gerir a sua música a partir de qualquer lugar, com o seu iPhone ou Mac.

## Passo 1: Configurar as permissões da pasta partilhada (opcional)

1. Abra o **Painel de Controlo** e aceda à secção **Pasta partilhada**.

![Pasta partilhada](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_599ebfa896164704ba4497524286ea58~mv2.png)

2. Selecione a pasta **Music** e clique em **Editar**.

3. No separador **Permissões**, configure as permissões. Ative o acesso de convidado com Só de leitura se apenas precisar de ouvir música, ou Leitura/Escrita se precisar de modificar ficheiros. Guarde as alterações.

![Permissões](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_43b09e36fc284a43b867e588da32b314~mv2.png)

## Passo 2: Encontrar o endereço IP do Synology NAS

1. Abra o **Painel de Controlo** e aceda ao separador **Interface de Rede**.

![Interface de Rede](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_51839801a6f44035b08b3a4b7d33f142~mv2.png)

2. Ou utilize o seu navegador web para visitar [find.synology.com](http://find.synology.com).

![Encontrar Synology](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_5bfb1db8e04d4eddb8ff5238f8b214da~mv2.png)

3. Anote o endereço IP do seu Synology NAS (por exemplo, 192.168.18.137).

## Passo 3: Encontrar as portas de rede do Synology NAS

Pode encontrar a documentação oficial do Synology sobre as portas de rede predefinidas do DSM neste [artigo do Centro de Conhecimento Synology](https://kb.synology.com/en-global/DSM/tutorial/What_network_ports_are_used_by_Synology_services).

O Synology DSM utiliza as seguintes portas predefinidas:
- **HTTP (Acesso Web):** Porta **5000**
- **HTTPS (Acesso Web Seguro):** Porta **5001**

Estas são as portas predefinidas para aceder à interface DSM.

![Portas de rede](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_61d64239cd7e4bfab2530c32b5a8ceee~mv2.png)

## Passo 4: Ativar a funcionalidade QuickConnect ID

Um Synology QuickConnect ID é um identificador único que permite aceder ao seu Synology NAS remotamente através da Internet, sem precisar de configurar definições de rede complicadas como o reencaminhamento de portas. O QuickConnect simplifica o acesso remoto, utilizando os servidores do Synology para estabelecer uma ligação entre o seu NAS e o seu dispositivo, como um smartphone ou computador, através do QuickConnect ID.

**Como encontrar ou configurar o seu QuickConnect ID:**

1. **Inicie sessão no DSM.**
2. Aceda a **Painel de Controlo > Acesso Externo > QuickConnect**.
3. **Ative o QuickConnect** e crie ou visualize o seu QuickConnect ID único.

![QuickConnect](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_504d681f7e5848fabe0ee57fc80e770b~mv2.png)

## Passo 5: Ligar ao Synology NAS no seu iPhone/Mac com o Evermusic ou o Flacbox

O [Evermusic](https://apps.apple.com/us/app/evermusic-cloud-music-player/id885367198) e o [Flacbox](https://apps.apple.com/us/app/flacbox-hi-res-music-player/id1097564256) são aplicações de leitor de música concebidas para dispositivos iOS e macOS, cada uma com funcionalidades e capacidades únicas para gerir e desfrutar da sua biblioteca de música.

1. Abra a aplicação Evermusic ou Flacbox e aceda ao separador **Ligações**.

![Ligações](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_d2dedf2cc0614bbe818f89e9d165411c~mv2.png)

2. Escolha **Ligar um armazenamento na nuvem** e selecione **Synology Drive**.

![Synology Drive](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_eb5e8f1a02b64748a9fa23eee5df7e0d~mv2.jpg)

Tem duas opções de ligação: **manual**, com o endereço IP e a porta do servidor, ou **automática**, através do QuickConnect ID.

### Ligação manual

Para o método manual, precisa do endereço IP direto e do número da porta obtidos nos passos anteriores.

1. Introduza o URL do servidor obtido no passo 2, com o seguinte formato: PROTOCOLO://ENDEREÇO_IP:NÚMERO_DA_PORTA
   - Utilize a **porta 5000** para ligações HTTP e a **porta 5001** para ligações HTTPS.

   Por exemplo:
   - HTTP: [http://192.168.18.137:5000](http://192.168.18.137:5000)
   - HTTPS: [https://192.168.18.137:5001](https://192.168.18.137:5001)

2. O número real da porta pode ser confirmado no passo 3 da sua configuração.
3. Introduza o seu **nome de utilizador** e **palavra-passe** do Synology NAS.
4. Toque em **Iniciar sessão** para estabelecer a ligação.

![Ligação manual](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_8952ec16c92046fd81d62bff4139a97b~mv2.jpg)

### Ligação automática

Para a ligação automática, vai utilizar o **QuickConnect ID** do passo 4. Em vez de introduzir manualmente o endereço IP e o número da porta do seu Synology NAS, basta introduzir o **QuickConnect ID**. A aplicação obtém automaticamente as informações de ligação necessárias.

Este método permite aceder ao seu NAS remotamente, mesmo fora da sua rede doméstica, para que possa gerir os seus ficheiros através da Internet sem precisar de configurar o reencaminhamento de portas ou endereços IP estáticos.

![Ligação automática](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_68bd2a6bcbf844eea7248cbe1c1cb3fe~mv2.jpg)

## Autenticação de dois fatores

A partir do DSM 4.2, o Synology introduziu a **verificação em dois passos** para aumentar a segurança. Esta funcionalidade requer um código de **palavra-passe de utilização única (OTP)**, gerado por uma aplicação de autenticação, além das suas credenciais de início de sessão habituais. Se ativou a verificação em dois passos, depois de introduzir o seu nome de utilizador e palavra-passe, também terá de introduzir o OTP para iniciar sessão no DSM.

Tenha em atenção que, assim que a sua sessão expirar, a aplicação terá de ser reautorizada manualmente. Para reautorizar:

1. Aceda ao separador **Ligações** na aplicação.
2. Toque no botão **Mais ações** ao lado do nome do servidor.
3. Selecione **Definições** no menu para introduzir o novo código de autenticação e concluir o processo de reautorização.

Isto garante que, mesmo que aceda ao seu NAS a partir de uma rede não fidedigna, os seus dados permanecem seguros.

## Passo 6: Navegar e reproduzir música

1. Depois de ligado, o servidor aparece na secção **Armazenamento na nuvem**.

![Dispositivos ligados](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_61446121c6b240f1a2c04ecd4c4badc0~mv2.jpg)

2. Navegue até à pasta **Music** e toque em qualquer ficheiro de áudio para iniciar a reprodução.

![Reproduzir música](/docs/howto/how-to-connect-synology-nas-and-listen-to-music-on-your-iphone-or-mac/21260c_1702cbbfaa474d5b8c64fb9ca5e77dd4~mv2.jpg)

## Passo 7: Adicionar a pasta na nuvem ligada à biblioteca de música

1. Abra a secção **Biblioteca** na aplicação.
2. Toque no botão **Mais ações**, escolha **Adicionar ficheiros** e selecione **Ligações**.
3. Escolha o seu servidor NAS ligado e selecione a pasta **Music**. Toque em **Concluído**.
4. A aplicação analisa a pasta de música e adiciona os ficheiros de áudio suportados à biblioteca de música. Os metadados são carregados e as suas faixas são agrupadas por álbum, artista e género.

## Conclusão

Seguindo estes passos, pode configurar facilmente uma ligação ao seu Synology NAS e transmitir toda a sua biblioteca de música para o seu iPhone ou Mac com o Evermusic ou o Flacbox. Quer esteja em casa ou em movimento, desfrute de acesso integrado e de alta qualidade às suas faixas favoritas a partir de qualquer lugar com o QuickConnect. Aproveite a flexibilidade e a comodidade que estas aplicações oferecem e comece a gerir a sua coleção de música com facilidade em todos os seus dispositivos.

Com acesso remoto seguro através do QuickConnect e suporte para uma vasta gama de formatos de áudio, nunca estará longe da sua música. Agora, os seus ficheiros armazenados no NAS estão à distância de um toque!

## FAQ

{{% ls-details title="Qual é a diferença entre a ligação manual e o QuickConnect?" closed="true" %}}
A ligação manual utiliza o endereço IP e a porta do NAS e funciona na sua rede local. O QuickConnect utiliza o serviço de retransmissão do Synology para estabelecer uma ligação a partir de qualquer lugar através da Internet, sem reencaminhamento de portas.
{{% /ls-details %}}

{{% ls-details title="Posso transmitir música do Synology NAS fora da minha rede doméstica?" closed="true" %}}
Sim. Ative o QuickConnect no seu Synology NAS e utilize o QuickConnect ID no Evermusic ou no Flacbox para transmitir música a partir de qualquer lugar com ligação à Internet.
{{% /ls-details %}}

{{% ls-details title="Que formatos de áudio são suportados ao transmitir a partir do Synology NAS?" closed="true" %}}
O Evermusic e o Flacbox suportam FLAC, MP3, AAC, WAV, ALAC, OGG, WMA, DSD e muitos outros formatos. Todos os formatos suportados funcionam ao transmitir a partir do Synology NAS.
{{% /ls-details %}}

{{% ls-details title="Preciso de autenticação de dois fatores para me ligar?" closed="true" %}}
Não, a 2FA é opcional. No entanto, se ativou a verificação em dois passos no seu Synology DSM, a aplicação pede uma palavra-passe de utilização única durante o início de sessão. Terá de reautorizar quando a sessão expirar.
{{% /ls-details %}}

{{% ls-details title="Devo utilizar a API nativa do Synology, WebDAV ou SMB para me ligar?" closed="true" %}}
A API nativa do Synology com QuickConnect é a melhor escolha para acesso remoto. Para utilização na rede local, o SMB é geralmente a opção mais rápida. O WebDAV funciona bem tanto para acesso local como remoto. O Evermusic e o Flacbox suportam os três protocolos.
{{% /ls-details %}}
