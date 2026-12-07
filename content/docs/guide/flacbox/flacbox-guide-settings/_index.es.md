---
title: "Ajustes"
date: 2020-02-01
description: "Explora cada ajuste en Flacbox — desde preferencias de reproducción, motor de audio FFmpeg / sistema, salida de audio Hi-Res, ajustes del ecualizador, corrección de tono, duración del búfer IO, sincronización de metadatos, control de listas de reproducción, transferencias de archivos, widgets de pantalla de inicio, Apple CarPlay, personalización de UI, idioma, código de acceso, backup y restauración, y actualización a Premium."
keywords: [
  "ajustes Flacbox", "configuración reproductor de audio", "actualización premium Flacbox",
  "WiFi Drive", "sincronización de metadatos", "ecualizador", "velocidad de reproducción",
  "duplicados en lista", "ajustes gestor de archivos", "sincronización música offline",
  "editor de etiquetas de audio", "modo oscuro", "restaurar compras", "ajustes de backup",
  "ajustes widgets Flacbox", "ajustes CarPlay Flacbox",
  "ajustes FFmpeg Flacbox", "ajustes frecuencia de muestreo Flacbox",
  "ajustes corrección de tono Flacbox", "búfer IO Flacbox",
  "código de acceso Flacbox", "idioma Flacbox", "personalización Flacbox",
  "análisis Flacbox"
]
tags: ["guía", "flacbox", "ajustes"]
readingTime: 16
---


La pantalla de Ajustes es el centro de control de Flacbox. Desde aquí puedes actualizar a Premium, elegir el motor de reproducción (Estándar, Universal o Efectos de sonido), gestionar tu biblioteca de música, configurar el gestor de archivos, personalizar el editor de etiquetas de audio, activar widgets de pantalla de inicio y Apple CarPlay, hacer copias de seguridad de tus datos y acceder a ayuda e información legal. Las secciones están agrupadas bajo los encabezados: Compras y actualizaciones, Preferencias de la aplicación, Ayuda, Comentarios y más, y Legal y privacidad.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla Principal de Ajustes de Flacbox" image="/docs/guide/flacbox/img/settings-main.webp" >}}
{{< /cards >}}

## Actualizar a Premium

Actualiza la app a la versión Premium para eliminar todos los límites. La versión gratuita ofrece una compra única de por vida y dos opciones de suscripción (1 mes y 1 año) para eliminar todas las restricciones y actualizar a Premium.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Actualizar a Premium" image="/docs/guide/flacbox/img/upgrade-to-premium.webp" >}}
{{< /cards >}}

**Compartir en Familia** está habilitado para todas las compras y planes, para que puedas compartir la versión Premium con hasta cinco miembros de tu familia sin coste adicional.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Seleccionar un Plan Premium" image="/docs/guide/flacbox/img/select-premium-plan.webp" >}}
{{< /cards >}}

Puedes leer más sobre compras y la versión Premium aquí: [¿Cuál es la diferencia entre Flacbox y Flacbox Premium?](/docs/faq/flacbox/what-is-the-difference-between-flacbox-and-flacbox-premium/)

## Compartir Compras Entre iOS y Mac

Las compras de por vida y las suscripciones se comparten entre iOS y Mac, usando iCloud para sincronizar esta información. Si tienes la versión Premium en tu dispositivo iOS, asegúrate de tener instalada la última versión y que iCloud esté activado. Inicia la app en iOS y espera un minuto para que tu información de compra se suba a iCloud.

También puedes intentar tocar el botón Restaurar Compras en los ajustes de la app. Después, instala la última versión desde el App Store en tu Mac e inicia la app. Asegúrate de tener conexión a internet y de usar la misma cuenta de iCloud y App Store en Mac que usaste en iOS. Espera un minuto para que la app descargue la información de compra de iCloud. La versión Premium debería activarse automáticamente en tu Mac.

## Restaurar Compras en un Nuevo Dispositivo

Para restaurar tu compra en un nuevo dispositivo, usa el menú Compras → Restaurar Compras. Verás la lista de tus compras. Si no ves todas, confirma que el dispositivo está conectado al mismo Apple ID que se usó para las compras y asegúrate de que iCloud esté activado.

## Compras

Puedes restaurar compras anteriores desde este menú. Si encuentras errores de activación, intenta activar la opción Restaurar Compras al Iniciar la App.

## Actualización de Software

Toca Actualización de Software para comprobar si hay una versión más reciente de Flacbox disponible. La app comparará tu versión instalada con la última versión del App Store y te avisará si se recomienda actualizar.

## Novedades

Este menú está disponible después de lanzar una nueva versión. Muestra un resumen de los cambios y las nuevas funciones de la actualización más reciente.

## Reproductor de Audio

Esta sección configura el reproductor de audio y el motor de audio subyacente, incluyendo la elección del motor de reproducción y las opciones de salida de audio Hi-Res.

### General

Estos ajustes cubren los aspectos fundamentales del reproductor de audio — cola de reproducción, salida de audio y guardado de la cola y la posición de reproducción.

- **Repetir** — elige cómo se comporta el reproductor cuando termina una pista:
  - **Todo** — reproduce en bucle todas las pistas de tu cola.
  - **Uno** — repite solo la pista actual.
  - **Detener** — pausa la reproducción cuando termina la pista actual.
  - **Desactivado** — permite que tu cola se reproduzca sin repetir.
- **Aleatorio** — aleatoriza el orden de las pistas. Puedes establecerlo en **Desactivado** o **Activado**.
- **Motor de reproducción** — elige el motor de audio para la reproducción:
  - **Estándar** — usa el decodificador integrado del sistema (AVPlayer) con aceleración por hardware y menor consumo de batería. La corrección de tono y la frecuencia de muestreo de salida de audio no están disponibles.
  - **Universal** — usa FFmpeg para todos los archivos de audio, con compatibilidad con una amplia gama de formatos, corrección de tono y frecuencia de muestreo de salida de audio.
  - **Efectos de sonido** — usa el motor BASS™, que añade efectos de audio y procesamiento digital de señal además de la corrección de tono y la frecuencia de muestreo de salida de audio.
- **Frecuencia de Muestreo de Salida de Audio** — ajusta la frecuencia de muestreo de salida de audio para optimizar la calidad del sonido, especialmente útil con un DAC externo. Valores disponibles: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** y **384 kHz**.
- **Número de Canales de Salida de Audio** — para sistemas de audio multicanal con un DAC externo, especifica el número de canales: Mono, Estéreo, Centro / Izquierda / Derecha, Centro / Izquierda / Derecha / Surround, ITU BS.775-1, 5.1 Surround y SDDS.
- **Duración del Búfer IO Preferido de Salida de Audio** — configura la duración del búfer de entrada / salida. Un valor típico para minimizar la latencia al reproducir audio de alta resolución es de unos **5 milisegundos (0,005 segundos)**. Prueba distintas duraciones en tu dispositivo para encontrar el mejor equilibrio entre baja latencia y una reproducción sin cortes.
- **Modo de Salida de Audio (solo iOS)** — configura la salida de audio mixta para que el audio de Flacbox se mezcle con el de otras aplicaciones. Tienes instrucciones detalladas [aquí](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Guardar Posición de Reproducción** — guarda y restaura la posición de reproducción de las canciones de tu biblioteca musical.
- **Guardar cola de reproducción** — guarda la cola de reproducción antes de cerrar la app. Toca el botón de reproducción para restaurar la última cola guardada y continuar donde lo dejaste.

Con ambos **Guardar Posición de Reproducción** y **Guardar cola de reproducción** activados, abre cualquier carpeta, álbum, artista o género y verás un botón **Continuar Reproducción** en la parte superior de la pantalla.

### Personalización

La Personalización te permite personalizar el aspecto de la pantalla del reproductor de audio, cambiar los controles disponibles en la pantalla principal, la pantalla de bloqueo y la barra de estado, y configurar los controles de salto de tiempo.

- **Estilo de Pantalla del Reproductor de Audio** — configura la posición de los elementos en la pantalla del reproductor de audio.
- **Estilo de Desplazamiento de Portadas** — configura el estilo de desplazamiento preferido para las portadas de los álbumes.
- **Elementos Adicionales** — activa elementos extra en la pantalla del reproductor de audio. Información de Formato de Audio muestra la información de audio de la pista en reproducción encima de la portada; Deslizador de Volumen muestra el control deslizante de salida de audio debajo de los controles de reproducción.
- **Acciones en la pantalla principal** — configura qué botones deben verse por defecto en la pantalla principal del reproductor de audio: Modo Repetir y Aleatorio, Siguiente pista, Pista anterior, Saltar tiempo hacia atrás, Saltar tiempo hacia adelante, Temporizador de apagado, Google Chromecast, AirPlay y Bluetooth, Ecualizador de Audio, Buscar, Marcadores, Letra, Velocidad, Añadir Marcador, Añadir a Favoritos y más.
- **Controles de Reproducción en la Pantalla de Bloqueo** — elige qué controles aparecen en la pantalla de bloqueo. Valores posibles: Saltar tiempo hacia atrás, Saltar tiempo hacia adelante, Añadir Marcador, Añadir a Favoritos.
- **Saltar tiempo hacia adelante** y **Saltar tiempo hacia atrás** — elige el intervalo de tiempo para cada botón de salto.

### Carga de Archivos

Durante la carga de archivos, puedes cambiar el tipo de red usado para cargar canciones. Opciones disponibles: **Wi-Fi**, **Wi-Fi y Datos Móviles**.

- **Tiempo de Precarga** — establece el intervalo de tiempo del almacenamiento en búfer. Auméntalo si tu conexión de red es mala.
- **Usar URL Directa** — cuando está activado, se usa una URL directa para cargar la canción si el servidor lo admite. Esto puede acelerar la carga de las canciones, pero puede afectar a la estabilidad de la reproducción.

### Ecualizador de Audio

Configura el ecualizador de audio de 10 bandas, los presets y el preamplificador. Puedes leer más sobre cómo configurar el ecualizador de audio [aquí](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Velocidad de Reproducción

Ajusta la velocidad de reproducción del reproductor de audio de **0,02× a 3,00×**. Toca el icono de configuración de la esquina superior derecha para cambiar al **modo preciso** y hacer ajustes más finos.

### Corrección de Tono

Cambia los ajustes de corrección de tono usando los valores predefinidos, o cambia al **modo preciso** tocando el botón de la esquina superior derecha. La corrección de tono está disponible con los motores de reproducción Universal y Efectos de sonido, con un rango de **-1000 a +1000**.

### Caché de Reproducción

Las canciones de la cola del reproductor de audio se descargan automáticamente para garantizar una reproducción fluida. Si descargas archivos de audio manualmente, puedes desactivar esta opción para evitar duplicados. Aquí también puedes configurar el tamaño de la caché del reproductor de audio.

### Temporizador de Sueño

Activa un temporizador para detener la reproducción automáticamente después de un periodo determinado. Toca el icono de configuración de la esquina superior derecha para usar el **modo preciso**, con precisión de minuto a minuto.

## Biblioteca

Tus ajustes de biblioteca — sincronización automática, lectura de metadatos, carga de portadas, listas de reproducción, recientes y favoritos — están aquí.

### Análisis de metadatos

Cuando añades pistas a la biblioteca, el **lector de metadatos** se pone a trabajar. Este proceso en segundo plano lee todos los metadatos de tus pistas y las organiza por Artista, Álbum, Género y Compositor. Puedes ajustar la velocidad de lectura de metadatos para cargar los datos más rápido (a costa de un mayor consumo de batería). También puedes desactivar el lector de metadatos y mostrar los nombres de archivo en lugar de la información de las etiquetas.

El lector de metadatos **solo actualiza los metadatos de tu biblioteca musical** y no modifica los archivos guardados en tu cuenta en la nube ni en el almacenamiento local. Para editar los metadatos de los propios archivos de audio, usa el **editor de etiquetas** integrado mediante la acción correspondiente del menú de opciones.

Con **Escaneo en segundo plano** activado, el lector sigue funcionando en segundo plano. Si la app consume demasiada energía durante la reproducción de audio, iOS puede suspenderla.

Si tienes una colección de música grande, sincroniza los metadatos en la versión de escritorio de la aplicación y transfiere la biblioteca musical sincronizada a iOS con **Copia de seguridad y restauración**.

Con **Normalizar la codificación de metadatos** activado, la app normaliza automáticamente la codificación de los metadatos de todas las canciones. Esto corrige las codificaciones de etiquetas dañadas (por ejemplo, después de editar archivos en un PC con Windows) y evita que aparezcan caracteres incorrectos en la información de las pistas.

**Recargar metadatos** marca todos los archivos de tu biblioteca musical como si les faltaran metadatos, lo que hace que el lector de metadatos actualice todos los registros.

**Iniciar análisis de metadatos** inicia el lector de metadatos manualmente. El progreso se muestra debajo de la acción.

### Análisis del almacenamiento en la nube

La sincronización automática de música en línea añade automáticamente a la biblioteca musical las pistas de los servicios en la nube conectados. Para activarla, abre **Ajustes → Biblioteca → Análisis del almacenamiento en la nube** y selecciona **Carpetas en la nube**.

Con esta opción activada, la aplicación analiza las carpetas seleccionadas, identifica los archivos de audio compatibles y los añade a tu biblioteca. Inicia o detén el análisis con la acción **Iniciar análisis** / **Detener análisis**.

La sincronización en línea solo funciona cuando la app está en primer plano, así que sincronizar una biblioteca grande puede llevar un tiempo. Para acelerarla, mantén Flacbox abierto, conecta tu dispositivo a la corriente y activa **Ajustes → Ventana → Evitar el bloqueo de pantalla**.

Como alternativa, realiza la sincronización en línea en la versión de escritorio de la app y transfiere el resultado a iOS con **Copia de seguridad y restauración**.

También puedes elegir con qué frecuencia se ejecuta el análisis con **Intervalo de análisis**. Configurar el intervalo en **Inmediatamente** activa una sincronización cada vez que abres la app.

### Análisis del almacenamiento local

Configura el análisis del almacenamiento local y la sincronización de música sin conexión.

#### Carpetas sin conexión sincronizadas

Cuando marcas una carpeta en línea de tu servidor en la nube como disponible sin conexión (con **Activar modo sin conexión** en el menú **Más acciones**), aparece aquí. El contenido de la carpeta se descarga en **Archivos Locales → Carpetas Sin Conexión**. Cuando la carpeta en línea cambia (se añaden, eliminan o actualizan archivos), la app comprueba los cambios y actualiza la copia local en tu dispositivo. La lista de carpetas sin conexión se encuentra en **Ajustes → Gestor de archivos → Carpetas sin conexión sincronizadas**.

En esta pantalla puedes iniciar manualmente la sincronización de las carpetas sin conexión, mostrar la carpeta sin conexión en la carpeta que la contiene y desactivar el modo sin conexión para la carpeta. Al desactivar el modo sin conexión se eliminan de tu dispositivo todas las copias locales de los archivos.

#### Intervalo de Tiempo

Elige con qué frecuencia la app comprueba si hay cambios en las carpetas sin conexión. Esta opción se encuentra en **Ajustes → Gestor de archivos → Intervalo de sincronización de carpetas sin conexión**.

#### Análisis de carpetas locales

Toca **Iniciar análisis** para buscar archivos de audio compatibles en todas las carpetas locales del directorio **Documentos** de la aplicación. Los archivos encontrados se añaden automáticamente a la biblioteca musical. Los archivos que están en tu dispositivo pero fuera del directorio Documentos de la aplicación deben añadirse manualmente a la biblioteca musical, ya que la app no puede acceder a ellos por las restricciones de seguridad de iOS / macOS.

**Importante:** Es recomendable iniciar periódicamente la sincronización de música sin conexión para mantener tu biblioteca musical al día con tus archivos locales.

### Personalización

Configura el estilo de la pantalla de la biblioteca musical. Hay dos opciones disponibles: **Menú simple** y **Menú con pestañas**. También puedes activar o desactivar las portadas de los álbumes en la pantalla de detalles del álbum.

### Portadas de Álbumes

Configura cómo la aplicación carga y almacena las portadas de los álbumes.

- **Tipo de Red** — elige **Wi-Fi** o **Wi-Fi y Datos Móviles** para descargar las portadas.
- **Cargar portadas de álbumes para archivos en línea** — cuando está activado, se cargan las portadas integradas de los archivos guardados en la nube. Esto puede consumir datos de red adicionales.
- **Buscar en la Carpeta** — cuando está activado, si una pista no tiene portada integrada, la app busca imágenes JPEG o PNG en la misma carpeta y las usa como portada del álbum.
- **Calidad** — selecciona la calidad de las portadas almacenadas en tu dispositivo.
- **Mostrar en Carpeta** — abre la carpeta donde se almacenan las portadas en caché.
- **Eliminar Todo** — elimina las portadas en caché para liberar espacio y obligar a la app a volver a cargarlas cuando sea necesario.

### Listas de Reproducción

Activa la opción de añadir la misma canción dos veces a una lista de reproducción. Por defecto, esta opción está desactivada.

### Recientes

Gestiona tu lista de canciones reproducidas recientemente.

- **Eliminar Lista** — elimina toda la lista de canciones reproducidas recientemente.
- **Número de elementos en la lista** — establece el número de elementos que aparecen en la lista.
- **Exportar lista** — exporta tu lista de canciones reproducidas recientemente como M3U, CSV o TXT. Tienes instrucciones detalladas [aquí](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Favoritos

Gestiona la lista de canciones favoritas.

- **Edición Simultánea** — cuando está activado, añadir a favoritos lo añade tanto en la biblioteca como en la sección de archivos.
- **Eliminar Lista** — elimina toda la lista de favoritas.
- **Exportar lista** — igual que en Recientes, exporta los favoritos como M3U, CSV o TXT.

### Eliminar biblioteca

Borra la base de datos de la biblioteca. Los archivos en el almacenamiento no se ven afectados.

## Código de Acceso

Activa la pantalla de código de acceso para proteger los datos de la app con un código numérico de 4 dígitos. Cuando está activado, se te pedirá el código cada vez que se abra la app. Combínalo con Face ID / Touch ID de iOS en el dispositivo para mayor protección.

## Gestor de Archivos

La sección Gestor de Archivos controla cómo se transfieren, almacenan y previsualizan los archivos.

### Tipo de red para transferencias de archivos

Elige tu preferencia de red para descargar archivos en tu dispositivo.

### Límite de transferencia de archivos en paralelo

Establece el número de hilos de descarga en paralelo. Un número mayor acelera las descargas, pero consume más batería.

### Tareas de Transferencia de Archivos

Muestra las tareas de carga y descarga activas actualmente.

### Transferencias en Segundo Plano

Permite descargas mientras la app está en segundo plano. Si las transferencias en segundo plano consumen mucha energía, iOS puede suspender la app.

### Guardar Archivos Descargados En

Elige el directorio de descargas predeterminado, o haz que la app te pregunte cada vez.

### Carpetas sin conexión sincronizadas

Gestiona la sincronización offline para carpetas seleccionadas. Para activarla, toca el botón de tres puntos junto a una carpeta y selecciona **Activar modo sin conexión**. Los archivos nuevos que se añadan a la carpeta en la nube se descargan automáticamente en tu dispositivo. Lee más sobre los modos sin conexión [aquí](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Intervalo de sincronización de carpetas sin conexión

Elige con qué frecuencia se sincronizan las carpetas sin conexión. **Inmediatamente** inicia una sincronización cada vez que abres la app.

### Mostrar todas las extensiones de nombre de archivo

Muestra los nombres de archivo completos, incluidas las extensiones, en el gestor de archivos.

### Editar Archivos en Línea

Desactiva la edición de archivos en línea para cambiar a modo de solo lectura en los servicios en la nube conectados y evitar eliminaciones accidentales. Esta acción quita las operaciones de edición de archivos de la interfaz.

### Al abrir archivos externos en esta aplicación

Especifica cómo la app gestiona los archivos importados de otras aplicaciones.

### Almacenamiento de miniaturas

Gestiona y elimina miniaturas de archivos generadas para liberar espacio.

### Archivos temporales

Vacía la carpeta de caché de la app para recuperar espacio.

## Editor de Etiquetas de Audio

Configura el editor de etiquetas de audio integrado, muy útil para corregir por lotes problemas de artista / álbum / año / género / portada en archivos en la nube y locales.

### Escalado de Portada de Álbum

Elige el método de escalado al guardar una portada en etiquetas de audio.

### Actualizar Archivos en Línea

Cuando está activado, la app actualiza automáticamente los metadatos de un archivo en el servidor en la nube en cuanto terminas de editarlo.

### Editar archivos en línea

Elige si la aplicación debe eliminar la copia descargada después de terminar de editar un archivo en línea de un servidor en la nube: **Eliminar siempre archivo descargado** o **No eliminar el archivo descargado**.

### Botones en la pantalla principal

Elige qué botones son visibles en la pantalla principal del editor de etiquetas.

Para edición por lotes de muchos archivos a la vez, instala nuestra app complementaria **Evertag**.

## Widgets

Activa los widgets para que la app actualice los datos de los widgets durante la reproducción. Las actualizaciones de los widgets requieren energía adicional, por lo que esta opción está desactivada por defecto. Actívala solo si de verdad usas widgets en tu Pantalla de Inicio o Pantalla de Bloqueo.

Puedes añadir widgets de Flacbox manteniendo pulsada tu Pantalla de Inicio o Pantalla de Bloqueo, tocando **+**, buscando **Flacbox** y eligiendo un tamaño de widget. Los widgets muestran la portada actual, el título de la pista y el artista, y al tocarlos se abre directamente el reproductor a pantalla completa. Los widgets también funcionan en macOS en el Centro de notificaciones.

## CarPlay

Cambia los ajustes de CarPlay aquí. Este menú también está disponible dentro de la interfaz de CarPlay, para que puedas ajustar la experiencia mientras conduces.

### Ordenar

Configura las opciones de ordenación para todas las pantallas de CarPlay.

### Elementos por página

Elige si la app usa paginación en la pantalla de CarPlay. La paginación hace que los menús respondan con fluidez en bibliotecas grandes.

### Esquema de colores

Selecciona el esquema de colores para la pantalla de inicio de CarPlay.

### Mostrar Imágenes

Desactiva las imágenes en la pantalla de CarPlay para optimizar la velocidad de carga y reducir el uso de memoria en bibliotecas grandes.

## Wi-Fi Drive

Activa **Wi-Fi Drive** para transferir archivos desde un ordenador a tu dispositivo con un navegador web de escritorio, Finder o el Explorador de archivos. Tienes instrucciones detalladas sobre cómo usar Wi-Fi Drive [aquí](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalización

Personaliza la interfaz de usuario según tus preferencias.

### Esquema de Color

Elige el tema de la interfaz y activa el modo oscuro. Cuando se selecciona **Automático**, la app sigue los ajustes de apariencia del dispositivo.

### Estilo de Fondo

Modifica el estilo de fondo de la aplicación. Actualmente la única opción es **Portada de Álbum Difuminada**, que usa la portada de la pista en reproducción como fondo difuminado de la app.

### Apariencia de los Elementos de la Lista

Ajusta cómo se muestran los elementos en las listas. Es útil en pantallas pequeñas: puedes dejar que la app ajuste automáticamente la altura de las filas según el contenido, o mostrar iconos más pequeños en las celdas de la lista para dar más espacio al texto.

### Elementos por página

Por defecto, la aplicación usa paginación para acelerar la carga del contenido. Puedes desactivar la paginación para cargarlo todo a la vez.

### Estilo de Pantalla de Archivos Locales

Cambia el estilo de presentación de la sección **Archivos Locales**.

### Estilo de pantalla de la biblioteca

Personaliza el aspecto de la pantalla **Biblioteca**. Esta opción se encuentra en **Ajustes → Biblioteca → Personalización**.

### Estilo de Pantalla del Reproductor de Audio

Configura el aspecto de la pantalla del **Reproductor de Audio**. Esta opción se encuentra en **Ajustes → Reproductor de audio → Personalización**.

### Estilo del Menú Contextual

Elige el estilo del menú contextual que aparece al tocar el botón **Más Acciones**.

## Ventana

Configura preferencias relacionadas con la ventana.

### Nueva ventana

Abre una ventana adicional de la app para trabajar con varias vistas en paralelo (disponible en dispositivos compatibles con varias ventanas).

### Evitar el bloqueo de pantalla

Elige si la pantalla debe permanecer activa mientras usas la aplicación. Es útil al analizar bibliotecas grandes o durante sesiones largas de edición de etiquetas.

## Accesibilidad

Activa el **Modo de texto** para ocultar todas las imágenes de la interfaz. El Modo de texto se activa automáticamente cuando VoiceOver está activo y también resulta útil en configuraciones muy pequeñas o solo de texto.

## Idioma

Cambia el idioma de la aplicación y sustituye el predeterminado del sistema. El cambio se aplica después de cerrar completamente y volver a abrir Flacbox. Los idiomas admitidos actualmente incluyen: Afrikáans, Akan, Albanés, Amhárico, Árabe, Armenio, Asamés, Aymara, Azerbaiyano, Bambara, Bengalí, Vasco, Bielorruso, Bosnio, Búlgaro, Birmano, Catalán, Cebuano, Chino (Simplificado), Chino (Tradicional), Corso, Croata, Checo, Danés, Divehi, Dogri, Neerlandés, Inglés, Esperanto, Estonio, Ewe, Filipino, Finlandés, Francés, Gallego, Ganda, Georgiano, Alemán, Griego, Guaraní, Gujarati, Criollo Haitiano, Hausa, Hawaiano, Hebreo, Hindi, Hmong, Húngaro, Islandés, Igbo, Ilocano, Indonesio, Irlandés, Italiano, Japonés, Javanés, Kannada, Kazajo, Jemer, Kinyarwanda, Coreano, Krio, Kurdo, Kurdo Soraní, Kirguís, Lao, Latín, Letón, Lingala, Lituano, Luxemburgués, Macedonio, Maithili, Malgache, Malayo, Malayalam, Maltés, Maorí, Maratí, Mizo, Mongol, Nepalí, Sotho del Norte, Noruego Bokmål, Nyanja, Odia, Oromo, Pastún, Persa, Polaco, Portugués, Punjabi, Rumano, Ruso, Samoano, Sánscrito, Gaélico Escocés, Serbio, Shona, Sindhi, Cingalés, Eslovaco, Esloveno, Somalí, Sotho del Sur, Español, Sundanés, Suajili, Sueco, Tayiko, Tamil, Tártaro, Telugu, Tailandés, Tsonga, Turco, Turcomano, Ucraniano, Urdu, Uigur, Uzbeko, Vietnamita, Galés, Xhosa, Yidis, Yoruba, Zulú.

## Copia de seguridad y restauración

Usa esta función para hacer copias de seguridad de todos los datos de la app o migrarlos a otro dispositivo. Puedes elegir qué incluir:

- **Base de Datos** — todas tus pistas de la biblioteca musical, incluidas las listas de reproducción. Las pistas sin conexión no se incluyen para que el archivo de copia de seguridad tenga un tamaño manejable.
- **Portadas de Álbumes** — todas tus portadas en caché.
- **Ajustes** — todos los ajustes de la app.

Toca **Hacer Copia de Seguridad de los Datos** para iniciar la copia de seguridad. Los datos de la aplicación se escriben en un único archivo que podrás usar más adelante para restaurar el estado de la aplicación en un dispositivo nuevo o después de reinstalarla.

Para restaurar los datos de la aplicación en un dispositivo nuevo, mueve el archivo de copia de seguridad al nuevo dispositivo con un servicio en la nube conectado o con iCloud y ábrelo en el nuevo dispositivo.

Instrucciones detalladas paso a paso: [Cómo transferir tu biblioteca musical entre dispositivos: guía paso a paso](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Guía del usuario

Accede a la guía de la aplicación para obtener ayuda y orientación sobre cómo usar la app de forma eficaz.

## Preguntas Frecuentes

Encuentra respuestas a preguntas comunes en la sección de FAQ.

## Enviar Comentarios

¿Tienes comentarios o necesitas ayuda? Envía tus comentarios a nuestro equipo de soporte directamente desde la app.

## Compartir Esta App

Comparte la app con tus amigos para correr la voz.

## Obtener más aplicaciones

Explora otras apps de Everappz.

## Términos y Condiciones

Describe los términos y condiciones de uso de la aplicación. Léelos antes de usar la aplicación.

## Política de Privacidad

Visita la página de política de privacidad para entender nuestras prácticas de tratamiento de datos. Léela antes de usar la aplicación.

## Análisis y Recopilación de Datos

Comprueba qué servicios están habilitados para análisis y recopilación de datos y desactiva los que no quieras.

## Avisos Legales

Contiene información sobre cada biblioteca usada en la app junto con el número de versión e información de compilación.
