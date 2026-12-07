---
title: "Lejátszási listák"
date: 2020-01-01
description: "Ismerje meg, hogyan hozhat létre, importálhat, szabhat testre és kezelhet lejátszólistákat az Evermusicban. Részletes lépések szerkesztéshez, rendezéshez, offline módhoz és akadálymentességhez."
keywords: [
  "Evermusic", "lejátszólisták", "lejátszólista kezelés", "M3U lejátszólista importálás",
  "lejátszólista szerkesztése", "offline lejátszólista", "lejátszólista sorrend módosítása", "lejátszólista borító",
  "lejátszólista akadálymentesség", "hanglejátszó"
]
tags: ["evermusic", "útmutató", "lejátszólisták"]
readingTime: 6
---


## Áttekintés

A Lejátszólisták szakasz eszközöket biztosít a számok listákba rendezéséhez. Tartalmaz egy tartalmi nézetet az összes létrehozott lejátszólistája bemutatásával, egy „..." gombot a navigációs sávban különböző lejátszólistához kapcsolódó műveletekkel, és egy navigációs eszköztárat „Keresés", „Összes lejátszása" és „Összes keverése" gombokkal. Ezenkívül minden egyes lejátszólistának van egy „..." gombja a lejátszólista cím mellett, amely az adott lejátszólistára vonatkozó különböző műveleteket kínál.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evermusic Lejátszólisták képernyő" image="/docs/guide/evermusic/evermusic-guide-playlists/img/playlists-main.webp" >}}
{{< /cards >}}

## Lejátszólista létrehozása

Új lejátszólista létrehozásához koppintson a „+" gombra vagy a navigációs sáv jobb felső sarkában lévő „..." gombra, válassza az „Új lejátszási lista" lehetőséget, és adjon nevet a lejátszólistának. Elnevezés után koppintson a „Mentés" gombra.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Új lejátszólista létrehozása" image="/docs/guide/evermusic/evermusic-guide-playlists/img/playlists-add-new.webp" >}}
{{< /cards >}}

Ez elindítja a „Dalok hozzáadása" párbeszédet, ahol kiválaszthatja, mely számokat adja hozzá az új lejátszólistához. A számok forrásfajta szerint vannak kategorizálva, és több lehetősége van:

- **Könyvtár**: A zenei könyvtárában lévő számok.
- **Fájlok ebben az alkalmazásban**: Az alkalmazás Documents könyvtárában tárolt hangfájlok.
- **Fájlok ezen az iPhone/iPad/Mac-en**: Az eszközön más mappákban található hangfájlok, az alkalmazáson kívül.
- **Kapcsolatok**: Csatlakoztatott felhőtárhely-szolgáltatásokban tárolt online fájlok.

Alapértelmezés szerint csak egyszer adhatja hozzá a számot egy lejátszólistához. Az ismétlődő dalok engedélyezéséhez a lejátszólistában kapcsolja be ezt a funkciót az alkalmazás Beállítások - Könyvtár - Lejátszási listák - Duplikátumok a lejátszási listában - Engedélyezés menüpontban.

## Lejátszólista importálása

Az Evermusicba hozzáadtuk az M3U fájlimportálás funkcióját, így nem kell manuálisan létrehozni a lejátszólistákat.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Lejátszólista importálása fájlforrásból" image="/docs/guide/evermusic/evermusic-guide-playlists/img/playlists-import-from-files.webp" >}}
{{< /cards >}}

Először lépjen a „Lejátszólisták" szakaszba. Ezután koppintson a jobb felső sarokban lévő „Több" gombra. A megjelenő menüből válassza a „Lejátszólista importálása" lehetőséget.

A következő képernyőn válassza ki a fájl helyét. Támogatott lehetőségek a következők:

- Csatlakoztatott felhőtárhely
- Fájlok az alkalmazásban
- Fájlok az eszközön

Válasszuk ki a csatlakoztatott felhőtárhelyet, és nyissuk meg a lejátszólista fájlt tartalmazó mappát. A támogatott lejátszólista fájlkiterjesztések a következők: M3U, M3U8 és CUE. Válassza ki a lejátszólista fájlt, és koppintson a „Kész" gombra a kiválasztás megerősítéséhez.

Az alkalmazás feldolgozza a lejátszólista fájlt, létrehoz egy számlista, megkeresi ezeket a fájlokat a tárhelyen, és összeállít egy végleges lejátszólistát, amelyet importál a zenei könyvtárba. Döntő fontosságú, hogy az M3U/CUE fájl tartalmazza a médiafájlok helyes elérési útjait, és a fájloknak ott kell lenniük a tárhelyen. A lejátszólista importálásáról bővebben [itt](/docs/howto/how-to-import-m3u-playlist-to-evermusic-and-flacbox) olvashat.

## Lejátszólista részletek képernyő

Lejátszólista megnyitásakor megjelenik a „Lejátszólista részletek képernyő". Ezen a képernyőn a jobb felső sarokban lévő „..." gombbal érheti el a lejátszólista beállításait, és az albumkép alatt három gomb található: „Keresés", „Lejátszás folytatása", „Összes lejátszása" és „Összes keverése". Ezenkívül van egy „Offline mód" jelölőnégyzet is.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Lejátszólista részletek képernyő" image="/docs/guide/evermusic/evermusic-guide-playlists/img/playlists-detail-screen.webp" >}}
{{< /cards >}}

- **Lejátszás folytatása**: Az ehhez a lejátszólistához tartozó lejátszási pozíció visszaállítása.
- **Keresés**: Keresés elvégzése az aktuális lejátszólistában.
- **Összes lejátszása**: Az aktuális lejátszólista összes számának hozzáadása a lejátszóvárólistához.
- **Összes keverése**: Hasonló az „Összes lejátszásához", de keverés után adja hozzá a számokat a hanglejátszó várólistájához.
- **Offline mód**: Az összes szám letöltése ebből a lejátszólistából a helyi fájlokba. A lejátszólistához hozzáadott bármely új elem automatikusan letöltődik.

## További műveletek lejátszólistához a Lejátszólisták képernyőn

A lejátszólistára vonatkozó műveleteket a lejátszólista cím melletti „..." gombra koppintva érheti el. Az elérhető műveletek:

- **Összes lejátszása:** Az lejátszólista számait az új lejátszóvárólistához adja.
- **Következő lejátszása:** Az lejátszólista számait a meglévő lejátszóvárólistá tetejére adja.
- **Lejátszás később:** Az lejátszólista számait a meglévő lejátszóvárólistá aljára adja.
- **Kép szerkesztése:** A lejátszólista albumképének szerkesztése.
- **Offline mód engedélyezése:** Engedélyezi az offline módot a lejátszólistához. Ebben az esetben a meglévő és az új számok automatikusan letöltődnek. Az offline módról bővebben [itt](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/) olvashat.
- **Lista exportálása:** Ezt a lejátszólistát különböző formátumokban exportálhatja, ahogy [itt](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/) le van írva.
- **Hozzáadás az archívumhoz:** Ezt a lejátszólistát m3u fájllal, albumborítóval és az összes számmal archiválhatja, ahogy [itt](/docs/howto/how-to-archive-zip-playlists-albums-artists-and-genres-in-evermusic-flacbox-and-transfer-to) le van írva.
- **Dalok hozzáadása:** Több szám hozzáadása az aktuális lejátszólistához.
- **Átnevezés:** A lejátszólista átnevezése.
- **Lejátszási lista törlése:** A lejátszólista törlése a Zenei könyvtárból. Ne feledje, ez a művelet nem vonható vissza.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Lejátszólistához tartozó további műveletek menü" image="/docs/guide/evermusic/evermusic-guide-playlists/img/playlists-more-actions-for-separate-playlist.webp" >}}
{{< /cards >}}

## További műveletek lejátszólistához a Lejátszólista részletek képernyőn

A lejátszólistára vonatkozó műveleteket a jobb felső sarokban lévő „..." gombra koppintva érheti el. Az elérhető műveletek:

- **Kiválasztás:** Aktiválja a számkiválasztási módot, amely hasznos több szám törlésénél a lejátszólistából vagy sorrendjük módosításánál.
- **Következő lejátszása:** Az lejátszólista számait a meglévő lejátszóvárólistá tetejére adja.
- **Lejátszás később:** Az lejátszólista számait a meglévő lejátszóvárólistá aljára adja.
- **Dalok hozzáadása:** Új dalok hozzáadása a lejátszólistához.
- **A dalok sorrendjének megváltoztatása:** A lejátszólistában lévő dalok sorrendjének kézi módosítása fogd és húzd módszerrel.
- **Átnevezés:** Az aktuális lejátszólista átnevezése.
- **Kép szerkesztése:** Az aktuális lejátszólista albumborítójának szerkesztése.
- **Lista exportálása:** Ezt a lejátszólistát különböző formátumokban exportálhatja. Bővebben [itt](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/) olvashat.
- **Hozzáadás az archívumhoz:** Az aktuális lejátszólistát az összes számmal és m3u fájllal tömörítheti. Bővebben [itt](/docs/howto/how-to-archive-zip-playlists-albums-artists-and-genres-in-evermusic-flacbox-and-transfer-to) olvashat.
- **Rendezés:** A lejátszólistában lévő számok sorrendjének módosítása. A rendezési lehetőségek: „A szám címe", „A szám sorszáma", „Album", „Előadó", „Albumbeli előadó", „Műfaj", „Szerző", „Értékelés", „Év", „Ütések per perc", „Időtartam", „Fájlnév", „Fájl módosítási dátuma", „Fájl létrehozási dátuma" és „Kézi". A „Kézi" rendezési lehetőség lehetővé teszi a dalok kézi átrendezését fogd és húzd módszerrel.
- **Keresés:** Egy adott szám keresése az aktuális lejátszólistában.
- **Rács/Lista:** A képernyő elrendezési megjelenítésének módosítása.
- **Lejátszási lista törlése:** A lejátszólista törlése a Zenei könyvtárból. Fontos, hogy ez a művelet nem törli a számokat a tárhelyről, és nem vonható vissza.

## Dalok sorrendjének módosítása egy lejátszólistában

A lejátszólistában lévő dalok sorrendjének módosításához koppintson a jobb felső sarokban lévő „..." gombra, és válassza a „Kiválasztás" lehetőséget a kiválasztási módba való belépéshez. Használja az átrendezési vezérlőt és a fogd és húzd mozdulatokat az egyes számok mellett, hogy felfelé vagy lefelé mozgassa azokat. Az átrendezési vezérlőre koppintva a szám a lista tetejére kerül. A kiválasztási módból való kilépéshez és a változások alkalmazásához koppintson a „Kész" gombra.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Dal sorrendjének módosítása egy lejátszólistában" image="/docs/guide/evermusic/evermusic-guide-playlists/img/playlists-change-songs-order.webp" >}}
{{< /cards >}}

## Lejátszólista borítókép módosítása

A lejátszólista borítóképének módosításához koppintson a jobb felső sarokban lévő „..." gombra, és válassza a „Kép szerkesztése" lehetőséget. Válasszon képet az elérhető forrásokból, és erősítse meg a változásokat a „Kész" gombra koppintva.

## Dalok hozzáadása egy lejátszólistához

Nyissa meg a lejátszólistát, koppintson a jobb felső sarokban lévő „..." gombra, majd válassza a „Dalok hozzáadása" lehetőséget a párbeszéd megnyitásához. Válassza ki a hozzáadni kívánt számokat, és erősítse meg a változásokat a „Kész" gombra koppintva.

## Több dal törlése egy lejátszólistából

Nyissa meg a lejátszólistát, koppintson a jobb felső sarokban lévő „..." gombra, és válassza a „Kiválasztás" lehetőséget a kiválasztási módba való belépéshez. Válassza ki a törölni kívánt számokat, és koppintson a képernyő alján lévő „Törlés a lejátszási listából" gombra. Erősítse meg a változásokat a „Kész" gombra koppintva.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Kiválasztási mód egy lejátszólistában" image="/docs/guide/evermusic/evermusic-guide-playlists/img/playlists-selection-mode-in-playlist-details-screen.webp" >}}
{{< /cards >}}

## Szám beállítások

A lejátszólistában minden számhoz van egy műveletek listája, amelyet a „..." gombra koppintva érhet el. Ha nem látja az összes műveletet, görgessen le a megtekintésükhöz. Törölheti a számot a lejátszólistából, letöltheti, szerkesztheti a hangjelzőket és még sok mást.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Szám beállítások menü egy lejátszólistában" image="/docs/guide/evermusic/evermusic-guide-playlists/img/playlists-track-options.webp" >}}
{{< /cards >}}

- **Következő lejátszása:** A számot a lejátszóvárólistá tetejére adja.
- **Lejátszás később:** A számot a lejátszóvárólistá aljára fűzi.
- **Hozzáadás a lejátszási listához:** A számot egy lejátszólistához adja.
- **Hozzáadás a kedvencekhez:** A számot kedvencként jelöli meg a gyors hozzáféréshez.
- **Letöltés:** A számot offline elérhetővé teszi. Megjelenik az átviteli várólistában, a „Helyi fájlok" fülön, valamint a Könyvtár „Helyi fájlok" részében.
- **Audiocímkék szerkesztése:** Megnyitja a beépített jelzőszerkesztőt a szám metaadatainak módosításához.
- **Megnyitás itt:** Exportálja a számot és megnyitja egy másik alkalmazásban.
- **Megjelenítés mappában:** Felfedi a mappát, ahol a hangfájl található.
- **Megjelenítés a Finderben:** A Macről importált fájlok esetén ez a művelet felfedi a mappát, ahol a hangfájl a Mac számítógépen található.
- **Törlés a lejátszási listából:** Törli a számot a lejátszólistából.
- **Törlés a felhőtárhelyről:** Törli a számot a lejátszólistából és a kapcsolódó felhőszolgáltatásból. Ne feledje, ez a művelet nem vonható vissza.
- **Törlés a könyvtárból:** Törli a számot a zenei könyvtárból, miközben érintetlenül hagyja a fájlt a tárhelyen.

## Akadálymentesség

Alkalmazásunk teljes mértékben akadálymentesített a VoiceOver technológiával, biztosítva, hogy minden összetevőnek jól megtervezett felirata és leírása legyen. Amikor a VoiceOver aktív, az alkalmazás szöveges módra fordítja a felhasználói felületet, csak akadálymentes és hasznos elemeket jelenítve meg a navigáció sebességének és kényelmének javítása érdekében. A szöveges módot a Beállítások > Akadálymentesség > Szöveges mód menüpontban is aktiválhatja.

A szám pozíciójának beállításához lejátszólistában VoiceOver-rel:

1. Nyisson meg egy lejátszólistát, és koppintson a „Több" gombra.
2. Válassza „A dalok sorrendjének megváltoztatása" lehetőséget. A nézet szerkesztési módra vált.
3. Koppintson a szám cím melletti átrendezési jelzőre a fókusz megadásához.
4. Gyorsan koppintson kétszer az átrendezési jelzőre. A második koppintásnál ne engedje el az ujját — tartsa addig, amíg egy hang nem jelzi, hogy a cella kész az áthelyezésre.
5. Most áthelyezheti a cellát egy új pozícióba.

Más összetevők a rendszer által biztosított VoiceOver mintázatoknak megfelelően működnek.
