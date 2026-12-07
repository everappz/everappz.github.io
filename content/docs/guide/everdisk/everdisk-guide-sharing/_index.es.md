---
title: "Compartir"
date: 2026-08-20
description: "Aprende cómo funciona la función de compartir en Everdisk: toca Iniciar para convertir tu iPhone o iPad en una unidad inalámbrica, elige qué compartir (archivos, carpetas, fotos y música), pon en marcha los cinco servidores (DLNA, HTTP, WebDAV, SMB, FTP), cifra la conexión SMB con SMB3 (AES), consulta las direcciones de conexión, mira quién está conectado y mantén la función activa por Wi-Fi o cable USB."
keywords: ["compartir con Everdisk", "unidad inalámbrica iPhone", "empezar a compartir", "compartir archivos iPhone", "compartir fotos en red", "DLNA HTTP WebDAV FTP", "qué compartir", "cómo conectarse", "mantén la app abierta", "compartir por Wi-Fi o cable USB"]
tags: ["everdisk", "guía", "compartir"]
readingTime: 9
---


La pestaña **Compartir** es el corazón de Everdisk. Es donde conviertes tu iPhone o iPad en una unidad inalámbrica, eliges exactamente lo que quieres compartir y obtienes las direcciones que usan otros dispositivos para conectarse. Es la primera pestaña que ves al abrir la app.

## Iniciar y detener la función de compartir

En el centro de la pantalla de Compartir hay un botón redondo y grande.

- Toca **Iniciar** para poner en línea todos tus servidores activados a la vez. El botón muestra **Iniciando…** y luego **Detener** cuando la función ya está activa.
- Toca **Detener** para volver a dejarlo todo sin conexión. Los dispositivos conectados se desconectan.

Mientras la función está activa, los archivos, las fotos y la música que hayas elegido están disponibles para cualquier dispositivo de la misma red que se conecte con uno de los cinco métodos de abajo.

> La función de compartir solo se ejecuta mientras la app está abierta. Consulta **Mantén la app abierta**, cerca del final de esta página, para entender por qué y cómo mantener activas las transferencias grandes.

## Elige qué compartir

Antes de empezar, toca el encabezado **Qué compartir** para abrir tres grupos. Puedes compartir cualquier combinación de ellos, pero tienes que elegir al menos un elemento para poder empezar.

**Archivos y carpetas**

- La carpeta **Documentos** propia de la app se comparte de forma predeterminada. Puedes dejar de compartirla si lo prefieres.
- Toca **Añadir carpeta** para compartir una carpeta de cualquier parte de tu dispositivo, o **Añadir archivo** para compartir archivos sueltos.
- Cada elemento compartido tiene un botón de **Información** y un botón de **Detener compartición**.

**Fotos y vídeos**

- Activa **Permitir acceso a toda la biblioteca de fotos** para compartir toda tu biblioteca de fotos y vídeos, o
- toca **Añadir fotos** para elegir a mano solo las fotos y los vídeos que quieras compartir.

**Música**

- Activa **Permitir acceso a toda la biblioteca de música** para compartir toda tu biblioteca de música, o
- toca **Añadir canciones** para compartir solo canciones concretas.
- Las pistas protegidas (DRM) o guardadas solo en la nube no se pueden compartir.

Si intentas empezar sin nada seleccionado, Everdisk muestra un aviso de **Nada que compartir**. Si cambias lo que compartes mientras la función está activa, tienes que **detener y volver a iniciar** para aplicar el cambio.

## Los cinco servidores

Everdisk comparte el mismo contenido de cinco formas a la vez. Cada una está pensada para un tipo de dispositivo distinto y se puede activar o desactivar en **Ajustes -> Compartir -> Conexiones**. De forma predeterminada, las cinco están activadas.

- **TV y centro multimedia (DLNA)**: para smart TV y reproductores multimedia. Descubren tu dispositivo por sí solos y muestran tus fotos, vídeos y música con miniaturas de vista previa.
- **Navegador (HTTP)**: para cualquier teléfono, tablet u ordenador. La otra persona abre un enlace en su navegador web para explorar y descargar tus archivos. No hay que instalar nada.
- **Ordenador (WebDAV)**: para un Mac, un PC con Windows o un equipo Linux. Tu dispositivo aparece como una unidad de red normal, así que puedes arrastrar archivos en ambos sentidos.
- **Equipo (avanzado) (SMB)**: una unidad de red para Mac, Windows y Linux. En un Mac aparece por su cuenta en la barra lateral del Finder; en Windows, ábrela en el Explorador de archivos con una dirección `smb://`. Es la única conexión que puedes **cifrar**, con cifrado SMB3 (AES).
- **Otras apps y dispositivos (FTP)**: para apps de archivos y usuarios avanzados que trabajan con FTP.

Para ver instrucciones de conexión paso a paso de cada tipo, consulta [Conecta tus dispositivos](/docs/guide/everdisk/everdisk-guide-connect).

## Cómo conectarse y direcciones de conexión

Después de tocar Iniciar, la sección **Cómo conectarse** muestra una tarjeta por cada servidor activo con la **dirección** exacta que hay que escribir en el otro dispositivo. Cada dirección es fácil de copiar: tócala para copiarla, usa el botón **Compartir** para enviarla o toca el botón de **info (i)** para ver instrucciones detalladas de cada protocolo.

- La tarjeta de DLNA muestra una dirección de descripción del dispositivo que termina en `/device-desc.xml` para los reproductores que la piden.
- Cuando tu dispositivo está conectado a un Mac con cable, aparece una dirección adicional con una insignia de **Conexión por cable** que usa el nombre `.local` de tu dispositivo.

También puedes abrir la dirección como un **código QR** para que la cámara de otro dispositivo salte directamente a ella.

## Quién está conectado

La sección **Quién está conectado** muestra en tiempo real los dispositivos conectados a ti en ese momento. Toca el botón de más acciones junto a cualquier dispositivo para **Bloquear este dispositivo** si no lo reconoces. Los dispositivos bloqueados se gestionan en [Acceso y privacidad](/docs/guide/everdisk/everdisk-guide-access).

## El nombre y el avatar de tu dispositivo

Cada dispositivo tiene un nombre amigable (como "Speedy-Hare") y un avatar de color. Este es el nombre que una TV, un ordenador u otra app muestra para tu dispositivo en la red, así que es fácil de reconocer. Puedes regenerar el nombre y el avatar gratis, o poner un nombre, un icono o una foto de avatar personalizados con Premium. Consulta [Ajustes](/docs/guide/everdisk/everdisk-guide-settings).

## Compartir por Wi-Fi o por cable USB

La función de compartir puede ejecutarse en dos situaciones:

- **Por Wi-Fi**: tu dispositivo y los demás están en la misma red Wi-Fi.
- **Por cable USB**: tu dispositivo está conectado a un **Mac** con cable, incluso sin nada de Wi-Fi. Es más rápido que el Wi-Fi y sigue funcionando en un avión, en un hotel o en una red bloqueada.

Si no hay ni Wi-Fi ni cable disponibles, el botón **Iniciar** se desactiva y aparece un aviso de **Sin conexión Wi-Fi**. Si la conexión se cae mientras compartes, Everdisk detiene la función automáticamente y te avisa. Toca el botón de info en cualquiera de estos avisos para ver una explicación completa.

## Mantén la app abierta

Como tu iPhone o iPad actúa de servidor, **la función de compartir solo funciona mientras Everdisk está abierta en pantalla**. Si cierras la app o bloqueas el dispositivo durante mucho tiempo, el sistema puede pausar la app y la función se detiene.

Para transferencias grandes:

- Mantén Everdisk abierta y en primer plano.
- Conecta tu dispositivo a la corriente.
- Pon **Bloqueo automático** en **Nunca** en la app de Ajustes de iOS mientras haces la transferencia.

Puedes activar **Avisar antes de desconectar** (en Ajustes -> Compartir) para que Everdisk te recuerde volver a abrir la app antes de que el sistema la suspenda. Toca el botón de info en el aviso de **Mantén la app abierta** para ver más detalles.

## Siguientes pasos

- [Conecta tus dispositivos](/docs/guide/everdisk/everdisk-guide-connect): conecta una TV, un ordenador, un navegador, un teléfono o un cable USB.
- [Acceso y privacidad](/docs/guide/everdisk/everdisk-guide-access): añade una contraseña y controla la edición.
- [Ajustes](/docs/guide/everdisk/everdisk-guide-settings): activa o desactiva servidores y ajusta la calidad.
