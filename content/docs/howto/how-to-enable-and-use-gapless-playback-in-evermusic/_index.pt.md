---
title: "Como ativar e utilizar a reprodução sem intervalos no Evermusic"
date: 2026-07-05
description: "Ative a verdadeira reprodução sem intervalos no Evermusic para iPhone, iPad e Mac. Saiba como ativá-la nas Definições, como utilizá-la com álbuns e listas de reprodução, como funciona internamente e porque é uma reprodução sem intervalos real e precisa até à amostra, e não um crossfade."
keywords: ["reprodução sem intervalos iPhone", "como ativar reprodução sem intervalos Evermusic", "reprodução sem intervalos real iOS", "leitor de música sem intervalos iPhone", "reprodução sem intervalos versus crossfade", "sem pausa entre músicas iPhone", "leitor FLAC sem intervalos iOS", "reprodução de álbum ao vivo iPhone", "álbum concetual sem intervalos", "mistura de DJ sem intervalos iOS", "Evermusic sem intervalos", "transição contínua entre faixas leitor de música"]
tags: ["Evermusic", "Reprodução sem intervalos", "Como fazer", "Áudio", "Reprodução", "Crossfade", "FLAC", "Álbuns", "Listas de reprodução"]
readingTime: 4
---

{{< ls-author-byline >}}

**Resumo:** Abra **Definições > Leitor de áudio > Reprodução sem intervalos** e ative o interruptor. A partir daí, as músicas são reproduzidas sem pausa, clique ou estalo entre elas. O Evermusic faz o pré-buffer e descodifica a faixa seguinte enquanto a atual ainda está a tocar e, depois, faz a transição entre amostras de áudio num buffer contínuo, de modo que a passagem é realmente perfeita. É reprodução sem intervalos real e precisa até à amostra, não um crossfade.

## O que é a reprodução sem intervalos?

A reprodução sem intervalos elimina o breve silêncio que normalmente surge entre duas faixas. Quando está ativada, a última nota de uma música flui diretamente para a primeira nota da seguinte, **sem pausa, sem clique e sem estalo**.

É importante sobretudo para músicas que foram masterizadas para serem ouvidas como uma única peça contínua:

- **Gravações ao vivo e concertos**, em que os aplausos e o ruído do público se prolongam entre as músicas.
- **Misturas de DJ e sets contínuos**, em que uma faixa é sincronizada no ritmo com a seguinte.
- **Obras clássicas**, em que os andamentos devem decorrer seguidos.
- **Álbuns concetuais**, em que as faixas se fundem ou fazem crossfade diretamente umas nas outras por conceção (por exemplo, *The Dark Side of the Moon* ou *Abbey Road*).

Sem a reprodução sem intervalos, estes álbuns são interrompidos por uma pequena pausa em cada transição de faixa, o que quebra a continuidade pretendida pelo artista.

## Como ativar a reprodução sem intervalos no Evermusic

A reprodução sem intervalos vem **desativada por predefinição**, pelo que basta ativá-la uma vez e ela permanece ativada.

1. Abra o **Evermusic**.
2. Aceda ao separador **Definições**.
3. Toque em **Leitor de áudio**.
4. Toque em **Reprodução sem intervalos**.
5. Ative o interruptor **Reprodução sem intervalos**.

Já está. A alteração é guardada imediatamente e aplica-se a tudo o que reproduzir a seguir.

> **Nota:** Quando a reprodução sem intervalos está ativada, a **reprodução com transição suave (crossfade) é desativada automaticamente**. As duas funcionalidades fazem coisas opostas — o crossfade sobrepõe e mistura o final de uma faixa com o início da seguinte, enquanto a reprodução sem intervalos preserva o áudio exato e simplesmente elimina a pausa entre elas. Utiliza uma ou outra, não ambas.

## Como utilizar a reprodução sem intervalos

Depois de ativada, não há mais nada a fazer — simplesmente funciona. Para a melhor experiência:

- **Reproduza um álbum completo ou uma lista de reprodução contínua** por ordem. Coloque o álbum inteiro na fila, prima reproduzir e deixe-o tocar do princípio ao fim.
- **Mantenha as faixas na ordem pretendida.** A reprodução sem intervalos é relevante entre faixas adjacentes, pelo que o modo aleatório é menos relevante para um álbum concetual ou um set ao vivo.
- **Funciona igualmente com ficheiros locais e na nuvem.** Quer a sua música esteja armazenada no dispositivo, numa unidade na nuvem ou num servidor multimédia, o Evermusic começa a preparar a faixa seguinte antecipadamente para que a transição seja perfeita. Para fontes remotas, simplesmente começa a fazer o buffer um pouco mais cedo.
- **Funciona com formatos sem perdas e com perdas**, incluindo FLAC, Apple Lossless (ALAC), MP3, AAC e outros.

## Como funciona a reprodução sem intervalos no Evermusic

Veja o que acontece internamente, em termos simples.

O motor de reprodução do Evermusic mantém **duas faixas em execução ao mesmo tempo**: a que está a ouvir (a entrada *atual*) e a que está na fila logo a seguir (a entrada *seguinte*).

1. **A faixa seguinte é preparada antecipadamente.** Enquanto a faixa atual ainda está a tocar, o Evermusic obtém, descodifica e faz o **pré-buffer** da faixa seguinte em segundo plano. Quando a faixa atual termina, a seguinte já está descodificada e pronta a reproduzir — não há pausa de "a carregar".
2. **A saída nunca para.** O ciclo de renderização do motor extrai continuamente amostras de áudio de um buffer partilhado e envia-as para os altifalantes ou auscultadores. Este ciclo não para na transição de faixa.
3. **A transição acontece entre amostras.** Quando a faixa atual chega à sua amostra final, o Evermusic muda a fonte para a faixa seguinte **dentro do leitor**, e não dentro do fluxo de áudio. O buffer de saída continua a fluir sem interrupção, pelo que a troca acontece no espaço entre duas amostras de áudio — pequeno demais para o ouvido detetar.

Como a transição acontece ao nível da amostra num buffer que nunca pausa, não há silêncio a inserir nem descodificador a reiniciar na transição. É isso que elimina o clique, o estalo e a pausa.

## Porque é reprodução sem intervalos a sério

Algumas aplicações apenas *simulam* a reprodução sem intervalos. A do Evermusic é a verdadeira, e eis a diferença:

- **É precisa até à amostra, não um crossfade.** O crossfade esconde a pausa sobrepondo e fundindo duas faixas, o que altera o áudio que ouve na transição. A reprodução sem intervalos mantém cada amostra de ambas as faixas exatamente como foram masterizadas e apenas elimina o silêncio entre elas.
- **Não há pausa de reinício do descodificador.** Muitas implementações "sem intervalos" ainda fazem uma breve pausa para abrir e descodificar o ficheiro seguinte. O Evermusic descodifica a faixa seguinte *antecipadamente*, pelo que não há nada a esperar na transição.
- **Nenhum silêncio é inserido.** Alguns codificadores e leitores adicionam alguns milissegundos de preenchimento entre as faixas. A transição em buffer contínuo do Evermusic significa que nenhum preenchimento é adicionado na reprodução.
- **Nada é recodificado.** O seu áudio permanece intacto. A reprodução sem intervalos é obtida pela *forma* como as faixas são agendadas e armazenadas em buffer, e não por processamento ou recompressão do som.
- **Funciona em todo o lado.** Por estar integrada no núcleo do motor de reprodução, a reprodução sem intervalos funciona com ficheiros locais, unidades na nuvem, servidores multimédia, formatos sem perdas e com perdas — o mesmo resultado perfeito em todos eles.

O resultado é que um álbum ao vivo, um set de DJ sincronizado no ritmo ou um disco concetual é reproduzido exatamente da forma como foi concebido: como uma única peça musical contínua.

## Perguntas frequentes

{{% ls-details title="Como ativo a reprodução sem intervalos no Evermusic?" closed="true" %}}
Abra o Evermusic, aceda a Definições > Leitor de áudio > Reprodução sem intervalos e ative o interruptor. Vem desativada por predefinição. Depois de ativada, aplica-se a tudo o que reproduzir e permanece ativada até a desligar.
{{% /ls-details %}}

{{% ls-details title="A reprodução sem intervalos do Evermusic é real ou é apenas crossfade?" closed="true" %}}
É reprodução sem intervalos real e precisa até à amostra. O Evermusic descodifica e faz o pré-buffer da faixa seguinte enquanto a atual está a tocar e, depois, faz a transição entre amostras de áudio num buffer contínuo, de modo que nenhum silêncio, clique ou preenchimento é inserido e não ocorre pausa de reinício do descodificador. O crossfade é uma funcionalidade separada e diferente, que sobrepõe e mistura as faixas; a reprodução sem intervalos mantém o áudio exatamente como foi masterizado e apenas elimina a pausa.
{{% /ls-details %}}

{{% ls-details title="Porque é que ainda ouço uma pausa entre algumas faixas?" closed="true" %}}
Certifique-se de que a reprodução sem intervalos está ativada em Definições > Leitor de áudio > Reprodução sem intervalos. Se a pausa continuar, pode estar incluída na própria gravação (alguns ficheiros incluem alguns segundos de silêncio real no início ou no fim de uma faixa). A reprodução sem intervalos elimina a pausa que o leitor normalmente adicionaria entre as faixas; não consegue remover o silêncio que faz parte do ficheiro de áudio.
{{% /ls-details %}}

{{% ls-details title="A reprodução sem intervalos funciona com FLAC e outros ficheiros sem perdas?" closed="true" %}}
Sim. A reprodução sem intervalos funciona com FLAC, Apple Lossless (ALAC) e formatos com perdas como MP3 e AAC, quer os ficheiros estejam armazenados localmente, na nuvem ou num servidor multimédia.
{{% /ls-details %}}

{{% ls-details title="Posso utilizar a reprodução sem intervalos e o crossfade ao mesmo tempo?" closed="true" %}}
Não. Fazem coisas opostas, pelo que ativar a reprodução sem intervalos desativa automaticamente o crossfade. Utilize a reprodução sem intervalos para álbuns ao vivo, misturas de DJ e discos concetuais, em que o áudio deve ser preservado exatamente; utilize o crossfade se quiser que as músicas se fundam umas nas outras.
{{% /ls-details %}}

{{% ls-details title="A reprodução sem intervalos funciona ao transmitir a partir da nuvem?" closed="true" %}}
Sim. O Evermusic começa a fazer o buffer e a descodificar a faixa seguinte antecipadamente, inclusive para unidades na nuvem e servidores multimédia, de modo que a transição continua perfeita. Em ligações mais lentas, simplesmente começa a preparar a faixa seguinte um pouco mais cedo.
{{% /ls-details %}}

{{% ls-details title="A reprodução sem intervalos reduz a qualidade do áudio?" closed="true" %}}
Não. A reprodução sem intervalos não recodifica nem processa o seu áudio. Apenas muda a forma como as faixas são agendadas e armazenadas em buffer para que não haja pausa entre elas. Cada amostra é reproduzida exatamente como está no ficheiro.
{{% /ls-details %}}
