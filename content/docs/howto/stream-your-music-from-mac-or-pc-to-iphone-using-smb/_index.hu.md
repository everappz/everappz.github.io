---
title: "Zenéje streamelése Macről vagy PC-ről iPhone-ra SMB használatával"
description: "Ismerje meg, hogyan streamelheti zenegyűjteményét Macről vagy Windows PC-ről iPhone-ra vagy iPadre az Evermusic és az SMB protokoll segítségével. Egyszerű lépésről lépésre útmutató a csatlakozáshoz és a zene élvezetéhez szinkronizálás nélkül."
date: 2016-05-29
readingTime: 3
tags: ["cloud", "streaming", "computer", "mp3", "file", "downloader", "manager", "pc", "mac", "sharing", "windows", "smb"]
keywords: ["zene streamelése Macről iPhone-ra", "SMB audio streaming iOS", "Evermusic SMB beállítás", "PC zene csatlakoztatása iPhone", "Mac zene megosztás iOS", "SMB Windows fájl streaming", "Evermusic PC mappa hozzáférés"]
---

{{< ls-author-byline >}}


**Röviden:** Használja az Evermusic alkalmazást iPhone-hoz vagy iPadhez, hogy zenét streameljen a Macéről vagy Windows PC-jéről a helyi hálózatán keresztül SMB használatával. Nincs szinkronizálás, nincs másolás -- csak engedélyezze a fájlmegosztást a számítógépén, csatlakozzon az alkalmazásban, és játssza le. A beállítás kevesebb mint 5 percet vesz igénybe.

Elmerül a zene tengerében a MAC-én vagy PC-jén, és gondtalanul szeretné élvezni az iPhone-ján vagy iPadjén? Ne keressen tovább, mint az Evermusic. Az Evermusic segítségével hihetetlenül egyszerű csatlakoztatni a számítógépét az SMB protokoll használatával, és streamelni kedvenc dalait anélkül, hogy aggódnia kellene az extra tárhely foglalása vagy a szinkronizálási problémák miatt. Íme egy lépésről lépésre útmutató a kezdéshez:

## 1. lépés: SMB protokoll engedélyezése a számítógépén

![Evermusic - SMB támogatás - Mac megosztási képernyő](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_4c8f67e6cad0498080909244213f84af~mv2.png)

### Ha MAC-et használ

- Nyissa meg a Rendszerbeállítások -> Megosztás menüt.
- Engedélyezze a Fájlmegosztás szolgáltatást.
- A "Megosztott mappák" részben adja hozzá a zenei mappáját, válasszon egy felhasználót, és állítsa be a jogosultsági szinteket (Olvasás és írás vagy Csak olvasás).
- A nagyobb kényelem érdekében választhatja a "Mindenki: Csak olvasás" lehetőséget a zenei mappához, így könnyen hozzáférhető lesz az Evermusic-ban.
- Ne felejtse el megjegyezni a számítógépe URL-jét (smb://192.168.xx.xx) a következő lépésekhez.

![Evermusic - SMB támogatás - Fájlmegosztás képernyő](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_32c05fd0930a4ec28256afe40c0ba8a5~mv2.png)

- Érintse meg a "Beállítások" gombot, és engedélyezze a "Fájlok és mappák megosztása SMB használatával" opciót.
- Engedélyezze a "Windows fájlmegosztás" opciót az elérhető fiókokhoz.

![Evermusic - SMB támogatás - Fájlok és mappák megosztása képernyő](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_26acaa067aae40788465c1698b0458dc~mv2.png)

### Ha Windows PC-t használ

![Evermusic - SMB támogatás - Fájlok megosztása Windowson](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_c503c5d0d1f44daeb14d5a4cadfe9ac2~mv2.png)

- Kattintson jobb gombbal a zenei mappájára.
- Válassza a "Tulajdonságok" lehetőséget.
- Nyissa meg a "Megosztás" fület.
- Kattintson a "Megosztás..." gombra.
- Válassza ki azokat a személyeket, akikkel meg szeretné osztani, és állítsa be jogosultsági szintjeiket.
- A MAC-hez hasonlóan választhatja a "Mindenki: Olvasás" lehetőséget a kiválasztott zenei mappához.
- Kattintson a "Kész" gombra a beállítások mentéséhez.

![Evermusic - SMB támogatás - Megosztott mappa Windowson](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_350e2dca694b41bcade8f455acc4e481~mv2.png)

## 2. lépés: Számítógépe automatikus hozzáadása

- Most nyissa meg az Evermusic-ot, és lépjen a "Kapcsolatok" fülre ("Hálózat", ha régebbi alkalmazásverziót használ).
- Ha látja a számítógépét, miután a "Helyi hálózat" részben megérintette az "Elérhető eszközök" elemet ("Elérhető megosztások", ha régebbi alkalmazásverziót használ), és az előző lépésben a "Mindenki: Csak olvasás" lehetőséget választotta, egyszerűen érintse meg a számítógépét, és automatikusan csatlakozik.
- Ha ez nem történik meg, manuálisan is hozzáadhatja a számítógépét.

![Evermusic - SMB támogatás - Fiók csatlakoztatása képernyő](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_b1a1b89d7756458c952957fc2dd05582~mv2.jpg)

## 3. lépés: Számítógépe manuális hozzáadása

- Érintse meg a "Felhőtárhely csatlakoztatása" gombot ("Fiók hozzáadása", ha régebbi alkalmazásverziót használ)
- Válassza az "SMB" lehetőséget az elérhető szerverek listájából a következő képernyőn.
- Az "SMB" beállítások képernyőn:
  - Adja meg a szerver URL-jét a megosztott mappa elérési útjával. Megadhatja a szerver nevét vagy a szerver IP-címét. Például:
  
    ```
    smb://ameleshko.local/Music/
    smb://192.168.0.102/Music/
    smb://192.168.0.102/
    ```
  
  - Adja meg a felhasználónevét és jelszavát, vagy hagyja üresen ezeket a mezőket, ha az előző lépésben a "Mindenki: Csak olvasás" lehetőséget választotta.
  - A "WORKGROUP" mező opcionális, és akkor kell használni, ha Active Directory tartománya van.

![Evermusic - SMB támogatás - Hitelesítő adatok megadása képernyő](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_9e043c2fa28d4932a7e7fb7e01df6923~mv2.jpg)

Miután csatlakoztatta az SMB fiókját, megjelenik a "Felhőtárhely" ("Fiókok") részben. Nyissa meg a csatlakoztatott fiókot megérintésével, navigáljon a zenei mappához, és érintse meg bármelyik hangfájlt a lejátszó elindításához.

![Evermusic - SMB támogatás - Csatlakoztatott mappa megnyitása képernyő](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_d517e0d9a8ae4d5d973f0b42e396dc71~mv2.jpg)

Élvezze zenegyűjteményét zökkenőmentesen iPhone-ján vagy iPadjén az Evermusic segítségével.

![Evermusic - SMB támogatás - Hanglejátszó képernyő](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/21260c_fa2058e0ed9d48e0921b7229e5747f02~mv2.jpg)

## 4. lépés: SMB2 megkerülő megoldás

Ha problémákat tapasztal a mappák böngészésével vagy a speciális karaktereket (például ü, ö, é) tartalmazó fájlok lejátszásával, ez az SMB2 protokollhoz kapcsolódhat. Aktívan dolgozunk a probléma megoldásán.

Ideiglenes megoldásként próbálja meg engedélyezni az SMB 1-et a szerverén és az alkalmazás beállításaiban. Alternatívaként csatlakozhat az SMB szerveréhez a rendszer fájlmegnyitó menüjén keresztül. Így teheti meg:

1. Navigáljon a "Helyi fájlok" részhez.
2. Görgessen le az "Az eszközön található fájlok" részhez, és érintse meg a "Fájlok megnyitása..." vagy "Mappák megnyitása..." lehetőséget.
3. Keresse meg a szerverét, és válassza ki a szükséges fájlokat vagy mappákat.
4. Érintse meg a "Megnyitás" gombot a választás megerősítéséhez.

## 5. lépés: WebDAV megkerülő megoldás

Ezenkívül megpróbálhat csatlakozni a NAS-ához WebDAV vagy DLNA protokollokkal, ha támogatottak.

Ezeket a lépéseket követve megkerülheti a fájlnevekben lévő speciális karakterekkel kapcsolatos problémákat, és továbbra is élvezheti médiafájljait.

U.i. Hangfájlokat is átvihet a MAC/PC-jéről az iPhone-jára az iTunes fájlmegosztás segítségével, és lejátszhat helyi hangfájlokat. Tudjon meg többet erről a funkcióról útmutatónkban: [Hogyan játssza le az iTunes fájlokat iPhone-on](/docs/howto/how-to-play-local-itunes-files-on-my-iphone).

## Gyakran ismételt kérdések

{{% ls-details title="Streamelhetek zenét a PC-mről az iPhone-omra iTunes nélkül?" closed="true" %}}
Igen. Az Evermusic SMB-n keresztül csatlakozik a PC-jéhez a helyi Wi-Fi hálózatán. Nincs szükség iTunes-ra. Csak engedélyezze a fájlmegosztást a PC-jén, és csatlakozzon az alkalmazásban.
{{% /ls-details %}}

{{% ls-details title="Az SMB streaming mobiladatot használ?" closed="true" %}}
Nem. Az SMB a helyi Wi-Fi hálózatán keresztül működik. Nincs szükség internetkapcsolatra vagy mobiladatra.
{{% /ls-details %}}

{{% ls-details title="Milyen hangformátumokat támogat az Evermusic SMB-n keresztül?" closed="true" %}}
Az Evermusic támogatja az MP3, FLAC, AAC, WAV, AIFF, OGG, WMA, ALAC és más általános hangformátumokat. A fájlok közvetlenül az SMB megosztásról játszódnak le.
{{% /ls-details %}}

{{% ls-details title="Streamelhetek zenét NAS-ról az iPhone-omra?" closed="true" %}}
Igen. Ha a NAS-a támogatja az SMB-t (a legtöbb igen, beleértve a Synology, QNAP és WD My Cloud eszközöket), ugyanezekkel a lépésekkel csatlakozhat hozzá.
{{% /ls-details %}}

{{% ls-details title="Be kell kapcsolva hagynom a számítógépemet streamelés közben?" closed="true" %}}
Igen. Mivel az Evermusic közvetlenül a számítógépéről streameli a fájlokat, annak bekapcsolva és ugyanahhoz a hálózathoz csatlakozva kell lennie, mint az iPhone-ja.
{{% /ls-details %}}

{{% ls-details title="Van fájlméret-korlát az SMB streamelésnél?" closed="true" %}}
Nem. Az Evermusic bármilyen méretű fájlt streamel SMB-n keresztül. A nagy veszteségmentes fájlok (FLAC, WAV) probléma nélkül működnek.
{{% /ls-details %}}
