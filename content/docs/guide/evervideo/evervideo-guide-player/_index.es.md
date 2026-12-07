---
title: "Reproductor Multimedia"
date: 2020-02-01
lastmod: 2026-06-01
description: "Aprende a usar el reproductor multimedia de Evervideo en iPhone, iPad y Mac. Imagen dentro de imagen, decodificación hardware H.264/HEVC, ecualizadores de audio y vídeo, subtítulos incrustados y externos, selección de pistas de audio y vídeo, escalado y rotación de vídeo, velocidad de reproducción, temporizador de sueño, AirPlay 2, Google Chromecast, transmisiones RTSP y el reproductor compacto siempre visible."
keywords: [
  "guía reproductor Evervideo", "ajustes reproductor vídeo", "ecualizador Evervideo",
  "Picture-in-Picture iPhone", "PiP vídeo iPad", "PiP vídeo Mac",
  "AirPlay 2 vídeo", "Google Chromecast vídeo",
  "subtítulos vídeo iPhone", "subtítulos SRT externos",
  "reproductor subtítulos ASS SSA", "libass iOS",
  "subtítulos duales aprendizaje idiomas",
  "ecualizador vídeo brillo contraste", "ecualizador audio reproductor vídeo",
  "bloqueo rotación reproductor vídeo", "modo escalado vídeo iOS",
  "decodificador hardware H.264 iPhone", "decodificador hardware HEVC iPad",
  "velocidad reproducción vídeo", "reproductor vídeo FFmpeg iOS",
  "reproductor RTSP iPhone", "reproductor vídeo compacto",
  "reproductor vídeo VR 360 iPhone"
]
tags: ["guía", "evervideo", "reproductor", "PiP", "subtítulos", "ecualizador de vídeo"]
readingTime: 14
---


El Reproductor Multimedia es la pantalla principal de la app donde controlas la reproducción y la mayoría de las funciones de Evervideo. Reproduce tanto archivos de vídeo como de audio y está construido sobre un motor de reproducción personalizado basado en FFmpeg con decodificación H.264 y HEVC acelerada por hardware. Vamos a explorar cómo usarlo.

## Acceder al Reproductor Multimedia

Puedes llegar al reproductor de pantalla completa desde la barra de reproductor compacto. En iPhone, el reproductor compacto se encuentra en la parte superior de la pantalla principal. En iPad y Mac, está en el lado izquierdo (o en la parte superior del panel principal). Para contraer el reproductor de pantalla completa de vuelta a la vista compacta, toca el botón de cerrar en la esquina inferior derecha o desliza hacia abajo. Para ocultar completamente el reproductor compacto, toca y desliza hacia abajo una vez más.

El reproductor compacto permanece visible mientras navegas por tu biblioteca, tu gestor de archivos o tus ajustes, para que nunca pierdas tu vídeo mientras buscas el siguiente.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Reproductor Multimedia de Evervideo a Pantalla Completa" image="/docs/guide/evervideo/img/evervideo-media-player-fullscreen.webp" >}}
{{< /cards >}}

## Formatos de Vídeo y Audio Admitidos

Evervideo reproduce prácticamente cualquier contenedor y códec moderno a través del motor FFmpeg incluido, con decodificación H.264 y HEVC acelerada por hardware en dispositivos compatibles.

- **Contenedores de vídeo:** MP4, M4V, MKV, MOV, AVI, FLV, WMV, ASF, WebM, TS, M2TS, MTS, MPG, MPEG, OGV, 3GP, 3G2, F4V, RM, RMVB, VOB, DAT — y muchos más.
- **Códecs de vídeo:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1, MPEG-2, MPEG-4, MJPEG, ProRes, Theora, WMV — más prácticamente cualquier otro códec que FFmpeg admite.
- **Códecs de audio:** AAC, MP3, FLAC, ALAC, OGG / Vorbis, OPUS, AC-3, EAC-3, DTS, AMR, WMA, APE, TTA, MPC, WV — y muchos más.
- **Formatos de subtítulos:** SRT, VTT (WebVTT), ASS / SSA y pistas de subtítulos de texto o imagen integradas.
- **Protocolos de streaming:** HTTP / HTTPS, HLS (m3u8), RTSP (cámaras IP e IPTV) y streaming directo de archivos mediante SMB / WebDAV / FTP / SFTP / NFS / DLNA.

Eso cubre prácticamente cualquier archivo de vídeo que sea probable que encuentres — incluyendo rips MKV, transmisiones RTSP de cámaras de seguridad y descargas web AV1 webm.

## Controles de Reproducción

En la parte inferior de la pantalla del reproductor verás botones para Reproducir, Pausar, Siguiente y Anterior. También hay botones opcionales como Saltar Adelante y Saltar Atrás (10 segundos por defecto) que puedes activar en los ajustes de la app. Mantén presionados los botones Siguiente / Anterior para avanzar o retroceder rápidamente. Arrastra el control deslizante de reproducción para saltar a cualquier posición.

## Repetir y Reproducir Aleatoriamente

Toca el botón de repetir para alternar entre modos de repetición:

- **Repetir: Todo** — repite cada vídeo de tu cola.
- **Repetir: Uno** — repite solo el vídeo actual.
- **Repetir: Detener** — la reproducción se detiene cuando termina la cola.
- **Repetir: Desactivado** — ningún vídeo de la cola se repite.

Usa el botón de **Aleatorio** para aleatorizar el orden de los vídeos en la cola.

## Imagen dentro de imagen (PiP)

En iPhone y iPad, Evervideo admite completamente Imagen dentro de imagen (PiP). Toca el icono PiP en la pantalla del reproductor o simplemente desliza Evervideo al segundo plano — el vídeo continúa reproduciéndose en una ventana flotante sobre todas las demás apps. Arrastra la ventana flotante a cualquier esquina; pellizca para cambiar el tamaño; toca una vez para mostrar controles básicos de reproducción / pausa / omisión; toca el pequeño botón de expandir para volver al Evervideo completo.

PiP funciona con cada formato de vídeo que Evervideo reproduce, incluyendo archivos transmitidos desde la nube y transmisiones RTSP. PiP también sigue funcionando mientras tu teléfono está bloqueado (dependiendo de tu configuración de Bloqueo Automático).

## Reproductor Compacto

El reproductor compacto es un mini reproductor persistente que permanece visible en la parte superior de cada pantalla de la app mientras navegas por la biblioteca, el gestor de archivos o los ajustes. Tócalo para expandirlo al reproductor de pantalla completa; desliza hacia abajo para contraerlo de nuevo.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Ajustes de Vídeo de Evervideo desde el Reproductor Compacto en la Pantalla Principal" image="/docs/guide/evervideo/img/evervideo-video-settings-from-compact-player-view-on-the-main-screen.webp" >}}
{{< /cards >}}

## AirPlay 2

Para AirPlay, toca el botón AirPlay en el reproductor. Evervideo admite AirPlay 2, por lo que puedes transmitir vídeo a Apple TV, HomePod o cualquier altavoz o smart TV compatible con AirPlay 2. En una configuración con múltiples dispositivos AirPlay, puedes enrutar el audio a múltiples receptores simultáneamente.

## Google Chromecast

Para usuarios de Google Cast, el icono Cast aparece en el reproductor. Tócalo para elegir un dispositivo y comenzar a transmitir. Asegúrate de que tu teléfono y el receptor Cast estén en la misma red Wi-Fi. No todos los códecs son compatibles con el hardware de Chromecast — algunos archivos pueden necesitar transcodificación.

## Transmisiones en Vivo RTSP

Evervideo puede reproducir fuentes RTSP directamente — cámaras IP, cámaras de timbre, transmisiones IPTV, emisiones y cualquier otra URL `rtsp://`. Añade la transmisión como una conexión RTSP en Archivos → Enlaces en Línea → Añadir enlace, luego tócala para comenzar a ver. Las transmisiones RTSP funcionan en Imagen dentro de imagen, el reproductor compacto, y se transmiten por AirPlay 2 y Chromecast igual que un vídeo normal.

## Selección de Pista de Audio

Para vídeos con múltiples pistas de audio (comentarios, doblajes alternativos, pistas del director), toca el botón Ajustes de audio y vídeo en el reproductor, abre la pestaña Audio y elige Pista de audio — luego selecciona la pista que deseas. Esto es esencial para películas en idiomas extranjeros, archivos BDMV / MKV con múltiples doblajes y contenido instructivo con pistas de comentarios.

## Selección de Pista de Vídeo

Algunos archivos de vídeo incluyen múltiples transmisiones de vídeo (Blu-rays multi-ángulo, cortes alternativos). Elige Pista de vídeo en Ajustes de audio y vídeo → Vídeo para cambiar entre ellas durante la reproducción.

## Subtítulos — Internos y Externos

Evervideo te da un control detallado sobre los subtítulos:

- **Pista de subtítulos** — selecciona entre las pistas integradas en el archivo.
- **Archivo de subtítulos** — carga archivos `.srt`, `.vtt`, `.ass` o `.ssa` desde tu dispositivo, iCloud Drive o cualquier servicio en la nube conectado.
- **Renderizado Libass** — el estilo avanzado de ASS / SSA (fuentes, colores, posiciones, efectos de karaoke) se renderiza correctamente gracias a la librería libass incluida.
- **Tamaño de fuente de subtítulos** — elige el tamaño de fuente con el que se muestran los subtítulos.

Puedes configurar todo esto en Ajustes → Reproductor multimedia → Subtítulos antes de la reproducción, o usar Ajustes de audio y vídeo → Subtítulos desde el reproductor para cambiar al vuelo.

## Ecualizador de Audio

Evervideo incluye un ecualizador de audio completo para ajustar las bandas sonoras de vídeo para tus auriculares, altavoces o equipo hi-fi. Toca el icono del ecualizador en la vista de volumen (o Ajustes de audio y vídeo → Audio → Ecualizador de audio), activa el ecualizador con el interruptor en la esquina superior derecha, y elige un preset o arrastra los controles deslizantes de banda para crear el tuyo propio. Los presets personalizados se pueden exportar e importar para compartirlos entre dispositivos o hacer copias de seguridad.

## Ecualizador de Vídeo

Para ajustar la imagen, Evervideo proporciona un ecualizador de vídeo dedicado — ajusta brillo, contraste, saturación y matiz en tiempo real durante la reproducción. Al igual que el ecualizador de audio, los presets de vídeo personalizados se pueden exportar e importar para compartir o hacer copias de seguridad. Úsalo para iluminar una escena oscura en un día soleado, aumentar la saturación en contenido desvaído o calentar un tono de color frío.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Ecualizador de Vídeo de Evervideo" image="/docs/guide/evervideo/img/evervideo-video-equalizer.webp" >}}
{{< /cards >}}

## Modo de Escalado de Vídeo

Elige cómo el vídeo llena la pantalla:

- **Ajustar a la pantalla** — preservar la relación de aspecto original; barras negras donde sea necesario.
- **Rellenar pantalla** — llenar toda la pantalla, recortando el vídeo si es necesario.
- **Estirar para llenar** — estirar el vídeo para llenar la pantalla, distorsionando si es necesario.
- **Original** — mantener la resolución nativa a 1:1.

## Rotación de Vídeo

Para vídeos grabados con la orientación incorrecta, elige **Ajustes de audio y vídeo → Vídeo → Modo de rotación de vídeo** y selecciona **0°**, **90°**, **180°** o **270°** para rotar la imagen sin salir del reproductor.

## Decodificación Hardware (H.264 y HEVC)

Evervideo decodifica H.264 y HEVC por hardware en los dispositivos compatibles y usa la decodificación por software FFmpeg para todo lo demás. La decodificación hardware es más rápida, usa menos batería y funciona más fresco. No hay ningún ajuste para cambiarla — Evervideo elige el decodificador automáticamente según el archivo y el dispositivo.

## Viewport VR 360°

Para ver vídeos esféricos de 360°, abre **Ajustes de audio y vídeo → Vídeo → Modo de visualización de vídeo** en el reproductor y elige **Modo VR** — al girar el dispositivo cambia el ángulo de visión. Elige **Modo VR Box** para dividir la pantalla para un visor de realidad virtual, o **Modo estándar** para volver a la vista plana normal. La misma opción está disponible en **Ajustes → Reproductor multimedia → Vídeo**.

## Velocidad de Reproducción

Toca el control de Velocidad en la barra de herramientas del reproductor para cambiar la velocidad de reproducción — desacelera para análisis (0,25× o 0,5×) o acelera para tutoriales y conferencias (1,25×, 1,5×, 2× y hasta 3×). Toca el icono de configuración en la esquina superior derecha de la pantalla de Velocidad para cambiar al modo preciso con ajustes más finos. También está disponible la corrección de tono por pista.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Velocidad de Reproducción de Evervideo en la Barra de Herramientas Principal" image="/docs/guide/evervideo/img/evervideo-media-player-playback-speed-on-main-toolbar.webp" >}}
{{< /cards >}}

## Cola del Reproductor

Para ver tu cola del reproductor, toca el botón de cola en el reproductor. Cada vídeo en la cola tiene más acciones — toca los tres puntos para verlas. Para reordenar un vídeo en la cola, usa el indicador de reordenamiento cerca del título y arrástralo a una nueva posición.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Cola de Reproducción de Evervideo" image="/docs/guide/evervideo/img/evervideo-playback-queue.webp" >}}
{{< /cards >}}

## Temporizador de Sueño

Abre Ajustes → Reproductor multimedia → Temporizador de apagado, actívalo y elige cuánto tiempo quieres que continúe la reproducción antes de parar automáticamente. También puedes añadir el botón Temporizador de apagado directamente a la pantalla principal del reproductor a través de Ajustes → Reproductor multimedia → Personalización → Acciones en la pantalla principal.

## Marcadores del Reproductor

Guarda tu lugar en vídeos largos — conferencias, audiolibros en vídeo, tutoriales, descargas de YouTube de horas — tocando Añadir Marcador del menú Más acciones. Los marcadores aparecen en la lista Más acciones → Marcadores del vídeo y persisten entre sesiones.

## Menú de Más Acciones

Toca el botón de Más Acciones "..." en el reproductor para acceder a funciones adicionales.

- **Continuar Reproducción** — reanudar la cola desde la última posición.
- **Buscar** — encontrar un vídeo específico en tu cola.
- **Marcadores** — ver y saltar a marcadores.
- **Velocidad** — ajustar la velocidad de reproducción.
- **Recientes** — vídeos reproducidos recientemente.
- **Favoritos** — vídeos favoritos.
- **Ecualizador de Audio** — activar el ecualizador de audio.
- **Ajustes de audio y vídeo** — un botón en la pantalla principal del reproductor de forma predeterminada (se mueve a Más acciones si lo quitas de la pantalla principal). Sus pestañas **Vídeo**, **Audio**, **Subtítulos**, **Dispositivos** y **General** contienen el ecualizador de vídeo, la selección de pista de audio / vídeo / subtítulos, el archivo de subtítulos y el tamaño de fuente, el modo de rotación de vídeo y el modo de escalado de vídeo.
- **Activar Imagen dentro de imagen** — entrar en modo PiP.
- **AirPlay** / **Chromecast** — enviar a un dispositivo.
- **Temporizador de apagado** — establecer un temporizador para detener la reproducción.
- **Guardar Cola como Lista de Reproducción** — guardar la cola actual como una nueva lista de reproducción.
- **Eliminar Cola** — vaciar la cola y detener la reproducción.
- **Ajustes** — ir directamente a los ajustes del reproductor.
- **Ayuda** — abrir la guía.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Pantalla de Más Acciones del Reproductor de Evervideo" image="/docs/guide/evervideo/img/evervideo-media-player-more-actions.webp" >}}
{{< /cards >}}

## Ajustes del Reproductor

El árbol completo de ajustes del reproductor está documentado en la [guía de Ajustes](/docs/guide/evervideo/evervideo-guide-settings/). Las secciones más usadas:

- **General** — Repetir, Aleatorio, Carga de archivos, Guardar posición de reproducción, Guardar cola de reproducción.
- **Vídeo** — Pista de vídeo, ecualizador de vídeo, modo de escalado de vídeo, modo de rotación de vídeo, modo de visualización de vídeo, fotogramas por segundo preferidos.
- **Audio** — Ecualizador de audio, frecuencia de muestreo, canales, duración del buffer IO, modo mixto.
- **Subtítulos** — Pista de subtítulos, archivo de subtítulos, tamaño de fuente de subtítulos.
- **Dispositivos** (iOS) — AirPlay / Chromecast.
- **Personalización** — Estilo de pantalla del reproductor multimedia (Estilo alineado en la parte superior / Estilo alineado al centro / Estilo alineado en la parte inferior / Estilo minimalista), acciones en la pantalla principal, controles de reproducción en la pantalla de bloqueo, saltar tiempo hacia adelante / saltar tiempo hacia atrás.
- **Caché de Reproducción** — caché de disco para streaming más fluido.
- **Temporizador de apagado** — parada automática.

## Accesibilidad

Evervideo es completamente accesible con VoiceOver. Cada componente tiene una etiqueta y descripción bien diseñadas. Cuando VoiceOver está activo, la app cambia al Modo de texto para que solo se muestren elementos significativos — mejorando la velocidad de navegación y la claridad. También puedes activar el Modo de texto en Ajustes → Accesibilidad → Modo de texto.

### Ajustar Controles Deslizantes con VoiceOver

1. **Selecciona el control deslizante** — desliza hacia la izquierda o derecha hasta que VoiceOver lo anuncie.
2. **Ajusta el valor** — toca dos veces y mantén presionado el control deslizante, luego arrastra hacia arriba o abajo para cambiar el valor rápidamente. VoiceOver anuncia el nuevo valor mientras avanzas.

Otros componentes funcionan como se espera, usando los patrones de VoiceOver proporcionados por el sistema.
