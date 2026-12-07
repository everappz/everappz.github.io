---
title: "Conectarse a servidores"
date: 2026-08-20
description: "Usa la pestaña Dispositivos de Everdisk para conectarte a otros servidores de tu red. Añade y explora servidores DLNA, WebDAV, FTP, SFTP y SMB y unidades NAS, reproduce audio y vídeo, descarga archivos y crea, sube, renombra, mueve o elimina en los servidores que lo permitan."
keywords: ["pestaña Dispositivos de Everdisk", "conectar a NAS", "cliente DLNA iPhone", "cliente WebDAV iPhone", "cliente FTP iPhone", "cliente SFTP iPhone", "cliente SMB iPhone", "conectar a recurso compartido SMB", "explorar servidor de red", "reproducir desde NAS", "descargar desde servidor", "conectar nube WebDAV"]
tags: ["everdisk", "guía", "dispositivos", "conexiones"]
readingTime: 9
---


Everdisk no es solo una unidad inalámbrica: también es un cliente para los demás dispositivos de tu red. La pestaña **Dispositivos** te permite conectarte a servidores **DLNA**, **WebDAV**, **FTP**, **SFTP** y **SMB**, incluidos Mac, PC con Windows, máquinas Linux, unidades NAS y servidores multimedia, para luego explorar, reproducir y descargar sus archivos.

## La pantalla de Dispositivos

La pestaña Dispositivos tiene dos partes:

- **Conexiones**: los servidores que ya has guardado.
- **Dispositivos disponibles**: los servidores que Everdisk encuentra automáticamente en tu red local.

Para conectarte a algo que Everdisk ya encontró, solo tienes que tocarlo en **Dispositivos disponibles**. Para añadir un servidor a mano, toca el botón de **más (+)** o **Nueva conexión**.

## Añadir una conexión nueva

Toca **Nueva conexión** y elige el tipo de servidor al que quieres acceder:

- **DLNA / UPnP**: lo mejor para servidores multimedia. Reproduce vídeo, música y fotos desde bibliotecas multimedia, unidades de almacenamiento en red y TV y ordenadores compatibles con DLNA. DLNA es de solo lectura: puedes explorar, reproducir y descargar, pero no puedes subir ni cambiar archivos.
- **WebDAV**: conéctate a servidores de archivos, unidades de almacenamiento en red y unidades en la nube compatibles con WebDAV. Lectura y escritura cuando el servidor lo permite.
- **FTP**: habitual en routers, unidades de almacenamiento en red y alojamiento web. El puerto predeterminado es el 21 (990 para FTPS seguro); puedes indicar un puerto personalizado en la dirección, por ejemplo `ftp://host:2121`. Deja el usuario y la contraseña vacíos para el acceso anónimo.
- **SFTP**: conéctate de forma segura por SSH. El puerto predeterminado es el 22; usa un puerto personalizado en la dirección si hace falta, por ejemplo `sftp://host:2222`.
- **SMB**: conéctate a Mac, PC con Windows, servidores Linux y almacenamiento en red (NAS) que comparten carpetas por **SMB / CIFS**. Introduce una dirección como `smb://server-address/share-name/` (ejemplos: `smb://local-server-name/share-name/folder-path`, `smb://192.168.1.105/share-name/folder-path`, `smb://remote-server.com`). SMB añade dos campos opcionales: un nombre de **Grupo de trabajo** y una **Versión del protocolo** que puedes dejar en **Versión automática** o forzar a **SMB1** o **SMB2**. Si los archivos o las carpetas con caracteres especiales no se abren, prueba a cambiar la versión a **SMB1**.

> Everdisk se conecta solo a estos protocolos de red local y de dirección directa. No inicia sesión en cuentas en la nube como Google Drive o Dropbox. Una unidad en la nube solo es accesible si ese servicio ofrece una dirección **WebDAV** que puedas escribir.

## Introducir la dirección e iniciar sesión

En el editor de conexión, rellena:

- **Título**: un nombre amigable para la conexión.
- **URL / dirección**: la dirección del servidor (se muestran ejemplos para cada tipo).
- **Usuario** y **Contraseña**: deja ambos vacíos si el servidor permite el acceso anónimo.

En WebDAV puedes permitir certificados no válidos si tu servidor usa uno autofirmado. Si no se puede verificar la identidad de un servidor seguro, Everdisk te pide que confirmes antes de confiar en él.

Los usuarios gratuitos pueden guardar hasta **10** conexiones. Premium elimina el límite.

## Explorar, reproducir y descargar

Una vez conectado, toca el servidor para abrirlo:

- **Explora** las carpetas en lista o cuadrícula, ordénalas y mira las miniaturas. Los servidores DLNA también muestran los detalles y las carátulas de la música.
- **Reproduce** audio y vídeo. El audio va a la cola del minirreproductor; el vídeo se reproduce a pantalla completa. El desplazamiento funciona mientras se reproduce un archivo en streaming.
- **Descarga** archivos a tu dispositivo. Selecciona varios a la vez para una descarga por lotes. Las descargas aparecen en **Transferencias de archivos** y llegan a tu carpeta **Documentos**.
- La opción **Información** de cualquier elemento muestra su tipo, tamaño, fecha, ruta y detalles multimedia.

## Cambiar archivos en un servidor

En los servidores que permiten la escritura (**WebDAV, FTP, SFTP y SMB**) también puedes gestionar archivos:

- **Nueva carpeta**
- **Subir archivos** desde tu dispositivo
- **Renombrar**, **Mover** y **Eliminar** (uno o varios elementos a la vez)

Los servidores **DLNA** son de solo lectura, así que estas acciones no están disponibles ahí.

## Controla tus transferencias

Las descargas y las subidas se ejecutan en segundo plano y aparecen en **Transferencias de archivos**, que abres desde la parte superior izquierda de la pestaña **Documentos**. Ahí puedes seguir el progreso y pausar, reanudar, reintentar, cancelar o borrar tareas. También puedes ajustar las transferencias en [Ajustes -> Red](/docs/guide/everdisk/everdisk-guide-settings) (solo Wi-Fi o Wi-Fi y datos móviles, cuántas se ejecutan a la vez y si continúan en segundo plano).

## Siguientes pasos

- [Archivos y documentos](/docs/guide/everdisk/everdisk-guide-files): gestiona todo lo que descargas.
- [Fotos, música y vídeo](/docs/guide/everdisk/everdisk-guide-media): reproduce lo que transmites.
- [Ajustes](/docs/guide/everdisk/everdisk-guide-settings): límites de conexión y opciones de transferencia.
