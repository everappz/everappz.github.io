---
title: "Zenetár"
date: 2020-02-01
description: "Ismerje meg, hogyan hozhatja létre, rendezheti és szinkronizálhatja zenetárát a Flacboxban iPhone-on, iPaden és Macon. Adjon hozzá számokat manuálisan vagy szinkronizálja felhőszolgáltatásokból, kezelje a metaadatokat, album borítókat, lejátszási listákat, kedvenceket, legutóbbiakat és könyvjelzőket. Tartalmazza a Hi-Res audio támogatást, MusicBrainz tagszerkesztőt, online és offline szinkronizálást és személyre szabási lehetőségeket."
keywords: [
  "Flacbox zenetár", "zene szinkronizálása felhőből", "zene metaadatok rendezése",
  "audio tagek szerkesztése Flacbox", "offline zene szinkronizálás", "helyi zene importálása",
  "Flacbox lejátszási lista kezelés", "albumborító keresés Flacbox",
  "iPhone zene metaadatok", "Flacbox app útmutató",
  "Flacbox MusicBrainz", "Flacbox tagok normalizálása",
  "Flacbox hi-res zenetár", "Flacbox FFmpeg könyvtár",
  "Flacbox szóló albumok", "Flacbox szerző nézet"
]
tags: ["zene", "útmutató", "flacbox", "könyvtár"]
readingTime: 11
---


A zenetár kezelése egyszerű a Flacboxban, ahol könnyedén rendszerezheti az összes számát — helyi FLAC, ALAC, DSD, MP3, M4A, OGG, WMA, APE és tucatnyi más formátum — egyetlen, kereshető gyűjteménybe. Két lehetőség áll rendelkezésére a zenetár felépítéséhez: manuális hozzáadás (pontosan kiválasztja, mit adjon hozzá) vagy automatikus szinkronizálás (a Flacbox megvizsgálja a kijelölt felhőmappákat és automatikusan hozzáadja az új fájlokat, amint megjelennek).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Zenetár Albumok nézet" image="/docs/guide/flacbox/img/media-library-albums.webp" >}}
{{< /cards >}}

## Manuális hozzáadás

A számok manuális hozzáadásához koppintson a bal felső sarokban lévő **Zene hozzáadása** ikonra, és válasszon mappákat vagy fájlokat egy csatlakoztatott felhőtárhely-szolgáltatásból vagy az eszközén lévő fájlokból. Amikor számokat ad hozzá a könyvtárhoz, csak hivatkozások jönnek létre azokra a számokra — a tényleges fájlok az eredeti helyükön maradnak az értékes lemezterület megőrzése érdekében. Ha a számokat offline is elérhetővé szeretné tenni, használja a beállítások menü Letöltés műveletét, vagy kapcsolja be az Offline módot a lejátszási listákhoz és a számgyűjteményekhez.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Dalok hozzáadása a zenetárhoz" image="/docs/guide/flacbox/img/library-add-songs.webp" >}}
{{< /cards >}}

A Mac verzióban fájlokat is húzhat és ejthet a könyvtárba, vagy az iPhone-on és iPaden a **Fájlok megnyitása…** / **Mappa megnyitása…** lehetőséget használhatja a rendszer fájlválasztójából.

## Lejátszás folytatása

Visszaállítja az audiojátszó sorát az utolsó mentett pozícióból, ha ez a funkció engedélyezve van az alkalmazás beállításaiban. Engedélyezze mind a **Lejátszási sor mentése**, mind a **Lejátszási pozíció mentése** lehetőséget a Beállítások → Hanglejátszó → Általános menüpontban a legjobb élmény érdekében. Bekapcsolás után minden mappa, album, előadó, műfaj és lejátszási lista képernyő tetején megjelenik a **Lejátszás folytatása** gomb — koppintson rá, és pontosan ott folytathatja, ahol legutóbb abbahagyta.

## Helyek

A könyvtárban lévő összes szám forrástípus és zenei tagek szerint van csoportosítva. A számokat forrás szerint szűrheti a jobb felső sarokban lévő **További műveletek** gombbal és a **Szűrő** kiválasztásával.

### Online fájlok

Ez a szakasz a csatlakoztatott felhőtárhely-szolgáltatások zenéjét mutatja. Az itt lévő számok igény szerint streamelődnek; semmi sem foglal helyi tárhelyet, amíg kifejezetten le nem tölti őket, vagy be nem kapcsolja az offline módot.

### Fájlok ebben az alkalmazásban

Itt találhat offline lejátszáshoz elérhető zenét, amely a helyi fájlokból származik. Ide tartoznak az alkalmazás Dokumentumok könyvtárában lévő fájlok — minden, amit letöltött, Wi-Fi Drive-on keresztül átvitt, vagy a Finder fájlmegosztásán keresztül importált.

### Fájlok ezen az iPhone-on / iPaden / Macon

Ez a kategória tartalmazza az alkalmazásba az eszközéről importált zenéket, amelyeket a **Fájlok megnyitása…** rendszerpárbeszédablakkal adott hozzá. Az eredeti fájlok az eredeti helyükön maradnak; a Flacbox csak hivatkozást tárol rájuk.

## Kategóriák

Amikor számokat ad hozzá a zenetárhoz, az alkalmazás automatikusan beolvassa a hangtag-jaikat, és kategóriákba rendezi azokat, mint például Dalok, Lejátszatlan dalok, Albumok, Album előadók, Előadók, Műfajok és Szerzők.

## Tagok szerinti csoportosítás

Ezek a kategóriák segítenek a számok zenei tagek szerinti rendezésében. Amikor számokat ad hozzá a zenetárhoz, az alkalmazás beolvassa a metaadataikat, és ezek szerint a kategóriák szerint csoportosítja őket. Ha nem látja az összes albumát, győződjön meg arról, hogy az alkalmazás minden számot megvizsgált. A vizsgálat előrehaladását a Beállítások → Könyvtár → Metaadatok vizsgálata → A könyvtárban feldolgozott fájlok menüpontban ellenőrizheti. Helyi fájlok esetén az offline mappákat újra is vizsgálhatja a Beállítások → Könyvtár → Helyi tároló vizsgálata → Helyi mappák vizsgálata → Vizsgálat indítása menüpontban. Miután a metaadat-olvasó minden műveletet befejezett, a következő kategóriák jelennek meg a zenetárban:

- **Dalok** — az összes dal csoportosítva a TRACK_TITLE tag szerint. A rendezési sorrendet a jobb felső sarokban lévő További műveletek menüben ellenőrizheti.
- **Lejátszatlan dalok** — az összes dal, amelyet még soha nem játszottak le.
- **Albumok** — dalok csoportosítva az ALBUM_NAME tag szerint, az előadó, albumelőadó és zeneszerző tagek figyelmen kívül hagyásával. Ha több azonos nevű, de különböző előadótól származó albuma van, érdemes az alább ismertetett Exkluzív albumok rendezést használnia.
- **Albumelőadók** — dalok csoportosítva csak az ALBUM_ARTIST_TAG szerint. Hasznos ahhoz, hogy a válogatásalbumok és együttműködések tisztán elkülönüljenek a szólómunkáktól.
- **Előadók** — dalok csoportosítva csak az ARTIST_TAG szerint.
- **Műfajok** — dalok csoportosítva a GENRE tag szerint.
- **Zeneszerzők** — dalok csoportosítva a COMPOSER tag szerint — felbecsülhetetlen a klasszikus zenei könyvtáraknál, ahol a „zeneszerző” az elsődleges navigációs szempont.

## Kedvencek

Dalokat jelölhet kedvencként az audiojátszó képernyőjén vagy a beállítások menüből. A kedvencek megjelennek a saját szakaszukban, így egy koppintással megtalálhatja őket.

## Legutóbbiak

Ez a szakasz az összes nemrég lejátszott számot jeleníti meg. Testreszabhatja, hogy hány elemet tartson a legutóbbiak listája a Beállítások → Könyvtár → Legutóbbiak → A lista elemeinek száma menüpontban, és a listát M3U / CSV / TXT formátumba exportálhatja, hogy biztonsági mentést készítsen hallgatási előzményeiről.

## Könyvjelzők

Audio könyvjelzőket hozhat létre, miközben egy dal játszik, és kezelheti azokat ezen a képernyőn — tökéletes hangoskönyvekhez, hosszú miksekhez, előadásokhoz vagy kedvenc dal refrén jelöléséhez. Az audio könyvjelzők használatáról részletes útmutatót [itt](/docs/guide/evermusic/evermusic-guide-music-library) talál.

## Felső eszköztár

A navigációs sáv alatt elhelyezett felső eszköztár számos kényelmes műveletet kínál: Keresés, Összes lejátszása, Összes keverése és Lejátszás folytatása. Az eszköztárat egy egyszerű lefelé húzással jelenítheti meg vagy rejtheti el.

## Keresés

A keresési funkció lehetővé teszi egy adott szám, előadó, album vagy műfaj megtalálását a zenetárban. A Keresés képernyőn a Rendezés, Szűrő és Rács / Lista nézet műveletek is elérhetők. A keresés helyben fut a zenetár-adatbázison, tehát teljesen offline működik, és gépelés közben megjeleníti az eredményeket.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Zenetár keresés" image="/docs/guide/flacbox/img/media-library-search.webp" >}}
{{< /cards >}}

## Beállítások menü

A zenetárban minden dalhoz tartozik egy menü további műveletekkel, amely a dal neve melletti hárompontos gombra koppintással érhető el. Ezek a műveletek attól függően változnak, hogy egyetlen dalról vagy egy gyűjtemény részéről van-e szó.

### Egyedi dalokhoz

- **Következő lejátszása** — hozzáadja a dalt a lejátszósor tetejéhez.
- **Lejátszás később** — hozzáfűzi a dalt a lejátszósor aljához.
- **Hozzáadás a lejátszási listához** — hozzáadja a dalt egy lejátszási listához.
- **Hozzáadás a kedvencekhez** — kedvencként jelöli a dalt a gyors hozzáférés érdekében.
- **Letöltés** — a dalt helyi fájlokba menti. Megjelenik a **Helyi fájlok** lapon és a **Fájlok ebben az alkalmazásban** szakaszban.
- **Audiocímkék szerkesztése** — megnyitja a beépített audio tag szerkesztőt a hiányzó metaadatok javításához; vegye figyelembe, hogy ez módosítja a dalt a tárhelyén.
- **Megjelenítés mappában** — feltárja a hangfájl tárolási mappáját.
- **Megjelenítés a Finderben** — a Macről importált fájlok esetén ez a művelet megmutatja azt a mappát, ahol a hangfájl a Macen található.
- **Megnyitás itt:** — exportálja a hangfájlt egy másik alkalmazásba.
- **Törlés a felhőtárhelyről** — eltávolítja a fájlt mind a zenetárból, mind a felhőtárhelyről. **Ez a művelet visszafordíthatatlan.**
- **Törlés a könyvtárból** — törli a dalt a zenetárból, de a fájl a tárhelyen marad. Ha az automatikus szinkronizálás be van kapcsolva, és a fájl létezik a távoli tárhelyen, egy szinkronizálás után újra megjelenik a könyvtárban.

### Dal gyűjtemények esetén

Az olyan dalgyűjteményeknél, mint az Albumok, Előadók, Műfajok vagy Zeneszerzők, a beállítások menü a következő műveleteket tartalmazza.

- **Összes lejátszása** — a kiválasztott gyűjtemény dalaival helyettesíti a lejátszósorát.
- **Következő lejátszása** — hozzáadja a gyűjtemény dalait a lejátszósor tetejéhez.
- **Lejátszás később** — hozzáfűzi a gyűjtemény dalait a lejátszósor aljához.
- **Hozzáadás a lejátszási listához** — a gyűjtemény dalait egy lejátszási listába helyezi, új lista létrehozásának lehetőségével.
- **Offline mód engedélyezése** — letölti a gyűjtemény dalait a helyi fájlokba. A fájlok a **Helyi fájlok** lapon és a **Fájlok ebben az alkalmazásban** szakaszban jelennek meg. Ha új elemek kerülnek a gyűjteménybe a szerveren, azok automatikusan letöltődnek.
- **Kép szerkesztése** — megváltoztatja az album borítót a dal gyűjteményhez.
- **Hozzáadás az archívumhoz** — a teljes gyűjteményt egyetlen ZIP fájlba csomagolja az egyszerű biztonsági mentéshez vagy átvitelhez (Prémium funkció).
- **Lista exportálása** — exportálja a gyűjteményt M3U, CSV vagy TXT formátumba más lejátszókban való használathoz vagy archiváláshoz.
- **Törlés a könyvtárból** — eltávolítja a dal gyűjteményt a zenetárból. Ez a művelet nem törli a tényleges fájlokat a tárhelyről. Ha az automatikus szinkronizálás be van kapcsolva, és a fájlok léteznek a távoli tárhelyen, egy szinkronizálás után újra megjelennek a könyvtárban.

## Kiválasztási mód

A kiválasztási módot a jobb felső sarokban lévő További műveletek gombbal aktiválhatja. Ebben a módban egyszerre több számot választhat ki, és kötegelt műveleteket végezhet — hozzáadás lejátszási listához, kedvencként jelölés, törlés a könyvtárból, letöltés és még sok más.

## Album részletek

Az Előadó, Album előadó vagy Szerző szakasz megnyitásakor egy Dalok / Összes album / Exkluzív albumok / Szóló albumok kapcsoló jelenik meg.

- **Dalok** — megjeleníti az összes dalt, ahol ez az Előadó / Album előadó / Szerző szerepel a hangtag-ekben.
- **Összes album** — megjeleníti az összeállítás albumokat és az összes albumot, ahol az előadó jelen van.
- **Exkluzív albumok** — megjeleníti azokat az albumokat, ahol a megadott előadó az egyetlen előadó azzal az albumnévvel.
- **Szóló albumok** — megjeleníti azokat az albumokat, ahol csak a megadott előadó számai jelennek meg, még akkor is, ha más előadóknak is van azonos nevű albumuk.

Ez különösen hasznos a zsúfolt „Various Artists” válogatások rendbetételéhez nagy könyvtárakban.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Album részletek képernyő" image="/docs/guide/flacbox/img/media-library-album-details-screen.webp" >}}
{{< /cards >}}

## Beállítások

Koppintson a További műveletek → Beállítások lehetőségre a zenetár preferenciáinak konfigurálásához.

### Metaadatok vizsgálata

Amikor számokat ad hozzá a könyvtárhoz, a metaadatok olvasója munkához lát. Ez a háttérfolyamat beolvassa az összes metaadatot a számokból, és rendezi azokat Előadó, Album, Műfaj és Szerző szerint. Beállíthatja a metaadatok olvasásának sebességét az adatok gyorsabb betöltéséhez — vegye figyelembe, hogy a gyorsabb olvasás több energiát fogyaszt. A metaadatok olvasóját teljes mértékben letilthatja, és tagadatok helyett fájlneveket jeleníthet meg.

Fontos, hogy a metaadatok olvasója csak a zenetárban lévő metaadatokat frissíti, és nem módosítja a felhőfiókjában vagy a helyi tárhelyen tárolt fájlokat. Ha a hangfájlok metaadatait szeretné szerkeszteni, ezt a beépített tagszerkesztővel teheti meg, amelyet a beállítások menü megfelelő műveletével indíthat el.

### A metaadat-olvasó elérhető módjai

- **Deaktiválva** — a metaadat-olvasó ki van kapcsolva, és a hangtagadatok helyett fájlnevek jelennek meg.
- **Jelenlegi dal** — az alkalmazás csak az éppen lejátszott dal metaadatait olvassa be. Lassú hálózati kapcsolat esetén használja ezt az opciót, hogy a metaadat-olvasó ne küldjön túl sok kérést a felhőszervernek, ami a lejátszás megszakadását okozhatja.
- **Lejátszási sor** — az alkalmazás a lejátszósor összes dalának metaadatait beolvassa.
- **Könyvtár** — az alkalmazás a zenetár összes dalának metaadatait beolvassa.

Ha a **Háttérvizsgálat** kapcsoló be van kapcsolva, a metaadat-olvasó háttérmódban is tovább dolgozik. Ha az alkalmazás túl sok energiát használ hanglejátszás közben, az iOS felfüggesztheti.

Nagy zenegyűjtemény esetén ezért érdemes a metaadatok szinkronizálását az alkalmazás asztali verzióján elvégezni, majd a szinkronizált könyvtárat a Biztonsági mentés és visszaállítás funkcióval átvinni a mobileszközre.

Ha **A metaadatok kódolásának normalizálása** opció engedélyezve van, az alkalmazás automatikusan normalizálja a zenetár összes dalának metaadat-kódolását. Ez megoldja a hibás hangtag-kódolásból eredő problémákat (például ha a fájlokat Windows PC-n szerkesztették), és megakadályozza, hogy hibás karakterek jelenjenek meg a számok adataiban.

A **Metaadatok újratöltése** művelet a zenetár minden fájlját hiányzó metaadatúként jelöli meg, így a metaadat-olvasó minden rekordot frissít.

Koppintson a **Metaadatok vizsgálatának indítása** gombra az olvasó kézi elindításához. A művelet állapota alatta látható.

### Felhőtárhely vizsgálata

Az automatikus online zene szinkronizálás lehetővé teszi számok hozzáadását a csatlakoztatott felhőszolgáltatásokból a zenetárhoz automatikusan. A funkció aktiválásához menjen a Beállítások → Könyvtár → Felhőtárhely vizsgálata menüpontba, és válassza a **Felhőmappák** lehetőséget.

Ha ez az opció engedélyezve van, az alkalmazás átvizsgálja az összes kiválasztott mappát, azonosítja a támogatott hangfájlokat, és hozzáadja őket a könyvtárhoz. A vizsgálatot a **Vizsgálat indítása** vagy a **Vizsgálat leállítása** gombra koppintva indíthatja el vagy állíthatja le.

Az online zene szinkronizálása csak akkor működik, ha az alkalmazás az előtérben van, így egy nagy könyvtár szinkronizálása eltarthat egy ideig. A folyamat gyorsításához hagyja nyitva az alkalmazást, csatlakoztassa áramforráshoz, és kapcsolja be az alkalmazás beállításaiban az Ablak → Képernyőzár megakadályozása opciót.

Az online zene szinkronizálását az alkalmazás asztali verzióján is elvégezheti, majd a zenetárat a Biztonsági mentés és visszaállítás funkcióval átviheti az iOS verzióba.

Azt is beállíthatja a **Vizsgálati időköz** opcióval, milyen gyakran vizsgálja az alkalmazás a felhőmappákat. Ha az időközt Azonnal értékre állítja, az online szinkronizálás minden alkalommal elindul, amikor megnyitja az alkalmazást.

### Offline szinkronizálás

A szinkronizált offline mappák a Beállítások → Fájlkezelő menüpontban konfigurálhatók, a helyi mappák vizsgálata pedig a Beállítások → Könyvtár → Helyi tároló vizsgálata menüpontban történik.

#### Szinkronizált offline mappák

Amikor egy felhőmappát offline elérhetővé tesz (a További műveletek menüből), az megjelenik a Helyi fájlok → Offline mappák szakaszban. Az alkalmazás letölti a tartalmát az eszközére. Ha a felhőben módosítja a mappát — például fájlokat ad hozzá, töröl vagy frissít —, az alkalmazás észleli ezeket a változásokat, és automatikusan frissíti a helyi másolatot.

Ezen a képernyőn manuálisan elindíthatja az offline mappák szinkronizálását, megjelenítheti az offline mappát a szülőmappájában, és kikapcsolhatja a mappa offline módját. Az offline mód kikapcsolása eltávolítja a fájlok összes helyi másolatát az eszközéről.

#### Offline mappák szinkronizálási időköze

Beállíthatja, hogy az alkalmazás milyen gyakran ellenőrizze az offline mappákat a módosítások szempontjából.

#### Helyi mappák vizsgálata

Koppintson a **Vizsgálat indítása** gombra, hogy az alkalmazás átvizsgálja az alkalmazás Dokumentumok könyvtárában lévő összes helyi mappát a támogatott hangfájlok megtalálásához. Ezek a helyi fájlok mind automatikusan bekerülnek a zenetárba. Az eszközén, de az alkalmazáson kívül található helyi fájlokat kézzel kell hozzáadni a zenetárhoz, mivel az iOS / macOS biztonsági korlátozásai miatt az alkalmazás nem fér hozzá a Dokumentumok könyvtárán kívüli fájlokhoz.

#### Fontos

Érdemes időnként elindítani az offline zene szinkronizálását, hogy a zenetár naprakész maradjon a helyi fájlokkal.

### Személyre szabás

Ebben a szakaszban igényei szerint konfigurálhatja a zenetár képernyő stílusát. Két lehetőség áll rendelkezésre: Egyszerű menü és Füles menü. Azt is be- vagy kikapcsolhatja, hogy az album részletek képernyőkön megjelenjenek-e az albumborítók.

### Album borítók

Itt konfigurálhatja, hogyan tölti be és tárolja az alkalmazás az album borítókat.

- **Hálózattípus** — Wi-Fi vagy Wi-Fi és mobil adat a borítók letöltéséhez.
- **Albumborítók betöltése online fájlokhoz** — ha engedélyezve van, a felhőtárhelyen tárolt fájlok beágyazott albumborítói is betöltődnek. Ez további adatforgalommal járhat.
- **Keresés a mappában** — ha engedélyezve van, és egy számnak nincs beágyazott borítója, az alkalmazás JPEG vagy PNG képeket keres ugyanabban a mappában, és azokat használja albumborítóként.
- **Minőség** — válassza ki az eszközén tárolt albumborítók minőségét.
- **Megjelenítés mappában** — megnyitja a gyorsítótárazott albumborítók mappáját, így kezelheti őket, vagy biztonsági mentést készíthet róluk.
- **Összes törlése** — törli a gyorsítótárazott albumborítókat a tárhely felszabadításához, és arra kényszeríti az alkalmazást, hogy szükség esetén újra betöltse őket.

Alapértelmezés szerint az alkalmazás ellenőrzi a számokba ágyazott albumborítókat, és ha vannak, megjeleníti őket. Ha nincsenek beágyazott albumborítók, és a **Keresés a mappában** opció be van kapcsolva, az alkalmazás JPEG vagy PNG képeket keres a szülőmappában, és azokat használja albumborítóként a mappa összes számához.

### Lejátszási listák

Engedélyezheti az opciót, hogy ugyanazt a dalt kétszer adhassa hozzá egy lejátszási listához. Alapértelmezés szerint ez az opció ki van kapcsolva.

### Legutóbbiak

Kezelheti a nemrég lejátszott dalok listáját.

- **Lista törlése** — törli a nemrég lejátszott dalok teljes listáját.
- **A lista elemeinek száma** — beállítja a listában megjelenő elemek számát.
- **Lista exportálása** — exportálja a nemrég lejátszott dalok listáját M3U, CSV vagy TXT formátumba. Részletes útmutató [itt](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Kedvencek

Kezelheti a kedvenc dalok listáját.

- **Párhuzamos szerkesztés** — ha engedélyezve van, egy dal kedvencekhez adása egyszerre hozzáadja azt a zenetárban és a fájlok szakaszban is.
- **Lista törlése** — törli a kedvenc dalok teljes listáját.
- **Lista exportálása** — a Legutóbbiakhoz hasonlóan exportálja a kedvencek listáját M3U, CSV vagy TXT formátumba.

### Könyvtár törlése

Ez a művelet törli a zenetár adatbázisát, de a zenefájlokat érintetlenül hagyja a tárhelyen.

### Elemek száma oldalanként

Alapértelmezés szerint az alkalmazás lapozást használ a tartalom betöltési idejének csökkentéséhez és a nagy könyvtárak gyors működéséhez. Letilthatja ezt az opciót, hogy az alkalmazás egyszerre töltse be az összes elérhető adatot. Ehhez nyissa meg az alkalmazás beállításait, görgessen le a Személyre szabás → Elemek száma oldalanként opcióhoz, és válassza az Összes elem lehetőséget.
