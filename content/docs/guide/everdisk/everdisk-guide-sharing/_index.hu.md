---
title: "Megosztás"
date: 2026-08-20
description: "Ismerje meg, hogyan működik a megosztás az Everdiskben: érintse meg az INDÍTÁS gombot, hogy vezeték nélküli meghajtóvá alakítsa iPhone-ját vagy iPadjét, válassza ki, mit oszt meg (fájlokat, mappákat, fotókat és zenét), futtassa az öt kiszolgálót (DLNA, HTTP, WebDAV, SMB, FTP), titkosítsa az SMB kapcsolatot SMB3-mal (AES), olvassa le a csatlakozási címeket, nézze meg, ki csatlakozott, és tartsa folyamatosan a megosztást Wi-Fi-n vagy USB-kábelen keresztül."
keywords: ["Everdisk megosztás", "vezeték nélküli meghajtó iPhone", "megosztás indítása", "fájlok megosztása iPhone", "fotók megosztása hálózaton", "DLNA HTTP WebDAV FTP", "mit osszak meg", "hogyan csatlakozzak", "tartsa nyitva az alkalmazást", "megosztás Wi-Fi-n vagy USB-kábelen"]
tags: ["everdisk", "guide", "sharing"]
readingTime: 9
---


A **Megosztás** fül az Everdisk szíve. Itt alakítja vezeték nélküli meghajtóvá iPhone-ját vagy iPadjét, itt választja ki pontosan, mit szeretne megosztani, és itt kapja meg a címeket, amelyekkel a többi eszköz csatlakozik. Ez az első fül, amit az alkalmazás megnyitásakor lát.

## A megosztás elindítása és leállítása

A Megosztás képernyő közepén egy nagy, kerek gomb található.

- Érintse meg az **INDÍTÁS** gombot, hogy az összes engedélyezett kiszolgálót egyszerre online állapotba hozza. A gombon előbb az **INDÍTÁS…**, majd a megosztás elindulása után a **LEÁLLÍTÁS** felirat jelenik meg.
- Érintse meg a **LEÁLLÍTÁS** gombot, hogy mindent újra offline állapotba hozzon. A csatlakozott eszközök kapcsolata megszakad.

Amíg a megosztás fut, az Ön által kiválasztott fájlok, fotók és zenék elérhetők az azonos hálózaton lévő bármely eszközről, amely az alábbi öt módszer valamelyikével csatlakozik.

> A megosztás csak addig működik, amíg az alkalmazás nyitva van. Nézze meg a **Az app nyitva tartása** részt a lap vége felé, hogy megtudja, miért van így, és hogyan tarthatja folyamatban a nagy adatátviteleket.

## Válassza ki, mit oszt meg

Mielőtt elindítaná, érintse meg a **Mit szeretne megosztani** fejlécet, hogy megnyissa a három csoportot. Ezek bármilyen keverékét megoszthatja, de legalább egy dolgot ki kell választania, mielőtt a megosztás elindulhat.

**Fájlok és mappák**

- Az alkalmazás saját **Dokumentumok** mappája alapértelmezés szerint meg van osztva. Ha szeretné, leállíthatja a megosztását.
- Érintse meg a **Mappa hozzáadása** gombot, hogy megosszon egy mappát az eszköze bármely részéről, vagy a **Fájl hozzáadása** gombot egyes fájlok megosztásához.
- Minden megosztott elemhez tartozik egy **Információ** és egy **Megosztás leállítása** gomb.

**Fényképek és videók**

- Kapcsolja be a **Hozzáférés a teljes fényképkönyvtárhoz** lehetőséget a teljes fotó- és videógyűjteménye megosztásához, vagy
- érintse meg a **Fényképek hozzáadása** gombot, hogy egyesével válassza ki, mely fotókat és videókat szeretné megosztani.

**Zene**

- Kapcsolja be a **Hozzáférés a teljes zenei könyvtárhoz** lehetőséget a teljes zenegyűjteménye megosztásához, vagy
- érintse meg a **Számok hozzáadása** gombot, hogy csak a kiválasztott dalokat ossza meg.
- A védett (DRM) számokat, illetve a csak a felhőben tárolt számokat nem lehet megosztani.

Ha úgy próbálja elindítani, hogy semmit sem választott ki, az Everdisk egy **Nincs mit megosztani** üzenetet jelenít meg. Ha megosztás közben módosítja, mit oszt meg, **állítsa le, majd indítsa újra** a megosztást a változtatás érvényesítéséhez.

## Az öt kiszolgáló

Az Everdisk ugyanazt a tartalmat egyszerre ötféleképpen osztja meg. Mindegyik más-más típusú eszközhöz készült, és mindegyik ki- vagy bekapcsolható a **Beállítások → Megosztás → Kapcsolatok** menüben. Alapértelmezés szerint mind az öt be van kapcsolva.

- **TV és médiaközpont (DLNA)** - okostévékhez és médialejátszókhoz. Ezek maguktól felfedezik az eszközét, és megjelenítik a fotóit, videóit és zenéit, előnézeti bélyegképekkel.
- **Böngésző (HTTP)** - bármilyen telefonhoz, tablethez vagy számítógéphez. A másik fél egy webböngészőben megnyit egy hivatkozást, hogy böngéssze és letöltse a fájljait. Semmit sem kell telepíteni.
- **Számítógép (WebDAV)** - egy Machez, Windows PC-hez vagy Linux géphez. Az eszköze megszokott hálózati meghajtóként jelenik meg, így mindkét irányban áthúzhatja a fájlokat.
- **Számítógép (speciális) (SMB)** - hálózati meghajtó Machez, Windowshoz és Linuxhoz. Macen magától megjelenik a Finder oldalsávjában; Windowson a Fájlkezelőben nyissa meg egy `smb://` címmel. Ez az egyetlen kapcsolat, amelyet **titkosíthat**, SMB3-titkosítással (AES).
- **Más alkalmazások és eszközök (FTP)** - azoknak a fájlalkalmazásoknak és haladó felhasználóknak, akik FTP-t használnak.

Az egyes típusokhoz tartozó lépésről lépésre haladó csatlakozási útmutatóért lásd az [Eszközei csatlakoztatása](/docs/guide/everdisk/everdisk-guide-connect) oldalt.

## Hogyan csatlakozhat és a csatlakozási címek

Miután megérintette az INDÍTÁS gombot, a **Hogyan csatlakozhat** szakasz minden aktív kiszolgálóhoz megjelenít egy kártyát a pontos **címmel**, amelyet a másik eszközön be kell írnia. Minden cím könnyen másolható - érintse meg a másoláshoz, használja a **Megosztás** gombot az elküldéséhez, vagy érintse meg az **info (ⓘ)** gombot a részletes, protokollonkénti utasításokért.

- A DLNA-kártya egy eszközleíró címet mutat, amely `/device-desc.xml` végződésű, azoknak a lejátszóknak, amelyek ezt kérik.
- Amikor az eszköze kábellel csatlakozik egy Machez, egy további cím jelenik meg **Kábeles kapcsolat** jelzéssel, amely az eszköze `.local` nevét használja.

A címet **QR-kódként** is megnyithatja, így egy másik eszköz kamerája egyből rá tud ugrani.

## Ki csatlakozott

A **Ki csatlakozott** szakasz valós időben listázza az Önhöz jelenleg kapcsolódó eszközöket. Érintse meg a további műveletek gombot bármelyik eszköz mellett, és válassza az **Eszköz letiltása** lehetőséget, ha nem ismeri fel. A blokkolt eszközöket a [Hozzáférés és adatvédelem](/docs/guide/everdisk/everdisk-guide-access) oldalon kezelheti.

## Az eszköz neve és avatarja

Minden eszköznek van egy barátságos neve (például "Speedy-Hare") és egy színes avatarja. Ezt a nevet mutatja egy TV, számítógép vagy más alkalmazás az Ön eszközéről a hálózaton, így könnyű felismerni. A nevet és az avatart ingyen újragenerálhatja, vagy Premiummal egyéni nevet, ikont vagy fotóavatart állíthat be. Lásd a [Beállítások](/docs/guide/everdisk/everdisk-guide-settings) oldalt.

## Megosztás Wi-Fi-n vagy USB-kábelen

A megosztás két helyzetben futhat:

- **Wi-Fi-n keresztül** - az Ön eszköze és a többi eszköz ugyanazon a Wi-Fi hálózaton van.
- **USB-kábelen keresztül** - az eszköze kábellel csatlakozik egy **Machez**, még akkor is, ha egyáltalán nincs Wi-Fi. Ez gyorsabb a Wi-Fi-nél, és működik repülőn, szállodában vagy zárt hálózaton is.

Ha sem Wi-Fi, sem kábel nem áll rendelkezésre, az **INDÍTÁS** gomb inaktív lesz, és egy **Nincs Wi-Fi kapcsolat** üzenet jelenik meg. Ha a kapcsolat megszakad megosztás közben, az Everdisk automatikusan leállítja a megosztást, és értesíti erről. Érintse meg az info gombot bármelyik ilyen üzeneten a teljes magyarázatért.

## Az app nyitva tartása

Mivel iPhone-ja vagy iPadje a kiszolgáló szerepét tölti be, **a megosztás csak addig működik, amíg az Everdisk nyitva van a képernyőn**. Ha bezárja az alkalmazást vagy hosszabb időre lezárja az eszközt, a rendszer felfüggesztheti az alkalmazást, és a megosztás leáll.

Nagy adatátvitelekhez:

- Tartsa az Everdisket nyitva és előtérben.
- Csatlakoztassa az eszközét a töltőhöz.
- Az adatátvitel idejére állítsa az **Automatikus zárolás** beállítást **Soha** értékre az iOS Beállítások alkalmazásban.

Bekapcsolhatja az **Értesítés a lekapcsolódás előtt** lehetőséget (a Beállítások → Megosztás menüben), így az Everdisk emlékezteti, hogy nyissa meg újra az alkalmazást, mielőtt a rendszer felfüggeszti. Érintse meg az info gombot a **Az app nyitva tartása** bannerén a további részletekért.

## Következő lépések

- [Eszközei csatlakoztatása](/docs/guide/everdisk/everdisk-guide-connect) - csatlakoztasson egy TV-t, számítógépet, böngészőt, telefont vagy USB-kábelt.
- [Hozzáférés és adatvédelem](/docs/guide/everdisk/everdisk-guide-access) - adjon hozzá jelszót, és szabályozza a szerkesztést.
- [Beállítások](/docs/guide/everdisk/everdisk-guide-settings) - kapcsolja be vagy ki a kiszolgálókat, és hangolja a minőséget.
