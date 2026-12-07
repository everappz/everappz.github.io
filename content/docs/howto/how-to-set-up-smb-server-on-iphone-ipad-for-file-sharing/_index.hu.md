---
title: "Hogyan állítson be SMB szervert iPhone-on és iPad-en fájlmegosztáshoz"
description: "Alakítsa iPhone-ját vagy iPadjét SMB fájlszerverré az Everdiskkel, és nyissa meg hálózati meghajtóként egy Macről, egy másik iPhone-ról, Linuxról vagy Androidról Wi-Fi felett. Teljes beállítás, az smb-cím és a port, opcionális SMB3-titkosítás, és lépésről lépésre csatlakozás minden eszközhöz."
date: 2026-09-19
tags: ["everdisk", "smb", "fájlmegosztás", "hálózati meghajtó", "iphone", "ipad", "mac", "finder", "titkosítás", "wifi"]
keywords: ["SMB szerver iPhone", "SMB szerver iPad", "hogyan állítson be SMB-t iPhone-on", "iPhone SMB megosztás", "iPhone SMB csatlakozás Mac Finder", "smb iphone-ról iphone-ra", "iOS Fájlok app csatlakozás szerverhez SMB", "fájlok megosztása iPhone SMB", "iphone hálózati meghajtó Finder", "SMB3-titkosítás iOS", "smb megosztás iPhone Android", "csatlakozás SMB-hez Linuxról", "iphone mint hálózati meghajtó", "fájlok megosztása iphone-ok között wifi", "iphone csatlakoztatása hálózati meghajtóként"]
readingTime: 10
---

{{< ls-author-byline >}}

Az SMB a macOS-be, a Windowsba és a Linuxba, valamint szinte minden hálózati meghajtóba (NAS) beépített fájlmegosztás. Amikor egy másik számítógép megosztott mappájához csatlakozik, és az normál lemezként nyílik meg a Finderben vagy a Fájlkezelőben, azt az SMB végzi. Az [Everdisk](/products/everdisk) segítségével elhelyezhet egy SMB-megosztást iPhone-ján vagy iPadjén, így maga a telefon jelenik meg hálózati meghajtóként, amelyet a többi eszköz böngész, amelyről másol, és amelyre másol.

Ez az a lehetőség, amelyhez akkor érdemes nyúlnia, ha azt szeretné, hogy iPhone-ja egy rendes meghajtóként viselkedjen, ne egy weboldalként. Gyors, mindkét irányba fog és visz, és ez az egyetlen kapcsolattípus az Everdiskben, amely minden átvitelt titkosítani tud. Ez az útmutató a beállítást és a Macről, egy másik iPhone-ról vagy iPad-ről, Linuxról, Androidról és Windowsról való csatlakozást ismerteti.

## Mire lesz szüksége

- Egy iPhone vagy iPad telepített [Everdiskkel](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8).
- Egy másik eszköz **ugyanazon a Wi-Fi hálózaton**.
- A fájlok, amelyeket meg szeretne osztani, az Everdisk Dokumentumok mappájában vagy az Ön által hozzáadott mappákban.

## Az SMB szerver beállítása az Everdiskben

### 1. lépés: Válassza ki, mit oszt meg és ki írhat

Nyissa meg az Everdisket, lépjen a **Megosztás** fülre, és érintse meg a **Mit szeretne megosztani** lehetőséget. A Dokumentumok mappa alapból meg van osztva. Adjon hozzá többet a **Mappa hozzáadása** és **Fájl hozzáadása** gombokkal, és kapcsolja be a Fényképek vagy a Zene könyvtárát, ha azokat is elérhetővé szeretné tenni.

Döntse el, hogy a többi eszköz csak olvashatja a fájljait, vagy módosíthatja is őket. Nyissa meg a **Beállítások**, majd a **Megosztás**, majd a **Hozzáférés** menüt, és állítsa be a **Fájlszerkesztés** lehetőséget. Bekapcsolva a csatlakozó eszközök fájlokat másolhatnak a telefonjára, valamint átnevezhetnek vagy törölhetnek. Kikapcsolva a megosztás csak olvasható.

Ha bejelentkezést szeretne, állítson be egy **Felhasználónevet** és **Jelszót** ugyanazon a Hozzáférés képernyőn. Hagyja mindkettőt üresen a vendéghozzáférés engedélyezéséhez.

### 2. lépés: Kapcsolja be az SMB szervert

Lépjen a **Beállítások**, majd a **Megosztás**, majd a **Kapcsolatok** menübe, és kapcsolja be a **Számítógép (speciális)** lehetőséget. Ez az SMB szerver (az SMB címkét viseli).

### 3. lépés: Indítsa el a megosztást, és jegyezze fel a címet

Lépjen vissza a **Megosztás** fülre, és érintse meg az **INDÍTÁS** gombot. A **Hogyan csatlakozhat** szakasz most már mutatja az SMB-címet. Így néz ki:

```
smb://192.168.1.20:4455/Share
```

Három dolgot érdemes tudni erről a címről:

- A kettőspont utáni szám a **port**. Az Everdisk alapból a **4455**-öt használja.
- A megosztás neve **Share**.
- Az első rész az iPhone-ja Wi-Fi-címe, így az Ön hálózatán más lesz.

Tartsa nyitva az Everdisket, amíg eszközök csatlakoznak, mert az iOS szünetelteti a túl sokáig a háttérben lévő alkalmazásokat.

## Csatlakozás egy Macről

Ez a legzökkenőmentesebb eset, mert a macOS natívan beszéli az SMB-t.

A leggyorsabb út: nyissa meg a **Findert**, és nézze meg az oldalsávot a **Locations** vagy **Network** alatt. Az Everdisk bejelenti magát a Wi-Fi hálózaton, így az iPhone-ja gyakran magától megjelenik ott. Kattintson rá, majd kattintson a **Connect As** gombra, és válassza a **Guest** lehetőséget, vagy adja meg a bejelentkezési adatait.

Csatlakozás kézzel:

1. A Finderben válassza a **Go**, majd a **Connect to Server** menüpontot (vagy nyomja meg a **Command és K** billentyűket).
2. Írja be az Everdiskben megjelenő SMB-címet, például `smb://192.168.1.20:4455/Share`.
3. Kattintson a **Connect** gombra, majd válassza a **Guest** lehetőséget, vagy adja meg **Felhasználónevét** és **Jelszavát**.

Az iPhone-ja megnyílik egy Finder-ablakban. Másoljon be vagy ki fájlokat húzással, pontosan úgy, mint bármely más meghajtón (ha a Fájlszerkesztés be van kapcsolva).

## Csatlakozás egy másik iPhone-ról vagy iPad-ről

Az iOS és az iPadOS meg tud nyitni SMB-megosztásokat a beépített **Fájlok** appban, ami tisztává és gyorssá teszi a telefonok közötti átvitelt.

A második készüléken:

1. Nyissa meg a **Fájlok** appot.
2. Érintse meg a **továbbiak** gombot (a három pont, iPhone-on jobbra fent), és válassza a **Connect to Server** lehetőséget.
3. Adja meg az Everdiskből származó SMB-címet, például `smb://192.168.1.20:4455/Share`.
4. Válassza a **Guest** lehetőséget, vagy a **Registered User** lehetőséget, és adja meg a bejelentkezési adatait.
5. A megosztás megjelenik a Locations alatt a Fájlokban. Böngésszen és másoljon mindkét irányba.

Használhatja az Everdisk saját **Eszközök** fülét is a második készüléken, amely tartalmaz egy SMB-klienst. Nyissa meg az Everdisket, lépjen az **Eszközök** fülre, érintse meg az **Új kapcsolat** lehetőséget, válassza az **SMB** lehetőséget, és adja meg a címet.

## Csatlakozás Linuxról

1. Nyissa meg a fájlkezelőjét (Files/Nautilus GNOME-on, Dolphin KDE-n).
2. Válassza az **Other Locations** vagy a **Connect to Server** lehetőséget.
3. Adja meg a címet, például `smb://192.168.1.20:4455/Share`.
4. Csatlakozzon vendégként, vagy adja meg a bejelentkezési adatait.

Egy terminálból a `smbclient //192.168.1.20/Share -p 4455` parancsot is futtathatja, és rákérdezéskor megadhatja a bejelentkezési adatait.

## Csatlakozás Androidról

Az Androidon nincs rendszerszintű SMB-böngésző, ezért használjon egy SMB-t támogató fájlkezelőt:

1. Telepítsen egy alkalmazást, mint a **CX File Explorer**, a **Solid Explorer** vagy az **X-plore File Manager**.
2. Adjon hozzá egy új **SMB** vagy **LAN** kapcsolatot.
3. Adja meg a hosztot (az iPhone-ja Wi-Fi-címét), állítsa be a **portot 4455-re**, és a megosztás nevét **Share**-re.
4. Csatlakozzon vendégként vagy a bejelentkezési adataival, majd böngésszen és másoljon.

## Csatlakozás Windowsról

A Windows tud olvasni SMB-megosztásokat, egy előre érdemes tudni való bökkenővel. A beépített Fájlkezelő csak a szabványos porton beszél SMB-t és nem engedi, hogy egyéni portot írjon be az elérési útba, az Everdisk pedig a 4455-ös portot használja. Így a sima **Hálózati meghajtó csatlakoztatása** útvonal gyakran nem éri el.

Két jó lehetősége van Windowson:

- Használjon egy olyan fájlkezelőt vagy SMB-klienst, amely lehetővé teszi egyéni port beállítását, és irányítsa az iPhone-ja címére a **4455**-ös porttal és a **Share** megosztásnévvel.
- Vagy csatlakozzon Windowsról inkább az Everdisk másik szerverei egyikével. A [WebDAV-beállítás](/docs/howto/how-to-set-up-webdav-server-on-iphone-ipad-for-file-access-and-sharing/) és az [FTP-beállítás](/docs/howto/how-to-set-up-ftp-server-on-iphone-ipad-for-file-transfers/) egyaránt jól működik a Windows Fájlkezelőből, a böngészőlink pedig bármely böngészőben.

Ha mégis ki szeretné próbálni a Hálózati meghajtó csatlakoztatása lehetőséget: nyissa meg a **Fájlkezelőt**, kattintson jobb gombbal az **Ez a gép** elemre, válassza a **Hálózati meghajtó csatlakoztatása** lehetőséget, és adja meg az Everdiskben megjelenő hosztot és megosztásnevet. Ha nem tud csatlakozni, az a fenti portkorlátozás, ezért váltson WebDAV-ra vagy FTP-re.

## Kapcsolja be a titkosítást a nem megbízható Wi-Fi-hez

Az SMB az egyetlen Everdisk-kapcsolat, amely minden átvitelt titkosítani tud, ami számít az olyan Wi-Fi-n, amelyet nem irányít teljesen, mint egy kávézó vagy egy irodai hálózat.

1. A **Beállítások**, **Megosztás**, **Hozzáférés** menüben állítson be egy **Felhasználónevet** és **Jelszót**. A titkosított kapcsolatok nem lehetnek névtelenek, ezért ez a lépés kötelező.
2. A **Beállítások**, **Megosztás** menüben kapcsolja be az **SMB-titkosítás megkövetelése** lehetőséget.
3. Állítsa le, és indítsa újra a megosztást, hogy a módosítás életbe lépjen.

Ekkor minden SMB-átvitelt **SMB3-titkosítás (AES)** véd. A csatlakozó eszköznek támogatnia kell az SMB3-at, amit egy modern Macen a Finder és a Windows 10 vagy újabb egyaránt megtesz. Az SMB-titkosítás az egyszeri Premium vásárlás része.

## Csak olvasható vagy olvasható és írható

A **Fájlszerkesztés** kapcsoló a Beállítások, Megosztás, Hozzáférés menüben minden szervernél ezt szabályozza, az SMB-t is beleértve. Kapcsolja be, és a csatlakozó eszközök feltölthetnek, átnevezhetnek és törölhetnek. Kapcsolja ki, és csak böngészhetnek és lemásolhatnak fájlokat a telefonjáról. Válassza a csak olvashatót, amikor olyasvalakinek ad át fájlokat, akiről nem szeretné, hogy bármit módosítson.

## Valós helyzetek, ahogy az emberek ezt használják

- **Egy nagy mappa áthelyezése az iPhone-jára egy Macről** úgy, hogy behúzza a Finder-ablakba, gyorsabban mint egy webes feltöltés.
- **Egy nap fényképeinek és videóinak leszedése a telefonjáról** egy laptopra iTunes vagy kábel nélkül.
- **Fájlok küldése két iPhone között** a Fájlok appon keresztül, harmadik alkalmazás nélkül egyik oldalon sem.
- **Egy fájllal helyben dolgozni**, egy dokumentumot közvetlenül a telefonról megnyitva egy alkalmazásban a Macen és visszamentve.

## Néhány tipp

- Tartsa nyitva az Everdisket, amíg egy eszköz csatlakozik. A telefon hosszú időre való lezárása szüneteltetheti az alkalmazást és megszakíthatja a kapcsolatot.
- Ha egy Mac nem látja a telefont a Finder oldalsávjában, csatlakozzon kézzel a Connect to Server lehetőséggel és a teljes smb-címmel.
- A nagy átvitelek legjobb sebességéhez tartsa a fénykép- és videóminőséget Eredetin a Beállításokban.
- Egy nem megbízható hálózaton kapcsolja be az SMB-titkosítás megkövetelése lehetőséget, és kapcsolja ki a többi szervert, amíg dolgozik.

## Gyakran ismételt kérdések

{{% ls-details title="Mi az iPhone-om SMB-címe és portja?" closed="true" %}}
Miután elindítja a megosztást, az Everdisk mutatja a címet a Megosztás képernyőn. Így néz ki: smb://192.168.1.20:4455/Share. A 4455 az a port, amelyet az Everdisk az SMB-hez használ, a Share pedig a megosztott mappa neve. Az első rész az iPhone-ja Wi-Fi-címe, így az Öné más lesz.
{{% /ls-details %}}

{{% ls-details title="Csatlakozhatok az iPhone-om SMB-megosztásához Windowsról?" closed="true" %}}
A Windows Fájlkezelő csak a szabványos porton csatlakozik SMB-hez és nem fogad el egyéni portot az elérési útban, az Everdisk pedig a 4455-ös portot használja. Így a sima Hálózati meghajtó csatlakoztatása útvonal gyakran nem éri el. Használjon egy olyan fájlkezelőt, amely lehetővé teszi egyéni port beállítását, vagy csatlakozzon Windowsról inkább WebDAV-val, FTP-vel vagy a böngészőlinkkel. Ezek mind portgondok nélkül működnek Windowsról.
{{% /ls-details %}}

{{% ls-details title="Hogyan osztok meg fájlokat két iPhone között SMB-vel?" closed="true" %}}
Indítsa el az SMB szervert az első iPhone-on az Everdiskben. A második iPhone-on nyissa meg a Fájlok appot, érintse meg a továbbiak gombot, válassza a Connect to Server lehetőséget, és adja meg az Everdiskben megjelenő smb-címet (például smb://192.168.1.20:4455/Share). Csatlakozzon Guest lehetőséggel vagy a bejelentkezési adataival, és a megosztás megjelenik a Fájlokban. Használhatja az Everdisk saját Eszközök fülét is a második telefonon.
{{% /ls-details %}}

{{% ls-details title="Automatikusan megjelenik az iPhone-om a Mac Finder oldalsávjában?" closed="true" %}}
Általában igen. Az Everdisk bejelenti az SMB-megosztást a Wi-Fi hálózatán, így az iPhone-ja gyakran megjelenik a Locations vagy a Network alatt a Finder oldalsávjában. Kattintson rá, és válassza a Connect As, majd a Guest lehetőséget, vagy adja meg a bejelentkezési adatait. Ha nem jelenik meg, csatlakozzon kézzel a Go, Connect to Server lehetőséggel és a teljes smb-címmel.
{{% /ls-details %}}

{{% ls-details title="Kell jelszó az SMB használatához?" closed="true" %}}
Nem, a bejelentkezés opcionális. Hagyja a Felhasználónevet és a Jelszót üresen a Beállítások, Megosztás, Hozzáférés menüben a vendéghozzáférés engedélyezéséhez. Állítsa be őket, ha azt szeretné, hogy a kapcsolatok bejelentkezzenek. Felhasználónév és jelszó csak akkor kötelező, ha bekapcsolja az SMB-titkosítás megkövetelése lehetőséget, mert a titkosított kapcsolatok nem lehetnek névtelenek.
{{% /ls-details %}}

{{% ls-details title="Titkosított az SMB kapcsolat?" closed="true" %}}
Lehet. Az SMB az egyetlen Everdisk-kapcsolat, amely támogatja a titkosítást. Állítson be egy felhasználónevet és jelszót, majd kapcsolja be az SMB-titkosítás megkövetelése lehetőséget a Beállítások, Megosztás menüben. Ekkor minden átvitelt SMB3 (AES) véd. A másik eszköznek támogatnia kell az SMB3-at, amit a modern Macek és a Windows 10 vagy újabb megtesznek. A titkosítás Premium funkció.
{{% /ls-details %}}

{{% ls-details title="Módosíthatják vagy törölhetik mások a fájljaimat SMB felett?" closed="true" %}}
Csak ha megengedi. A Fájlszerkesztés kapcsoló a Beállítások, Megosztás, Hozzáférés menüben szabályozza ezt. Bekapcsolva a csatlakozó eszközök feltölthetnek, átnevezhetnek és törölhetnek. Kikapcsolva a megosztás csak olvasható, és mások böngészhetnek és lemásolhatnak fájlokat a telefonjáról, de nem módosíthatnak semmit.
{{% /ls-details %}}

{{% ls-details title="Miért szakadt meg az SMB kapcsolatom?" closed="true" %}}
Az iPhone-ja a szerver, és az iOS szünetelteti a túl sokáig a háttérben maradó alkalmazásokat. Tartsa az Everdisket a képernyőn, amíg egy eszköz csatlakozik, és csatlakoztassa a telefont a hálózathoz a hosszú átvitelek alatt. Győződjön meg arról is, hogy mindkét eszköz ugyanazon a Wi-Fi hálózaton maradt.
{{% /ls-details %}}

{{% ls-details title="SMB, WebDAV vagy FTP, melyiket használjam?" closed="true" %}}
Használja az SMB-t, amikor azt szeretné, hogy a telefon valódi hálózati meghajtóként viselkedjen egy Macen, egy másik iPhone-on, Linuxon vagy egy NAS-on, és amikor titkosítást szeretne. Használja a WebDAV-ot, amikor egy olyan hálózati meghajtót szeretne, amely Windowsról is jól működik. Használja az FTP-t a legszélesebb kompatibilitáshoz régebbi eszközökkel és alkalmazásokkal. Az Everdisk mindegyiket egyszerre futtatja, így nincs egyhez kötve.
{{% /ls-details %}}

{{% ls-details title="Ingyenes az Everdisk?" closed="true" %}}
Igen, az Everdisk ingyenesen letölthető és az SMB szerver benne van. Az opcionális egyszeri Premium vásárlás hozzáadja az SMB-titkosítást, az egyéni portokat és néhány más extrát. Az SMB-t fizetés nélkül beállíthatja, és megoszthat fájlokat.
{{% /ls-details %}}

Készen áll kipróbálni? [Töltse le az Everdisket az App Store-ból](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8), és körülbelül egy perc alatt nyissa meg iPhone-ját a Finderben. Kérdés vagy visszajelzés? Írjon nekünk a **support@everappz.com** címre.
