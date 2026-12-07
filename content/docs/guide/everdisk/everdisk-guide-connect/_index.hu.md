---
title: "Eszközei csatlakoztatása"
date: 2026-08-20
description: "Lépésről lépésre utasítások az Everdisk vezeték nélküli meghajtóhoz való csatlakozáshoz: nézzen tartalmat okostévén DLNA-n keresztül, nyissa meg fájljait bármelyik webböngészőben, csatlakoztassa eszközét hálózati meghajtóként a Finderben, a Windowsban vagy a Linuxon WebDAV-on vagy SMB-n keresztül (választható SMB3/AES titkosítással), csatlakoztasson fájlalkalmazásokat FTP-n keresztül, és vigyen át adatot USB-kábelen egy Macre Wi-Fi nélkül."
keywords: ["csatlakozás Everdiskhez", "streamelés TV-re DLNA", "fájlok megnyitása böngészőben", "hálózati meghajtó csatlakoztatása Finder", "WebDAV Windows Linux", "FTP fájlalkalmazás", "USB-kábeles átvitel Mac", "iPhone csatlakoztatása számítógéphez", "hálózati meghajtó iPhone"]
tags: ["everdisk", "guide", "connect"]
readingTime: 11
---


Miután megérinti az **INDÍTÁS** gombot a [Megosztás](/docs/guide/everdisk/everdisk-guide-sharing) képernyőn, a többi eszköz öt különböző módon csatlakozhat az Ön fájljaihoz. Válassza azt a módszert, amely megfelel a használni kívánt eszköznek. Minden esetben a szükséges pontos **címet** a Megosztás képernyő **Hogyan csatlakozhat** szakaszában találja.

> Mindkét eszköznek **ugyanazon a Wi-Fi hálózaton** kell lennie - vagy Mac esetén **USB-kábellel** csatlakoztatva (lásd az utolsó szakaszt).

## Tartalom nézése TV-n (DLNA)

Ezt akkor használja, ha fotókat, videókat és zenét szeretne megjeleníteni egy okostévén vagy médialejátszón.

1. A **Beállítások → Megosztás → Kapcsolatok** menüben győződjön meg róla, hogy a **TV és médiaközpont** be van kapcsolva (alapértelmezés szerint be van).
2. A Megosztás képernyőn érintse meg az **INDÍTÁS** gombot.
3. A TV-n nyissa meg a beépített médialejátszót vagy médiakiszolgáló-alkalmazást (ennek neve lehet Media Player, SmartShare, AllShare vagy hasonló).
4. Az eszköze a nevével (például "Speedy-Hare") jelenik meg a médiakiszolgálók listájában. Válassza ki.
5. Böngésszen a megosztott fotói, videói és zenéi között, és indítsa el a lejátszást. Az előnézeti bélyegképek automatikusan megjelennek.

Megjegyzések:

- A DLNA nem védhető jelszóval, így ez a kapcsolat mindenki számára nyitva áll ugyanazon a Wi-Fi hálózaton, amíg be van kapcsolva.
- Ha egy videó nem játszható le egy régebbi TV-n, csökkentse a videó minőségét a **Beállítások → Megosztás → Videók** menüben, hogy az Everdisk kompatibilisebb formátumba alakítsa.

## Megnyitás webböngészőben (HTTP)

Ezt akkor használja, ha bárkinek át szeretne adni fájlokat, akinek van webböngészője - nincs telepítendő alkalmazás.

1. A **Beállítások → Megosztás → Kapcsolatok** menüben győződjön meg róla, hogy a **Böngésző** be van kapcsolva.
2. Érintse meg az **INDÍTÁS** gombot.
3. A Megosztás képernyőn másolja ki a **Böngésző** címet (vagy jelenítse meg a QR-kódját).
4. A másik telefonon, tableten vagy számítógépen nyisson meg bármilyen webböngészőt (Safari, Chrome, Edge, Firefox), és írja be azt a címet.
5. Megnyílik az oldal a megosztott fájljaival.

A böngészőben a másik fél a következőket teheti:

- Válthat a **lista** és a **rács** nézet között, és rendezhet név, dátum vagy méret szerint.
- Valódi **bélyegképeket** láthat fotókhoz, videókhoz, PDF-ekhez és zenei borítókhoz.
- Megnyithat egy fotót teljes képernyős **galériában** húzással, csippentéses nagyítással és diavetítéssel.
- Zenét játszhat le egy beépített **lejátszóban** lejátszási sorral, keveréssel és ismétléssel.
- **Letöltés** - letölthet bármelyik fájlt, vagy letölthet egy egész mappát (vagy több kiválasztott elemet) egyetlen **Archive.zip** fájlként.
- **Feltölthet** fájlokat vissza az Ön eszközére - de csak akkor, ha bekapcsolta a **Fájlszerkesztés** funkciót (lásd [Hozzáférés és adatvédelem](/docs/guide/everdisk/everdisk-guide-access)).

## Használat hálózati meghajtóként (WebDAV)

Ezt akkor használja, ha azt szeretné, hogy eszköze megszokott lemezként jelenjen meg egy Macen, Windows PC-n vagy Linux gépen, így mindkét irányban áthúzhatja a fájlokat.

**Macen (Finder)**

1. A **Beállítások → Megosztás → Kapcsolatok** menüben győződjön meg róla, hogy a **Számítógép** be van kapcsolva.
2. Érintse meg az **INDÍTÁS** gombot, és jegyezze meg a **Számítógép (WebDAV)** címet.
3. A Finderben válassza a **Ugrás → Csatlakozás kiszolgálóhoz** lehetőséget (vagy nyomja meg a **⌘K** billentyűkombinációt).
4. Írja be a WebDAV-címet pontosan úgy, ahogy megjelenik, majd kattintson a **Csatlakozás** gombra.
5. Adja meg a bejelentkezési nevet és jelszót, ha beállított ilyet, egyébként csatlakozzon vendégként.
6. Az eszköze megnyílik, mint bármely más hálózati meghajtó. Húzzon be vagy ki fájlokat.

**Windowson**

1. Nyissa meg a **Fájlkezelőt**, kattintson jobb gombbal az **Ez a gép** elemre, és válassza a **Hálózati hely hozzáadása** lehetőséget (vagy csatlakoztasson egy hálózati meghajtót).
2. Adja meg az Everdiskben megjelenített WebDAV-címet.
3. Adja meg a bejelentkezési nevet és jelszót, ha beállított ilyet.

**Linuxon**

1. Nyissa meg a fájlkezelőjét, és válassza a **Csatlakozás kiszolgálóhoz** lehetőséget (vagy használja a `davs://` / `dav://` előtagot).
2. Adja meg az Everdiskben megjelenített WebDAV-címet.

Az, hogy a kapcsolat csak olvasható vagy kétirányú, a **Fájlszerkesztés** beállítástól függ. Bekapcsolva fájlokat másolhat az eszközére, valamint átnevezheti és törölheti azokat; kikapcsolva a meghajtó csak olvasható.

## Csatlakozás SMB-n keresztül (titkosított hálózati meghajtó)

Az SMB egy hálózati meghajtó Machez, Windowshoz és Linuxhoz, az ezekben a rendszerekben már meglévő fájlmegosztásra építve, így az eszköze megszokott hálózati meghajtóként jelenik meg - és ez az egyetlen kapcsolat, amelyet titkosíthat.

1. A **Beállítások → Megosztás → Kapcsolatok** menüben győződjön meg róla, hogy a **Számítógép (speciális)** (az SMB kapcsolat) be van kapcsolva.
2. Érintse meg az **INDÍTÁS** gombot, és jegyezze meg az **SMB** címet, amely így néz ki: `smb://192.168.1.20:4455/Share`.
3. Csatlakozzon a számítógépéről:
   - **Mac:** az eszköze magától megjelenik a **Finder oldalsávjában** a **Helyek** (Hálózat) alatt - egyszerűen kattintson rá, és jelentkezzen be. Ha inkább kézzel szeretne csatlakozni, válassza a **Ugrás → Csatlakozás kiszolgálóhoz** (**⌘K**) lehetőséget, és adja meg a címet.
   - **Windows:** nyissa meg a **Fájlkezelőt**, kattintson jobb gombbal az **Ez a gép** elemre, és válassza a **Hálózati meghajtó csatlakoztatása** lehetőséget, majd adja meg a `\\<address>\Share` értéket a Megosztás képernyőn látható gazdagép- és megosztásnévvel (vagy írja be az `smb://` címet a címsorba).
   - **Linux:** a fájlkezelőjében válassza a **Csatlakozás kiszolgálóhoz** lehetőséget, és adja meg a címet.
4. Adja meg a bejelentkezési nevet és jelszót, ha beállított ilyet, egyébként csatlakozzon vendégként.
5. A megosztás neve **Share**. A **Fájlszerkesztés** bekapcsolásával mindkét irányba másolhat fájlokat; kikapcsolva csak olvasható.

**Kapcsolja be a titkosítást (ajánlott megbízhatatlan Wi-Fi-n)**

Az SMB az egyetlen Everdisk kapcsolat, amely titkosítható. Ahhoz, hogy minden átvitelt **SMB3-titkosítással (AES)** védjen:

1. A **Beállítások → Megosztás → Hozzáférés** menüben állítson be egy **Felhasználónevet** és **Jelszót** - a titkosított kapcsolatok nem lehetnek névtelenek.
2. A **Beállítások → Megosztás** menüben kapcsolja be az **SMB-titkosítás megkövetelése** lehetőséget.
3. **Állítsa le, majd indítsa újra** a megosztást, hogy a változtatás életbe lépjen.

Az Ön kliensének támogatnia kell az SMB3-at - a Finder egy modern Macen, vagy a **Windows 10 és újabb**. Az SMB-titkosítás Premium funkció.

## Fájlalkalmazás csatlakoztatása (FTP)

Ezt azokhoz a fájlkezelő és átviteli alkalmazásokhoz használja, amelyek FTP-t használnak (például a FileZilla vagy a Cyberduck egy számítógépen).

1. A **Beállítások → Megosztás → Kapcsolatok** menüben győződjön meg róla, hogy a **Más appok és eszközök** be van kapcsolva.
2. Érintse meg az **INDÍTÁS** gombot, és jegyezze meg az **FTP**-címet.
3. Az FTP-alkalmazásában adjon hozzá egy új kapcsolatot ezzel a címmel.
4. Adja meg a bejelentkezési nevet és jelszót, ha beállított ilyet, vagy hagyja üresen az anonim hozzáféréshez.

## Adatátvitel USB-kábelen (Mac, Wi-Fi nem szükséges)

Ezt akkor használja, ha nincs Wi-Fi, vagy ha a leggyorsabb és legbiztonságosabb átvitelt szeretné. Csak **Mac**kel működik.

1. Csatlakoztassa iPhone-ját vagy iPadjét a Machez a szokásos töltőkábellel.
2. Ha az eszköz rákérdez, érintse meg a **Megbízom ebben a számítógépben** lehetőséget.
3. Az Everdiskben érintse meg az **INDÍTÁS** gombot. Megjelenik egy **Gyors kapcsolat elérhető** üzenet, és a Megosztás képernyő egy további címet mutat **Kábeles kapcsolat** jelzéssel, amely `.local` végződésű.
4. A Macen nyissa meg a Findert → **Ugrás → Csatlakozás kiszolgálóhoz** (**⌘K**), és adja meg azt a `.local` címet (ez működik mind a Böngésző, mind a Számítógép kapcsolathoz).
5. Az eszköze megnyílik a kábelen keresztül - gyorsabban, mint Wi-Fi-n, és az adat soha nem érinti a routert vagy az internetet.

Megjegyzések:

- A **`.local` nevet** használja, ne IP-címet (az IP-címek csak Wi-Fi-n keresztül működnek), és soha ne a `localhost`-ot.
- A kábeles út **csak Machez** működik. A Windows PC-knek és Android-eszközöknek Wi-Fi-t kell használniuk.
- Fájlokat az Everdisk mappájába is behúzhat a Finder segítségével egy Macen, vagy az Apple Devices alkalmazással (illetve az iTunes-szal) Windowson, a szabványos iOS fájlmegosztáson keresztül.

## Következő lépések

- [Hozzáférés és adatvédelem](/docs/guide/everdisk/everdisk-guide-access) - adjon hozzá jelszót, engedélyezze a feltöltéseket, tiltson le egy eszközt.
- [Fotók, zene és videó](/docs/guide/everdisk/everdisk-guide-media) - ossza meg teljes gyűjteményét, és állítsa be a minőséget.
- [Csatlakozás kiszolgálókhoz](/docs/guide/everdisk/everdisk-guide-devices) - érje el a többi eszközt az Everdiskből.
