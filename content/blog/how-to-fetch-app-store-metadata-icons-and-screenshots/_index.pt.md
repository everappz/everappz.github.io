---
title: "Como obter metadados, ícones e capturas de ecrã da App Store gratuitamente"
date: 2026-06-13
description: "Guia passo a passo para obter metadados, ícone, capturas de ecrã e detalhes localizados da App Store de qualquer app iOS com o AppLookup.pro, uma ferramenta de navegador gratuita baseada na API oficial iTunes Search."
keywords: [
  "metadados app store", "obter dados app store", "transferir ícone app store",
  "transferir capturas app store", "ferramenta consulta app store", "itunes search api",
  "extrator de metadados de apps", "metadados de apps iOS", "ferramenta gratuita api app store",
  "transferir ícone de app alta resolução", "pesquisa de concorrentes app store",
  "dados localizados app store", "consulta app store por país", "ferramenta aso gratuita"
]
tags: [
  "Metadados App Store", "Consulta de Apps", "API iTunes Search",
  "Transferência de Ícones de Apps", "Capturas de Apps", "Pesquisa ASO"
]
sidebar:
  exclude: true
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

## Obtenha dados da App Store em segundos

**Versão curta:** o [AppLookup.pro](https://applookup.pro) é uma ferramenta gratuita que extrai dados públicos de qualquer app iOS, iPadOS, macOS ou tvOS. Obtém o título, a descrição, as novidades, a versão, o preço, as avaliações, o ícone da app, as capturas de ecrã, os dispositivos compatíveis e a resposta bruta da API do iTunes. Cada campo tem um botão para copiar com um toque. Abra o site, cole uma ligação da App Store ou escreva o nome da app e terá os dados.

Utilize-o para:

- **Pesquisa ASO.** Veja como as apps de topo escrevem títulos, subtítulos, descrições e palavras-chave.
- **Acompanhamento de concorrentes.** Verifique atualizações de versão, avaliações e preços em diferentes mercados.
- **Transferência de recursos.** Guarde o ícone oficial e as capturas de ecrã em tamanho real num único ZIP.
- **Verificações de localização.** Compare descrição, novidades e capturas em mais de 40 países da App Store.
- **Testes de API.** Copie o JSON bruto da iTunes Search API diretamente para o seu código ou para o Postman.

## O que é o AppLookup.pro?

O [AppLookup.pro](https://applookup.pro) é uma ferramenta gratuita de consulta da App Store que funciona no navegador. Funciona inteiramente no seu dispositivo. Cada resultado vem diretamente da [API oficial iTunes Search](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/index.html) da Apple. Sem scraping. Sem registo. Sem rastreamento.

### O que obtém

- **Pesquisa por nome da app ou URL da App Store.** O preenchimento automático mostra resultados em tempo real enquanto escreve.
- **Mais de 40 lojas por país.** Alterne entre US, UK, JP, DE, FR, BR e outros.
- **Metadados completos.** Título, subtítulo, programador, bundle ID, versão, preço, tamanho do ficheiro, avaliações, data de lançamento, classificação de conteúdo, idiomas e dispositivos compatíveis.
- **Recursos em alta resolução.** Ícones de apps e capturas de ecrã para iPhone, iPad, macOS e Apple TV.
- **Transferência em massa em ZIP.** Obtenha todos os ícones ou todas as capturas num único ficheiro.
- **JSON bruto da iTunes API.** A resposta exata da Apple, pronta para copiar.
- **Botões de copiar em cada campo.** Um toque coloca o valor na sua área de transferência.

## Como utilizar o AppLookup.pro passo a passo

### Passo 1. Escreva o nome da app ou cole um URL da App Store

Abra o [applookup.pro](https://applookup.pro) e comece a escrever o nome da app. O preenchimento automático mostra resultados da App Store em tempo real enquanto escreve.

Também pode colar uma ligação direta da App Store, como `https://apps.apple.com/us/app/instagram/id389801252`, ou apenas o ID da app. A ferramenta extrai o ID por si. Também lida com URLs de redirecionamento do Google.

![Escreva o nome de uma app ou um URL da App Store no AppLookup.pro](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/1-app-store-lookup-enter-app-name.webp)

### Passo 2. Obtenha as informações da app e transfira o ícone

Clique em **Lookup** ou prima Enter. A ferramenta chama a iTunes Search API oficial e mostra o ícone da app, o nome do programador, a avaliação, a versão e o preço em menos de um segundo.

Desloque-se até à secção **App Icon**. Cada tamanho de ícone que a Apple devolve aparece como um cartão. Cada cartão tem:

- **Direct Link.** Abre a imagem em tamanho real num novo separador.
- **Download.** Guarda o ficheiro no seu computador.

Utilize **Download All Icons (ZIP)** para obter todos os tamanhos de ícone num único ficheiro. O mesmo se aplica às capturas de ecrã: cada secção de plataforma tem o seu próprio botão **Download All (ZIP)**.

![Transfira ícones e capturas de ecrã de apps a partir do AppLookup.pro](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/2-app-store-lookup-view-app-details-icons.webp)

### Passo 3. Leia os detalhes da app e copie qualquer campo

Desloque-se até **App Details**. Verá o bundle ID, a versão, o preço, o tamanho do ficheiro, o SO mínimo, a data de lançamento, a data da última atualização, a classificação de conteúdo, os géneros, os IDs de géneros, os idiomas, o vendedor, o artist ID e o track ID.

Toque no botão **Copy** em qualquer cartão. O valor vai para a sua área de transferência e o botão mostra um sinal verde de 'Copied'.

O mesmo funciona em **Description**, **What's New** e **Supported Devices**. Estas secções podem ser deslocadas para que possa ler o texto inteiro sem perder o sítio, e o botão Copy coloca o campo inteiro na sua área de transferência.

![Veja todos os detalhes da App Store e copie qualquer campo com um toque](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/3-app-store-lookup-view-app-details.webp)

### Passo 4. Veja a resposta bruta da API da App Store

Precisa do JSON exato que a Apple devolve? Desloque-se até **Raw API Response**. O payload completo da iTunes Search API aparece num visualizador deslocável com um botão **Copy** no topo. Um toque copia todo o objeto JSON.

O **iTunes Lookup URL** é mostrado logo acima. Cole-o no Postman, no curl ou no seu navegador para repetir o mesmo pedido.

![Veja e copie a resposta JSON bruta da iTunes Search API](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/4-app-store-lookup-view-app-raw-api-response.webp)

### Passo 5. Mude o país para ver a versão localizada

Os metadados da App Store mudam consoante o país. A mesma app tem frequentemente título, subtítulo, descrição, capturas e preço diferentes em cada mercado.

Escolha um país no menu pendente no topo. O URL na caixa de introdução é atualizado automaticamente. Clique novamente em **Lookup** para obter a app nesse mercado.

É a forma mais rápida de verificar como um concorrente apresenta a app no Japão, na Alemanha, no Brasil ou em qualquer um dos mais de 40 países suportados.

![Alterne entre lojas por país para ver metadados localizados da App Store](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/5-app-store-lookup-change-app-country.webp)

### Passo 6. Copie os metadados localizados

Quando o resultado do país é carregado, cada campo funciona da mesma forma. Toque em **Copy** na descrição, nas novidades, no nome da app, no programador, no bundle ID ou em qualquer cartão de detalhe para capturar o texto localizado.

Isto facilita a criação de folhas de cálculo de comparação lado a lado ou o envio de textos localizados para uma revisão de tradução.

![Copie descrição e metadados localizados da App Store com um toque](/blog/how-to-fetch-app-store-metadata-icons-and-screenshots/6-app-store-lookup-copy-localized-app-description.webp)

## Quem utiliza o AppLookup.pro

- **Programadores independentes** que fazem pesquisa de ASO antes de um lançamento.
- **Equipas de ASO e marketing** que acompanham atualizações e preços de concorrentes.
- **Designers** que obtêm o ícone oficial em alta resolução e capturas para press kits e estudos de caso.
- **Equipas de localização** que verificam que mercados estão cobertos e onde ainda aparece o texto predefinido em inglês.
- **Engenheiros de backend e QA** que testam integrações com a iTunes Search API sem escrever um scraper.
- **Escritores e bloggers** que precisam do ícone oficial da app e de algumas capturas para um artigo.

## Privacidade e aviso legal

O AppLookup.pro funciona no seu navegador. Não há início de sessão. Não há rastreamento. Não há registo no servidor das apps que consulta. Os pedidos vão diretamente do seu navegador para a [iTunes Search API](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/index.html) da Apple.

Esta ferramenta destina-se **apenas a fins educativos e de pesquisa**. Todos os dados são obtidos da API pública oficial da Apple e continuam a ser propriedade da Apple Inc. e dos editores das apps listadas. A utilização da ferramenta está sujeita aos [Termos e Condições dos Serviços Multimédia da Apple](https://www.apple.com/legal/internet-services/terms/site.html). Respeite os limites de taxa da Apple e não redistribua recursos protegidos por direitos de autor.

## Experimente agora

Não precisa de uma chave de API, de uma conta de programador nem de um plano pago para inspecionar dados da App Store. Abra o [applookup.pro](https://applookup.pro), cole qualquer URL da App Store e terá os metadados, os ícones e o JSON bruto em segundos.

## Código aberto

O AppLookup.pro é de código aberto. Relatórios de erros, novos países e pull requests são bem-vindos.

{{< cards cols="1" >}}
  {{< ls-card link="https://github.com/everappz/AppStoreLookup" title="AppLookup.pro no GitHub" icon="github" tag="código aberto" >}}
{{< /cards >}}

---

## Perguntas frequentes

{{% ls-details title="O AppLookup.pro é mesmo gratuito?" closed="true" %}}
Sim. O AppLookup.pro é 100 por cento gratuito e de código aberto. Funciona no seu navegador. Não há registo, não há nível pago e não há limite de utilização além dos próprios limites da iTunes Search API da Apple.
{{% /ls-details %}}

{{% ls-details title="De onde vêm os dados?" closed="true" %}}
Cada resultado é obtido em tempo real da [API oficial iTunes Search](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/index.html) da Apple. A ferramenta não faz scraping das páginas da App Store e não armazena respostas em nenhum servidor.
{{% /ls-details %}}

{{% ls-details title="Posso transferir o ícone da app em alta resolução?" closed="true" %}}
Sim. A secção **App Icon** mostra todos os URLs de ícones que a Apple devolve. Cada cartão tem um Direct Link e um botão Download, e um botão Download All Icons ZIP agrupa-os todos num único ficheiro.
{{% /ls-details %}}

{{% ls-details title="Posso transferir todas as capturas de ecrã da App Store de uma só vez?" closed="true" %}}
Sim. Cada secção de capturas de ecrã (iPhone, iPad, macOS e Apple TV) tem um botão **Download All (ZIP)** que reúne todas as capturas em resolução total.
{{% /ls-details %}}

{{% ls-details title="Como vejo como uma app aparece noutro país?" closed="true" %}}
Escolha um país no menu pendente no topo da página. São suportadas mais de 40 lojas. Clique novamente em **Lookup** e a ferramenta obtém a app para esse país, mostrando o título, a descrição, as capturas, as novidades e o preço localizados.
{{% /ls-details %}}

{{% ls-details title="Posso copiar campos individuais como bundle ID ou data de lançamento?" closed="true" %}}
Sim. Cada campo de texto no resultado tem o seu próprio botão Copy: nome da app, programador, descrição, novidades, bundle ID, versão, preço, tamanho do ficheiro, SO mínimo, data de lançamento, classificação de conteúdo, idiomas, dispositivos compatíveis e JSON bruto.
{{% /ls-details %}}

{{% ls-details title="O AppLookup.pro funciona para qualquer app iOS?" closed="true" %}}
Funciona para qualquer app listada publicamente em pelo menos um país da App Store e devolvida pela iTunes Search API. As apps não listadas, removidas ou distribuídas em modo enterprise não aparecerão.
{{% /ls-details %}}

{{% ls-details title="Suporta apps para macOS e Apple TV?" closed="true" %}}
Sim. Se a app tiver capturas de macOS ou Apple TV na resposta da iTunes Search API, o AppLookup.pro mostra-as num painel deslocável próprio com botões de transferência.
{{% /ls-details %}}

{{% ls-details title="Posso utilizar o JSON bruto no meu próprio código?" closed="true" %}}
Sim. A secção Raw API Response mostra o JSON exato que a Apple devolve. Copie-o para o Postman, para um teste unitário ou para um pipeline de backend. Respeite os termos da API da Apple e limites de taxa razoáveis.
{{% /ls-details %}}

{{% ls-details title="É seguro colar URLs da App Store na ferramenta?" closed="true" %}}
Sim. O URL é analisado no seu navegador. A única chamada de rede de saída é a consulta à iTunes Search API da Apple.
{{% /ls-details %}}

{{% ls-details title="Qual é a diferença entre o AppLookup.pro e o AppKeywords.pro?" closed="true" %}}
O [AppLookup.pro](https://applookup.pro) serve para ler metadados da App Store de qualquer app publicada: pesquisa de concorrentes, transferência de recursos, verificações de localização. O [AppKeywords.pro](https://appkeywords.pro) serve para escrever metadados da App Store para a sua própria app: otimização de título, subtítulo e palavras-chave com suporte para o Fastlane. As duas ferramentas funcionam muito bem em conjunto.
{{% /ls-details %}}
