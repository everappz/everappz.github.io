---
title: "Hogyan kapcsolja be a zenei vizualizálót zenehallgatás közben iPhone-on, iPaden és Macen"
date: 2026-07-24
description: "Teljes útmutató a zenei vizualizáló használatához, miközben zenét hallgat iPhone-on, iPaden és Macen. Ismerje meg, hogyan kapcsolja be az Evermusicban és a Flacboxban, hogyan reagál a valós idejű Milkdrop (projectM) látvány a zenéjére, a képernyőn megjelenő vezérlőket, hogyan váltson előbeállítást vagy használja az Automatikus módot, és hogyan fut iOS-en és macOS-en OpenGL-lel és 500 előbeállítással."
keywords: ["zenei vizualizáló iPhone", "zenei vizualizáló iPad", "zenei vizualizáló Mac", "vizualizáló zenehallgatás közben", "hogyan kapcsolja be a zenei vizualizálót", "vizualizáló aktiválása iPhone", "Evermusic vizualizáló", "Flacbox vizualizáló", "Milkdrop iOS", "projectM iOS", "Milkdrop előbeállítások", "hangvizualizáló alkalmazás", "500 vizualizáló előbeállítás", "OpenGL zenei vizualizáló", "iTunes vizualizáló alternatíva", "trippy zenei látvány iPhone", "spektrum vizualizáló iOS", "teljes képernyős zenei vizualizáló"]
tags: ["Evermusic", "Flacbox", "Vizualizáló", "Útmutató", "Milkdrop", "projectM", "OpenGL", "iOS", "macOS", "Előbeállítások", "Zenelejátszó"]
readingTime: 9
---

{{< ls-author-byline >}}

**Rövid válasz:** Az [Evermusic](/products/evermusic) és a [Flacbox](/products/flacbox) is rendelkezik egy teljes képernyős **zenei vizualizálóval**, amely mozgó, színes látványt fest az Ön zenéjével egy ütemben. Nyissa meg az **Épp játszott** lejátszóból (**⋯ Több > Vizualizáció**) vagy a **Beállítások > Vizualizáció** menüből, majd válasszon egy előbeállítást vagy az **Automatikus** módot, és koppintson a **Vizualizáció indítása** gombra. A vizualizáló képernyőn koppintson egyszer a vezérlők megjelenítéséhez vagy elrejtéséhez, és használja az **Előző** és **Következő** nyilakat a látvány váltásához. A jól ismert **Milkdrop (projectM)** motort használja **500 előbeállítással**, **OpenGL**-lel renderel, és **iPhone-on, iPaden és Macen** működik. A lépések mindkét alkalmazásban azonosak. A teljes lépések alább.

{{< cards cols="1">}}
{{< ls-card title="" subtitle="Zenei vizualizáló: Starfield Sectors előbeállítás" image="/docs/howto/how-to-turn-on-a-music-visualizer-while-playing-music-on-iphone-ipad-mac/music-visualizer-starfield-sectors-preset.webp" imageStyle="border-radius: clamp(14px, 2vw, 28px);" >}}
{{< /cards >}}

## Mi az a vizualizáló?

A vizualizáló egy mozgó fényshow, amely valós időben reagál az Ön zenéjére. Ahogy a dal szól, a hang vezérli a képernyőn a formákat, színeket és mozgást, így a csendes pillanatok nyugodtnak tűnnek, a hangosak pedig energiával robbannak. Nagyszerű egy nagy képernyőn, Macen, vagy csak arra, hogy új módon élvezze a zenét. Ugyanez a vizualizáló mind az **Evermusicba**, mind a **Flacboxba** beépített, és mindegyikben ugyanúgy működik.

A motorháztető alatt **Milkdrop-stílusú előbeállításokat** használ a nyílt forráskódú **projectM** motoron keresztül, ugyanaz a látványcsalád, amelyre sokan emlékeznek az asztali zenelejátszókból. Minden előbeállítás egy másik animált jelenet, és az alkalmazás **500 darabbal** érkezik. A látványt **OpenGL**-lel rajzolja a sima, GPU-gyorsított animációért.

## Hogyan kapcsolja be a vizualizálót

Két módon nyithatja meg, és ezek azonosak az Evermusicban és a Flacboxban.

**A lejátszóból (leggyorsabb):**

1. Nyissa meg az **Épp játszott** lejátszó képernyőt.
2. Koppintson a **⋯ (Több)** gombra.
3. Koppintson a **Vizualizáció** lehetőségre.

**A Beállításokból:**

1. Lépjen a **Beállítások** fülre.
2. Koppintson a **Vizualizáció** lehetőségre.

Bármelyik módon az **előbeállítás-választóra** jut.

## Az előbeállítás-választó

Az előbeállítás-választó egy egyszerű lista, ahol kiválasztja, hogyan induljon a vizualizáló:

- **Automatikus** a lista tetején ül. Válassza ki, hogy az alkalmazás magától keverje az előbeállításokat, **30 másodpercenként** újra váltva egy sima **áttűnéssel**. Ez a legegyszerűbb módja a show élvezésének anélkül, hogy bármihez hozzáérne.
- **Bármely megnevezett előbeállítás** (a lista név szerint rendezett) azon a pontos látványon indítja a vizualizálót. Az utoljára használt előbeállítást megjegyzi és kiemeli, így könnyű újra megtalálni.

Miután meghozta döntését, koppintson a **Vizualizáció indítása** gombra, és a teljes képernyős show elkezdődik. Ahogy az alkalmazás fogalmaz: *„Válasszon ki egy előbeállítást az indításhoz, vagy használja az Automatikus módot, amely az előbeállításokat véletlenszerű sorrendben váltogatja, 30 másodpercenként sima átúsztatással.”*

## A vezérlők a vizualizáló képernyőn

A vizualizáló teljes képernyőn fut, hogy semmi ne kerüljön a látvány útjába. **Koppintson bárhová egyszer** a vezérlők előhozásához, és koppintson újra (vagy csak várjon néhány másodpercet) az elrejtésükhöz, hogy tiszta, teljes képernyős képet kapjon.

Amikor a vezérlők látszanak, ezt fogja látni:

- **Előbeállítás címe és számlálója (felül középen).** Az aktuális előbeállítás neve, alatta egy számlálóval, mint **429 / 500**, így mindig tudja, melyiket nézi és hány van. A fenti képernyőképen az aktuális előbeállítás a **Starfield Sectors**.
- **Előző és Következő nyilak (alul).** Koppintson a **Következő (>)** gombra, hogy a következő látványra ugorjon, vagy az **Előző (<)** gombra, hogy visszalépjen. Így kézzel lapozhat az előbeállítások között, amíg nem talál egyet, amely tetszik.
- **Bezárás gomb (felső sarok).** Koppintson rá, hogy elhagyja a vizualizálót és visszatérjen az alkalmazásba.

A képernyő **ébren is marad**, amíg a vizualizáló be van kapcsolva, így nem halványul el vagy zárol le a show közepén.

## Hogyan váltson előbeállítást

Két egyszerű módon válthatja a látványt:

1. **Kézzel.** Koppintson a képernyőre a vezérlők megjelenítéséhez, majd használja az **Előző** és **Következő** nyilakat, hogy egyesével haladjon az előbeállítások között. A cím és a számláló felül frissül, ahogy halad, és az alkalmazás megjegyzi az utolsó előbeállítást, amelyen megállt, a következő alkalomra.
2. **Automatikusan.** Indítsa a vizualizálót **Automatikus** módban (az előbeállítás-választóból). Az alkalmazás ekkor átkeveri Önnek az előbeállításokat, 30 másodpercenként váltva egy gyengéd áttűnéssel, így a show magától folyamatosan változik.

## iPhone, iPad és Mac

A vizualizáló az Evermusicban és a Flacboxban is működik, **iOS-en és macOS-en**:

- **iPhone-on és iPaden** kitölti a képernyőt, és **OpenGL ES**-szel rajzolódik, így sima marad még Retina kijelzőn is.
- **Macen** az alkalmazás a saját ablakában nyitja meg a vizualizálót, és natív **asztali OpenGL**-lel rajzolja, így ugyanazt a reaktív Milkdrop látványt kapja a nagy képernyőn.

Bármelyik módon a látvány pontosan a lejátszott hangra reagál, legyen az egy helyi FLAC fájl, egy szám egy felhőmeghajtóról vagy médiaszerverről, vagy egy internetes rádióadás.

## Tippek

- **Koppintson egyszer a vezérlők elrejtéséhez** a tiszta, teljes képernyős képért, majd koppintson újra, hogy visszahozza őket.
- **Próbálja ki az Automatikus módot** először, majd váltson az előbeállítások kézi választására, ha megtalálta a stílusokat, amelyek tetszenek.
- **A számláló (mint 429 / 500)** segít megjegyezni a kedvenceket, így visszalapozhat egy előbeállításhoz, amelyet élvezett.
- **Hagyja szólni.** A látvány követi a zenét, így minél dinamikusabb a szám, annál jobban mozog a jelenet.
- **Macen** átméretezheti a vizualizáló ablakát, hogy illeszkedjen a kijelzőjéhez vagy egy második képernyőhöz.

## GYIK

{{% ls-details title="Hogyan kapcsolom be a vizualizálót az Evermusicban vagy a Flacboxban?" closed="true" %}}
Nyissa meg az Épp játszott lejátszót, koppintson a ⋯ (Több) gombra, és válassza a Vizualizáció lehetőséget. Megnyithatja a Beállítások > Vizualizáció menüből is. Ezután válasszon egy előbeállítást (vagy az Automatikus módot), és koppintson a Vizualizáció indítása gombra. A lépések mindkét alkalmazásban azonosak.
{{% /ls-details %}}

{{% ls-details title="Mire épül a vizualizáló?" closed="true" %}}
A nyílt forráskódú projectM motort használja, amely Milkdrop-stílusú előbeállításokat játszik le. Ezek az animált, zenére reagáló látványok, amelyeket sokan ismernek az asztali zenelejátszókból. Az Evermusic és a Flacbox is 500 előbeállítást tartalmaz, és OpenGL-lel rajzolja őket.
{{% /ls-details %}}

{{% ls-details title="Hány vizualizáló előbeállítás van?" closed="true" %}}
500 előbeállítás. Mindegyik egy másik animált jelenet, és mozoghat köztük a Következő és Előző nyilakkal, vagy hagyhatja, hogy az Automatikus mód átkeverje őket Önnek.
{{% /ls-details %}}

{{% ls-details title="Reagál a vizualizáló a zenére?" closed="true" %}}
Igen. A látvány valós időben reagál a lejátszott hangra, így a formák, színek és mozgás a szám ütemével és energiájával változnak. Helyi fájlokkal, felhőmeghajtókkal, médiaszerverekkel és internetes rádióval működik.
{{% /ls-details %}}

{{% ls-details title="Hogyan váltok vizualizáló előbeállítást?" closed="true" %}}
Koppintson a képernyőre egyszer a vezérlők megjelenítéséhez, majd használja az Előző és Következő nyilakat alul, hogy az előbeállítások között mozogjon. A név és a számláló felül (például 429 / 500) frissül, ahogy váltja őket. Automatikus módban is indíthat, hogy az alkalmazás automatikusan váltsa az előbeállításokat.
{{% /ls-details %}}

{{% ls-details title="Mi az az Automatikus mód?" closed="true" %}}
Az Automatikus mód, amelyet az előbeállítás-választóból választhat, magától keveri az előbeállításokat, 30 másodpercenként újra váltva egy sima áttűnéssel. Ez a legegyszerűbb módja a show élvezésének anélkül, hogy megérintené a képernyőt.
{{% /ls-details %}}

{{% ls-details title="Hogyan rejtem el a képernyőn megjelenő vezérlőket?" closed="true" %}}
Koppintson a képernyőre egyszer a vezérlők elrejtéséhez a tiszta, teljes képernyős nézetért, és koppintson újra, hogy visszahozza őket. A vezérlők maguktól is elrejtőznek néhány másodperc után.
{{% /ls-details %}}

{{% ls-details title="Működik a vizualizáló Macen?" closed="true" %}}
Igen. Macen az Evermusic és a Flacbox is a saját ablakában nyitja meg a vizualizálót, és natív asztali OpenGL-lel rajzolja, így ugyanazt a zenére reagáló Milkdrop látványt kapja egy nagy képernyőn.
{{% /ls-details %}}

{{% ls-details title="Működik a vizualizáló iPhone-on és iPaden?" closed="true" %}}
Igen. iPhone-on és iPaden teljes képernyőn fut, OpenGL ES-szel rajzolva a sima animációért Retina kijelzőkön.
{{% /ls-details %}}

{{% ls-details title="Elhalványul vagy lezárul a képernyőm, miközben a vizualizáló fut?" closed="true" %}}
Nem. Az alkalmazás ébren tartja a képernyőt, amíg a vizualizáló be van kapcsolva, így a show-t nem szakítja meg a kijelző elhalványulása vagy lezárása.
{{% /ls-details %}}

{{% ls-details title="Megjegyzi az alkalmazás a kiválasztott előbeállításomat?" closed="true" %}}
Igen. Az utoljára kiválasztott előbeállítás elmentődik és kiemelődik az előbeállítás-választóban, így könnyű visszatérni a kedvencéhez.
{{% /ls-details %}}

{{% ls-details title="Hol jelenik meg az aktuális előbeállítás neve?" closed="true" %}}
A vizualizáló képernyő felső közepén, egy számlálóval együtt, mint 429 / 500, amely megmutatja, melyik előbeállításon van a teljes készletből.
 A példa képernyőképen az előbeállítás a Starfield Sectors.
{{% /ls-details %}}
