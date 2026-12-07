---
title: "Transferir ficheiros do computador para o iPhone através do protocolo SMB"
description: "Saiba como transferir e aceder a ficheiros grandes do seu Mac ou PC Windows no seu iPhone ou iPad com o Evermusic e o protocolo SMB. Um guia passo a passo para streaming e gestão de ficheiros sem interrupções."
date: 2022-03-17
readingTime: 3
tags: ["cloud", "streaming", "computer", "mp3", "file", "downloader", "manager", "pc", "mac", "sharing", "windows", "smb"]
keywords: ["transferir ficheiros para iPhone SMB", "transmitir música do PC no iPhone", "ligar Mac ao iPhone SMB", "configuração Evermusic SMB", "aceder a ficheiros do computador iPhone", "partilhar música Windows iOS", "transferência de ficheiros SMB Evermusic"]
---

{{< ls-author-byline >}}


**Resumo:** Utilize o Evermusic no seu iPhone ou iPad para aceder a ficheiros armazenados no seu Mac ou PC Windows através da rede local via SMB. Sem cabos, sem iTunes, sem necessidade de carregar para a nuvem. Ative a partilha de ficheiros no seu computador, ligue-se na aplicação e navegue ou reproduza os seus ficheiros sem fios.

Tem uma vasta coleção de ficheiros grandes no seu MAC ou PC e pretende aceder-lhes facilmente a partir do seu iPhone ou iPad? As nossas aplicações oferecem uma solução simples.

Siga estes passos para ativar o acesso contínuo entre o seu computador e o dispositivo iOS através do protocolo SMB:

## Passo 1: Ativar o protocolo SMB no seu computador

**Para MAC:**

1. Abra as "Preferências do Sistema" no seu MAC.
2. Clique em "Partilha".
3. Ative o serviço "Partilha de ficheiros".
4. Adicione a sua pasta de música à secção "Pastas partilhadas". Adicione um utilizador e escolha o nível de permissão (Leitura e escrita ou Só de leitura). Pode optar por "Todos: Só de leitura" para a pasta de música adicionada.

   ![Ecrã de definições do Mac](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_4c8f67e6cad0498080909244213f84af~mv2.png)

5. Tome nota do URL do computador (smb://192.168.xx.xx), pois irá utilizá-lo nos passos seguintes.
6. Clique em "Opções" e ative "Partilhar ficheiros e pastas através de SMB".

   ![Ecrã de partilha de ficheiros do Mac](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_32c05fd0930a4ec28256afe40c0ba8a5~mv2.png)

7. Ative a "Partilha de ficheiros do Windows" para as contas disponíveis.

   ![Ecrã de partilha SMB do Mac](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_26acaa067aae40788465c1698b0458dc~mv2.png)

**Para PC Windows:**

1. Clique com o botão direito do rato na sua pasta de música.
2. Selecione "Propriedades".
3. Navegue até ao separador "Partilha".
4. Clique em "Partilhar..."
5. Escolha as pessoas com quem pretende partilhar a pasta e especifique o nível de permissão. Pode selecionar "Todos: Leitura" para a pasta de música escolhida.

   ![Ecrã de partilha SMB do Windows](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_c503c5d0d1f44daeb14d5a4cadfe9ac2~mv2.png)

6. Clique em "Concluído".
7. Clique em "Concluído" na janela "Partilha de ficheiros" e tome nota do caminho da pasta.

   ![Pasta partilhada SMB do Windows](/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_350e2dca694b41bcade8f455acc4e481~mv2.png)

## Passo 2: Ligar o seu dispositivo iOS

1. Abra a aplicação no seu iPhone ou iPad.
2. Aceda ao separador "Ligações".

   {{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_1b1864a302194414a6ec4dc14f95bfaf~mv2.png"
  alt="Ecrã Ligações do Evermusic"
  caption="Ecrã Ligações do Evermusic"
  width="400"
>}}

*Se o seu computador aparecer na secção "Dispositivos disponíveis":*

Se o seu computador estiver visível depois de tocar em "Dispositivos disponíveis" na secção "Rede local" e tiver selecionado "Todos: Só de leitura" no passo anterior, basta tocar no seu computador e a ligação será estabelecida automaticamente.

*Se o seu computador não aparecer automaticamente:*

1. Toque em "Ligar um armazenamento na nuvem".
2. Selecione "SMB" no ecrã "Ligar um armazenamento na nuvem".

   
{{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_fd5a7b81f9cf427e99ccb0024c0a686c~mv2.jpeg"
  alt="Ecrã Ligar um armazenamento na nuvem do Evermusic"
  caption="Ecrã Ligar um armazenamento na nuvem do Evermusic"
  width="400"
>}}

3. No ecrã "Ligação SMB", introduza o URL do servidor com o caminho da pasta partilhada. Pode utilizar o nome do servidor ou o IP do servidor:

   ```
   smb://ameleshko.local/Music/ 
   smb://192.168.0.102/Music/ 
   smb://192.168.0.102/
   ```

4. Introduza o seu nome de utilizador e palavra-passe ou deixe estes campos em branco se tiver selecionado "Todos: Só de leitura" no passo anterior.
5. O campo "WORKGROUP" é opcional e deve ser utilizado se tiver um domínio do Active Directory.

  {{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_b6a9a4ad317447768f7f38b41bc07aca~mv2.png"
  alt="Ecrã do conector SMB do Evermusic"
  caption="Ecrã do conector SMB do Evermusic"
  width="400"
>}}

6. Depois de ligar o seu computador através do protocolo SMB, este aparecerá na secção "Armazenamento na nuvem" do ecrã "Ligações".
7. Abra o serviço ligado e navegue até à pasta pretendida.

  {{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_ed605ed873184662bbc26e75651cc8d8~mv2.png"
  alt="Pasta SMB aberta no Evermusic"
  caption="Pasta SMB aberta no Evermusic"
  width="400"
>}}

8. Pode utilizar o gestor de ficheiros integrado para editar os seus ficheiros conforme necessário.

  {{< figure
  src="/docs/howto/transfer-your-files-from-the-computer-to-iphone-using-smb-protocol/21260c_a514e7cbd5ba43aa9a49646a5cf138b4~mv2.jpeg"
  alt="Gestor de ficheiros do Evermusic"
  caption="Gestor de ficheiros do Evermusic"
  width="400"
>}}

## Passo 3: Solução para pastas SMB2 com caracteres especiais

Por vezes, pode deparar-se com problemas com pastas que contêm caracteres especiais ao utilizar o protocolo SMB2. Eis alguns passos para resolver este problema:

1. **Ativar SMB 1:**  
   • Como solução temporária, experimente ativar o SMB 1 no seu servidor e nas definições da aplicação. Isto pode ajudar a contornar os problemas relacionados com caracteres especiais nos nomes das pastas.

2. **Utilizar o menu de abertura de ficheiros do sistema:**  
   • Navegue até "Ficheiros locais".  
   • Desloque-se para baixo até à secção "Ficheiros neste dispositivo".  
   • Toque em "Abrir os ficheiros..." ou "Abrir as pastas...".  
   • Localize o seu servidor e selecione os ficheiros ou pastas necessários.  
   • Toque em "Abrir" para confirmar a sua seleção.

3. **Protocolos alternativos:**  
   • Se o problema persistir, considere ligar-se ao seu NAS através dos protocolos WebDAV ou DLNA, se o seu NAS suportar essas opções. Estes protocolos podem lidar melhor com caracteres especiais.

Seguindo estes passos, pode atenuar os problemas com caracteres especiais nos nomes das pastas ao utilizar o protocolo SMB2.

## Conclusão

Com estes passos, pode aceder facilmente à sua vasta coleção de ficheiros do seu MAC ou PC no seu iPhone ou iPad através das nossas aplicações.

## Perguntas frequentes

{{% ls-details title="Posso aceder a ficheiros no meu PC a partir do meu iPhone sem o iTunes?" closed="true" %}}
Sim. O Evermusic liga-se ao seu computador via SMB na sua rede Wi-Fi local. Não é necessária sincronização com o iTunes ou o Finder. Ative a partilha de ficheiros no seu PC e ligue-se diretamente a partir da aplicação.
{{% /ls-details %}}

{{% ls-details title="O acesso a ficheiros SMB funciona através da internet?" closed="true" %}}
Não. O SMB é um protocolo de rede local. O seu iPhone e o computador têm de estar na mesma rede Wi-Fi. Para acesso remoto, carregue os ficheiros para um serviço na nuvem como o Google Drive ou o Dropbox e ligue-se a ele no Evermusic.
{{% /ls-details %}}

{{% ls-details title="Que tipos de ficheiro posso aceder via SMB?" closed="true" %}}
O Evermusic suporta MP3, FLAC, AAC, WAV, AIFF, OGG, WMA, ALAC e outros formatos de áudio. Também pode navegar e gerir ficheiros que não sejam de áudio com o gestor de ficheiros integrado.
{{% /ls-details %}}

{{% ls-details title="Posso transferir ficheiros de um NAS para o meu iPhone através de SMB?" closed="true" %}}
Sim. A maioria dos dispositivos NAS (Synology, QNAP, WD My Cloud e outros) suporta SMB. Ligue-se ao seu NAS seguindo os mesmos passos deste guia.
{{% /ls-details %}}

{{% ls-details title="Preciso de copiar ficheiros para o meu iPhone para os reproduzir?" closed="true" %}}
Não. O Evermusic transmite ficheiros diretamente do seu computador ou NAS através da rede. Os ficheiros não são copiados para o seu iPhone, a menos que opte por transferi-los para reprodução offline.
{{% /ls-details %}}

{{% ls-details title="A partilha de ficheiros SMB é segura?" closed="true" %}}
A partilha de ficheiros SMB funciona apenas na sua rede local. Outros dispositivos em redes diferentes não podem aceder às suas pastas partilhadas. Para maior segurança, utilize nome de utilizador e palavra-passe em vez de acesso anónimo (Todos).
{{% /ls-details %}}
