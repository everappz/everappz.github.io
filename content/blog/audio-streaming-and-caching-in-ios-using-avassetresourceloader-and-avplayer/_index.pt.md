---
title: "Streaming de Áudio iOS com AVAssetResourceLoader"
date: 2015-06-20
description: "Aprenda a fazer streaming e cache de áudio no iOS com AVAssetResourceLoaderDelegate e AVPlayer, utilizando esquemas de URL personalizados e cache em disco."
keywords: ["streaming de áudio iOS", "AVAssetResourceLoaderDelegate", "AVURLAsset", "tutorial AVPlayer", "AVFoundation áudio", "AVAssetResourceLoadingRequest", "leitor de áudio personalizado iOS", "streaming de áudio na nuvem iOS", "cache de áudio iOS", "Swift AVPlayer esquema personalizado"]
tags: ["streaming", "AVPlayer", "AVFoundation", "iOS", "AVAssetResourceLoader", "tutorial", "Objective-C", "audio caching"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

![](/blog/audio-streaming-and-caching-in-ios-using-avassetresourceloader-and-avplayer/diagram.png)

**TL;DR:** Utilize `AVAssetResourceLoaderDelegate` com um esquema de URL personalizado para intercetar o carregamento de recursos do AVPlayer. Isto permite adicionar cabeçalhos de autorização personalizados para serviços na nuvem, fazer cache de áudio em disco e controlar o comportamento do streaming -- tudo sem escrever um proxy HTTP local. O código-fonte completo está no [GitHub](http://github.com/leshkoapps/AVAssetResourceLoader).

---

## Porque é que o AVPlayer precisa de um carregador de recursos personalizado

O `AVPlayer` reproduz áudio de ficheiros locais e de URL remotos. Para a maioria dos serviços na nuvem (Dropbox, Google Drive, Box), pode passar um URL de transferência direta e a reprodução funciona imediatamente.

No entanto, alguns serviços como o **Yandex.Disk** e o **WebDAV** exigem cabeçalhos de autorização personalizados nos pedidos GET. O `AVPlayer` não oferece nenhuma forma integrada de injetar esses cabeçalhos.

A solução: utilize a propriedade `resourceLoader` de `AVURLAsset`. Esta API interceta os pedidos de carregamento de recursos e funciona como um proxy HTTP local, sem a complexidade associada.

### Como funciona

O `AVPlayer` utiliza o `resourceLoader` quando não reconhece o esquema de URL. Ao substituir `https://` por um esquema personalizado (p. ex., `customscheme://`), obriga o AVPlayer a delegar todo o carregamento na sua aplicação.

É necessário implementar dois métodos de `AVAssetResourceLoaderDelegate`:

1. **`resourceLoader:shouldWaitForLoadingOfRequestedResource:`** -- chamado quando o AVPlayer precisa de dados. Guarde o `AVAssetResourceLoadingRequest` e inicie a sua operação de carregamento de dados.
2. **`resourceLoader:didCancelLoadingRequest:`** -- chamado quando um pedido é cancelado ou substituído.

## Como criar um AVPlayer personalizado

Configure um AVPlayer com um esquema de URL personalizado:

```objc
NSURL *url = [NSURL URLWithString:@"customscheme://host/audio.mp3"];
AVURLAsset *asset = [AVURLAsset URLAssetWithURL:url options:nil];
[asset.resourceLoader setDelegate:self queue:dispatch_get_main_queue()];
AVPlayerItem *item = [AVPlayerItem playerItemWithAsset:asset];
[self addObserversForPlayerItem:item];
self.player = [AVPlayer playerWithPlayerItem:item];
[self addObserversForPlayer];
```

Este código:
- Define um URL com o seu esquema personalizado
- Cria um `AVURLAsset` com um delegate na fila principal
- Constrói um `AVPlayerItem` a partir do asset
- Inicializa o `AVPlayer`

## Implementar o delegate do carregador de recursos

Crie uma classe chamada `LSFilePlayerResourceLoader` para obter os dados do servidor e passá-los ao `AVURLAsset`. Armazene as instâncias do carregador num dicionário indexado pelo URL do recurso.

```objc
- (BOOL)resourceLoader:(AVAssetResourceLoader *)resourceLoader shouldWaitForLoadingOfRequestedResource:(AVAssetResourceLoadingRequest *)loadingRequest {
    NSURL *resourceURL = [loadingRequest.request URL];
    if ([resourceURL.scheme isEqualToString:@"customscheme"]) {
        LSFilePlayerResourceLoader *loader = 
        [self resourceLoaderForRequest:loadingRequest];
        if (!loader) {
            loader = [[LSFilePlayerResourceLoader alloc] initWithResourceURL:resourceURL session:self.session];
            loader.delegate = self;
            [self.resourceLoaders setObject:loader forKey:[self keyForResourceLoaderWithURL:resourceURL]];
        }
        [loader addRequest:loadingRequest];
        return YES;
    }
    return NO;
}

- (void)resourceLoader:(AVAssetResourceLoader *)resourceLoader didCancelLoadingRequest:(AVAssetResourceLoadingRequest *)loadingRequest {
    LSFilePlayerResourceLoader *loader = [self resourceLoaderForRequest:loadingRequest];
    [loader removeRequest:loadingRequest];
}
```

Estes métodos verificam o esquema de URL, criam ou obtêm um carregador e adicionam o pedido à fila do carregador. Os esquemas não reconhecidos devolvem `NO`.

## Interface LSFilePlayerResourceLoader

```objc
@interface LSFilePlayerResourceLoader : NSObject

@property (nonatomic, readonly, strong) NSURL *resourceURL;
@property (nonatomic, readonly) NSArray *requests;
@property (nonatomic, readonly, strong) YDSession *session;
@property (nonatomic, readonly, assign) BOOL isCancelled;
@property (nonatomic, weak) id<LSFilePlayerResourceLoaderDelegate> delegate;

- (instancetype)initWithResourceURL:(NSURL *)url session:(YDSession *)session;
- (void)addRequest:(AVAssetResourceLoadingRequest *)loadingRequest;
- (void)removeRequest:(AVAssetResourceLoadingRequest *)loadingRequest;
- (void)cancel;

@end

@protocol LSFilePlayerResourceLoaderDelegate <NSObject>

@optional
- (void)filePlayerResourceLoader:(LSFilePlayerResourceLoader *)resourceLoader didFailWithError:(NSError *)error;
- (void)filePlayerResourceLoader:(LSFilePlayerResourceLoader *)resourceLoader didLoadResource:(NSURL *)resourceURL;

@end
```

## Carregamento de dados: processo em duas fases

Quando um pedido de carregamento entra na fila, são executadas duas operações em sequência:

- **contentInfoOperation** -- consulta o tamanho do conteúdo, o tipo MIME e o suporte de intervalos de bytes
- **dataOperation** -- obtém os dados do ficheiro a partir do `requestedOffset`

## Estratégia de cache em disco

Os dados transferidos são gravados num ficheiro temporário no disco. Os pedidos seguintes para o mesmo conteúdo são servidos a partir dessa cache, evitando chamadas de rede redundantes. Esta abordagem:

- Reduz a utilização de largura de banda
- Permite reproduções quase instantâneas
- Suporta operações de procura dentro dos intervalos em cache

## Processar pedidos pendentes

O método `processPendingRequests` preenche o `contentInformationRequest` de cada pedido com metadados e entrega os intervalos de bytes em cache. Os pedidos concluídos são removidos da fila.

## Código-fonte e próximos passos

Este tutorial apresenta uma visão geral de alto nível sobre a implementação de `AVAssetResourceLoaderDelegate` para streaming de áudio na nuvem com cabeçalhos de autorização personalizados. O código-fonte completo está disponível no [GitHub](http://github.com/leshkoapps/AVAssetResourceLoader).

Esta abordagem está na base do motor de streaming de áudio do [Evermusic](https://apps.apple.com/app/evermusic-offline-music-player/id885367198), que transmite música do Dropbox, Google Drive, OneDrive, Yandex.Disk e outros serviços na nuvem no iOS e macOS.

## Perguntas frequentes

{{% ls-details title="Quando devo utilizar AVAssetResourceLoaderDelegate em vez de um URL direto?" closed="true" %}}
Utilize-o quando o serviço na nuvem exigir cabeçalhos de autorização personalizados, quando precisar de cache em disco para áudio transmitido ou quando quiser um controlo detalhado sobre a forma como os dados são carregados e armazenados em buffer.
{{% /ls-details %}}

{{% ls-details title="Esta abordagem funciona com Swift?" closed="true" %}}
Sim. O protocolo `AVAssetResourceLoaderDelegate` funciona da mesma forma em Swift. Os exemplos em Objective-C traduzem-se diretamente.
{{% /ls-details %}}

{{% ls-details title="Também posso utilizar isto para streaming de vídeo?" closed="true" %}}
Sim. O `AVAssetResourceLoaderDelegate` funciona com qualquer tipo de multimédia suportado pelo AVPlayer, incluindo vídeo. Aplica-se a mesma abordagem de esquema personalizado.
{{% /ls-details %}}

{{% ls-details title="Isto suporta a reprodução de áudio em segundo plano?" closed="true" %}}
Sim, desde que ative o modo de segundo plano "Áudio, AirPlay e Imagem-em-imagem" nas capacidades da sua aplicação e configure corretamente o `AVAudioSession`.
{{% /ls-details %}}
