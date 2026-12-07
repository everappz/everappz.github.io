---
title: "Como transferir a sua biblioteca de música entre dispositivos no Evermusic: guia passo a passo"
description: "Transfira facilmente a sua biblioteca de música do Evermusic, listas de reprodução, capas de álbuns e definições de um iPhone, iPad ou Mac para outro com o Wi-Fi Drive e as ferramentas de cópia de segurança."
date: 2024-12-29
tags: ["bibliotecademusica", "transferencia", "wifi", "backup", "webdav", "restauro"]
keywords: ["transferir biblioteca de música Evermusic", "cópia de segurança e restauro de listas de reprodução Evermusic", "Evermusic WiFi Drive", "sincronizar Evermusic entre dispositivos", "mover base de dados Evermusic", "transferência de ficheiros Evermusic", "restaurar definições do leitor de áudio", "transferência de música WebDAV iOS"]
readingTime: 3
---

{{< ls-author-byline >}}


**Resumo:** Para transferir a sua biblioteca do Evermusic para um novo dispositivo, crie uma cópia de segurança no dispositivo de origem, inicie o Wi-Fi Drive, ligue o segundo dispositivo através da mesma rede, transfira a cópia de segurança e os ficheiros de música e restaure a partir da cópia de segurança. Todo o processo demora cerca de 10 minutos, consoante o tamanho da biblioteca.

Neste guia, vamos orientá-lo na transferência de toda a sua biblioteca de música — incluindo a base de dados, as capas de álbuns e as definições — de um dispositivo (iPhone ou Mac) para outro. Embora a sincronização automática da biblioteca de música e das listas de reprodução seja uma funcionalidade planeada para o futuro, atualmente este processo tem de ser feito manualmente.

## Passo 1: Crie uma cópia de segurança no primeiro dispositivo

1. **Abra a aplicação no seu primeiro dispositivo** (aquele com a sua biblioteca de música, listas de reprodução e serviços na nuvem ligados).
2. **Navegue até Definições** e selecione a opção **Cópia de segurança e restauro**.

![Backup and Restore](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_44dbabc06ba844c0b665f17ac01fec84~mv2.png)

3. No ecrã **Cópia de segurança e restauro**, escolha os itens a incluir no ficheiro de cópia de segurança:
   - **Base de dados** (inclui a sua biblioteca de música e listas de reprodução)
   - **Capas de álbuns**
   - **Definições**

Estas opções estão ativadas por predefinição.

![Backup Options](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_160d11e81b104384a5fef09ae196c260~mv2.png)

4. Toque em **Fazer cópia de segurança dos dados da aplicação** para iniciar o processo.

![Backup Application Data](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_5bab30ce6d7b4fcf8b67ad6bd18b5f21~mv2.png)

5. Quando a cópia de segurança estiver concluída, aparecerá um alerta informativo.

![Backup Complete](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_cc751d3e710941479102d286d0504a80~mv2.png)

Toque em **Mostrar ficheiro** para revelar o ficheiro de cópia de segurança no diretório **Documentos**. Os ficheiros de cópia de segurança são normalmente guardados na pasta **Backup**.

![Show Backup File](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_d857f23f0ad94ae8851f93baed15aeb1~mv2.png)

## Passo 2: Inicie o servidor Wi-Fi Drive

1. Vá à secção **Ligações** na aplicação.
2. Desloque-se para baixo até **Ligar através de Wi-Fi** e toque nessa opção.

![Connect Using Wi-Fi](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_7241696cb6a54f8d95d15cb9592bbeed~mv2.png)

3. No ecrã seguinte, toque em **Iniciar Wi-Fi Drive**.

- Opcionalmente, pode definir um nome de utilizador e uma palavra-passe por segurança, mas isso é desnecessário em redes domésticas.

4. Depois de iniciado, verá os endereços de servidor disponíveis. Estes podem ser utilizados em navegadores de computador ou aplicações WebDAV, mas neste guia avançaremos diretamente para os passos seguintes.

![Wi-Fi Drive Started](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_11ed60c4073640cc9aafda20cec8431c~mv2.png)

## Passo 3: Ligue o seu segundo dispositivo ao primeiro

1. Abra a aplicação no segundo dispositivo (para onde pretende transferir a biblioteca).
2. Certifique-se de que ambos os dispositivos estão ligados à mesma rede Wi-Fi.
3. No segundo dispositivo, abra o separador **Ligações** e selecione **Dispositivos disponíveis**.

![Available Devices](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_4d9abdd7dd80409caabfeca89535754d~mv2.png)

4. Deverá ver uma ligação WebDAV chamada **Evermusic** (o servidor que iniciámos no primeiro dispositivo). Toque nela para ligar.

5. Depois de ligado, verá todas as pastas do primeiro dispositivo.

![Connected to First Device](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_3075c7ee8dfb41f6a2496f8be0673d37~mv2.png)

## Passo 4: Prepare a transferência de ficheiros

1. No segundo dispositivo, vá a **Definições > Gestor de ficheiros** e ative **Guardar ficheiros transferidos em - Perguntar sempre**.

- Isto garante que pode selecionar a pasta de destino para cada transferência.

2. Regresse ao separador **Ligações** e navegue até ao servidor WebDAV ligado.

![Prepare for File Transfers](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_fb325a9cc68d419389ee76cd19b821d5~mv2.png)

## Passo 5: Transfira a cópia de segurança e os ficheiros de música

1. Abra a pasta **Backup** no servidor WebDAV ligado.

![Backup Folder](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_91254ba6f64649adbc8a759899a8618a~mv2.png)

2. Toque no botão **Mais ações** (três pontos) junto ao ficheiro de cópia de segurança e selecione **Transferir**.

3. Crie uma pasta **Backup** no segundo dispositivo para armazenar os ficheiros transferidos. Toque em **Concluído** para confirmar a sua seleção.

![Download Backup](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_ffd617db2ab64bbcb580b70aa94fe3df~mv2.png)

4. Transfira quaisquer ficheiros de música adicionais:
   - Verifique a pasta **Transferências** ou outras pastas relevantes no servidor WebDAV.

![Transfer Music Files](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_6536aba207bc4ff98af139f7dc8a2f45~mv2.png)

- Utilize a opção **Selecionar** para escolher ficheiros e toque em **Mais ações > Transferir**. Guarde-os na pasta correspondente no segundo dispositivo para manter a mesma estrutura de diretórios.

O objetivo é transferir todos os ficheiros do primeiro dispositivo para o dispositivo atual, garantindo que a estrutura de pastas permanece idêntica. Desta forma, as ligações na sua biblioteca de música e nas listas de reprodução mantêm-se intactas. Tenha em atenção que os ficheiros locais armazenados fora do diretório Documentos da aplicação no primeiro dispositivo têm de ser transferidos separadamente. Como a aplicação não consegue aceder a esses ficheiros no modo Wi-Fi Drive, terá de utilizar a aplicação Ficheiros do sistema para a transferência.

![Transfer Complete](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_352edb4aeb584d53b8646d7bf779de02~mv2.png)

## Passo 6: Acompanhe o progresso da transferência

1. No segundo dispositivo, vá à secção **Ficheiros locais** (ou ao separador **Transferências** no iPad/Mac).

2. Toque no botão **Transferências de ficheiros** no canto superior esquerdo para acompanhar a fila de transferência.

![Monitor Transfer](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_82c35eccb18245fe8e1135ab86532a52~mv2.png)

## Passo 7: Restaure os dados da cópia de segurança

1. Quando o ficheiro de cópia de segurança e todos os ficheiros de áudio necessários tiverem sido transferidos para o segundo dispositivo, abra a pasta **Backup**.

2. Toque no ficheiro de cópia de segurança e aparecerá uma mensagem de confirmação.

![Restore Backup](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_480c20fc3d664307b135881d04444fb5~mv2.png)

- **Nota:** O restauro substituirá todos os dados atuais da biblioteca de música, listas de reprodução, definições e capas de álbuns pelos dados da cópia de segurança.

3. Toque em **Restaurar** para iniciar o processo.

![Restore Process](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_469647cffde34ae7a448f7928d1436a9~mv2.png)

4. Depois de concluído o restauro, um alerta confirmará o sucesso.

![Restoration Complete](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_c6ca2dc848b64a26a30b511e9e4b79cd~mv2.png)

Verifique as secções **Listas de reprodução** ou **Biblioteca** para confirmar o restauro.

![Verify Restoration](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide/21260c_ff3f96fe50f845b392ef24f2de03a794~mv2.png)

## Passo 8: Volte a indexar a biblioteca de música

1. Para obter os melhores resultados, volte a indexar a sua biblioteca para garantir que todos os ficheiros foram detetados com sucesso.

2. Vá a **Definições > Biblioteca > Análise do armazenamento local** e selecione **Iniciar análise**.

Seguindo estes passos, transferirá com sucesso a sua biblioteca de música, listas de reprodução e definições para outro dispositivo. Se encontrar algum problema, não hesite em contactar o suporte.

## Perguntas frequentes

{{% ls-details title="Posso transferir a minha biblioteca do Evermusic sem Wi-Fi?" closed="true" %}}
O Wi-Fi Drive requer que ambos os dispositivos estejam na mesma rede Wi-Fi. Atualmente não existe opção de transferência por Bluetooth ou dados móveis. Em alternativa, pode utilizar o AirDrop ou a aplicação Ficheiros para mover manualmente o ficheiro de cópia de segurança e as pastas de música entre dispositivos.
{{% /ls-details %}}

{{% ls-details title="As ligações aos serviços na nuvem são transferidas com a cópia de segurança?" closed="true" %}}
A cópia de segurança inclui a sua base de dados, listas de reprodução, capas de álbuns e definições. As credenciais de início de sessão dos serviços na nuvem não são incluídas por motivos de segurança. Terá de voltar a ligar as suas contas na nuvem no novo dispositivo após o restauro.
{{% /ls-details %}}

{{% ls-details title="O que acontece à biblioteca existente no segundo dispositivo?" closed="true" %}}
O restauro de uma cópia de segurança substitui todos os dados existentes da biblioteca de música, listas de reprodução, definições e capas de álbuns no segundo dispositivo. Faça primeiro uma cópia de segurança separada do segundo dispositivo se quiser preservar os seus dados.
{{% /ls-details %}}

{{% ls-details title="Este processo funciona entre iPhone e Mac?" closed="true" %}}
Sim. O Evermusic suporta a transferência por Wi-Fi Drive entre qualquer combinação de iPhone, iPad e Mac. Ambos os dispositivos só precisam de estar na mesma rede Wi-Fi.
{{% /ls-details %}}

{{% ls-details title="Quanto tempo demora a transferência?" closed="true" %}}
O tempo de transferência depende do tamanho da sua biblioteca de música e da velocidade do Wi-Fi. Uma biblioteca típica de alguns gigabytes é transferida em 5-15 minutos numa rede doméstica normal.
{{% /ls-details %}}
