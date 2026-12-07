---
title: "Csatlakozás kiszolgálókhoz"
date: 2026-08-20
description: "Használja az Everdisk Eszközök fülét, hogy a hálózatán lévő többi kiszolgálóhoz csatlakozzon. Adjon hozzá és böngésszen DLNA, WebDAV, FTP, SFTP és SMB kiszolgálókat és NAS-meghajtókat, streameljen hangot és videót, töltsön le fájlokat, és hozzon létre, töltsön fel, nevezzen át, mozgasson vagy töröljön azokon a kiszolgálókon, amelyek ezt engedélyezik."
keywords: ["Everdisk Eszközök fül", "csatlakozás NAS-hoz", "DLNA kliens iPhone", "WebDAV kliens iPhone", "FTP kliens iPhone", "SFTP kliens iPhone", "SMB kliens iPhone", "csatlakozás SMB megosztáshoz", "hálózati kiszolgáló böngészése", "streamelés NAS-ról", "letöltés kiszolgálóról", "csatlakozás felhő WebDAV"]
tags: ["everdisk", "guide", "devices", "connections"]
readingTime: 9
---


Az Everdisk nem csupán egy vezeték nélküli meghajtó - egyben kliens is a hálózatán lévő többi eszközhöz. Az **Eszközök** fül lehetővé teszi, hogy **DLNA**, **WebDAV**, **FTP**, **SFTP** és **SMB** kiszolgálókhoz csatlakozzon - beleértve a Maceket, Windows PC-ket, Linux gépeket, NAS-meghajtókat és médiakiszolgálókat is -, majd böngéssze, streamelje és töltse le azok fájljait.

## Az Eszközök képernyő

Az Eszközök fül két részből áll:

- **Kapcsolatok** - a már elmentett kiszolgálói.
- **Elérhető eszközök** - azok a kiszolgálók, amelyeket az Everdisk automatikusan megtalál a helyi hálózatán.

Ha egy olyan eszközhöz szeretne csatlakozni, amelyet az Everdisk már megtalált, egyszerűen érintse meg az **Elérhető eszközök** listájában. Ha kézzel szeretne hozzáadni egy kiszolgálót, érintse meg a **plusz (+)** gombot vagy az **Új kapcsolat** lehetőséget.

## Új kapcsolat hozzáadása

Érintse meg az **Új kapcsolat** lehetőséget, és válassza ki az elérni kívánt kiszolgáló típusát:

- **DLNA / UPnP** - a legjobb választás médiakiszolgálókhoz. Streameljen videót, zenét és fotókat médiakönyvtárakból, hálózati tárolómeghajtókról, valamint DLNA-képes TV-kről és számítógépekről. A DLNA csak olvasható: böngészhet, streamelhet és letölthet, de nem tölthet fel és nem módosíthat fájlokat.
- **WebDAV** - csatlakozzon fájlkiszolgálókhoz, hálózati tárolómeghajtókhoz és WebDAV-ot támogató felhőmeghajtókhoz. Olvasás és írás, amikor a kiszolgáló engedélyezi.
- **FTP** - gyakori routereken, hálózati tárolómeghajtókon és webtárhelyeken. Az alapértelmezett port a 21 (990 a biztonságos FTPS esetén); egyéni portot is megadhat a címben, például `ftp://host:2121`. Hagyja üresen a bejelentkezési nevet és jelszót az anonim hozzáféréshez.
- **SFTP** - csatlakozzon biztonságosan SSH-n keresztül. Az alapértelmezett port a 22; szükség esetén egyéni portot használhat a címben, például `sftp://host:2222`.
- **SMB** - csatlakozzon Macekhez, Windows PC-khez, Linux kiszolgálókhoz és hálózati tárolókhoz (NAS), amelyek **SMB / CIFS** protokollon osztanak meg mappákat. Adjon meg egy `smb://server-address/share-name/` formátumú címet (példák: `smb://local-server-name/share-name/folder-path`, `smb://192.168.1.105/share-name/folder-path`, `smb://remote-server.com`). Az SMB két opcionális mezőt ad hozzá: egy **Munkacsoport** nevet, és egy **Protokollverziót**, amelyet hagyhat **Automatikus verzió** értéken, vagy kényszeríthet **SMB1**-re vagy **SMB2**-re. Ha a különleges karaktereket tartalmazó fájlok vagy mappák nem nyílnak meg, próbálja meg átváltani a verziót **SMB1**-re.

> Az Everdisk csak ezekhez a helyi hálózati és közvetlenül címzett protokollokhoz csatlakozik. Nem jelentkezik be felhőfiókokba, mint a Google Drive vagy a Dropbox. Egy felhőmeghajtó csak akkor érhető el, ha az adott szolgáltatás kínál egy **WebDAV**-címet, amelyet be tud írni.

## Adja meg a címet, és jelentkezzen be

A kapcsolatszerkesztőben töltse ki a következőket:

- **Cím (Title)** - egy barátságos név a kapcsolatnak.
- **URL / cím** - a kiszolgáló címe (minden típushoz példák jelennek meg).
- **Felhasználónév** és **Jelszó** - hagyja mindkettőt üresen, ha a kiszolgáló engedélyezi az anonim hozzáférést.

WebDAV esetén engedélyezheti az érvénytelen tanúsítványokat, ha a kiszolgálója önaláírt tanúsítványt használ. Ha egy biztonságos kiszolgáló azonossága nem ellenőrizhető, az Everdisk megerősítést kér, mielőtt megbízna benne.

Az ingyenes felhasználók legfeljebb **10** kapcsolatot menthetnek. A Premium eltávolítja a korlátot.

## Böngészés, streamelés és letöltés

Ha csatlakozott, érintse meg a kiszolgálót a megnyitásához:

- **Böngéssze** a mappákat listában vagy rácsban, rendezze őket, és nézze meg a bélyegképeket. A DLNA-kiszolgálók zenei részleteket és borítókat is megjelenítenek.
- **Streameljen** hangot és videót. A hang a minilejátszó lejátszási sorába kerül; a videó teljes képernyőn játszódik le. A tekerés streamelés közben is működik.
- **Töltsön le** fájlokat az eszközére. Válasszon ki többet egyszerre a kötegelt letöltéshez. A letöltések a **Fájlátvitelek** között jelennek meg, és a **Dokumentumok** mappájába kerülnek.
- Az **Információ** bármelyik elemnél megmutatja annak típusát, méretét, dátumát, elérési útját és médiarészleteit.

## Fájlok módosítása egy kiszolgálón

Azokon a kiszolgálókon, amelyek engedélyezik az írást - **WebDAV, FTP, SFTP és SMB** -, fájlokat is kezelhet:

- **Új mappa**
- **Fájlok feltöltése** az eszközéről
- **Átnevezés**, **Áthelyezés** és **Törlés** (egy vagy több elem egyszerre)

A **DLNA**-kiszolgálók csak olvashatók, így ezek a műveletek ott nem érhetők el.

## Kövesse nyomon az átviteleit

A letöltések és feltöltések a háttérben futnak, és a **Fájlátvitelek** között jelennek meg, amelyet a **Dokumentumok** fül bal felső részéből nyithat meg. Ott figyelheti a folyamatot, valamint szüneteltetheti, folytathatja, újrapróbálhatja, megszakíthatja vagy törölheti a feladatokat. Az átviteleket a [Beállítások → Hálózat](/docs/guide/everdisk/everdisk-guide-settings) menüben is finomhangolhatja (csak Wi-Fi vagy Wi-Fi és mobiladat, egyszerre hány fusson, és folytatódjanak-e a háttérben).

## Következő lépések

- [Fájlok és dokumentumok](/docs/guide/everdisk/everdisk-guide-files) - kezelje mindazt, amit letöltött.
- [Fotók, zene és videó](/docs/guide/everdisk/everdisk-guide-media) - játssza le, amit streamel.
- [Beállítások](/docs/guide/everdisk/everdisk-guide-settings) - kapcsolati korlátok és átviteli beállítások.
