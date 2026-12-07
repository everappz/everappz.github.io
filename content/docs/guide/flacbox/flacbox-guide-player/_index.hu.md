---
title: "Hanglejátszó"
date: 2020-02-01
description: "Ismerje meg, hogyan használja a Flacbox audiojátszóját iPhone-on, iPaden és Macon. Vezérelje a lejátszást, kezelje a sorokat, konfigurálja az FFmpeg / rendszer hangmotort, változtassa meg a mintavételezési frekvenciát, hangmagasság-korrekciót, IO puffer időtartamát, equalizert, audio könyvjelzőket, AirPlay 2-t, Google Cast-ot, CarPlay-t, widgeteket és Mac billentyűparancsokat."
keywords: [
  "Flacbox lejátszó útmutató", "audiojátszó beállítások", "Flacbox equalizer",
  "AirPlay zene streaming", "Google Cast zene", "audio könyvjelzők",
  "Flacbox lejátszási sor", "Flacbox ismétlés keverés", "Flacbox hangerő vezérlés",
  "macOS mini lejátszó", "VoiceOver zene app",
  "Flacbox FFmpeg", "Flacbox hangmagasság-korrekció", "Flacbox mintavételezési frekvencia",
  "Flacbox külső DAC", "Flacbox surround hang", "Flacbox IO puffer",
  "Flacbox lejátszási sebesség", "Flacbox alvásidőzítő"
]
tags: ["útmutató", "flacbox", "lejátszó"]
readingTime: 14
---


Az Audiojátszó az alkalmazás fő képernyője, ahol vezérli a zenét és a legtöbb lejátszási funkciót. Itt végzi a Flacbox hi-res hangmotor — a rendszer kodekekre és a beépített **FFmpeg** könyvtárra épülve — a nehéz munkát. Nézzük meg, hogyan használhatja.

## Az Audiojátszó elérése

A teljes képernyős lejátszóhoz a mini lejátszó sávból juthat. iPhone-on a mini lejátszó a főképernyő alján található. iPaden és Macen a bal oldalon található. A mini lejátszó iPhone-on való elrejtéséhez koppintson rá egyszer, és húzza le. A teljes képernyős lejátszó teljes bezárásához koppintson a bezárás gombra a jobb alsó sarokban.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audiojátszó főképernyő" image="/docs/guide/flacbox/img/audio-player-main-screen.webp" >}}
{{< /cards >}}

## Támogatott hangformátumok

A Flacbox a legnépszerűbb hangformátumokat játssza le — mind az Apple rendszer kodekjeit, mind a beépített FFmpeg motor által kezelt formátumokat:

3g2, 3gp, 3gp2, 3gpp, 8svx, aa, aac, aax, ac3, act, adt, adts, aif, aifc, aiff, alac, amr, amv, ape, asf, au, avi, awb, caf, cavs, cdda, cue, dct, dff, drc, dsf, dss, dvf, dvr-ms, ec3, f4a, f4b, f4p, f4v, flac, flv, gif, gifv, gsm, gxf, h261, h263, h264, ifv, iklax, ivf, ivs, l16, latm, loas, m2t, m2ts, m2v, m3u, m3u8, m4a, m4b, m4p, m4r, m4v, mka, mkv, mmf, mng, mod, mogg, mov, mp1, mp2, mp3, mp4, mp4v, mpa, mpc, mpe, mpeg, mpg, mpv, msv, mts, mxf, nsf, nsv, nut, oga, ogg, ogv, opus, pcm, pls, qt, ra, raw, rm, rmvb, roq, rv, sln, snd, svi, tod, tta, vob, voc, vox, vtt, w64, wav, wave, webm, wma, wmv, wv, xhe, xmv, y4m, yuv.

Ez gyakorlatilag minden modern veszteséges és veszteségmentes formátumot lefed, amely egy személyes zenegyűjteményben előfordulhat.

## Lejátszás vezérlők

A lejátszó képernyő alján megtalálja a Lejátszás, Szünet, Következő szám és Előző szám gombokat. Vannak opcionális gombok is, mint az Ugrás előre és az Ugrás vissza, amelyeket az alkalmazás beállításaiban engedélyezhet (hangoskönyvekhez hasznosak). Gyorsan előre- vagy visszatekerhet a Következő / Előző gombokat nyomva tartva. A szám egy adott részére való ugráshoz húzza a lejátszási csúszkát.

## Ismétlés és keverés

Koppintson az ismétlés gombra az ismétlési módok közötti váltáshoz:

- **Ismétlés: Összes** — a lejátszási sorban lévő összes számot ismétli.
- **Ismétlés: Egy** — csak az aktuális számot ismétli.
- **Ismétlés: Leállítás** — szünetel, amikor az aktuális szám véget ér.
- **Ismétlés: Deaktiválva** — egyszer lejátssza a sort ismétlés nélkül.

Használja a **Keverés** gombot a sorban lévő számok sorrendjének véletlenszerűsítéséhez.

## Hangerő vezérlés

Nyissa meg a Hangbeállítások képernyőt a lejátszás vezérlők alatti hangikon megnyomásával a hangerő csúszka eléréséhez. Itt talál gombokat is a **Google Cast** és **AirPlay** számára a lejátszás gyors átváltásához egy másik eszközre.

## Google Cast (Chromecast)

Google Cast felhasználók számára a **Cast** ikon megjelenik a lejátszó alján. Koppintson rá egy eszköz kiválasztásához és a streaming megkezdéséhez. Győződjön meg arról, hogy az eszköze és a Google Cast vevő ugyanazon a Wi-Fi hálózaton vannak. Megjegyzés: nem minden hangformátum kompatibilis a Google Casttal, egyes hi-res formátumokat át kell kódolni.

## AirPlay

Az AirPlay esetén keresse az **AirPlay** gombot a lejátszó alján. Koppintson rá és válasszon eszközt a streaminghez. A Flacbox támogatja az **AirPlay 2**-t, így egyszerre több HomePodra, Apple TV-re vagy AirPlay 2-kompatibilis hangszóróra tud lejátszani.

## Audio equalizer

A Flacbox tartalmaz egy **10 sávos equalizert** iPod-stílusú előbeállításokkal. Koppintson a Hangszínszabályzó lehetőségre a hangerő nézeten, majd kapcsolja be a jobb felső sarokban. Használhat előbeállításokat, mint az Acoustic és Bass Booster, vagy állítsa be az egyes frekvenciasávokat csúszkákkal. Készítse el saját előbeállításait, mentse azokat bármilyen névvel, és növelje az általános hangerőt a preamplifikátorral. Részletesebb útmutató az equalizer használatáról [itt](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox) érhető el.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audiojátszó Equalizer" image="/docs/guide/flacbox/img/audio-player-equalizer.webp" >}}
{{< /cards >}}

## Lejátszó mód eszköztár

Néhány lejátszóstílusnál van egy dedikált eszköztár a teljes képernyős lejátszó tetején. Ez az eszköztár három hasznos gombot tartalmaz:

- **Keresés** — gyorsan megtalálhat egy adott számot a lejátszási sorban.
- **Sebesség** — állítsa be a lejátszási sebességet 0,02×-tól 3,00×-ig. Tökéletes hangoskönyvekhez, podcastokhoz és előadásokhoz. Koppintson a **Normál** lehetőségre az alapértelmezett sebességhez való visszatéréshez.
- **Könyvjelzők** — számonként több könyvjelzőt hozhat létre. A könyvjelzők használatáról teljes útmutató [itt](/docs/howto/how-to-listen-to-audiobooks-on-iphone-ipad-mac-using-evermusic) érhető el.

## Lejátszási sor

A lejátszási sor megtekintéséhez koppintson az aktuális dal jobb oldalán lévő sor gombra. A sorban lévő minden dalhoz elérhető további műveletek — koppintson a három pontra a megtekintésükhez. Egy dal sorban való átrendezéséhez használja a cím melletti átrendezés jelzőt és húzza új pozícióba.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Lejátszási sor" image="/docs/guide/flacbox/img/playback_queue.webp" >}}
{{< /cards >}}

## Megjegyzések / Dalszövegek

A szám megjegyzéseinek, beágyazott dalszövegek és LRC fájlok megtekintéséhez kövesse az alábbi lépéseket:

1. Nyissa meg a **Beállítások** menüt.
2. Menjen a **Hanglejátszó** lehetőségre.
3. Válassza a **Személyre szabás** lehetőséget.
4. Koppintson a **Műveletek a főképernyőn** lehetőségre.
5. Engedélyezze a **Dalszövegek** lehetőséget.

Ezt követően koppintson a képernyő alján lévő lejátszási sor gombra többször a borítókép / sor nézet és a megjegyzések nézet közötti váltáshoz. A Megjegyzések képernyőn görgessen jobbra a **Megjegyzések**, a **Beágyazott dalszövegek** és az **LRC fájl** közötti váltáshoz. Részletes útmutató [itt](/docs/howto/how-to-add-and-view-comments-to-your-audio-tracks-on-iphone-ipad-and-mac-with-evermusic-and-flacbox) érhető el.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Dalszövegek és megjegyzések képernyő" image="/docs/guide/flacbox/img/lyrics-screen.webp" >}}
{{< /cards >}}

## Beállítások menü

A lejátszási sorban lévő minden dalhoz tartozik egy menü további műveletekkel, amely a dal neve melletti hárompontos gombra koppintva érhető el.

- **Következő lejátszása** — hozzáadja a dalt a lejátszósor tetejéhez.
- **Hozzáadás a lejátszási listához** — a dalt egy lejátszási listába foglalja, új lista létrehozásának lehetőségével.
- **Hozzáadás a kedvencekhez** — kedvencként jelöli a dalt a gyors elérés érdekében.
- **Letöltés** — a dalt a helyi fájlokba menti; megjelenik a **Helyi fájlok** lapon és a **Fájlok ebben az alkalmazásban** szakaszban.
- **Audiocímkék szerkesztése** — megnyitja a beépített audio tagok szerkesztőjét a hiányzó metaadatok javításához; ez a tárhelyén lévő dalt módosítja.
- **Megjelenítés mappában** — megmutatja a mappát, ahol a hangfájl tárolva van.
- **Megjelenítés a Finderben** — a Macéről importált fájlok esetén megmutatja azt a mappát, ahol a hangfájl a Macen található.
- **Megnyitás itt:** — exportálja a hangfájlt egy másik alkalmazásba.
- **Törlés a lejátszási sorból** — eltávolítja a kiválasztott dalt az audiojátszó sorából.
- **Törlés a felhőtárhelyről** — törli a dalt mind a zenetárból, mind a felhőtárhelyről. **Ez a művelet visszafordíthatatlan.**
- **Törlés a helyi fájlokból** — törli a dalt mind a zenetárból, mind a helyi tárhelyről. **Ez a művelet visszafordíthatatlan.**
- **Törlés a könyvtárból** — törli a dalt a zenetárból, miközben a fájl a tárhelyen marad.

Ugyanezek a lehetőségek érhetők el a lejátszási sorban éppen lejátszott elemhez is, a szám címe melletti **További műveletek** ikonra koppintva.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Beállítások a lejátszási sorban lévő elemhez" image="/docs/guide/flacbox/img/options-for-item-in-playback-queue.webp" >}}
{{< /cards >}}

## További lejátszó műveletek

Koppintson az aktuálisan lejátszott dal nevének bal oldalán lévő **További műveletek** "..." gombra a további műveletek megtekintéséhez.

- **Lejátszás folytatása** — onnan folytatja, ahol abbahagyta, a lejátszási sorral és a médiapozícióval együtt. Különösen hasznos hangoskönyvekhez. Az alkalmazás beállításaiban aktiválható.
- **Keresés** — gyorsan megtalálhat egy adott számot az audiojátszó sorában.
- **Könyvjelzők** — megtekintheti a létrehozott audio könyvjelzők listáját.
- **Dalszövegek** — megtekintheti a szám megjegyzéseit és beágyazott dalszövegeit, valamint az LRC fájlokat. Teljes útmutató [itt](/docs/howto/how-to-add-and-view-comments-to-your-audio-tracks-on-iphone-ipad-and-mac-with-evermusic-and-flacbox).
- **Sebesség** — beállíthatja a lejátszási sebességet ízlése szerint.
- **Legutóbbiak** — hozzáférhet a nemrég lejátszott dalok listájához.
- **Kedvencek** — megtekintheti kedvenc dalainak gyűjteményét.
- **Hangszínszabályzó** — aktiválhatja a hangszínszabályzót.
- **Alvásidőzítő** — beállíthat egy időzítőt a lejátszás leállítására egy meghatározott időintervallum után. Kiváló, ha zenére szeretne elaludni.
- **Lejátszási sor mentése lejátszási listába** — az aktuális lejátszási sort új lejátszási listaként menti.
- **Lejátszási sor törlése** — kiüríti a lejátszási sort, és leállítja a lejátszást.
- **Beállítások** — hozzáférhet az audiojátszó beállításaihoz.
- **Súgó** — segítséget és útmutatást kap.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audiojátszó További műveletek képernyő" image="/docs/guide/flacbox/img/audio-player-more-actions-screen.webp" >}}
{{< /cards >}}

## Audio könyvjelzők

Ez a funkció lehetővé teszi, hogy több könyvjelzőt hozzon létre a zenetárban lévő számokhoz — tökéletes hangoskönyvekhez, előadásokhoz, hosszú DJ miksekhez vagy kedvenc szám refrén jelöléséhez.

Új könyvjelző létrehozásához:

- Kezdje el a kívánt dal lejátszását.
- Nyissa meg a lejátszó képernyőt.
- Koppintson a **Könyvjelzők** gombra a lejátszó mód eszköztáron.
- Válassza a **Könyvjelző hozzáadása** lehetőséget.
- Válassza ki a könyvjelző idejét, és koppintson a **Kész** gombra a jobb felső sarokban.

Az aktuális szám könyvjelzőinek szerkesztése egyszerű: koppintson a jobb felső sarokban a **Szerkesztés** gombra a szerkesztési mód megnyitásához. Ebben a módban átrendezheti és törölheti a könyvjelzőket, módosíthatja a könyvjelzők idejét, és megváltoztathatja a címüket. Az audio könyvjelzőkről részletesebb útmutató [itt](/docs/howto/how-to-listen-to-audiobooks-on-iphone-ipad-mac-using-evermusic) érhető el.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Audio könyvjelzők képernyő" image="/docs/guide/flacbox/img/audio-bookmarks.webp" >}}
{{< /cards >}}

## Legutóbbiak és kedvencek

A lejátszó képernyőn koppintson a három pontra a Legutóbbiak és Kedvencek eléréséhez. Mindkét szakaszban kereshet dalokat, lejátszhatja vagy összekeverheti az összeset, exportálhatja és törölheti a listát. Részletes útmutató a dal listák exportálásáról [itt](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/) érhető el.

## Apple CarPlay (iPhone)

Csatlakoztassa iPhone-ját autójához USB-n vagy vezeték nélküli Apple CarPlay segítségével, és a Flacbox megjelenik a CarPlay kezdőképernyőjén, készen arra, hogy vezetés közben biztonságosan zenét játsszon le. A CarPlay felület dedikált lapokat tartalmaz a Könyvtárhoz, Kapcsolatokhoz, Helyi fájlokhoz és Beállításokhoz, és a lejátszásvezérlők, a keverés, az ismétlés, a lejátszási sor kezelése és a hangszínszabályzó mind elérhetők anélkül, hogy kézbe kellene vennie a telefonját. A CarPlay élményt tovább konfigurálhatja a Beállítások → CarPlay menüpontban — rendezési beállítások, lapozás, színséma, a képek betöltése, valamint egy lehetőség a lejátszás automatikus szüneteltetésére, amikor a CarPlay csatlakozik.

[Olvassa el a teljes CarPlay útmutatót](/docs/howto/how-to-play-your-own-music-on-iphone-using-carplay/).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Apple CarPlay-en" image="/docs/guide/flacbox/img/carplay-main.webp" >}}
{{< /cards >}}

## Kezdőképernyő widgetek (iPhone & iPad)

A Flacbox támogatja az iOS kezdőképernyő és záróképernyő widgeteket, így egy pillantással láthatja és vezérelheti a lejátszást. Győződjön meg arról, hogy a Widgetek engedélyezve vannak a Beállítások → Widgetek → Widgetek engedélyezése menüpontban, majd nyomja meg hosszan a kezdőképernyőt vagy záróképernyőt, koppintson a **+** gombra, keresse meg a **Flacboxot**, és adjon hozzá egy widgetet. A widget lejátszás közben frissül, és megjeleníti az éppen lejátszott szám borítóját, címét és előadóját.

## Mini lejátszó ablak (csak Mac)

A Mac felhasználók kompakt, mindig a többi ablak felett lebegő mini lejátszót használhatnak. Vigye a kurzort a Flacbox ablak jobb alsó sarkára, méretezze le a legkisebb méretére, majd koppintson az összecsukás gombra. A menüsor **Ablak → Ablakok megjelenítése mindig felül** parancsával az összes többi ablak felett tarthatja — tökéletes, ha a zenevezérlőket láthatóan szeretné tartani, miközben egy másik alkalmazásban dolgozik.

## Billentyűparancsok (csak Mac)

Mac felhasználók számára az állapotsorban elérhető egy rendszerszintű lejátszás menü billentyűparancsokkal. Például a szóköz billentyűvel indíthatja el vagy szüneteltetheti a lejátszást. A Leállítás, Következő szám, Előző szám, Időugrás, Ismétlés, Keverés és Lejátszási sebesség parancsokhoz is tartoznak billentyűparancsok.

## Audiojátszó beállítások

A beállítások eléréséhez koppintson a Tovább gombra a lejátszó képernyőn, és válassza a Beállítások lehetőséget. Itt az alább felsorolt szakaszokat találja.

### Általános

Ezek a beállítások a hanglejátszó alapvető működését fedik le, beleértve a lejátszási sort, a hangkimenetet és a lejátszó állapotának mentését.

- **Ismétlés** — válassza ki, hogyan viselkedjen az audiojátszó, amikor egy szám véget ér:
  - **Összes** — újrajátssza az összes számot a sorban.
  - **Egy** — csak az aktuális számot ismétli.
  - **Leállítás** — szünetelteti a lejátszást, amikor az aktuális szám véget ér.
  - **Deaktiválva** — hagyja, hogy a sor végigmenjen ismétlés nélkül.
- **Keverés** — véletlenszerűsítse a számok sorrendjét. Kapcsolja be (**Aktiválva**) vagy ki (**Deaktiválva**) a kapcsolót.
- **Lejátszómotor** — válassza a lejátszáshoz használt hangmotort:
  - **Standard** — a beépített rendszerdekódert (AVPlayer) használja hardveres gyorsítással és alacsonyabb akkumulátorhasználattal. Ezzel a motorral a hangmagasság-korrekció és a hangkimenet mintavételi frekvenciájának beállítása nem érhető el.
  - **Univerzális** — az FFmpeg-et használja a médiaformátumok széles körének támogatásához, és lehetővé teszi a hangmagasság-korrekció és a hangkimenet mintavételi frekvenciájának beállítását.
  - **Hangeffektek** — a BASS™ motort használja, amely hangeffekteket, digitális jelfeldolgozást, hangmagasság-korrekciót és speciális lejátszási beállításokat kínál.
- **Hangkimenet mintavételi frekvenciája** — állítsa be a hangkimenet mintavételi frekvenciáját a hangminőség optimalizálásához, ami különösen külső DAC használatakor hasznos. Elérhető értékek: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** és **384 kHz**.
- **Hangkimeneti csatornák száma** — külső DAC-kal működő többcsatornás hangrendszerekhez adja meg a csatornák számát: **Mono, Sztereó, Center / Left / Right, Center / Left / Right / Surround, ITU BS.775-1, 5.1 Surround** és **SDDS**.
- **Hangkimenet preferált IO-puffer-időtartama** — konfigurálja a hanglejátszás bemeneti / kimeneti pufferének időtartamát. A késleltetés minimalizálására nagy felbontású hang lejátszásakor a szokásos érték körülbelül **5 ezredmásodperc (0,005 másodperc)**. Az elfogadható pufferméret a hardver- és szoftverkörnyezettől függ, ezért próbáljon ki különböző időtartamokat a céleszközön, és válassza azt, amely a legjobb egyensúlyt nyújtja az alacsony késleltetés és a hibamentes lejátszás között.
- **Hangkimeneti mód (csak iOS)** — konfigurálja a kevert hangkimeneti módot, hogy a Flacbox hangja más alkalmazásokéval keveredjen. Részletes útmutató [itt](/docs/howto/how-to-record-video-while-playing-music-on-iphone) érhető el.
- **Lejátszási pozíció mentése** — biztosítja, hogy az alkalmazás elmentse és visszaállítsa a zenei könyvtárában lévő dalok lejátszási pozícióját.
- **Lejátszási sor mentése** — elmenti a lejátszási sort az alkalmazás bezárása előtt. A lejátszás folytatásához az alkalmazás újbóli megnyitásakor koppintson a **Lejátszás folytatása** lehetőségre bármely mappa, album, előadó vagy műfaj tetején. Az egyes fájlok lejátszását is visszaállíthatja az adott számra koppintva.

Ha a **Lejátszási pozíció mentése** és a **Lejátszási sor mentése** is engedélyezve van, nyisson meg bármely mappát, albumot, előadót vagy műfajt, és a képernyő tetején megjelenik a **Lejátszás folytatása** gomb az utoljára mentett számmal és pozícióval. Koppintson rá, hogy pontosan ott folytassa, ahol abbahagyta.

### Személyre szabás

A személyre szabással testre szabhatja a hanglejátszó képernyő megjelenését, módosíthatja a főképernyőn, a lezárási képernyőn és az állapotsávon elérhető vezérlőket, és konfigurálhatja az időugrás-vezérlőket.

- **Hanglejátszó képernyőstílusa** — konfigurálja az elemek elhelyezkedését a hanglejátszó képernyőn.
- **Albumborítók görgetési stílusa** — konfigurálja az albumborítók preferált görgetési stílusát.
- **További elemek** — extra elemek engedélyezése a hanglejátszó képernyőn. A **Hangformátum adatai** az éppen lejátszott szám hangadatait jeleníti meg a borítókép felett; a **Hangerő-csúszka** a hangkimenet csúszkáját mutatja a lejátszásvezérlők alatt.
- **Műveletek a főképernyőn** — konfigurálja, mely gombok legyenek alapértelmezés szerint láthatók a fő hanglejátszó képernyőn: **Ismétlés és keverés mód, Következő szám, Előző szám, Ugrás vissza, Ugrás előre, Alvásidőzítő, Google Chromecast, AirPlay és Bluetooth, Hangszínszabályzó, Keresés, Könyvjelzők, Dalszövegek, Sebesség, Könyvjelző hozzáadása, Hozzáadás a kedvencekhez** és továbbiak.
- **Lejátszási vezérlők a lezárási képernyőn** — válassza ki, mely vezérlők jelenjenek meg a lezárási képernyőn. Lehetséges értékek: **Ugrás vissza, Ugrás előre, Könyvjelző hozzáadása, Hozzáadás a kedvencekhez**.
- **Ugrás előre** / **Ugrás vissza** — válassza ki az időintervallumot az egyes ugrásgombokhoz.

### Fájl betöltés

A fájlbetöltés során módosíthatja a dalok betöltéséhez használt hálózattípust. Elérhető lehetőségek: **Wi-Fi**, **Wi-Fi és mobil adat**.

- **Előzetes betöltési idő** — állítsa be a pufferelési idő intervallumát. Növelje ezt az értéket, ha gyenge a hálózati kapcsolata.
- **Közvetlen URL használata** — ha engedélyezve van, közvetlen URL-t használ a dal betöltéséhez, ha a szerver támogatja. Ez felgyorsíthatja a dalok betöltését, de befolyásolhatja a lejátszás stabilitását.

### Audio equalizer

Testre szabhatja a hangszínszabályzó beállításait. A hangszínszabályzó konfigurálásáról [itt](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox) olvashat bővebben.

### Lejátszási sebesség

Állítsa be a hanglejátszó lejátszási sebességét **0,02×-tól 3,00×-ig**. Koppintson a jobb felső sarokban lévő konfigurációs ikonra a **precíz módra** váltáshoz a finomabb beállításokhoz.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Flacbox Lejátszási sebesség képernyő" image="/docs/guide/flacbox/img/playback-speed.webp" >}}
{{< /cards >}}

### Hangmagasság-korrekció

Módosítsa a hangmagasság-korrekció beállításait az előre megadott értékekkel. A jobb felső sarokban lévő gombra koppintva válthat az előre megadott értékek és a precíz mód között. A hangmagasság-korrekció az **Univerzális** és a **Hangeffektek** lejátszómotorral érhető el, **-1000-től +1000-ig** terjedő tartományban.

### Lejátszási gyorsítótár

A lejátszási sorban lévő dalok automatikusan letöltődnek a gördülékeny lejátszás biztosításához. Ha manuálisan tölt le hangfájlokat, a duplikátumok elkerülése érdekében letilthatja ezt a lehetőséget. Itt a hanglejátszó gyorsítótárának méretét is beállíthatja.

### Alvásidőzítő

Aktiváljon egy időzítőt a lejátszás automatikus leállításához egy meghatározott időszak után — hasznos, ha zenére szeretne elaludni. Koppintson a jobb felső sarokban lévő konfigurációs ikonra a percre pontos beállítást kínáló **precíz módhoz**.

## Akadálymentesítés

A Flacbox teljesen hozzáférhető **VoiceOver**-rel. Minden komponensnek jól megtervezett jelölése és leírása van. Amikor a VoiceOver aktív, az alkalmazás **Szöveges módra** vált, így csak a lényeges elemek jelennek meg, ami gyorsabbá és áttekinthetőbbé teszi a navigációt. A Szöveges módot a **Beállítások → Kisegítő lehetőségek → Szöveges mód** menüpontban is bekapcsolhatja.

### Csúszkák beállítása VoiceOver-rel

1. **Válassza ki a csúszkát** — legyintsen balra vagy jobbra, amíg a VoiceOver be nem jelenti.
2. **Módosítsa az értéket** — koppintson duplán, és tartsa az ujját a csúszkán, majd húzza fel vagy le az érték gyors módosításához. A VoiceOver közben bemondja az új értéket.

### Szám pozíciójának beállítása listában VoiceOver-rel

1. Koppintson az átrendezés jelző ikonra a szám neve mellett, hogy fókuszba kerüljön.
2. Gyorsan koppintson duplán az átrendezés jelzőre. A második koppintásnál ne engedje fel az ujját — tartsa, amíg egy hangjelzés nem jelzi, hogy a cella áthelyezhető.
3. Mozgassa a cellát az új pozíciójára.

A többi összetevő a rendszer által biztosított VoiceOver-mintáknak megfelelően, a várt módon működik.
