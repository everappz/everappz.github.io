---
title: "Hogyan állítson be WebDAV szervert iPhone-on és iPad-en fájleléréshez és megosztáshoz"
description: "Alakítsa iPhone-ját vagy iPad-jét WebDAV szerverré az Everdiskkel, és csatlakoztassa hálózati meghajtóként a Mac Finderben, a Windows Fájlkezelőben, Linuxon, Androidon vagy egy másik iPhone-on Wi-Fi felett. Teljes beállítás, a WebDAV-cím és a port, és lépésről lépésre csatlakozás minden eszközhöz."
date: 2026-09-19
tags: ["everdisk", "webdav", "hálózati meghajtó", "fájlmegosztás", "iphone", "ipad", "mac", "windows", "linux", "wifi"]
keywords: ["WebDAV szerver iPhone", "WebDAV szerver iPad", "hogyan állítson be WebDAV-ot iPhone-on", "iphone csatlakoztatása hálózati meghajtóként", "iPhone WebDAV csatlakozás Mac Finder", "WebDAV Windows Fájlkezelő iPhone", "iphone hálózati meghajtó Windows", "WebDAV Linux iPhone", "iPhone fájlok elérése számítógépről", "webdav iphone-ról iphone-ra", "fájlok megosztása iPhone WebDAV", "hálózati meghajtó csatlakoztatása iphone", "fájlátvitel iphone webdav", "webdav cím port iphone"]
readingTime: 9
---

{{< ls-author-byline >}}

A WebDAV egy mappát olyan hálózati meghajtóvá alakít, amelyet egy számítógép meg tud nyitni a normál fájlkezelőjében. Ugyanazon a webprotokollon fut, amelyet a böngészője használ, ezért jól utazik Mac, Windows és Linux között speciális illesztőprogramok nélkül. Az [Everdisk](/products/everdisk) segítségével WebDAV szervert futtathat iPhone-ján vagy iPad-jén, így a telefon meghajtóként jelenik meg, amelyet böngészhet, amelyről másolhat, és amelyre másolhat szinte bármelyik számítógépről.

A WebDAV a legjobb választás, amikor a Windows is szóba jön, mert a Windows Fájlkezelő tisztán csatlakozik hozzá. Ez az útmutató a beállítást és a Macről, Windowsról, Linuxról, Androidról és egy második iPhone-ról való csatlakozást ismerteti.

## Mire lesz szüksége

- Egy iPhone vagy iPad telepített [Everdiskkel](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8).
- Egy számítógép vagy másik eszköz **ugyanazon a Wi-Fi hálózaton**.
- A fájlok, amelyeket meg szeretne osztani, az Everdisk Dokumentumok mappájában vagy az Ön által hozzáadott mappákban.

## A WebDAV szerver beállítása az Everdiskben

### 1. lépés: Válassza ki, mit oszt meg, és állítsa be a hozzáférést

Nyissa meg az Everdisket, lépjen a **Megosztás** fülre, és érintse meg a **Mit szeretne megosztani** lehetőséget. A Dokumentumok mappa alapból meg van osztva. Adjon hozzá többet a **Mappa hozzáadása** és **Fájl hozzáadása** gombokkal.

Nyissa meg a **Beállítások**, majd a **Megosztás**, majd a **Hozzáférés** menüt. Kapcsolja be a **Fájlszerkesztés** lehetőséget, ha azt szeretné, hogy a csatlakozó számítógépek fájlokat másolhassanak a telefonjára, valamint átnevezhessenek vagy törölhessenek, vagy kapcsolja ki egy csak olvasható meghajtóhoz. Állítson be itt egy **Felhasználónevet** és **Jelszót**, ha bejelentkezést szeretne, vagy hagyja őket üresen a vendéghozzáféréshez.

### 2. lépés: Kapcsolja be a WebDAV szervert

Lépjen a **Beállítások**, majd a **Megosztás**, majd a **Kapcsolatok** menübe, és kapcsolja be a **Számítógép** lehetőséget. Ez a WebDAV szerver (a WebDAV címkét viseli).

### 3. lépés: Indítsa el a megosztást, és jegyezze fel a címet

Térjen vissza a **Megosztás** fülre, és érintse meg az **INDÍTÁS** gombot. A **Hogyan csatlakozhat** szakasz mutatja a WebDAV-címet. Így néz ki:

```
http://192.168.1.20:8080
```

A kettőspont utáni szám a **port**, amely alapból **8080**. Az első rész az iPhone-ja Wi-Fi-címe, így az Öné más lesz. Tartsa nyitva az Everdisket a képernyőn, amíg egy eszköz csatlakozik.

## Csatlakozás egy Macről

1. Nyissa meg a **Findert**, válassza a **Go**, majd a **Connect to Server** menüpontot (vagy nyomja meg a **Command és K** billentyűket).
2. Írja be az Everdiskben megjelenő WebDAV-címet, például `http://192.168.1.20:8080`.
3. Kattintson a **Connect** gombra, majd válassza a **Guest** lehetőséget, vagy adja meg **Felhasználónevét** és **Jelszavát**.

Az iPhone-ja megnyílik egy Finder-ablakban, és normál mappaként viselkedik. Másoljon fájlokat mindkét irányba, ha a Fájlszerkesztés be van kapcsolva.

## Csatlakozás Windowsról

A Windowsban van beépített WebDAV-kliens, így ez a Fájlkezelőből működik.

1. Nyissa meg a **Fájlkezelőt**, kattintson jobb gombbal az **Ez a gép** elemre az oldalsávban, és válassza a **Hálózati hely hozzáadása** lehetőséget (a **Hálózati meghajtó csatlakoztatása** lehetőséget is használhatja).
2. Amikor a cím után kérdez, írja be ugyanazt a WebDAV-címet az Everdiskből, például `http://192.168.1.20:8080`, majd kattintson a **Tovább** gombra.
3. Adja meg **Felhasználónevét** és **Jelszavát**, ha beállított ilyet.

A készülék ekkor megjelenik az Ez a gép alatt hálózati helyként, amelyet megnyithat, és amelyről fájlokat másolhat. Ha a Windows először nem hajlandó csatlakozni, győződjön meg róla, hogy a **WebClient** szolgáltatás fut (keresse meg a Szolgáltatásokat a Start menüben, keresse meg a WebClientet, és állítsa indításra), majd próbálja újra.

## Csatlakozás Linuxról

1. Nyissa meg a fájlkezelőjét, és válassza a **Connect to Server** vagy az **Other Locations** lehetőséget.
2. Adja meg a címet WebDAV-előtaggal, például `dav://192.168.1.20:8080` (a `davs://` előtagot csak akkor használja, ha beállított TLS-t).
3. Csatlakozzon vendégként, vagy adja meg bejelentkezési adatait.

## Csatlakozás Androidról

Az Androidon nincs rendszerszintű WebDAV-böngésző, ezért használjon egy azt támogató fájlkezelőt:

1. Telepítsen egy alkalmazást, mint a **Solid Explorer** vagy a **CX File Explorer**.
2. Adjon hozzá egy új **WebDAV** kapcsolatot.
3. Adja meg a hosztot és a **8080-as portot**, válassza a `http` sémát, és adja meg bejelentkezési adatait, ha beállított ilyet.

## Csatlakozás egy másik iPhone-ról vagy iPad-ről

Az iOS Fájlok appja nem tartalmaz WebDAV-klienst, ezért használja ezek egyikét:

- **Az Everdisk saját Eszközök füle.** A második készüléken nyissa meg az Everdisket, lépjen az **Eszközök** fülre, érintse meg az **Új kapcsolat** lehetőséget, válassza a **WebDAV** lehetőséget, és adja meg a címet, például `http://192.168.1.20:8080`. Ez a legegyszerűbb út és semmi extra nem kell hozzá.
- **Egy WebDAV-alkalmazás**, mint a Documents by Readdle, amely ugyanazzal a címmel és bejelentkezéssel hozzá tud adni egy WebDAV-kapcsolatot.

## Inkább egy gyors linket szeretne meghajtó helyett?

Ha csak gyorsan meg szeretne fogni egy fájlt, és egyáltalán nem szeretne meghajtót csatlakoztatni, kapcsolja be a **Böngésző** kapcsolatot a Beállítások, Megosztás, Kapcsolatok menüben. Az Everdisk ekkor ad egy webcímet, amelyet bármely eszköz bármely böngészőjében megnyithat a fájljai böngészéséhez és letöltéséhez. Ez a leggyorsabb módszer egy fájl átadására egy Windows PC-nek, egy Chromebooknak vagy egy barát telefonjának.

## Csak olvasható vagy olvasható és írható

A **Fájlszerkesztés** kapcsoló a Beállítások, Megosztás, Hozzáférés menüben dönti el ezt. A bekapcsolt állapot azt jelenti, hogy a csatlakozó számítógépek feltölthetnek, átnevezhetnek és törölhetnek. A kikapcsolt állapot azt jelenti, hogy a meghajtó csak olvasható, így mások megtekinthetik és lemásolhatják a fájljait, de nem módosíthatják őket.

## Valós helyzetek, ahogy az emberek ezt használják

- **Fájlok másolása az iPhone-jára egy Windows PC-ről** úgy, hogy hálózati helyként csatlakoztatja, és áthúzza őket.
- **Fényképek és dokumentumok áthelyezése egy laptopra** a már ismert fájlkezelővel, kábel és iTunes nélkül.
- **Egy dokumentum helyben szerkesztése** a Macjéről, közvetlenül a telefonról megnyitva és visszamentve.
- **Egy mappa áthelyezése egy iPhone és egy iPad között** az Everdisk Eszközök fülével a fogadó készüléken.

## Néhány tipp

- Tartsa nyitva az Everdisket, amíg egy eszköz csatlakozik. A telefon hosszú időre való lezárása szüneteltetheti az alkalmazást.
- Windowson, ha a kapcsolat sikertelen, indítsa el a WebClient szolgáltatást, és próbálja újra a címet.
- A WebDAV és az SMB egyaránt hálózati meghajtóként csatlakozik. Használja a WebDAV-ot, amikor Windows is szerepel, és az [SMB](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/) szervert, amikor Finder-sebességet és titkosítást szeretne.
- A leggyorsabb átvitelekhez tartsa a fénykép- és videóminőséget Eredetin a Beállításokban.

## Gyakran ismételt kérdések

{{% ls-details title="Mi az iPhone-om WebDAV-címe és portja?" closed="true" %}}
Miután elindítja a megosztást, az Everdisk mutatja a címet a Megosztás képernyőn. Így néz ki: http://192.168.1.20:8080. A 8080 az a port, amelyet az Everdisk a WebDAV-hoz használ, az első rész pedig az iPhone-ja Wi-Fi-címe, így az Öné más lesz.
{{% /ls-details %}}

{{% ls-details title="Hogyan csatlakozom az iPhone-om WebDAV-jához Windowsról?" closed="true" %}}
Nyissa meg a Fájlkezelőt, kattintson jobb gombbal az Ez a gép elemre, és válassza a Hálózati hely hozzáadása vagy a Hálózati meghajtó csatlakoztatása lehetőséget. Adja meg az Everdiskből származó WebDAV-címet, például http://192.168.1.20:8080, majd adja meg bejelentkezési adatait, ha beállított ilyet. Ha a Windows nem hajlandó csatlakozni, győződjön meg róla, hogy a WebClient szolgáltatás fut (keresse meg a Szolgáltatásokat, keresse meg a WebClientet, indítsa el), és próbálja újra.
{{% /ls-details %}}

{{% ls-details title="Használhatok WebDAV-ot két iPhone között?" closed="true" %}}
Igen, de az iOS Fájlok appjának nincs WebDAV-kliense, ezért használja az Everdisket a második készüléken. Nyissa meg az Eszközök fület, érintse meg az Új kapcsolat lehetőséget, válassza a WebDAV lehetőséget, és adja meg az első telefonon megjelenő címet. Egy WebDAV-alkalmazás, mint a Documents by Readdle, szintén működik.
{{% /ls-details %}}

{{% ls-details title="Kell jelszó a WebDAV-hoz?" closed="true" %}}
Nem, a bejelentkezés opcionális. Hagyja a Felhasználónevet és a Jelszót üresen a Beállítások, Megosztás, Hozzáférés menüben a vendéghozzáféréshez, vagy állítsa be őket, ha azt szeretné, hogy a kapcsolatok bejelentkezzenek.
{{% /ls-details %}}

{{% ls-details title="Módosíthatják mások a fájljaimat WebDAV felett?" closed="true" %}}
Csak ha Ön megengedi. A Fájlszerkesztés kapcsoló a Beállítások, Megosztás, Hozzáférés menüben szabályozza ezt. A bekapcsolt állapot engedi a csatlakozó eszközöknek a feltöltést, átnevezést és törlést. A kikapcsolt állapot csak olvashatóvá teszi a meghajtót, így mások megtekinthetik és lemásolhatják, de nem módosíthatnak semmit.
{{% /ls-details %}}

{{% ls-details title="WebDAV vagy SMB, mi a különbség?" closed="true" %}}
Mindkettő hálózati meghajtóként csatlakoztatja az iPhone-ját. A WebDAV a webprotokollon fut és tisztán csatlakozik a Windows Fájlkezelőből, ami a fő erőssége. Az SMB a natív fájlmegosztás Macen, Linuxon és NAS-eszközökön, általában gyorsabb egy Macen, és ez az egyetlen Everdisk-kapcsolat, amely titkosítani tudja az átviteleket. Az Everdisk mindkettőt egyszerre futtatja.
{{% /ls-details %}}

{{% ls-details title="Miért szakad meg a WebDAV meghajtóm?" closed="true" %}}
Az iPhone-ja a szerver, és az iOS szünetelteti a túl sokáig a háttérben maradó alkalmazásokat. Tartsa az Everdisket a képernyőn, amíg egy eszköz csatlakozik, és csatlakoztassa a töltőhöz a hosszú átvitelekhez. Győződjön meg arról is, hogy mindkét eszköz még mindig ugyanazon a Wi-Fi hálózaton van.
{{% /ls-details %}}

{{% ls-details title="Csatlakozhatok WebDAV felett Wi-Fi nélkül?" closed="true" %}}
Igen, ha az iPhone-ját egy Machez csatlakoztatja egy kábellel. Az Everdisk ekkor mutat egy extra kábeles kapcsolat címet, amelyet a csatlakoztatott Mac megnyithat a Finderben, ami Wi-Fi nélkül is működik. A kábelen csak az a Mac éri el a készüléket.
{{% /ls-details %}}

{{% ls-details title="Ingyenes az Everdisk?" closed="true" %}}
Igen, az Everdisk ingyenesen letölthető és a WebDAV szerver benne van. Egy opcionális egyszeri Premium vásárlás olyan extrákat ad hozzá, mint az egyéni portok és a fénykép- és videóátalakítás. A WebDAV-ot fizetés nélkül beállíthatja, és megoszthat fájlokat.
{{% /ls-details %}}

Készen áll kipróbálni? [Töltse le az Everdisket az App Store-ból](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8), és pár perc alatt csatlakoztassa iPhone-ját meghajtóként. Kérdés vagy visszajelzés? Írjon nekünk a **support@everappz.com** címre.
