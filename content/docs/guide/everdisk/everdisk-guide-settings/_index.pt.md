---
title: "Definições"
date: 2026-08-20
description: "Uma visita completa às definições do Everdisk: perfil do dispositivo (nome e avatar), os cinco servidores de ligação, controlos de acesso, encriptação SMB (SMB3/AES), qualidade de fotografias e vídeos, portas personalizadas, miniaturas DLNA, opções de rede e transferência, opções do gestor de ficheiros e Premium."
keywords: ["definicoes Everdisk", "nome avatar do dispositivo", "servidores de ligacao", "qualidade de fotografias e videos", "portas personalizadas HTTP WebDAV FTP", "miniaturas DLNA", "transferencias em paralelo", "eliminar ficheiros permanentemente", "cache de miniaturas", "Everdisk Premium"]
tags: ["everdisk", "guia", "definicoes"]
readingTime: 12
---


O separador **Definições** agrupa tudo em cinco áreas - **Partilha**, **Rede**, **Gestor de ficheiros**, **Visualizadores** e **Aspeto** - além do Premium, dos avisos, da ajuda, do feedback e das ligações legais. Esta página explica em detalhe as definições de Partilha, Rede e Gestor de ficheiros; **Visualizadores** escolhe o visualizador que abre ficheiros PDF, Word, folhas de cálculo, apresentações e OpenDocument, e **Aspeto** define o modo claro/escuro e a cor de destaque. Esta página explica cada definição e a respetiva predefinição.

## Premium

No topo das Definições vê o seu estado Premium, ou um botão **Mudar para o Premium**. O Everdisk é gratuito, com alguns limites; uma compra única **Premium Vitalícia** remove-os. Consulte [Premium](#premium-lifetime) no final desta página.

## Definições de Partilha

### Geral

- **Iniciar a partilha do dispositivo automaticamente** - inicia a partilha assim que abre a aplicação. *(Premium.)*
- **Partilhar pasta Documentos** - partilha a pasta Documentos da própria aplicação. Ativado por predefinição.
- **Avisar antes de desligar** - lembra-o de reabrir a aplicação antes de o sistema a suspender em segundo plano. Desativado por predefinição; pede a permissão de notificações da primeira vez.

### Perfil do Dispositivo

- **Nome do dispositivo** - o nome que os outros dispositivos veem para si na rede. Toque para editar. *(Premium.)*
- **Avatar do dispositivo** - o ícone e a cor de fundo do seu dispositivo. Pode escolher um ícone, um gradiente de fundo ou **escolher um avatar das Fotografias**. *(Premium.)*
- **Gerar novo nome e avatar** e **Gerar novo avatar** - obtenha um novo nome e/ou avatar aleatório. *(Gratuito.)*

### Acesso

- **Início de sessão** e **Palavra-passe** - exigem um início de sessão para as ligações do Navegador, do Computador e de Outras Aplicações.
- **Edição de ficheiros** - permite que os dispositivos ligados carreguem, mudem o nome e eliminem. Ativado por predefinição.
- **Dispositivos bloqueados** - faça a gestão dos dispositivos que bloqueou.

Consulte [Acesso e Privacidade](/docs/guide/everdisk/everdisk-guide-access) para mais detalhes.

### Ligações

Ative ou desative cada servidor. Todos os cinco estão ativados por predefinição, e cada um tem um botão de info (ⓘ) com instruções de ligação:

- **TV e central de multimédia** (DLNA)
- **Navegador** (HTTP)
- **Computador** (WebDAV)
- **Outras apps e dispositivos** (FTP)
- **Computador (avançado)** (SMB) - uma unidade de rede para Mac, Windows e Linux; num Mac aparece sozinha na barra lateral do Finder. A única ligação que pode ser encriptada.

### Fotografias

- **Formato** - Original ou Mais Compatível (JPEG).
- **Qualidade** - Original, Alta, Média ou Baixa.

Qualquer opção que não seja Original converte as fotografias à medida que são partilhadas, o que é mais lento. A conversão é uma funcionalidade Premium.

### Vídeos

- **Formato** - Original ou Mais Compatível (H.264 MP4).
- **Qualidade** - Original, Alta, Média ou Baixa.

A mesma ideia das Fotografias: o Original é o mais rápido e a conversão é Premium. Baixe a qualidade se uma TV mais antiga não conseguir reproduzir um vídeo.

### Avançado

- **Porta HTTP** (predefinição 80), **Porta WebDAV** (predefinição 8080), **Porta SMB** (predefinição 4455), **Porta FTP** (predefinição 2121). O DLNA escolhe a sua porta automaticamente. *(Alterar as portas é Premium; os utilizadores gratuitos podem ver os valores.)*

### Encriptação SMB

- **Exigir encriptação SMB** - cifra cada transferência SMB com **encriptação SMB3 (AES)** para que mais ninguém na rede consiga ler os seus ficheiros. Desativado por predefinição. Requer um **início de sessão e palavra-passe** definidos acima (as ligações encriptadas não podem ser anónimas) e um cliente que suporte SMB3, como o Finder num Mac moderno ou o Windows 10 e posterior. As alterações entram em vigor da próxima vez que iniciar a partilha. *(Premium.)*

### Miniaturas DLNA

- **Mostrar miniaturas** - publica imagens de pré-visualização para as TVs. Ativado por predefinição (gratuito).
- Escolha que tamanhos publicar: **Pequeno (160 px)**, **Médio (640 px)**, **Grande (1024 px)**, **Muito grande (4096 px)**.

## Definições de Rede

- **Transferências de ficheiros** - use apenas **Wi-Fi**, ou **Wi-Fi e Dados Móveis**, para as transferências. Predefinição Wi-Fi.
- **Limite de transferências paralelas** - quantas transferências decorrem em simultâneo. Predefinição 5.
- **Transferências em segundo plano** - mantêm as transferências a decorrer enquanto usa outros ecrãs. Ativado por predefinição.
- **Miniaturas de ficheiros** - se as miniaturas dos ficheiros noutros dispositivos são obtidas apenas por Wi-Fi ou também por dados móveis. Predefinição Wi-Fi.

## Definições do Gestor de Ficheiros

- **Eliminar ficheiros permanentemente** - elimina imediatamente, sem lixo. Desativado por predefinição. Consulte [Acesso e Privacidade](/docs/guide/everdisk/everdisk-guide-access).
- **Cache de miniaturas** - veja quanto espaço ocupam as miniaturas em cache e **Limpar cache de miniaturas**.

## Avisos

- **Repor todas as mensagens de aviso** - traz de volta os banners de dicas que fechou. Encontra-a no ecrã principal das Definições, em **Avisos**.

## Feedback e legal

Na parte de baixo pode **Avaliar esta App**, **Enviar comentários**, **Ver mais apps** e abrir os **Termos e Condições** e a **Política de Privacidade**.

## Premium Lifetime

O Everdisk é gratuito. Uma única compra **Premium Vitalícia** - um pagamento único, não uma subscrição - desbloqueia:

- **Pastas ilimitadas** - partilhe mais de 5 pastas.
- **Ligações ilimitadas** - guarde mais de 10 servidores no separador Dispositivos.
- **Conversão de fotos e vídeos** - partilhe em qualquer qualidade que não seja a Original.
- **Configuração avançada do servidor** - defina as suas próprias portas HTTP, WebDAV, SMB e FTP e exija encriptação SMB3 (AES) para as transferências SMB.
- **Iniciar partilha automaticamente** - inicie a partilha automaticamente ao abrir a aplicação.
- **Personalização do dispositivo** - um nome de dispositivo, ícone de avatar, gradiente de fundo ou avatar de fotografia personalizados.

O Premium está associado ao seu Apple ID. Use **Restaurar compras** para o desbloquear nos seus outros dispositivos com sessão iniciada no mesmo Apple ID.

## Passos seguintes

- [Partilha](/docs/guide/everdisk/everdisk-guide-sharing) - o ecrã de Partilha em detalhe.
- [Acesso e Privacidade](/docs/guide/everdisk/everdisk-guide-access) - palavras-passe, edição e bloqueio.
- [FAQ](/docs/faq/everdisk) - respostas rápidas às perguntas mais frequentes.
