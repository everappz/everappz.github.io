---
title: "Hogyan csatlakoztassa a NAS tárolót WebDAV segítségével és hallgasson zenét iPhone-on vagy Macen"
date: 2024-07-28
description: "Ismerje meg, hogyan konfigurálhatja a WebDAV-ot Synology NAS-án, és hogyan streamelhet zenét iPhone-ra vagy Macre az Evermusic vagy a Flacbox segítségével. Kövesse lépésről lépésre szóló útmutatónkat."
keywords: ["nas csatlakoztatás", "webdav synology", "zene streamelés nas", "evermusic webdav", "flacbox webdav", "webdav iphone", "webdav mac"]
tags: ["zene", "streamelés", "tárolás", "nas", "csatlakoztatás", "webdav"]
readingTime: 2
---

{{< ls-author-byline >}}


**Röviden:** Telepítse és engedélyezze a WebDAV-ot Synology NAS-án, konfigurálja a megosztott mappa jogosultságait, majd csatlakozzon az Evermusic vagy Flacbox alkalmazásból a NAS IP-címe és a WebDAV port (alapértelmezett 5005/5006) használatával. Teljes zenei könyvtárát streamelheti és kezelheti anélkül, hogy fájlokat másolna az eszközére.

Fedezze fel, hogyan csatlakoztathatja NAS tárolóját WebDAV segítségével, és hogyan streamelheti könnyedén zenei könyvtárát iPhone-ra vagy Macre. A WebDAV (Web-based Distributed Authoring and Versioning) egy protokoll, amely lehetővé teszi fájlok kezelését és megosztását az interneten keresztül. A WebDAV beállításával NAS-án hozzáférhet zenei gyűjteményéhez és streamelheti azt, biztosítva, hogy kedvenc dalai mindig kéznél legyenek.

Ebben az útmutatóban megmutatjuk, hogyan állíthat be WebDAV kapcsolatot az egyik legnépszerűbb NAS szerveren, a Synology NAS-on. Kövesse egyszerű lépéseinket a WebDAV konfigurálásához Synology NAS-án, és böngészheti, streamelheti és kezelheti zenei könyvtárát közvetlenül iPhone-ról vagy Macről.

## 1. lépés: WebDAV telepítése a Synology NAS-ra

1. Jelentkezzen be Synology NAS-ára, és nyissa meg a **Csomagközpontot**.
2. Keressen rá a "webdav" kifejezésre, és telepítse a WebDAV csomagot, ha még nincs telepítve. Nyissa meg a WebDAV szervert a konfiguráláshoz.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_1d6c299738f34ab6bf6444d0180d7a17~mv2.png" alt="WebDAV telepítése a Synologyra" width="600" >}}

## 2. lépés: WebDAV szerver konfigurálása

1. A WebDAV beállítások oldalán jelölje be a **HTTP engedélyezése**, **HTTPS engedélyezése**, **Anonim WebDAV engedélyezése** és **DavDepthInfinity engedélyezése** jelölőnégyzeteket.
2. Kattintson az **Alkalmaz** gombra a módosítások mentéséhez. Jegyezze fel a HTTP és HTTPS kapcsolatok portszámait, amelyek alapértelmezés szerint 5005 és 5006.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_61268a79aab046fdb50bf0e24495958b~mv2.png" alt="WebDAV beállítások konfigurálása" width="600" >}}

## 3. lépés: Megosztott mappa jogosultságainak konfigurálása

1. Nyissa meg a **Vezérlőpultot**, és lépjen a **Megosztott mappa** részhez.
2. Válassza ki a **Zene** mappát, és kattintson a **Szerkesztés** gombra.
3. A **Jogosultságok** fülön konfigurálja a jogosultságokat. Engedélyezze a vendég hozzáférést Csak olvasás jogosultsággal, ha csak zenét szeretne hallgatni, vagy Olvasás/Írás jogosultsággal, ha fájlokat kell módosítania. Mentse a módosításokat.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_599ebfa896164704ba4497524286ea58~mv2.png" alt="Megosztott mappa jogosultságai" width="600" >}}

## 4. lépés: Synology NAS IP-címének megkeresése

1. Nyissa meg a **Vezérlőpultot**, és lépjen a **Hálózati interfész** fülre, vagy látogasson el webböngészőben a [find.synology.com](http://find.synology.com) oldalra.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_51839801a6f44035b08b3a4b7d33f142~mv2.png" alt="NAS IP-cím megkeresése" width="600" >}}

2. Jegyezze fel a Synology NAS IP-címét (pl. 192.168.18.137).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_5bfb1db8e04d4eddb8ff5238f8b214da~mv2.png" alt="Synology NAS IP-cím" width="600" >}}

## 5. lépés: Csatlakozás a Synology NAS-hoz Evermusic/Flacbox segítségével

1. Nyissa meg az Evermusic vagy Flacbox alkalmazást, és lépjen a **Kapcsolatok** fülre.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_d2dedf2cc0614bbe818f89e9d165411c~mv2.png" alt="Kapcsolatok fül az Evermusicban" width="600" >}}

2. Automatikus csatlakozáshoz érintse meg az **Elérhető eszközök** elemet a **Helyi hálózat** részben, keresse meg a Synology NAS-t, és érintse meg a csatlakozáshoz.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_7536b0b169674a9199784da275b1cf6b~mv2.png" alt="Elérhető eszközök listája" width="600" >}}

3. Manuális csatlakozáshoz válassza a **Felhőtárhely csatlakoztatása** lehetőséget, majd a **WebDAV** opciót. Adja meg a szerver címét a következő formátumban: PROTOCOL_NAME://IP_ADDRESS:PORT_NUMBER (pl. [https://192.168.18.137:5006](https://192.168.18.137:5006)).

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_45ecc52850874ca18d7be50d086365fc~mv2.png" alt="Manuális WebDAV konfiguráció" width="600" >}}

4. Vendég hozzáféréshez hagyja üresen a bejelentkezési és jelszó mezőket, vagy adja meg Synology hitelesítő adatait. Érintse meg a **Bejelentkezés** gombot.

## 6. lépés: Navigálás és zenelejátszás

1. A csatlakozás után a szerver megjelenik a **Felhőtárhely** részben.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_2cadbe057eed4e0eba098b767014de29~mv2.png" alt="Csatlakoztatott eszközök az Evermusicban" width="600" >}}

2. Navigáljon a **Zene** mappához, és érintse meg bármelyik hangfájlt a lejátszás indításához.

{{< figure src="/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac/21260c_7a9da6bb9cef4585a7cc76839283d3a5~mv2.png" alt="Zene mappa böngészése" width="600" >}}

## 7. lépés: Csatlakoztatott felhőmappa hozzáadása a zenei könyvtárhoz

1. Nyissa meg a **Könyvtár** részt az alkalmazásban.
2. Érintse meg a **További műveletek** gombot, válassza a **Fájlok hozzáadása** lehetőséget, majd a **Kapcsolatok** opciót.
3. Válassza ki a csatlakoztatott NAS szervert, majd a **Zene** mappát. Érintse meg a **Kész** gombot.
4. Az alkalmazás átvizsgálja a zene mappát, és hozzáadja a támogatott hangfájlokat a zenei könyvtárhoz. A metaadatok betöltődnek, és számai album, előadó és műfaj szerint csoportosítva jelennek meg.

## Összefoglalás

Ezeket a lépéseket követve könnyedén beállíthat egy WebDAV kapcsolatot Synology NAS-án, és streamelheti zenei könyvtárát iPhone-ra vagy Macre az Evermusic vagy Flacbox segítségével. Élvezze a zökkenőmentes hozzáférést kedvenc dalaihoz bármikor.

## GYIK

{{% ls-details title="Mely NAS eszközök támogatják a WebDAV-ot?" closed="true" %}}
A legtöbb népszerű NAS márka támogatja a WebDAV-ot, beleértve a Synology, QNAP, TrueNAS és Western Digital márkákat. A WebDAV beállítási utasításokért nézze meg NAS-a gyártójának dokumentációját.
{{% /ls-details %}}

{{% ls-details title="Mi a különbség a WebDAV és az SMB között a NAS zenestreameléshez?" closed="true" %}}
A WebDAV HTTP/HTTPS-en keresztül működik, és jobban alkalmas az interneten keresztüli távoli hozzáférésre. Az SMB általában gyorsabb helyi hálózatokon. Az Evermusic és a Flacbox mindkét protokollt támogatja, tehát válasszon aszerint, hogy helyi vagy távoli hozzáférésre van szüksége.
{{% /ls-details %}}

{{% ls-details title="Szükségem van felhasználónévre és jelszóra a WebDAV-hoz a Synologyn?" closed="true" %}}
Nem, ha engedélyezi az anonim WebDAV hozzáférést, és konfigurálta a vendég jogosultságokat a megosztott mappán. A jobb biztonság érdekében használhatja Synology hitelesítő adatait.
{{% /ls-details %}}

{{% ls-details title="Streamelhetek FLAC-ot és más nagy felbontású formátumokat NAS-ról WebDAV-on keresztül?" closed="true" %}}
Igen. Mind az Evermusic, mind a Flacbox támogatja a FLAC, ALAC, WAV, DSD és más nagy felbontású formátumokat NAS tárolóról WebDAV-on keresztüli streamelés esetén.
{{% /ls-details %}}

{{% ls-details title="Miért nem találja az alkalmazás a NAS-omat az Elérhető eszközökben?" closed="true" %}}
Győződjön meg róla, hogy az iPhone/Mac és a NAS ugyanazon a Wi-Fi hálózaton van. Ha az automatikus felderítés nem működik, használja a manuális csatlakozás opciót, és adja meg közvetlenül a NAS IP-címét és a WebDAV portot.
{{% /ls-details %}}
