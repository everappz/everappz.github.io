---
title: "Acceso y privacidad"
date: 2026-08-20
description: "Mantén seguro lo que compartes con Everdisk: protege el acceso con un usuario y contraseña, cifra la conexión SMB con SMB3 (AES), controla si los dispositivos conectados pueden subir, renombrar y eliminar con la Edición de archivos, bloquea dispositivos desconocidos, elige entre papelera y eliminación permanente y entiende por qué todo se queda en tu red local."
keywords: ["protección con contraseña Everdisk", "cifrado SMB", "cifrado SMB3 AES", "interruptor de edición de archivos", "bloquear dispositivo", "dispositivos bloqueados", "eliminar archivos permanentemente", "solo red local", "compartir archivos de forma privada", "DLNA sin contraseña", "seguridad de red"]
tags: ["everdisk", "guía", "acceso", "privacidad", "seguridad"]
readingTime: 8
---


Everdisk mantiene tus archivos en tu propia red y te da controles sencillos sobre quién puede acceder a ellos y qué puede hacer. Encontrarás estos controles en **Ajustes -> Compartir -> Acceso**, más algunos ajustes relacionados en el gestor de archivos.

## Protege el acceso con un usuario y contraseña

De forma predeterminada, cualquiera de la misma red que tenga tu dirección puede abrir tus archivos compartidos. Para exigir un inicio de sesión:

1. Ve a **Ajustes -> Compartir -> Acceso**.
2. Introduce un **Usuario** y una **Contraseña**.
3. Ahora las conexiones de **Navegador (HTTP)**, **Ordenador (WebDAV)**, **Equipo (avanzado) (SMB)** y **Otras apps y dispositivos (FTP)** piden esos datos antes de mostrar tus archivos.

Deja ambos campos vacíos para el acceso abierto. Tu contraseña se guarda de forma segura en el Llavero del dispositivo.

> **DLNA siempre está abierto.** La conexión de TV y centro multimedia (DLNA) no se puede proteger con contraseña, así que, una vez activada, cualquier dispositivo de la misma red Wi-Fi puede explorar tu contenido compartido. Desactívala si solo quieres conexiones protegidas, y comparte únicamente en redes de confianza.

## Cifra la conexión SMB (SMB3 / AES)

Un usuario y una contraseña controlan **quién** puede conectarse, pero los datos en sí siguen viajando sin cifrar en la mayoría de las conexiones. **SMB es la única conexión que Everdisk puede cifrar**, lo que codifica cada transferencia para que nadie más en la misma red pueda leerla.

Para activarlo:

1. Establece un **Usuario** y una **Contraseña** como arriba: las conexiones cifradas no pueden ser anónimas.
2. Ve a **Ajustes -> Compartir** y activa **Requerir cifrado SMB**.
3. **Detén e inicia** la compartición de nuevo para que el cambio surta efecto.

Entonces cada transferencia SMB queda protegida con **cifrado SMB3 (AES)**. El dispositivo que se conecta debe admitir SMB3: el Finder de un Mac moderno, o **Windows 10 y posteriores**. Es una gran opción en una Wi-Fi en la que no confías del todo. El Cifrado SMB es una función Premium.

## Permitir o bloquear la edición (Edición de archivos)

El interruptor de **Edición de archivos** controla si los dispositivos conectados solo pueden ver tus archivos o también cambiarlos.

- **Activado** (el valor predeterminado): los dispositivos conectados pueden **subir, renombrar y eliminar** tus archivos compartidos, así que tu dispositivo funciona como una unidad de red de doble sentido real.
- **Desactivado**: tus archivos compartidos son de **solo lectura**. Los demás pueden verlos y descargarlos, pero no pueden añadir ni cambiar nada.

Al activarlo aparece una breve advertencia, porque permite que otras personas modifiquen tus archivos. Lleva una insignia de **Importante** mientras está activado.

## Bloquear un dispositivo

Si ves un dispositivo que no reconoces:

1. En la pantalla de Compartir, búscalo en **Quién está conectado**.
2. Toca su botón de más acciones y elige **Bloquear este dispositivo**.

Los dispositivos bloqueados aparecen en **Ajustes -> Compartir -> Acceso -> Dispositivos bloqueados**, donde puedes **desbloquear** uno o **Desbloquear todos los dispositivos**. El bloqueo sigue al dispositivo aunque cambie su dirección de red (para las conexiones de Navegador, Ordenador y TV).

## Papelera frente a eliminación permanente

Cuando se elimina un archivo (tú en el gestor de archivos, o un dispositivo conectado), normalmente va a una **papelera** recuperable para que puedas recuperarlo.

Si prefieres que los archivos se quiten de inmediato sin posibilidad de recuperación, activa **Eliminar archivos permanentemente** en **Ajustes -> Gestor de archivos -> Eliminando archivos**. Está desactivado de forma predeterminada. **Afecta al gestor de archivos del dispositivo** y a **las eliminaciones hechas por la red**; no cambia cómo gestionan la eliminación la biblioteca de Fotos ni la de Música del sistema.

## Todo se queda en local

Everdisk comparte solo por tu **red local**: nada se sube a internet y no hay ninguna cuenta en la nube de por medio. Vale la pena tener en cuenta algunas cosas:

- Everdisk necesita el permiso de **Red local** de iOS para que los dispositivos cercanos puedan encontrarla. Si ese permiso está desactivado, un aviso explica cómo volver a activarlo en la app de Ajustes de iOS.
- Para lograr la máxima privacidad, comparte solo mientras estás en una red Wi-Fi **de casa o privada** de confianza, y ten cuidado en el Wi-Fi público. Un usuario y contraseña ayudan, pero no sustituyen a una red de confianza.
- La **opción más privada de todas es un cable USB a un Mac**: los datos van directamente por el cable y nunca pasan por el router ni por internet. Consulta [Conecta tus dispositivos](/docs/guide/everdisk/everdisk-guide-connect).

## Siguientes pasos

- [Compartir](/docs/guide/everdisk/everdisk-guide-sharing): elige qué compartir y empieza a compartir.
- [Ajustes](/docs/guide/everdisk/everdisk-guide-settings): todos los ajustes de Acceso y del gestor de archivos en un solo lugar.
