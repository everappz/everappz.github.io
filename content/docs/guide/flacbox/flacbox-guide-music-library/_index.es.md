---
title: "Biblioteca Musical"
date: 2020-02-01
description: "Aprende a crear, organizar y sincronizar tu biblioteca musical en Flacbox en iPhone, iPad y Mac. Añade pistas manualmente o sincroniza desde servicios en la nube, gestiona metadatos, portadas de álbumes, listas de reproducción, favoritos, recientes y marcadores. Incluye soporte de audio Hi-Res, editor de etiquetas MusicBrainz, sincronización online y offline, y opciones de personalización."
keywords: [
  "Flacbox biblioteca musical", "sincronizar música desde la nube", "organizar metadatos de música",
  "editar etiquetas de audio Flacbox", "sincronizar música offline", "importar música local",
  "gestión de listas de reproducción Flacbox", "búsqueda de portada de álbum Flacbox",
  "metadatos de música iPhone", "guía de la app Flacbox",
  "Flacbox MusicBrainz", "Flacbox normalizar etiquetas",
  "Flacbox biblioteca de música hi-res", "Flacbox biblioteca FFmpeg",
  "Flacbox álbumes en solitario", "Flacbox vista de compositor"
]
tags: ["música", "guía", "flacbox", "biblioteca"]
readingTime: 11
---


Gestionar tu biblioteca musical es muy sencillo con Flacbox, donde puedes organizar sin esfuerzo todas tus pistas — FLAC, ALAC, DSD, MP3, M4A, OGG, WMA, APE locales y docenas de otros formatos — en una colección única y con función de búsqueda. Tienes dos opciones para crear tu biblioteca musical: añadir pistas manualmente (tú eliges exactamente qué se añade) o la sincronización automática (Flacbox analiza las carpetas en la nube que indiques y añade automáticamente los archivos nuevos a medida que aparecen).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Vista de Álbumes de la Biblioteca Musical" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Adición Manual

Para añadir pistas manualmente, toca el icono **Añadir música** de la esquina superior izquierda y elige carpetas o archivos de un servicio de almacenamiento en la nube conectado o archivos ubicados en tu dispositivo. Al añadir pistas a la biblioteca, solo se crean enlaces a esas pistas: los archivos reales permanecen en sus ubicaciones originales para ahorrar un valioso espacio en disco. Si quieres que las pistas estén disponibles sin conexión, puedes usar la acción Descargar del menú de opciones o activar el modo sin conexión para listas de reproducción y colecciones de pistas.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Añadir Canciones a la Biblioteca Musical" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

También puedes arrastrar y soltar archivos en la biblioteca en la versión para Mac, o usar **Abrir los archivos...** / **Abrir una carpeta...** del selector de archivos del sistema en iPhone y iPad.

## Continuar Reproducción

Restaura la cola del reproductor de audio desde la última posición guardada si esta función está activada en los ajustes de la aplicación. Para disfrutar de la mejor experiencia, activa tanto **Guardar cola de reproducción** como **Guardar posición de reproducción** en **Ajustes → Reproductor de audio → General**. Una vez activadas, aparece un botón **Continuar reproducción** en la parte superior de cada pantalla de carpeta, álbum, artista, género y lista de reproducción: tócalo para volver directamente a la pista y la posición exactas en las que lo dejaste.

## Ubicaciones

Todas las pistas de tu biblioteca están cuidadosamente agrupadas por tipo de fuente y etiquetas de música. Puedes filtrar canciones por ubicación usando el botón **Más acciones** de la esquina superior derecha y seleccionando **Filtrar**.

### Archivos en línea

Esta sección muestra la música de tus servicios de almacenamiento en la nube conectados. Estas pistas se reproducen en streaming bajo demanda; nada ocupa espacio local hasta que lo descargas expresamente o activas el modo sin conexión.

### Archivos en Esta Aplicación

Aquí puedes encontrar música disponible para reproducción sin conexión, procedente de tus archivos locales. Esto incluye los archivos del directorio Documentos de la app: todo lo que hayas descargado, transferido mediante Wi-Fi Drive o importado con Compartir archivos de Finder.

### Archivos en Este iPhone / iPad / Mac

Esta categoría incluye la música importada en la aplicación desde tu dispositivo, añadida mediante el diálogo del sistema **Abrir los archivos...**. Los archivos originales permanecen en su ubicación original; Flacbox solo guarda un enlace a ellos.

## Categorías

Cuando añades pistas a tu biblioteca musical, la app lee automáticamente sus etiquetas de audio y las organiza en categorías como Canciones, Canciones no reproducidas, Álbumes, Artistas del álbum, Artistas, Géneros y Compositores.

## Agrupación por Etiquetas

Estas categorías te ayudan a organizar tus pistas según sus etiquetas de música. Cuando añades pistas a la biblioteca musical, la app lee sus metadatos y las agrupa en estas categorías. Si no ves todos tus álbumes, asegúrate de que la app haya analizado todas las pistas. Puedes consultar el progreso del análisis en Ajustes → Biblioteca → Análisis de metadatos → Archivos procesados en la biblioteca. Para los archivos locales, también puedes volver a analizar las carpetas sin conexión en Ajustes → Biblioteca → Análisis del almacenamiento local → Análisis de carpetas locales → Iniciar análisis. Cuando el lector de metadatos termine todas las operaciones, verás las siguientes categorías en tu biblioteca musical:

- **Canciones** — todas las canciones agrupadas por la etiqueta TRACK_TITLE. Puedes consultar el orden en el menú Más acciones de la esquina superior derecha.
- **Canciones no reproducidas** — todas las canciones que nunca se han reproducido.
- **Álbumes** — canciones agrupadas por la etiqueta ALBUM_NAME, sin tener en cuenta las etiquetas de artista, artista del álbum y compositor. Si tienes varios álbumes con el mismo nombre pero de artistas distintos, plantéate usar la clasificación Álbumes exclusivos que se describe más abajo.
- **Artistas del álbum** — canciones agrupadas solo por ALBUM_ARTIST_TAG. Es útil para mantener los recopilatorios y las colaboraciones bien separados de los trabajos en solitario.
- **Artistas** — canciones agrupadas solo por ARTIST_TAG.
- **Géneros** — canciones agrupadas por la etiqueta GENRE.
- **Compositores** — canciones agrupadas por la etiqueta COMPOSER, algo fundamental en bibliotecas de música clásica, donde el «compositor» es el eje principal de navegación.

## Favoritos

Puedes marcar canciones como favoritas en la pantalla del reproductor de audio o usando el menú de opciones. Los favoritos aparecen en su propia sección para que los encuentres con un solo toque.

## Recientes

Esta sección muestra todas las pistas reproducidas recientemente. Puedes personalizar cuántos elementos guarda la lista de recientes en Ajustes → Biblioteca → Recientes → Número de elementos en la lista, y exportar la lista a M3U / CSV / TXT para hacer una copia de seguridad de tu historial de escucha.

## Marcadores

Puedes crear marcadores de audio mientras se reproduce una canción y gestionarlos en esta pantalla, perfecto para audiolibros, mezclas largas, clases o simplemente para marcar el estribillo de una pista favorita. Tienes instrucciones detalladas sobre cómo trabajar con marcadores de audio [aquí](/docs/guide/evermusic/evermusic-guide-music-library).

## Barra de Herramientas Superior

Situada justo debajo de la barra de navegación, la barra de herramientas superior ofrece varias acciones prácticas: Buscar, Reproducir todo, Reproducir todo en orden aleatorio y Continuar reproducción. Puedes mostrar u ocultar esta barra deslizando hacia abajo.

## Búsqueda

La función de búsqueda te permite localizar una pista, artista, álbum o género concretos en tu biblioteca musical. En la pantalla de búsqueda tienes acceso a las acciones Ordenar, Filtrar y vista Cuadrícula / Lista. La búsqueda se realiza localmente en la base de datos de la biblioteca musical, así que funciona totalmente sin conexión y muestra resultados mientras escribes.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Búsqueda en la Biblioteca Musical" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Menú de Opciones

Cada canción de tu biblioteca musical tiene un menú con más acciones, al que accedes tocando el botón de tres puntos junto al título de la canción. Estas acciones varían según se trate de una sola canción o de parte de una colección.

### Para Canciones Individuales

- **Reproducir a continuación** — añade la canción al principio de la cola del reproductor.
- **Reproducir más tarde** — añade la canción al final de la cola del reproductor.
- **Añadir a la lista de reproducción** — añade la canción a una lista de reproducción.
- **Añadir a favoritos** — marca la canción como favorita para acceder a ella rápidamente.
- **Descargar** — guarda la canción en los archivos locales. Aparece en la pestaña **Archivos locales** y en la sección **Archivos en esta aplicación**.
- **Editar etiquetas de audio** — abre el editor de etiquetas de audio integrado para corregir los metadatos que faltan; ten en cuenta que esto modificará la canción en tu almacenamiento.
- **Mostrar en carpeta** — muestra la carpeta donde está guardado el archivo de audio.
- **Mostrar en Finder** — para archivos importados desde tu Mac, esta acción muestra la carpeta de tu Mac donde se encuentra el archivo de audio.
- **Abrir en** — exporta el archivo de audio a otra app.
- **Eliminar de almacenamiento en la nube** — elimina el archivo tanto de la biblioteca musical como del almacenamiento en la nube. **Esta acción es irreversible.**
- **Eliminar de la biblioteca** — elimina la canción de tu biblioteca musical, pero el archivo permanece en el almacenamiento. Si la sincronización automática está activada y el archivo existe en el almacenamiento remoto, volverá a aparecer en tu biblioteca tras una sincronización.

### Para Colecciones de Canciones

Para colecciones de canciones como Álbumes, Artistas, Géneros o Compositores, el menú de opciones incluye las siguientes acciones.

- **Reproducir todo** — sustituye la cola del reproductor por las canciones de la colección seleccionada.
- **Reproducir a continuación** — añade las canciones de esta colección al principio de la cola del reproductor.
- **Reproducir más tarde** — añade las canciones de esta colección al final de la cola del reproductor.
- **Añadir a la lista de reproducción** — incluye las canciones de esta colección en una lista de reproducción, con la opción de crear una nueva.
- **Activar modo sin conexión** — descarga las canciones de esta colección en los archivos locales. Los archivos aparecen en la pestaña **Archivos locales** y en la sección **Archivos en esta aplicación**. Si se añaden elementos nuevos a la colección en el servidor, se descargarán automáticamente.
- **Editar imagen** — cambia la portada del álbum de la colección de canciones.
- **Añadir al archivo comprimido** — agrupa toda la colección en un único archivo ZIP para hacer copias de seguridad o transferirla fácilmente (función Premium).
- **Exportar lista** — exporta la colección a M3U, CSV o TXT para usarla en otros reproductores o archivarla.
- **Eliminar de la biblioteca** — elimina la colección de canciones de tu biblioteca musical. Esta acción no elimina los archivos reales del almacenamiento. Si la sincronización automática está activada y los archivos existen en el almacenamiento remoto, volverán a aparecer en tu biblioteca tras una sincronización.

## Modo de Selección

Puedes activar el modo de selección con el botón Más acciones de la esquina superior derecha. En este modo puedes seleccionar varias pistas a la vez y realizar acciones por lotes: añadir a una lista de reproducción, marcar como favoritas, eliminar de la biblioteca, descargar y mucho más.

## Detalle del Álbum

Cuando abres las secciones Artista, Artista del álbum o Compositor, puedes ver un selector de Canciones / Todos los álbumes / Álbumes exclusivos / Álbumes en solitario.

- **Canciones** — muestra todas las canciones en cuyas etiquetas de audio aparece este Artista / Artista del álbum / Compositor.
- **Todos los álbumes** — muestra los recopilatorios y todos los álbumes en los que aparece el artista.
- **Álbumes exclusivos** — muestra los álbumes en los que el artista indicado es el único artista con ese nombre de álbum.
- **Álbumes en solitario** — muestra los álbumes en los que solo aparecen las pistas del artista indicado, aunque otros artistas tengan álbumes con el mismo nombre.

Esto resulta especialmente útil para ordenar los recopilatorios desordenados de «Varios artistas» en bibliotecas grandes.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Pantalla de Detalle del Álbum" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Ajustes

Toca Más acciones → Ajustes para configurar las preferencias de tu biblioteca musical.

### Análisis de metadatos

Cuando añades pistas a la biblioteca, el lector de metadatos se pone a trabajar. Este proceso en segundo plano lee todos los metadatos de tus pistas y las organiza por Artista, Álbum, Género y Compositor. Puedes ajustar la velocidad de lectura de metadatos para cargar los datos más rápido; ten en cuenta que una lectura más rápida consume más energía. También puedes desactivar por completo el lector de metadatos y mostrar los nombres de archivo en lugar de la información de las etiquetas.

Es importante saber que el lector de metadatos solo actualiza los metadatos de tu biblioteca musical y no modifica los archivos guardados en tu cuenta en la nube ni en el almacenamiento local. Si quieres editar los metadatos de los archivos de audio, puedes hacerlo con el editor de etiquetas integrado, que puedes abrir desde la acción correspondiente del menú de opciones.

### Modos disponibles del lector de metadatos

- **Desactivado** — el lector de metadatos está apagado y se muestran los nombres de archivo en lugar de los datos de las etiquetas de audio.
- **Canción actual** — la aplicación lee los metadatos solo de la canción que se está reproduciendo. Usa esta opción si tu conexión de red es lenta, para evitar que el lector de metadatos envíe muchas solicitudes al servidor en la nube, lo que podría provocar interrupciones en la reproducción.
- **Cola de reproducción** — la app lee los metadatos de todas las canciones de la cola del reproductor de audio.
- **Biblioteca** — la app lee los metadatos de todas las canciones de la biblioteca musical.

Cuando el interruptor **Escaneo en segundo plano** está activado, el lector de metadatos sigue funcionando en segundo plano. Ten en cuenta que, si la app consume mucha energía durante la reproducción de audio, el sistema operativo iOS puede suspenderla.

Por eso, si tienes una colección de música grande, es recomendable usar la versión de escritorio de la aplicación para sincronizar los metadatos. Después puedes usar la función Copia de seguridad y restauración de los ajustes de la app para transferir la biblioteca sincronizada del ordenador al móvil.

Cuando la opción **Normalizar la codificación de metadatos** está activada, la app normaliza automáticamente la codificación de los metadatos de todas las canciones de la biblioteca musical. Esto corrige los problemas de codificación dañada de las etiquetas de audio (por ejemplo, después de editar archivos en un PC con Windows) y evita que aparezcan caracteres incorrectos en la información de las pistas.

La acción **Recargar metadatos** marca todos los archivos de tu biblioteca musical como si les faltaran metadatos, lo que hace que el lector de metadatos actualice todos los registros.

Toca **Iniciar análisis de metadatos** para iniciar el lector manualmente. El progreso de la operación se muestra debajo.

### Análisis del almacenamiento en la nube

La sincronización automática de música en línea te permite añadir automáticamente a la biblioteca musical las pistas de los servicios en la nube conectados. Para activar esta función, ve a Ajustes → Biblioteca → Análisis del almacenamiento en la nube y selecciona **Carpetas en la nube**.

Con esta opción activada, la aplicación analiza todas las carpetas seleccionadas, identifica los archivos de audio compatibles y los integra sin problemas en tu biblioteca. Puedes iniciar o detener el análisis tocando **Iniciar análisis** o **Detener análisis**.

La sincronización de música en línea solo funciona cuando la app está en primer plano, lo que significa que sincronizar una biblioteca grande puede llevar un tiempo. Para acelerar el proceso, deja la app abierta, conecta el dispositivo a la corriente y activa Ventana → Evitar el bloqueo de pantalla en los ajustes de la aplicación.

Como alternativa, puedes sincronizar la música en línea en la versión de escritorio de la app y transferir la biblioteca musical a la versión para iOS con la función Copia de seguridad y restauración.

También puedes definir con qué frecuencia quieres analizar tus carpetas en la nube con **Intervalo de análisis**. Si estableces el intervalo en Inmediatamente, la sincronización en línea se iniciará cada vez que abras la aplicación.

### Sincronización Sin Conexión

Las carpetas sin conexión sincronizadas se configuran en Ajustes → Gestor de archivos, y las carpetas locales se analizan en Ajustes → Biblioteca → Análisis del almacenamiento local.

#### Carpetas sin conexión sincronizadas

Cuando haces que una carpeta en la nube esté disponible sin conexión (mediante el menú Más acciones), aparece en la sección Archivos locales → Carpetas sin conexión. La app descarga su contenido en tu dispositivo. Si haces cambios en la carpeta en la nube (como añadir, eliminar o actualizar archivos), la app detecta esos cambios y actualiza la copia local automáticamente.

En esta pantalla puedes iniciar manualmente la sincronización de las carpetas sin conexión, mostrar la carpeta sin conexión en la carpeta que la contiene y desactivar el modo sin conexión para la carpeta. Al desactivar el modo sin conexión se eliminan de tu dispositivo todas las copias locales de los archivos.

#### Intervalo de sincronización de carpetas sin conexión

Puedes definir el intervalo de tiempo con el que la app debe comprobar si hay cambios en las carpetas sin conexión.

#### Análisis de carpetas locales

Toca **Iniciar análisis** para analizar todas las carpetas locales del directorio Documentos de la aplicación en busca de archivos de audio compatibles. Todos estos archivos locales se añaden sin problemas a tu biblioteca musical. Los archivos locales que están en tu dispositivo pero fuera de esta aplicación deben añadirse manualmente a la biblioteca musical, ya que la app no tiene acceso a archivos fuera del directorio Documentos de la aplicación por las restricciones de seguridad de iOS / macOS.

#### Importante

Es recomendable iniciar periódicamente la sincronización de música sin conexión para mantener tu biblioteca musical al día con tus archivos locales.

### Personalización

En esta sección puedes configurar el estilo de la pantalla de la biblioteca musical a tu gusto. Hay dos opciones disponibles: Menú simple y Menú con pestañas. También puedes activar o desactivar las portadas de los álbumes en las pantallas de detalle del álbum.

### Portadas de Álbumes

Aquí puedes configurar cómo la aplicación carga y almacena las portadas de los álbumes.

- **Tipo de red** — elige Wi-Fi o Wi-Fi y datos móviles para descargar las portadas.
- **Cargar portadas de álbumes para archivos en línea** — cuando está activado, se cargan las portadas integradas de los archivos guardados en la nube. Esto puede consumir datos de red adicionales.
- **Buscar en la carpeta** — cuando está activado, si una pista no tiene portada integrada, la app busca imágenes JPEG o PNG en la misma carpeta y las usa como portada del álbum.
- **Calidad** — elige la calidad de las portadas almacenadas en tu dispositivo.
- **Mostrar en carpeta** — abre la carpeta donde se guardan en caché las portadas para que puedas gestionarlas o hacer una copia de seguridad.
- **Eliminar todo** — elimina las portadas en caché para liberar espacio y obligar a la app a volver a cargarlas cuando sea necesario.

Por defecto, la app busca portadas integradas en tus pistas y las muestra si están disponibles. Si no hay portadas integradas y la opción **Buscar en la carpeta** está activada, la app busca imágenes JPEG o PNG en la carpeta que las contiene y las usa como portada del álbum para todas las pistas de esa carpeta.

### Listas de Reproducción

Puedes activar la opción para añadir la misma canción dos veces a una lista de reproducción. Por defecto, esta opción está desactivada.

### Recientes

Puedes gestionar tu lista de canciones reproducidas recientemente.

- **Eliminar lista** — elimina toda la lista de canciones reproducidas recientemente.
- **Número de elementos en la lista** — establece el número de elementos que aparecen en la lista.
- **Exportar lista** — exporta tu lista de canciones reproducidas recientemente a M3U, CSV o TXT. Tienes instrucciones detalladas [aquí](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favoritos

Puedes gestionar la lista de tus canciones favoritas.

- **Edición simultánea** — cuando está activada, al añadir una canción a favoritos se añade a la vez en la biblioteca musical y en la sección de archivos.
- **Eliminar lista** — elimina toda la lista de canciones favoritas.
- **Exportar lista** — igual que en Recientes, exporta la lista de favoritos a M3U, CSV o TXT.

### Eliminar Biblioteca

Esta acción borrará la base de datos de la biblioteca musical, pero dejará tus archivos de música intactos en el almacenamiento.

### Elementos por página

Por defecto, la aplicación usa paginación para reducir el tiempo de carga del contenido y que las bibliotecas grandes respondan con fluidez. Sin embargo, puedes desactivar esta opción y dejar que la aplicación cargue todos los datos disponibles a la vez. Para ello, abre los ajustes de la aplicación, desplázate hasta Personalización → Elementos por página y elige Todos los elementos.
