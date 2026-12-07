---
title: "Conecta tus dispositivos"
date: 2026-08-20
description: "Instrucciones paso a paso para conectarte a tu unidad inalámbrica Everdisk: mira contenido en una smart TV por DLNA, abre tus archivos en cualquier navegador web, monta tu dispositivo como unidad de red en Finder, Windows o Linux por WebDAV o SMB (con cifrado SMB3/AES opcional), conecta apps de archivos por FTP y transfiere por cable USB a un Mac sin Wi-Fi."
keywords: ["conectarse a Everdisk", "transmitir a la TV DLNA", "abrir archivos en el navegador", "montar unidad de red Finder", "WebDAV Windows Linux", "app de archivos FTP", "transferir por cable USB Mac", "conectar iPhone al ordenador", "unidad de red iPhone"]
tags: ["everdisk", "guía", "conectar"]
readingTime: 11
---


En cuanto tocas **Iniciar** en la pantalla de [Compartir](/docs/guide/everdisk/everdisk-guide-sharing), otros dispositivos pueden conectarse a tus archivos de cinco formas distintas. Elige el método que encaje con el dispositivo que quieras usar. En todos los casos, la **dirección** exacta que necesitas aparece en la sección **Cómo conectarse** de la pantalla de Compartir.

> Ambos dispositivos tienen que estar en la **misma red Wi-Fi** o, en el caso de un Mac, conectados con un **cable USB** (consulta la última sección).

## Mirar en una TV (DLNA)

Usa esto para mostrar fotos, vídeos y música en una smart TV o un reproductor multimedia.

1. En **Ajustes -> Compartir -> Conexiones**, asegúrate de que **TV y centro multimedia** está activado (lo está de forma predeterminada).
2. En la pantalla de Compartir, toca **Iniciar**.
3. En tu TV, abre su reproductor multimedia integrado o su app de servidor multimedia (puede llamarse Media Player, SmartShare, AllShare o algo parecido).
4. Tu dispositivo aparece en la lista de servidores multimedia con su nombre (por ejemplo, "Speedy-Hare"). Selecciónalo.
5. Explora tus fotos, vídeos y música compartidos y empieza a reproducir. Las miniaturas de vista previa aparecen automáticamente.

Notas:

- DLNA no se puede proteger con contraseña, así que esta conexión queda abierta a cualquiera de la misma red Wi-Fi mientras esté activada.
- Si un vídeo no se reproduce en una TV antigua, baja la calidad del vídeo en **Ajustes -> Compartir -> Vídeos** para que Everdisk lo convierta a un formato más compatible.

## Abrir en un navegador web (HTTP)

Usa esto para pasar archivos a cualquiera que tenga un navegador web, sin instalar ninguna app.

1. En **Ajustes -> Compartir -> Conexiones**, asegúrate de que **Navegador** está activado.
2. Toca **Iniciar**.
3. En la pantalla de Compartir, copia la dirección de **Navegador** (o muestra su código QR).
4. En el otro teléfono, tablet u ordenador, abre cualquier navegador web (Safari, Chrome, Edge, Firefox) y escribe esa dirección.
5. La página se abre con tus archivos compartidos.

En el navegador, la otra persona puede:

- Cambiar entre la vista de **lista** y la de **cuadrícula** y ordenar por nombre, fecha o tamaño.
- Ver **miniaturas** reales de fotos, vídeos, PDF y carátulas de música.
- Abrir una foto en una **galería** a pantalla completa con deslizamiento, zoom con los dedos y pase de diapositivas.
- Reproducir música en un **reproductor** integrado con cola, aleatorio y repetición.
- **Descargar** cualquier archivo, o descargar una carpeta entera (o varios elementos seleccionados) como un único **Archive.zip**.
- **Subir** archivos de vuelta a tu dispositivo, solo si activaste la **Edición de archivos** (consulta [Acceso y privacidad](/docs/guide/everdisk/everdisk-guide-access)).

## Usarlo como unidad de red (WebDAV)

Usa esto para que tu dispositivo aparezca como un disco normal en un Mac, un PC con Windows o un equipo Linux, y así puedas arrastrar archivos en los dos sentidos.

**En un Mac (Finder)**

1. En **Ajustes -> Compartir -> Conexiones**, asegúrate de que **Ordenador** está activado.
2. Toca **Iniciar** y anota la dirección de **Ordenador (WebDAV)**.
3. En Finder, elige **Ir -> Conectar al servidor** (o pulsa **Cmd+K**).
4. Escribe la dirección WebDAV exactamente como aparece y haz clic en **Conectar**.
5. Introduce el usuario y la contraseña si definiste alguno; si no, conéctate como invitado.
6. Tu dispositivo se abre como cualquier otra unidad de red. Arrastra archivos hacia dentro o hacia fuera.

**En Windows**

1. Abre el **Explorador de archivos**, haz clic derecho en **Este equipo** y elige **Agregar una ubicación de red** (o asigna una unidad de red).
2. Introduce la dirección WebDAV que muestra Everdisk.
3. Introduce el usuario y la contraseña si definiste alguno.

**En Linux**

1. Abre tu gestor de archivos y elige **Conectar al servidor** (o usa `davs://` / `dav://`).
2. Introduce la dirección WebDAV que muestra Everdisk.

Que la conexión sea de solo lectura o de doble sentido depende del ajuste de **Edición de archivos**. Con él activado puedes copiar archivos en tu dispositivo y renombrarlos o eliminarlos; con él desactivado, la unidad es de solo lectura.

## Conectar por SMB (unidad de red cifrada)

SMB es una unidad de red para Mac, Windows y Linux, basada en la compartición de archivos que ya traen esos sistemas, así que tu dispositivo aparece como una unidad de red normal, y es la única conexión que puedes cifrar.

1. En **Ajustes -> Compartir -> Conexiones**, asegúrate de que **Equipo (avanzado)** (la conexión SMB) está activado.
2. Toca **Iniciar** y anota la dirección **SMB**, que tiene el aspecto de `smb://192.168.1.20:4455/Share`.
3. Conéctate desde tu ordenador:
   - **Mac:** tu dispositivo aparece por su cuenta en la **barra lateral del Finder** en **Ubicaciones** (Red): solo haz clic en él e inicia sesión. Para conectarte a mano, elige **Ir -> Conectar al servidor** (**Cmd+K**) e introduce la dirección.
   - **Windows:** abre el **Explorador de archivos**, haz clic derecho en **Este equipo** y elige **Conectar a unidad de red**, luego introduce `\\<address>\Share` usando el host y el nombre del recurso compartido de la pantalla de Compartir (o escribe la dirección `smb://` en la barra de direcciones).
   - **Linux:** en tu gestor de archivos elige **Conectar al servidor** e introduce la dirección.
4. Introduce el usuario y la contraseña si definiste alguno; si no, conéctate como invitado.
5. El recurso compartido se llama **Share**. Con **Edición de archivos** activada puedes copiar archivos en ambos sentidos; con ella desactivada es de solo lectura.

**Activa el cifrado (recomendado en Wi-Fi no confiable)**

SMB es la única conexión de Everdisk que se puede cifrar. Para proteger cada transferencia con **cifrado SMB3 (AES)**:

1. En **Ajustes -> Compartir -> Acceso**, establece un **Usuario** y una **Contraseña**: las conexiones cifradas no pueden ser anónimas.
2. En **Ajustes -> Compartir**, activa **Requerir cifrado SMB**.
3. **Detén e inicia** la compartición de nuevo para que el cambio surta efecto.

Tu cliente debe admitir SMB3: el Finder de un Mac moderno, o **Windows 10 y posteriores**. El Cifrado SMB es una función Premium.

## Conectar una app de archivos (FTP)

Usa esto con apps de gestión y transferencia de archivos que trabajan con FTP (por ejemplo, FileZilla o Cyberduck en un ordenador).

1. En **Ajustes -> Compartir -> Conexiones**, asegúrate de que **Otras apps y dispositivos** está activado.
2. Toca **Iniciar** y anota la dirección **FTP**.
3. En tu app de FTP, añade una conexión nueva con esa dirección.
4. Introduce el usuario y la contraseña si definiste alguno, o déjalos vacíos para el acceso anónimo.

## Transferir por cable USB (Mac, sin necesidad de Wi-Fi)

Usa esto cuando no haya Wi-Fi, o cuando quieras la transferencia más rápida y privada. Solo funciona con un **Mac**.

1. Conecta tu iPhone o iPad al Mac con el cable de carga habitual.
2. Si el dispositivo te lo pide, toca **Confiar en este ordenador**.
3. En Everdisk, toca **Iniciar**. Aparece un aviso de **Conexión rápida disponible** y la pantalla de Compartir muestra una dirección adicional con una insignia de **Conexión por cable** que termina en `.local`.
4. En el Mac, abre Finder -> **Ir -> Conectar al servidor** (**Cmd+K**) e introduce esa dirección `.local` (sirve tanto para la conexión de Navegador como para la de Ordenador).
5. Tu dispositivo se abre a través del cable, más rápido que por Wi-Fi, y los datos nunca pasan por el router ni por internet.

Notas:

- Usa el **nombre `.local`**, no una dirección IP (las direcciones IP solo funcionan por Wi-Fi), y nunca `localhost`.
- La conexión por cable es **solo para Mac**. Los PC con Windows y los dispositivos Android tienen que usar Wi-Fi.
- También puedes arrastrar archivos a la carpeta de Everdisk con Finder en un Mac, o con la app Dispositivos Apple (o iTunes) en Windows, mediante el uso compartido de archivos estándar de iOS.

## Siguientes pasos

- [Acceso y privacidad](/docs/guide/everdisk/everdisk-guide-access): añade una contraseña, permite subidas, bloquea un dispositivo.
- [Fotos, música y vídeo](/docs/guide/everdisk/everdisk-guide-media): comparte toda tu biblioteca y ajusta la calidad.
- [Conectarse a servidores](/docs/guide/everdisk/everdisk-guide-devices): accede a otros dispositivos desde Everdisk.
