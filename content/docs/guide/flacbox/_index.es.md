---
date: 2020-01-01
title: 'Flacbox'
description: 'Aprende a usar Flacbox — el reproductor de música en la nube con alta resolución FLAC, DSD, ALAC y FFmpeg para iPhone, iPad y Mac. Conecta iCloud Drive, Google Drive, Dropbox, OneDrive, MEGA, Box, pCloud, Synology, QNAP, NAS, WebDAV, SMB y DLNA. Transmite y descarga audio de alta resolución, edita metadatos, escucha audiolibros, haz scrobble en Last.fm, usa Apple CarPlay y widgets de pantalla de inicio, y personaliza el ecualizador de 10 bandas.'
keywords: [
  "guía de usuario Flacbox", "cómo usar Flacbox", "reproductor de música hi-res iPhone", "reproductor FLAC iPhone",
  "reproductor DSD iOS", "reproductor ALAC Mac", "app de música sin pérdidas", "reproductor de música en la nube iPhone",
  "reproductor FLAC offline Mac", "gestor de biblioteca musical", "editor de etiquetas de audio",
  "reproductor FLAC CarPlay", "app de audio Chromecast", "música AirPlay 2",
  "widgets Flacbox", "CarPlay Flacbox", "reproductor de música FFmpeg iOS",
  "reproductor de audiolibros iPhone", "marcadores de audio iOS", "corrección de tono app de música",
  "tasa de muestreo de salida de audio", "DAC externo iPhone", "USB DAC Mac",
  "app de música Synology", "app de música QNAP", "reproductor de música NAS iPhone",
  "reproductor de música WebDAV", "streaming de música SMB", "reproductor de música DLNA",
  "música iCloud Drive", "Google Drive FLAC", "reproductor FLAC Dropbox",
  "transferencia de música Wi-Fi Drive", "importar playlist M3U", "scrobbling Last.fm"
]
tags: ["flacbox", "guía", "hi-res", "FLAC", "FFmpeg", "cloud", "CarPlay", "widgets"]
---


### Te damos la bienvenida a la guía de Flacbox

Flacbox es un reproductor de música de alta resolución para iPhone, iPad y Mac que te permite convertir tu almacenamiento en la nube favorito, tu NAS y tus servidores multimedia en tu propio servicio de streaming personal.

Flacbox se conecta a una lista notablemente amplia de fuentes, todo en una sola app:

- **Almacenamiento en la nube personal:** iCloud Drive · Google Drive · Dropbox · OneDrive · Box · MEGA · pCloud · Yandex Disk · MediaFire · WD My Cloud Home · TeraCLOUD (InfiniCLOUD) · HiDrive · IceDrive · Koofr · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Internxt · Proton Drive · AliDrive (阿里云盘) · Baidu Pan (百度网盘).
- **Servidores autohospedados:** Plex · Jellyfin · Emby · Subsonic (y cualquier servidor compatible con Subsonic — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (y ownCloud mediante la API compartida) · Synology Drive · QNAP.
- **Protocolos NAS y de uso compartido de archivos:** SMB (SMB1, SMB2, Auto) · WebDAV (HTTP / HTTPS) · FTP / FTPS · SFTP (autenticación por contraseña o por clave pública) · NFS · DLNA / UPnP (reproducción y descarga). Funciona con Apple Time Capsule, Synology, QNAP, WD My Cloud, cualquier host Linux con Samba / NFS / SSH o una carpeta compartida en tu Mac o PC con Windows.
- **Almacenamiento de objetos compatible con S3:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces y cualquier otro endpoint con API de S3.
- **Descubrimiento en la red local:** La sección Dispositivos disponibles muestra automáticamente cada servicio Bonjour / mDNS de tu Wi-Fi — servidores Plex, Jellyfin y Emby, Synology, QNAP, routers AirPort con discos conectados, Time Capsule — para que puedas conectarte con un toque sin escribir una dirección IP.

Mientras la mayoría de las apps de música se limitan al motor de audio integrado de Apple, Flacbox incluye **FFmpeg** junto con los códecs del sistema para que puedas reproducir formatos que iOS no admite de serie — WMA, OGG, OPUS, APE, DSD, DSF, DFF, TTA, MPC, WV, además de la familia habitual MP3 / AAC / M4A / WAV / AIFF / ALAC / FLAC. Junto con una frecuencia de muestreo de salida de audio configurable (44,1 / 48 / 64 / 88,2 / 96 kHz), salida multicanal (Mono → 5.1 → SDDS → ITU BS.775-1), ajuste del búfer de E/S y corrección de tono, Flacbox ofrece a los audiófilos un control que la mayoría de las apps de música de consumo simplemente no ofrecen.

### Disfruta de un streaming fluido y de la reproducción sin conexión

Flacbox cuenta con almacenamiento en búfer inteligente para un streaming fluido y un gestor de descargas integrado para que puedas descargar listas de reproducción, artistas, álbumes, carpetas o pistas sueltas completas en tu dispositivo y usarlas sin conexión. Cuando te quedes sin espacio, borra los archivos en caché con un solo toque y sigue reproduciendo desde la nube. El modo sin conexión para carpetas, listas de reproducción, álbumes y artistas también sincroniza automáticamente las pistas nuevas en cuanto aparecen en la nube, así que tu colección sin conexión siempre está al día.

### Biblioteca musical organizada automáticamente

Cuando importas pistas de audio, Flacbox analiza sus metadatos y las organiza en una biblioteca musical ordenada — agrupadas por Canciones, Canciones no reproducidas, Álbumes, Artistas del álbum, Artistas, Géneros y Compositores. Usa la búsqueda integrada para encontrar cualquier cosa en segundos, filtra por origen (nube en línea / sin conexión / dispositivo) y elige entre los diseños de biblioteca Menú simple / Menú con pestañas. Para bibliotecas con recopilatorios mixtos de «varios artistas», Flacbox ofrece vistas específicas de Todos los álbumes / Álbumes exclusivos / Álbumes en solitario para mostrar los resultados correctos sin ruido.

### Corrige metadatos y etiqueta tu música

Si te encuentras con etiquetas dañadas o codificaciones desordenadas (un quebradero de cabeza habitual con archivos ripeados o antiguos), el editor de etiquetas ID3 integrado puede limpiarlas, de forma manual o con búsquedas automáticas en MusicBrainz. También puedes normalizar codificaciones de caracteres rotas (ideal para etiquetas en cirílico, japonés o chino que llegaron desde PC con Windows), buscar portadas de álbum que faltan y escribir los cambios automáticamente en el archivo original en la nube. Para una edición por lotes más profunda, instala nuestra app complementaria Evertag.

### Transferencias sencillas desde Mac, PC o NAS

Mueve música entre tu ordenador y tu iPhone o iPad con cualquiera de estas herramientas: SMB, WebDAV, DLNA, Wi-Fi Drive (arrastrar y soltar en cualquier navegador de escritorio), Compartir archivos de iTunes / Finder mediante un cable Lightning o USB-C, memorias USB o iXpand Flash Drives. ¿Tienes un Apple Time Capsule, WD My Cloud, Synology, QNAP o cualquier otro NAS que ofrezca SMB / WebDAV / DLNA / FTP / SFTP? Conéctalo una vez y reproduce toda tu biblioteca sin ocupar espacio en el dispositivo.

### Personaliza tu sonido con el ecualizador

Flacbox incluye un ecualizador de 10 bandas con presets al estilo del iPod (Acoustic, Bass Booster, Classical, Dance, Rock, Pop, Jazz y muchos más), un preamplificador y la posibilidad de guardar tus propios presets. Tanto si lo ajustas para unos IEM de audiófilo, un HomePod mini o el equipo de música del coche, puedes moldear el sonido exactamente como te guste.

### Ideal para audiolibros

Flacbox es un excelente reproductor de audiolibros — varios marcadores por pista, velocidad de reproducción precisa (0,02× a 3,00×), Continuar reproducción para retomar exactamente donde lo dejaste, botones de salto de tiempo personalizables y un temporizador de apagado que baja el volumen suavemente a la hora de dormir. Los marcadores de capítulo M4B y los archivos largos son totalmente compatibles.

### Escucha en cualquier lugar, también en el coche y en la pantalla de inicio

Transmite música al Apple TV / HomePod mediante AirPlay 2, envíala a altavoces Google Chromecast y televisores compatibles con Cast, y llévatelo todo de viaje con Apple CarPlay. Usa los widgets de la pantalla de inicio en iPhone y iPad para ver de un vistazo la pista que está sonando, y el scrobbling de Last.fm para conservar tu historial de escucha en todas tus apps.

### Privacidad y seguridad

Flacbox usa únicamente SDK oficiales e inicios de sesión basados en OAuth de cada proveedor de nube: tu contraseña nunca llega a la app. Los tokens de acceso se guardan cifrados en el llavero de iOS, todas las transferencias están protegidas con TLS, y si revocas el acceso en tu cuenta de la nube o eliminas Flacbox del dispositivo, todo se borra al instante. Protege tu biblioteca con un código de acceso opcional para tener una capa extra de privacidad.

### Primeros pasos con Flacbox

Esta guía te lleva por cada parte de Flacbox en iPhone, iPad y Mac: desde conectar servicios en la nube, organizar tu biblioteca, transferir archivos y gestionar listas de reproducción hasta ajustar el ecualizador y configurar el motor de audio. Usa las tarjetas de abajo para ir directamente a la sección que necesites.

{{< cards cols="2">}}

{{< ls-card icon="map" link="/docs/guide/flacbox/flacbox-guide-navigation" title="Navegación" subtitle="Barra de pestañas en iPhone, menú izquierdo en iPad y Mac, mini reproductor, widgets, CarPlay." >}}

{{< ls-card icon="cloud" link="/docs/guide/flacbox/flacbox-guide-connections" title="Conexiones" subtitle="iCloud, Google Drive, Dropbox, OneDrive, NAS, WebDAV, SMB, DLNA." >}}

{{< ls-card icon="collection" link="/docs/guide/flacbox/flacbox-guide-music-library" title="Biblioteca Musical" subtitle="Canciones, Álbumes, Artistas, Géneros, Compositores — sincronizar, buscar, editar metadatos." >}}

{{< ls-card icon="music-note" link="/docs/guide/flacbox/flacbox-guide-playlists" title="Listas de reproducción" subtitle="Crear, importar M3U / M3U8 / CUE, reordenar y exportar a M3U / CSV / TXT." >}}

{{< ls-card icon="folder" link="/docs/guide/flacbox/flacbox-guide-local-files" title="Archivos Locales" subtitle="Música offline, unidades USB, Wi-Fi Drive, gestor de archivos, carpetas offline." >}}

{{< ls-card icon="play" link="/docs/guide/flacbox/flacbox-guide-player" title="Reproductor de Audio" subtitle="Salida hi-res, ecualizador, tono, marcadores, AirPlay, Chromecast, velocidad, temporizador de sueño." >}}

{{< ls-card icon="adjustments" link="/docs/guide/flacbox/flacbox-guide-settings" title="Ajustes" subtitle="Motor de audio, biblioteca, gestor de archivos, CarPlay, widgets, personalización, idioma, copia de seguridad." >}}

{{< ls-card icon="question-mark-circle" link="/docs/faq/flacbox" title="FAQ" subtitle="Encuentra respuestas a las 50 preguntas más frecuentes sobre Flacbox." >}}

{{< /cards >}}
