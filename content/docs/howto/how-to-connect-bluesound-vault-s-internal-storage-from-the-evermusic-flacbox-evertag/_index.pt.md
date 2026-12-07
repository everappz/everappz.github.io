---
title: "Como ligar o armazenamento interno do Bluesound VAULT a partir do Evermusic, Flacbox e Evertag"
date: 2022-03-10
description: "Aprenda a aceder ao disco rígido interno do Bluesound VAULT a partir do Evermusic, Flacbox e Evertag através do protocolo SMB para gerir, editar e reproduzir ficheiros de áudio."
keywords: ["bluesound vault", "ligar armazenamento smb", "evermusic smb", "flacbox vault", "evertag smb", "armazenamento nas música", "unidade interna vault"]
tags: ["evermusic", "ligar", "bluesound vault"]
readingTime: 1
---

{{< ls-author-byline >}}


**Resumo:** Ligue-se ao armazenamento interno do seu Bluesound VAULT via SMB com o Evermusic, o Flacbox ou o Evertag. Encontre o endereço IP do VAULT na aplicação BluOS, introduza-o como uma ligação SMB com acesso de convidado e comece a reproduzir ou gerir os seus ficheiros de música.

O Bluesound VAULT possui um disco rígido interno e funciona como um armazenamento ligado à rede (NAS). O acesso ao disco rígido interno do VAULT permite adicionar/eliminar ficheiros e editar etiquetas de metadados a partir das nossas aplicações Evermusic, Flacbox e Evertag.

**Seguem-se os passos para aceder ao disco rígido interno do seu VAULT:**

1. Na aplicação BluOS, selecione **Ajuda > Diagnósticos**.

2. Na página de **Diagnósticos**, obtenha o **Endereço IP** do VAULT. Este **Endereço IP** será utilizado nos passos seguintes.

3. Abra o Evermusic, Flacbox ou Evertag.

   ![Aplicações Everappz](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_fba6c71e08a34c2ca755fd4e3b21ee6d~mv2.jpg)

4. Abra o ecrã "Ligações" e selecione o item de menu "Ligar um armazenamento na nuvem".

   ![Ecrã Ligações do Evermusic](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_3828fec0f2794cfb84e43db5344bfe33~mv2.png)

5. Selecione o serviço de nuvem "SMB".

   ![Ecrã Ligar um armazenamento na nuvem do Evermusic](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_41d5a37fc4004e47875983cf450b25ea~mv2.png)

6. No ecrã de configuração SMB, introduza o URL no seguinte formato:

   ```
   SMB://<<VAULT-IP>>
   ```

   Substitua `<<VAULT-IP>>` pelo **Endereço IP** obtido no Passo 2.

   **Nota:** deixe os campos Login e Palavra-passe em branco, porque o armazenamento VAULT suporta o modo CONVIDADO.

   ![Ecrã de ligação SMB do Evermusic](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_f8fc082181d34a97aabc07f766cfc0a9~mv2.png)

7. Toque no botão "Entrar" para guardar a configuração.

8. Abra o armazenamento na nuvem ligado, navegue até à pasta com ficheiros de áudio e toque em qualquer ficheiro para iniciar o leitor de áudio.

   ![Ecrã do servidor SMB aberto no Evermusic](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_7995f7c14e0d457e9a41b0bebe9838ce~mv2.png)

9. Também pode editar ficheiros com o gestor de ficheiros integrado.

   ![Ecrã do gestor de ficheiros do Evermusic](/docs/howto/how-to-connect-bluesound-vault-s-internal-storage-from-the-evermusic-flacbox-evertag/21260c_d925743af9384755a17b699b304d70af~mv2.png)

Com estes passos simples, pode aceder facilmente ao disco rígido interno do seu Bluesound VAULT e assumir o controlo da sua biblioteca de música com o Evermusic, o Flacbox ou o Evertag.

## Perguntas frequentes

{{% ls-details title="Preciso de um nome de utilizador e palavra-passe para me ligar ao Bluesound VAULT?" closed="true" %}}
Não. O Bluesound VAULT suporta acesso de convidado (anónimo) via SMB. Deixe os campos Login e Palavra-passe em branco ao configurar a ligação.
{{% /ls-details %}}

{{% ls-details title="Posso editar etiquetas de música no Bluesound VAULT?" closed="true" %}}
Sim. Com o Evertag, pode editar etiquetas de metadados (título, artista, álbum, etc.) de ficheiros de áudio armazenados diretamente no disco rígido interno do VAULT.
{{% /ls-details %}}

{{% ls-details title="Que protocolos o Bluesound VAULT suporta?" closed="true" %}}
O Bluesound VAULT disponibiliza o seu armazenamento interno via SMB (Server Message Block). O Evermusic, o Flacbox e o Evertag suportam ligações SMB, o que torna a ligação simples.
{{% /ls-details %}}

{{% ls-details title="Posso transmitir música do VAULT sem copiar ficheiros para o meu iPhone?" closed="true" %}}
Sim. Depois de ligado via SMB, pode transmitir ficheiros de áudio diretamente da unidade interna do VAULT sem os copiar para o seu dispositivo.
{{% /ls-details %}}
