---
title: "Conexiones"
date: 2020-02-01
description: "Aprende a conectar servicios en la nube y dispositivos NAS a Flacbox. Transmite música de alta resolución desde iCloud Drive, Dropbox, Google Drive, OneDrive, MEGA, Box, pCloud, Synology Drive, Yandex Disk y más. Usa SMB, WebDAV, DLNA, FTP / SFTP, Wi-Fi Drive, iTunes / Finder File Sharing y unidades flash USB."
keywords: [
  "configuración cloud Flacbox", "conectar Google Drive a Flacbox", "streaming de música SMB",
  "reproductor WebDAV iOS", "app de música DLNA", "streaming de audio NAS", "Wi-Fi Drive iPhone",
  "transferir archivos al iPhone", "Flacbox iTunes File Sharing", "conectar NAS al iPhone",
  "app de música Synology Drive", "app de música QNAP", "app de música Bluesound",
  "Flacbox pCloud", "Flacbox MEGA", "Flacbox OneDrive", "Flacbox Yandex Disk",
  "Flacbox HiDrive", "Flacbox MediaFire", "app de música scrobbling Last.fm",
  "música iXpand Flash Drive", "USB DAC iPhone"
]
tags: ["guía", "flacbox", "conexiones", "cloud", "NAS"]
readingTime: 12
---


En esta pantalla puedes conectar todas las fuentes que contienen tu música. Puedes integrar servicios en la nube populares como Dropbox, Google Drive, iCloud Drive, OneDrive, MEGA, Box, pCloud, Yandex Disk, Synology Drive y muchos más, así como tu Mac, PC o NAS mediante protocolos estándar. Tanto si tu colección está en un servicio pensado para streaming como Dropbox como si está en un NAS personal como Synology, QNAP, Buffalo, Apple Time Capsule o WD My Cloud Home, Flacbox se conecta a todos ellos desde una sola pantalla.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla de Conexiones de Flacbox" image="/docs/guide/flacbox/img/connections-main.webp" >}}
{{< /cards >}}

## Conectar al Almacenamiento en la Nube

- Abre la pestaña **Conexiones**.
- Selecciona **Conectar un almacenamiento en la nube** en el menú.
- Elige un servicio de almacenamiento en la nube de la lista.
- Introduce tus credenciales en la página de autorización oficial del proveedor de la nube y luego toca **Hecho**.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Añadir un Servicio de Almacenamiento en la Nube" image="/docs/guide/flacbox/img/add-cloud-storage.webp" >}}
{{< /cards >}}

Si tienes algún problema, comprueba tu conexión a internet y tu usuario / contraseña. En la versión Premium de la app puedes añadir un número ilimitado de servicios; la versión gratuita admite hasta tres.

## Servicios de Almacenamiento en la Nube, Servidores de Medios y Protocolos Compatibles

Flacbox admite una gama excepcionalmente amplia de fuentes para tu música. Todo lo que aparece a continuación funciona desde una única pantalla, **Conectar un almacenamiento en la nube**.

**Almacenamiento personal en la nube:** iCloud Drive · Dropbox · OneDrive · Google Drive · MEGA · Box · pCloud · Yandex Disk · WD My Cloud Home · MediaFire · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).

**Servidores autohospedados:** Plex · Jellyfin · Emby · Subsonic (y cualquier servidor compatible con Subsonic — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (y ownCloud mediante la API compartida) · Synology Drive · QNAP.

**Protocolos NAS y de uso compartido de archivos:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP · FTPS · SFTP (SSH File Transfer Protocol, autenticación por contraseña o por clave pública) · NFS · DLNA / UPnP (reproducción y descarga).

**Almacenamiento de objetos compatible con S3:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces y cualquier otro endpoint con API de S3.

**Descubrimiento en la red local:** La sección Dispositivos disponibles muestra automáticamente cada servicio Bonjour / mDNS de tu red Wi-Fi para que puedas conectarte con un toque sin escribir una dirección IP.

Cada conexión usa el **SDK oficial o el protocolo abierto** del servicio, con autorización basada en OAuth cuando es compatible. Puedes conectar varias cuentas del mismo servicio (por ejemplo, dos cuentas de Google Drive, un Dropbox personal junto a uno del trabajo, o un servidor Plex y otro Jellyfin) y explorarlas una al lado de otra en la pantalla Conexiones.

## Seguridad y Privacidad

Usamos únicamente SDK oficiales y conexiones seguras para interactuar con los servicios en la nube conectados. La aplicación no tiene acceso a tu usuario ni a tu contraseña, y todas las transferencias están cifradas con TLS.

Cuando introduces tu usuario y contraseña, la aplicación te muestra la página de autorización oficial del proveedor del servicio en la nube, y todo el proceso de autorización tiene lugar fuera de la aplicación. Después, tras una autorización correcta, el proveedor del servicio en la nube envía a la aplicación un auth-token, que se usa para hacer las llamadas a la API.

Un auth-token es una clave digital que permite a aplicaciones de terceros interactuar con el almacenamiento en la nube en tu nombre. El token se guarda en tu dispositivo en el almacenamiento seguro del sistema de Apple (Keychain), que está cifrado y protegido por el código de tu dispositivo o por el bloqueo biométrico. Puedes descargar archivos de los servicios en la nube conectados a tu dispositivo; esos archivos se colocan en el directorio Documentos de la app y puedes eliminarlos en cualquier momento con el gestor de archivos integrado.

La aplicación no comparte ninguna información de tus cuentas en la nube conectadas con Everappz, anunciantes ni terceros. Puedes revocar el acceso a tu cuenta en la nube en cualquier momento abriendo la página de ajustes de la cuenta en tu navegador web.

## Revocar Auth-Token

Para revocar un auth-token, inicia sesión en tu cuenta en la nube en un navegador web y ve a la página de seguridad o de aplicaciones conectadas. Allí encontrarás todas las apps de terceros conectadas a tu cuenta en la nube y podrás eliminar cualquiera de ellas si ya no quieres usarla. Tienes instrucciones detalladas para cuentas de Google [aquí](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account).

También puedes desconectar la cuenta en la nube dentro de la propia aplicación: al hacerlo, el auth-token se elimina inmediatamente de tu dispositivo. Si desinstalas la aplicación de tu dispositivo, todos los datos descargados y los tokens de acceso se eliminan automáticamente con ella.

## Desconectar un Almacenamiento en la Nube o Cambiar la Configuración

- **Accede a las opciones del almacenamiento en la nube** — localiza el servicio conectado en la pantalla **Conexiones**.
- **Toca el botón "..."** junto al título del servicio para abrir más opciones:
  - **Renombrar** — cambia el nombre del servicio en la nube tal como aparece en tu lista.
  - **Ajustes** — modifica la configuración o los datos de autenticación. A veces puede que tengas que volver a autorizar el servicio en la nube conectado si el token de autorización ha caducado.
  - **Desconectar** — corta por completo la conexión entre la app y el servicio en la nube. Esto elimina de la biblioteca musical de la app todas las canciones asociadas a ese servicio, pero las deja intactas en el servidor.

## Conectar a un Ordenador o NAS

También puedes conectar tu ordenador, un NAS personal u otros dispositivos de red mediante los protocolos SMB, DLNA o WebDAV. Es la forma más sencilla de llevar a Flacbox una biblioteca de música doméstica que ya tengas (esté en un Mac, un PC con Windows, un equipo Synology o un NAS) sin copiar nada.

## Conectar a un Ordenador Usando SMB

- Toca **Conectar un almacenamiento en la nube → SMB**.
- Introduce la dirección IP del ordenador y el nombre de la carpeta compartida en el campo URL con el formato `smb://dirección-ip-ordenador/carpeta-compartida`.
- Elige la versión del protocolo: **Automático**, **SMB1** o **SMB2**.
- Introduce tu usuario y contraseña (si es necesario).
- Toca **Hecho**.

Si la conexión se realiza correctamente, verás el almacenamiento conectado en la sección **Almacenamiento en la nube**. Tienes un tutorial completo sobre cómo conectar tu Mac o PC mediante SMB [aquí](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/).

## Conectar a un NAS Usando WebDAV

Todos los pasos son iguales que en SMB, excepto el campo URL. La URL debe tener el formato `http://nombre-servidor`, o `https://nombre-servidor` si el servidor admite SSL. WebDAV funciona con **Synology, QNAP, Nextcloud, ownCloud** y muchos otros servidores: en cualquier lugar donde haya un endpoint WebDAV disponible.

Tienes un tutorial completo sobre cómo conectar un NAS mediante WebDAV [aquí](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac).

## Conectar a un Ordenador o NAS Usando DLNA

También puedes compartir una biblioteca de música ubicada en tu PC con Windows o en tu NAS personal mediante el protocolo DLNA / UPnP y acceder a esa biblioteca en la app, como se describe [aquí](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone). DLNA es un protocolo popular y ampliamente compatible, pero solo te permite reproducir o descargar música: no puedes subir archivos ni crear carpetas nuevas en un servidor DLNA.

## Conectar a un NAS o Servidor Usando FTP, FTPS o SFTP

Flacbox también admite los protocolos clásicos de transferencia de archivos. Para conectar un servidor mediante FTP o FTPS, toca **Conectar un almacenamiento en la nube → FTP**, introduce la URL del host con el formato `ftp://nombre-servidor` (o `ftps://nombre-servidor` para una conexión cifrada), indica tu usuario y contraseña y toca **Hecho**. Para **SFTP** (SSH File Transfer Protocol), elige **SFTP** y proporciona una contraseña o un par de claves SSH. Ambos funcionan con dispositivos NAS, hosts Linux y cualquier servidor que tenga un servicio FTP / FTPS / SSH.

## Conectar a un Recurso Compartido NFS

Flacbox incluye compatibilidad con **NFS** (Network File System), muy útil para hosts Linux, servidores BSD y dispositivos NAS que prefieren ofrecer las bibliotecas de música mediante NFS en lugar de SMB. Elige **NFS** en el menú **Conectar un almacenamiento en la nube**, introduce la dirección del servidor y la ruta exportada y toca **Hecho**.

## Conectar un Plex Media Server

Flacbox puede conectarse directamente a un Plex Media Server y explorar tu biblioteca musical por Artistas, Álbumes, Géneros y Listas de reproducción. Toca **Conectar un almacenamiento en la nube → Plex**, inicia sesión con tu cuenta de Plex, elige un servidor y la biblioteca aparecerá junto a tus servicios en la nube. Los servidores Plex de la misma red local también se detectan automáticamente en la sección **Dispositivos disponibles**.

## Conectar un Servidor Jellyfin o Emby

Los servidores multimedia **Jellyfin** (de código abierto) y **Emby** (comercial) funcionan de forma nativa en Flacbox. Toca **Conectar un almacenamiento en la nube → Jellyfin** o **Emby**, introduce la URL de tu servidor (algo como `http://server-ip:8096`) y las credenciales, y tu biblioteca musical estará lista para reproducirse en streaming. Igual que con Plex, las bibliotecas de la red local aparecen automáticamente en **Dispositivos disponibles**.

## Conectar un Servidor Subsonic o Navidrome

Flacbox es compatible con la API de Subsonic, lo que significa que funciona con el propio **Subsonic**, con **Navidrome** y con cualquier otro servidor compatible con Subsonic, como Airsonic, Funkwhale, Gonic, Logitech Media Server (LMS) o Ampache. Toca **Conectar un almacenamiento en la nube → Subsonic**, introduce la URL del servidor y las credenciales, y la biblioteca aparecerá en la pantalla Conexiones. Es la forma más sencilla de dar a Flacbox acceso a una colección de música autohospedada sin exponer el recurso compartido de archivos subyacente.

## Conectar al Almacenamiento de Objetos Compatible con S3

Para quienes alojan sus propios servicios y para los audiófilos que usan almacenamiento de objetos en la nube, Flacbox incluye un conector compatible con S3. Toca **Conectar un almacenamiento en la nube → Almacenamiento S3** e introduce la URL del endpoint, la región, la clave de acceso, la clave secreta y el nombre del bucket. Funciona con AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces y cualquier otro servicio que ofrezca un endpoint con API de S3.

## Dispositivos Disponibles

Esta sección muestra todos los dispositivos de tu red local a los que puedes conectarte desde Flacbox mediante el descubrimiento Bonjour. Para establecer una conexión, sigue estos pasos:

- Abre la app y ve a la sección **Dispositivos disponibles** en Conexiones.
- Toca el dispositivo al que quieres conectarte.
- Si es necesario, introduce tus datos de inicio de sesión para completar la conexión.

Es la forma más rápida de descubrir un recurso compartido SMB, WebDAV o DLNA en tu red doméstica sin escribir direcciones IP a mano.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Dispositivos Disponibles en la Red Local" image="/docs/guide/flacbox/img/available-devies.webp" >}}
{{< /cards >}}

## Wi-Fi Drive

Wi-Fi Drive es una tecnología práctica que permite transferir archivos de forma inalámbrica desde tu ordenador a tu dispositivo iOS mediante cualquier navegador de escritorio. Para usar esta función correctamente, asegúrate de que tu dispositivo y tu ordenador estén conectados a la misma red Wi-Fi. Esta es una guía paso a paso para usar Wi-Fi Drive.

### Activar Wi-Fi Drive

- Abre la aplicación y ve a la pestaña **Conexiones**.
- Selecciona **Conectar usando Wi-Fi** para acceder a la pantalla principal de Wi-Fi Drive.
- (Opcional) Establece un nombre de usuario y una contraseña para el servidor web integrado y proteger el acceso.
- Toca **Iniciar Wi-Fi Drive** para activar Wi-Fi Drive.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Wi-Fi Drive" image="/docs/guide/flacbox/img/wifi-drive.webp" >}}
{{< /cards >}}

### Acceder a Wi-Fi Drive desde tu Ordenador

- En tu ordenador (de sobremesa o portátil), abre un navegador web (como Chrome, Firefox o Safari).
- En la barra de direcciones del navegador, introduce la URL que te indica la aplicación.

### Transferir Archivos de Forma Inalámbrica

Cuando la página web correspondiente a tu dispositivo iOS se abra en el navegador, podrás arrastrar y soltar fácilmente archivos desde tu ordenador a la página web. Los archivos que sueltes empezarán a transferirse a tu dispositivo iOS y estarán disponibles en Flacbox.

También puedes montar Wi-Fi Drive directamente en Finder en macOS (Ir → Conectarse al servidor…) o en el Explorador de archivos en Windows (Conectar a unidad de red…) y usar tu iPhone o iPad como una unidad de red normal.

Tienes instrucciones detalladas sobre cómo transferir archivos de forma inalámbrica con Wi-Fi Drive [aquí](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## iTunes / Finder File Sharing

Compartir archivos de iTunes (ahora Compartir archivos de Finder en macOS Catalina y posteriores) es otra forma de transferir archivos de un ordenador a un dispositivo mediante un cable Lightning o USB-C.

- Conecta el dispositivo al ordenador con un cable y abre **Finder** en el Mac (o **iTunes** en Windows).
- Abre **Ubicaciones → Tu dispositivo conectado → Archivos** y busca la app Flacbox.
- Toca el icono de la app para ver todas las carpetas compartidas.
- Copia archivos del ordenador a la carpeta compartida del dispositivo arrastrándolos y soltándolos.

Tienes instrucciones detalladas sobre cómo usar Compartir archivos de Finder [aquí](/docs/howto/how-to-play-local-itunes-files-on-my-iphone/).

## Conectar una Unidad Flash USB

Si tienes una tarjeta SD o una memoria USB, puedes conectarla con un adaptador de Lightning a USB / lector de tarjetas SD o con una unidad USB-C (en iPad y iPhone 15 / 16 / 17 / Pro). La app es compatible con lectores de tarjetas certificados por Apple y con iXpand Flash Drives. Con una iXpand Flash Drive, insértala en el puerto Lightning y abre la aplicación: verás un mensaje de dispositivo externo conectado y la información del dispositivo. Toca el icono de la memoria para acceder a la carpeta de música y toca cualquier archivo de audio para empezar a reproducirlo.

Tienes instrucciones detalladas sobre cómo conectar una memoria USB a tu iPhone y escuchar música o gestionar los archivos que contiene [aquí](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it).

## Gestor de Archivos

Una vez conectado un servicio de almacenamiento en la nube, toca su icono para ver todos los archivos y carpetas disponibles. Puedes usar el gestor de archivos integrado para trabajar con estos archivos: descargar, renombrar, mover, subir, eliminar y mucho más. Cuando inicias una descarga, el archivo aparece en la cola de transferencias. Para abrir la cola de transferencias, ve a la pestaña Archivos locales y toca el icono de flechas giratorias de la esquina superior izquierda. Todos los archivos y carpetas descargados están disponibles en la sección Archivos locales.

## Barra de Herramientas Superior

La barra de herramientas superior, situada justo debajo de la barra de navegación, ofrece varias acciones útiles al alcance de la mano. Puedes mostrarla u ocultarla deslizando hacia abajo.

- **Buscar** — realiza una búsqueda rápida en el directorio actual para encontrar sin esfuerzo archivos o carpetas concretos.
- **Continuar reproducción** — si está activada en los ajustes de la aplicación, restaura la cola del reproductor de audio y la última posición de reproducción de la carpeta actual. Una forma práctica de continuar donde lo dejaste.
- **Reproducir todo** — analiza la carpeta actual y sus subcarpetas y añade todos los archivos de audio encontrados a una nueva cola del reproductor. Útil cuando quieres reproducir todas las pistas de un directorio.
- **Reproducir todo en orden aleatorio** — como Reproducir todo, pero mezcla los archivos antes de añadirlos a la cola del reproductor de audio. Ideal para redescubrir una carpeta de música antigua.

## Opciones de Carpeta

Al abrir una carpeta, encontrarás un práctico conjunto de acciones tocando el botón **"..."** de la esquina superior derecha.

- **Seleccionar** — activa el modo de selección de archivos. Te permite elegir uno o varios archivos de la carpeta y realizar acciones con toda la selección.
- **Nueva carpeta** — crea una carpeta nueva dentro de la carpeta actual. Ideal para mantener tu biblioteca bien estructurada.
- **Activar modo sin conexión** — activa el modo sin conexión para la carpeta actual. El modo sin conexión va más allá de una simple descarga: supervisa activamente la carpeta en busca de cambios. Si añades archivos nuevos en línea, aparecerán automáticamente en tu dispositivo.
- **Subir archivos** — sube archivos de tu dispositivo a la carpeta en línea. Así podrás acceder a ellos desde cualquier lugar a través del mismo servicio en la nube.
- **Buscar** — busca archivos concretos en la carpeta actual.
- **Ordenar** — ordena los archivos por nombre, tamaño, fecha de modificación o metadatos. El orden predeterminado refleja el del servidor, pero puedes cambiarlo a tu gusto.
- **Cuadrícula / Lista** — cambia entre la vista de tabla y la vista de miniaturas. La vista de tabla muestra una lista compacta; la vista de miniaturas muestra portadas grandes para identificarlas visualmente de un vistazo.

## Editar Archivos Online

Cuando necesites gestionar varios archivos en tu almacenamiento en la nube, usa el **Modo de selección** para agilizar tus acciones:

- **Activa el modo de selección** — toca el botón **"..."** de la esquina superior derecha y elige **Seleccionar**.
- **Elige archivos** — aparecen casillas junto a cada archivo y carpeta. Tócalas para seleccionar uno o varios elementos.
- **Realiza acciones** — una vez seleccionados los archivos o carpetas, tendrás acceso a Reproducir a continuación, Reproducir más tarde, Añadir a la biblioteca, Añadir a la lista de reproducción, Copiar, Subir, Mover, Renombrar y Eliminar.

Si prefieres usar el almacenamiento en la nube conectado en modo de solo lectura (para evitar eliminaciones accidentales), establece Ajustes → Gestor de archivos → Editar archivos en línea → Desactivado para ocultar de la interfaz todas las operaciones destructivas.

## Acciones de Archivo

Toca el icono **"..."** junto al título de un archivo para ver su menú de acciones:

- **Reproducir a continuación** — inserta el archivo al principio de la cola del reproductor, para que suene justo después de la pista actual.
- **Reproducir más tarde** — añade el archivo al final de la cola del reproductor.
- **Añadir a la biblioteca** — incorpora el archivo a tu biblioteca musical, organizado por artista, álbum, género o compositor.
- **Añadir a la lista de reproducción** — añade el archivo a una lista de reproducción existente o crea una nueva.
- **Editar etiquetas de audio** — abre el editor de etiquetas integrado para modificar los metadatos. En los archivos en línea, la pista se descarga temporalmente, se edita y se vuelve a subir cuando lo confirmas.
- **Añadir a favoritos** — añade el archivo a tu lista de favoritos para acceder a él rápidamente.
- **Descargar** — descarga el archivo o la carpeta en tu dispositivo para usarlo sin conexión.
- **Renombrar** — cambia el nombre del archivo directamente en el almacenamiento remoto.
- **Mover** — traslada el archivo a otra carpeta de tu almacenamiento en la nube.
- **Abrir en** — exporta el archivo a otra app compatible. El archivo se descarga en tu dispositivo y después aparece la hoja Compartir del sistema.
- **Eliminar** — elimina permanentemente el archivo de tu almacenamiento en la nube. **Esta acción no se puede deshacer.**

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Más Acciones para un Archivo en el Almacenamiento Cloud Conectado" image="/docs/guide/flacbox/img/more-actions-for-file-in-connected-cloud-storage.webp" >}}
{{< /cards >}}

Si la lista de acciones no cabe en la pantalla, simplemente desplázate hacia abajo en el menú de acciones para ver más opciones.

## Acciones de Carpeta

Para cada carpeta de tu almacenamiento en la nube tienes una gran variedad de acciones disponibles tocando el icono **"..."** junto al título de la carpeta. Si no ves todas las acciones, desplázate hacia abajo para ver más.

- **Reproducir todo** — sustituye la cola actual del reproductor por todos los elementos de la carpeta seleccionada.
- **Reproducir a continuación** — añade la carpeta entera al principio de la cola del reproductor.
- **Reproducir más tarde** — añade el contenido de la carpeta al final de la cola del reproductor.
- **Añadir a la biblioteca** — incorpora el contenido de la carpeta a tu biblioteca musical.
- **Añadir a la lista de reproducción** — añade la carpeta entera a una lista de reproducción. También puedes crear una lista nueva; su nombre se rellena automáticamente con el nombre de la carpeta.
- **Añadir a favoritos** — añade la carpeta a tus favoritos para acceder a ella rápidamente.
- **Activar modo sin conexión** — más allá de una simple descarga, supervisa continuamente la carpeta en busca de archivos nuevos y los descarga automáticamente en cuanto aparecen en línea.
- **Descargar** — descarga todo el contenido de la carpeta en tu dispositivo para acceder a él sin conexión.
- **Renombrar** — cambia el nombre de la carpeta directamente en el almacenamiento remoto.
- **Mover** — traslada la carpeta a otra ubicación de tu almacenamiento en la nube.
- **Añadir al archivo comprimido** — agrupa el contenido de la carpeta en un único archivo ZIP (función Premium).
- **Eliminar** — elimina permanentemente la carpeta y su contenido de tu almacenamiento en la nube. **Esta acción no se puede deshacer.**

## Acceso Rápido

La sección Acceso rápido está en la parte superior de la pantalla. Te da acceso rápido a tus archivos favoritos y abiertos recientemente de los servicios en la nube conectados. Cada vez que abres un archivo o una carpeta de la nube, se añade a la lista Archivos abiertos recientemente. Para vaciar esta lista, abre Recientes, toca el botón Más acciones y elige Eliminar lista. También puedes marcar como favoritas las carpetas muy anidadas para acceder a ellas rápidamente sin tener que recorrer toda la estructura de directorios.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Enlaces Online y Acceso Rápido" image="/docs/guide/flacbox/img/online-links.webp" >}}
{{< /cards >}}

## Otros Servicios

Esta sección muestra funciones adicionales que mejoran tu experiencia. Actualmente, la app admite el scrobbling de **Last.fm**: cuando está conectado, tus estadísticas de reproducción se envían automáticamente a tu cuenta de Last.fm. Después puedes visitar tu perfil de Last.fm para ver estadísticas de escucha y recibir recomendaciones musicales personalizadas. Tienes instrucciones detalladas de configuración [aquí](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Conectar Last.fm" image="/docs/guide/flacbox/img/last-fm-connect.webp" >}}
{{< /cards >}}
