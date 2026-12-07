---
title: "Hogyan állítson be FTP szervert iPhone-on és iPad-en fájlátvitelhez"
description: "Alakítsa iPhone-ját vagy iPad-jét FTP szerverré az Everdiskkel, és vigyen át fájlokat egy Macről, Windows PC-ről, Linuxról, Androidról, egy FTP-alkalmazásból, mint a FileZilla, vagy egy másik iPhone-ról Wi-Fi felett. Teljes beállítás, az ftp-cím és a port, vendéghozzáférés, és lépésről lépésre csatlakozás minden eszközhöz."
date: 2026-09-19
tags: ["everdisk", "ftp", "fájlátvitel", "filezilla", "cyberduck", "iphone", "ipad", "mac", "windows", "wifi"]
keywords: ["FTP szerver iPhone", "FTP szerver iPad", "hogyan állíts be FTP-t iPhone-on", "iphone ftp szerver alkalmazás", "FileZilla csatlakoztatása iPhone-hoz", "Cyberduck iPhone FTP", "fájlátvitel iPhone FTP", "ftp iphone-ról számítógépre", "ftp iphone-ról iphone-ra", "csatlakozás iPhone FTP-hez Windowsról", "ftp cím port iphone", "névtelen ftp iphone", "fájlok megosztása iphone ftp", "iphone ftp kamerához nas-hoz"]
readingTime: 9
---

{{< ls-author-byline >}}

Az FTP a fájlátvitel régi megbízható eszköze. Évtizedek óta létezik, éppen ezért annyira hasznos: szinte minden, ami képes egy szerverrel kommunikálni, érti. A kamerák, a smart TV-k, a routerek, a hálózati meghajtók, az automatizálási eszközök és minden asztali FTP-alkalmazás beszéli az FTP-t. Az [Everdisk](/products/everdisk) segítségével FTP szervert futtathat iPhone-ján vagy iPad-jén, így a telefon olyan hellyé válik, amelyhez ezek az eszközök és alkalmazások csatlakozhatnak és fájlokat mozgathatnak.

Akkor nyúljon az FTP-hez, amikor a többi lehetőség nem illik, például egy régebbi eszköznél vagy egy olyan alkalmazásnál, amely csak FTP felett tud csatlakozni. Ez az útmutató a beállítást és a Macről, Windowsról, egy FTP-alkalmazásból, Linuxról, Androidról és egy második iPhone-ról való csatlakozást ismerteti.

## Mire lesz szüksége

- Egy iPhone vagy iPad telepített [Everdiskkel](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8).
- Egy számítógép, alkalmazás vagy eszköz **ugyanazon a Wi-Fi hálózaton**.
- A fájlok, amelyeket meg szeretne osztani, az Everdisk Dokumentumok mappájában vagy az Ön által hozzáadott mappákban.

## Az FTP szerver beállítása az Everdiskben

### 1. lépés: Válassza ki, mit oszt meg, és állítsa be a hozzáférést

Nyissa meg az Everdisket, lépjen a **Megosztás** fülre, és érintse meg a **Mit szeretne megosztani** lehetőséget. A Dokumentumok mappa alapból meg van osztva. Adjon hozzá többet a **Mappa hozzáadása** és **Fájl hozzáadása** gombokkal.

Nyissa meg a **Beállítások**, majd a **Megosztás**, majd a **Hozzáférés** menüt. Kapcsolja be a **Fájlszerkesztés** lehetőséget, ha azt szeretné, hogy mások feltölthessenek, átnevezhessenek és törölhessenek, vagy kapcsolja ki, hogy csak letöltést engedélyezzen. Állítson be egy **Felhasználónevet** és **Jelszót**, ha bejelentkezést szeretne, vagy hagyja őket üresen, hogy bárki vendégként csatlakozhasson.

### 2. lépés: Kapcsolja be az FTP szervert

Lépjen a **Beállítások**, majd a **Megosztás**, majd a **Kapcsolatok** menübe, és kapcsolja be a **Más appok és eszközök** lehetőséget. Ez az FTP szerver (az FTP címkét viseli).

### 3. lépés: Indítsa el a megosztást, és jegyezze fel a címet

Térjen vissza a **Megosztás** fülre, és érintse meg az **INDÍTÁS** gombot. A **Hogyan csatlakozhat** szakasz mutatja az FTP-címet. Így néz ki:

```
ftp://192.168.1.20:2121
```

A kettőspont utáni szám a **port**, amely alapból **2121**. Az első rész az iPhone-ja Wi-Fi-címe, így az Öné más lesz. Tartsa nyitva az Everdisket a képernyőn, amíg egy eszköz csatlakozik.

## Csatlakozás egy Macről

1. Nyissa meg a **Findert**, válassza a **Go**, majd a **Connect to Server** menüpontot (vagy nyomja meg a **Command és K** billentyűket).
2. Írja be az Everdiskben megjelenő FTP-címet, például `ftp://192.168.1.20:2121`.
3. Kattintson a **Connect** gombra, majd válassza a **Guest** lehetőséget, vagy adja meg a **Felhasználónevet** és a **Jelszót**.

A Finder csatlakoztatja az FTP-megosztást, így böngészhet és fájlokat másolhat a Macjére. Vegye figyelembe, hogy a Finder az FTP-t csak olvashatóként nyitja meg. Amikor egy Macről szeretne feltölteni, használjon egy FTP-alkalmazást az alábbiak szerint.

## Csatlakozás Windowsról

1. Nyissa meg a **Fájlkezelőt**, és kattintson a fenti címsorra.
2. Írja be az Everdiskből származó FTP-címet, például `ftp://192.168.1.20:2121`, és nyomja meg az **Enter** billentyűt.
3. Adja meg a **Felhasználónevet** és a **Jelszót**, ha beállított egyet, vagy folytassa vendégként.

A megosztott fájlok megjelennek az ablakban, és átmásolhatja őket a PC-jére.

## Csatlakozás egy FTP-alkalmazással (FileZilla, Cyberduck)

Feltöltésekhez és teljes körű vezérléshez egy FTP-alkalmazás a legjobb eszköz. A **FileZilla** és a **Cyberduck** ingyenes, és Windowson, Macen és Linuxon fut.

1. Nyissa meg az alkalmazást, és hozzon létre egy új kapcsolatot.
2. Állítsa be a **Host** mezőt az iPhone-ja Wi-Fi-címére, a **Port** mezőt pedig **2121**-re.
3. A bejelentkezéshez adja meg a **Felhasználónevet** és a **Jelszót**, vagy válassza az **Anonymous** lehetőséget, ha nem állított be egyet.
4. Csatlakozzon, és húzzon fájlokat mindkét irányba (a feltöltésekhez be kell kapcsolni a Fájlszerkesztést).

## Csatlakozás Linuxról

1. Nyissa meg a fájlkezelőjét, és válassza a **Connect to Server** vagy az **Other Locations** lehetőséget.
2. Adja meg a címet, például `ftp://192.168.1.20:2121`.
3. Csatlakozzon vendégként vagy a bejelentkezési adataival.

Bármely Linux FTP-klienst is használhat a terminálból, ugyanarra a hosztra és a 2121-es portra irányítva.

## Csatlakozás Androidról

Az Androidon nincs rendszerszintű FTP-böngésző, ezért használjon egy alkalmazást:

1. Telepítsen egy FTP-klienst, mint az **AndFTP**, az **FTPCafe**, vagy egy FTP-támogatással rendelkező fájlkezelőt, mint a **Solid Explorer**.
2. Adjon hozzá egy kapcsolatot a hoszttal, a **2121-es porttal**, és a bejelentkezési adataival vagy az Anonymous lehetőséggel.
3. Böngésszen és vigyen át fájlokat.

## Csatlakozás egy másik iPhone-ról vagy iPad-ről

Az iOS Fájlok appja nem tartalmaz FTP-klienst, ezért használja ezek egyikét a második készüléken:

- **Az Everdisk saját Eszközök füle.** Nyissa meg az Everdisket, lépjen az **Eszközök** fülre, érintse meg az **Új kapcsolat** lehetőséget, válassza az **FTP** lehetőséget, és adja meg a címet, például `ftp://192.168.1.20:2121`. Ez a legegyszerűbb út.
- **Egy dedikált FTP-alkalmazás** iOS-re, ugyanazzal a hoszttal, a 2121-es porttal és a bejelentkezéssel.

## Csatlakozás más eszközökhöz: kamerák, TV-k, routerek és NAS

Itt ragyog az FTP. Sok eszközben van beépített FTP-kliens, amely fájlokat tud küldeni vagy lekérni:

- **A kamerák**, amelyek FTP felett töltenek fel fényképeket, egyenesen az iPhone-jára küldhetik őket.
- **A smart TV-k, routerek, NAS-dobozok és automatizálási eszközök**, amelyek támogatják az FTP-t, ugyanígy csatlakozhatnak.

Irányítsa őket az iPhone-ja Wi-Fi-címére, a **2121**-es portra és a bejelentkezési adataira (vagy az Anonymous lehetőségre), az Everdiskben megjelenő cím segítségével.

## Csak olvasható vagy olvasható és írható

A **Fájlszerkesztés** kapcsoló a Beállítások, Megosztás, Hozzáférés menüben szabályozza ezt. A bekapcsolt állapot engedi a feltöltést, átnevezést és törlést. A kikapcsolt állapot azt jelenti, hogy mások csak letölthetnek. Válassza a csak olvasható módot, amikor fájlokat ad ki, és nem szeretné, hogy bármit módosítsanak a telefonján.

## Valós helyzetek, ahogy az emberek ezt használják

- **A FileZilla csatlakoztatása az iPhone-jához** és egy csomó fájl egyszerre való feltöltése a telefonra.
- **Egy régi alkalmazás vagy eszköz, amely csak FTP-t beszél**, elérheti a fájljait, amikor semmi más nem csatlakozik.
- **Fényképek fogadása egy kamerából**, amely FTP felett tölt fel.
- **Fájlok áthelyezése egy iPhone és egy iPad között** az Everdisk Eszközök fülével a fogadó készüléken.

## Néhány tipp

- Tartsa nyitva az Everdisket, amíg egy eszköz csatlakozik, mivel az iOS egy idő után szünetelteti a háttéralkalmazásokat.
- Egy Macről való feltöltéshez használja a FileZillát vagy a Cyberduckot a Finder helyett, mert a Finder az FTP-t csak olvashatóként nyitja meg.
- Hagyja a bejelentkezést üresen a legszélesebb kompatibilitáshoz, majd csatlakozzon Anonymous módon, amelyet a legtöbb FTP-kliens kínál.
- Az FTP nem titkosítja a forgalmát. Nem megbízható hálózaton használja inkább az [SMB szervert titkosítással](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/).

## Gyakran ismételt kérdések

{{% ls-details title="Mi az iPhone-om FTP-címe és portja?" closed="true" %}}
Miután elindítja a megosztást, az Everdisk mutatja a címet a Megosztás képernyőn. Így néz ki: ftp://192.168.1.20:2121. A 2121 az a port, amelyet az Everdisk az FTP-hez használ, az első rész pedig az iPhone-ja Wi-Fi-címe, így az Öné más lesz.
{{% /ls-details %}}

{{% ls-details title="Hogyan csatlakoztatom a FileZillát vagy a Cyberduckot az iPhone-omhoz?" closed="true" %}}
Nyissa meg az alkalmazást, és hozzon létre egy új kapcsolatot. Állítsa be a Host mezőt az iPhone-ja Wi-Fi-címére, a Port mezőt pedig 2121-re. Adja meg a Felhasználónevet és a Jelszót, vagy válassza az Anonymous lehetőséget, ha nem állított be egyet az Everdiskben. Csatlakozzon, és mindkét irányba húzhat fájlokat, amikor a Fájlszerkesztés be van kapcsolva.
{{% /ls-details %}}

{{% ls-details title="Csatlakozhatok az iPhone-om FTP-jéhez Windowsról?" closed="true" %}}
Igen. Nyissa meg a Fájlkezelőt, kattintson a címsorra, írja be az Everdiskből származó FTP-címet (például ftp://192.168.1.20:2121), és nyomja meg az Enter billentyűt. Adja meg a bejelentkezési adatait, ha beállított egyet, vagy folytassa vendégként. Feltöltésekhez és több vezérléshez használjon inkább egy FTP-alkalmazást, mint a FileZilla.
{{% /ls-details %}}

{{% ls-details title="Kell bejelentkezés az FTP-hez?" closed="true" %}}
Nem, a bejelentkezés opcionális. Hagyja a Felhasználónevet és a Jelszót üresen a Beállítások, Megosztás, Hozzáférés menüben, és csatlakozzon Anonymous módon, amelyet a legtöbb FTP-kliens kínál. Állítson be egy bejelentkezést, ha azt szeretné, hogy a kapcsolódók először bejelentkezzenek.
{{% /ls-details %}}

{{% ls-details title="Miért csak letölteni tudok, feltölteni nem FTP felett?" closed="true" %}}
Két gyakori ok van. Először, a Fájlszerkesztés kapcsolónak a Beállítások, Megosztás, Hozzáférés menüben bekapcsolva kell lennie a feltöltések, átnevezések és törlések engedélyezéséhez. Másodszor, a Mac Finder az FTP-t csak olvashatóként nyitja meg, ezért használjon egy FTP-alkalmazást, mint a FileZilla vagy a Cyberduck, amikor fel szeretne tölteni.
{{% /ls-details %}}

{{% ls-details title="Használhatok FTP-t két iPhone között?" closed="true" %}}
Igen. Indítsa el az FTP szervert az első iPhone-on. A másodikon nyissa meg az Everdisket, lépjen az Eszközök fülre, érintse meg az Új kapcsolat lehetőséget, válassza az FTP lehetőséget, és adja meg az első telefonon megjelenő címet. Egy dedikált FTP-alkalmazás iOS-re szintén működik, mivel az iOS Fájlok appja nem tartalmaz FTP-klienst.
{{% /ls-details %}}

{{% ls-details title="Biztonságos az FTP?" closed="true" %}}
A sima FTP nem titkosítja a forgalmát, ezért kezelje olyan hálózatokhoz való eszközként, amelyekben megbízik, mint az otthoni Wi-Fi-je. Olyan hálózaton, amelyet nem Ön felügyel, használja az SMB szervert bekapcsolt SMB-titkosítás megkövetelése lehetőséggel, amely minden átvitelt véd.
{{% /ls-details %}}

{{% ls-details title="Mely eszközök csatlakozhatnak FTP felett?" closed="true" %}}
Szinte minden FTP-klienssel rendelkező eszköz. Ide tartoznak a Mac, Windows és Linux számítógépek, az FTP-alkalmazások, mint a FileZilla és a Cyberduck, az Android fájlkezelők, és a hardverek, mint a kamerák, smart TV-k, routerek, NAS-dobozok és automatizálási eszközök. Ez a széles körű elérhetőség a fő ok az FTP választására.
{{% /ls-details %}}

{{% ls-details title="Miért szakadt meg az FTP kapcsolatom?" closed="true" %}}
Az iPhone-ja a szerver, és az iOS szünetelteti a túl sokáig a háttérben maradó alkalmazásokat. Tartsa az Everdisket a képernyőn, amíg egy eszköz csatlakozik, és csatlakoztassa a töltőhöz a hosszú átvitelekhez. Győződjön meg arról is, hogy mindkét eszköz még mindig ugyanazon a Wi-Fi hálózaton van.
{{% /ls-details %}}

{{% ls-details title="Ingyenes az Everdisk?" closed="true" %}}
Igen, az Everdisk ingyenesen letölthető, és az FTP szerver benne van. Egy opcionális egyszeri Premium vásárlás olyan extrákat ad hozzá, mint az egyéni portok és a fénykép- és videóátalakítás. Az FTP-t fizetés nélkül beállíthatja, és átvihet fájlokat.
{{% /ls-details %}}

Készen áll kipróbálni? [Töltse le az Everdisket az App Store-ból](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8), és pár perc alatt csatlakoztassa az első FTP-klienst. Kérdése vagy visszajelzése van? Írjon nekünk a **support@everappz.com** címre.
