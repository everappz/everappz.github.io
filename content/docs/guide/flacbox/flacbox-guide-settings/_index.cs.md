---
title: "Nastavení"
date: 2020-02-01
description: "Prozkoumejte každé nastavení ve Flacboxu — od předvoleb přehrávání, zvukového engine FFmpeg / systému, výstupu zvuku s vysokým rozlišením, úprav ekvalizéru, korekce výšky tónu, doby trvání IO bufferu, synchronizace metadat, ovládání seznamů skladeb, přenosů souborů, widgetů domovské obrazovky, Apple CarPlay, přizpůsobení uživatelského rozhraní, jazyka, přístupového kódu, zálohování a obnovení po upgradování na Premium."
keywords: [
  "nastavení Flacbox", "konfigurace přehrávače zvuku", "upgrade na Premium Flacbox",
  "WiFi Drive", "synchronizace metadat", "ekvalizér", "rychlost přehrávání",
  "duplikáty v seznamu skladeb", "nastavení správce souborů", "offline synchronizace hudby",
  "editor audio tagů", "tmavý režim", "obnovit nákupy", "nastavení zálohy",
  "nastavení widgetů Flacbox", "nastavení CarPlay Flacbox",
  "nastavení FFmpeg Flacbox", "nastavení vzorkovací frekvence Flacbox",
  "nastavení korekce výšky tónu Flacbox", "IO buffer Flacbox",
  "přístupový kód Flacbox", "jazyk Flacbox", "personalizace Flacbox",
  "analytika Flacbox"
]
tags: ["průvodce", "flacbox", "nastavení"]
readingTime: 16
---


Obrazovka Nastavení je řídicím centrem Flacboxu. Odsud můžete upgradovat na Premium, zvolit přehrávací modul (Standardní, Univerzální nebo Zvukové efekty), spravovat hudební knihovnu, nastavit správce souborů, přizpůsobit editor audio tagů, aktivovat widgety domovské obrazovky a Apple CarPlay, zálohovat data a přistupovat k nápovědě a právním informacím. Sekce jsou seskupeny pod záhlavími: Nákupy a aktualizace, Nastavení aplikace, Nápověda, Zpětná vazba a další a Právní informace a soukromí.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Hlavní obrazovka nastavení Flacbox" image="/docs/guide/flacbox/img/settings-main.webp" >}}
{{< /cards >}}

## Upgrade na Premium

Upgradujte aplikaci na verzi Premium a odstraňte všechna omezení. Bezplatná verze aplikace nabízí jednorázový doživotní nákup v aplikaci a dvě možnosti předplatného (1 měsíc a 1 rok) pro odstranění všech omezení a upgrade na Premium.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Upgrade Flacboxu na Premium" image="/docs/guide/flacbox/img/upgrade-to-premium.webp" >}}
{{< /cards >}}

**Rodinné sdílení** je povoleno pro všechny nákupy a plány, takže můžete sdílet verzi Premium až s pěti členy rodiny bez dalších nákladů.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Vybrat Premium plán Flacboxu" image="/docs/guide/flacbox/img/select-premium-plan.webp" >}}
{{< /cards >}}

Více o nákupech a verzi Premium si můžete přečíst zde: [Jaký je rozdíl mezi Flacboxem a Flacbox Premium](/docs/faq/flacbox/what-is-the-difference-between-flacbox-and-flacbox-premium/).

## Sdílení nákupů mezi iOS a Macem

Doživotní nákupy a předplatná jsou sdíleny mezi iOS a Macem pomocí iCloud pro synchronizaci těchto informací. Pokud máte verzi Premium na svém iOS zařízení, ujistěte se, že máte nainstalovanou nejnovější verzi a že iCloud je povolen. Spusťte aplikaci na iOS a počkejte minutu, než se informace o vašem nákupu nahrají do iCloudu.

Můžete také zkusit klepnout na tlačítko Obnovit nákupy v nastavení aplikace. Poté nainstalujte nejnovější verzi aplikace z App Store na Mac a spusťte aplikaci. Ujistěte se, že máte internetové připojení a používáte stejný účet iCloud a App Store na Macu, který jste použili na iOS. Počkejte minutu, než aplikace stáhne informace o nákupu z iCloudu — verze Premium by se měla na vašem Macu aktivovat automaticky.

## Obnovení nákupů na novém zařízení

Chcete-li obnovit nákup na novém zařízení, použijte nabídku Nákupy → Obnovit nákupy. Zobrazí se seznam vašich nákupů. Pokud nevidíte všechny, potvrďte, že zařízení je připojeno ke stejnému Apple ID, které bylo použito k provedení nákupů, a ujistěte se, že iCloud je povolen.

## Nákupy

Z této nabídky můžete obnovit předchozí nákupy. Pokud narazíte na chyby aktivace, zkuste povolit možnost Obnovit nákupy při spuštění aplikace.

## Aktualizace softwaru

Klepnutím na Aktualizace softwaru zkontrolujete, zda je k dispozici novější verze Flacboxu. Aplikace porovná vaši nainstalovanou verzi s nejnovější verzí v App Store a oznámí vám, zda se doporučuje aktualizace.

## Co je nového

Tato nabídka je dostupná po vydání nové verze. Zobrazuje souhrn změn a nových funkcí v nejnovější aktualizaci.

## Audio přehrávač

Tato sekce konfiguruje přehrávač zvuku a základní zvukový engine, včetně výběru přehrávacího modulu a možností výstupu zvuku s vysokým rozlišením.

### Obecné

Tato nastavení pokrývají základní aspekty přehrávače zvuku — frontu přehrávání, výstup zvuku a ukládání fronty přehrávání a pozice přehrávání.

- **Opakovat** — zvolte, jak se přehrávač zvuku chová po skončení skladby:
  - **Všechny** — znovu přehraje všechny skladby ve vaší frontě.
  - **Jedna** — opakuje pouze aktuální skladbu.
  - **Zastavit** — pozastaví přehrávání po skončení aktuální skladby.
  - **Deaktivováno** — umožňuje přehrát frontu bez opakování.
- **Náhodně** — randomizuje pořadí skladeb ve frontě. Lze nastavit na **Deaktivováno** nebo **Aktivováno**.
- **Přehrávací modul** — zvolte zvukový engine používaný pro přehrávání:
  - **Standardní** — používá vestavěný systémový dekodér (AVPlayer) s hardwarovou akcelerací a nižší spotřebou baterie. Korekce výšky tónu a vzorkovací frekvence audio výstupu nejsou k dispozici.
  - **Univerzální** — používá FFmpeg pro všechny zvukové soubory s podporou široké škály formátů, korekce výšky tónu a vzorkovací frekvence audio výstupu.
  - **Zvukové efekty** — používá engine BASS™, který ke korekci výšky tónu a vzorkovací frekvenci audio výstupu přidává zvukové efekty a digitální zpracování signálu.
- **Vzorkovací frekvence audio výstupu** — upravte vzorkovací frekvenci výstupu zvuku pro optimalizaci kvality zvuku, zvláště užitečné s externím DAC. Dostupné hodnoty: **8 kHz, 11,025 kHz, 16 kHz, 22,05 kHz, 44,1 kHz, 48 kHz, 64 kHz, 88,2 kHz, 96 kHz, 176,4 kHz, 192 kHz, 312 kHz, 352,8 kHz** a **384 kHz**.
- **Počet kanálů audio výstupu** — pro vícekanálové zvukové systémy s externím DAC zadejte počet kanálů: Mono, Stereo, Střed / Levý / Pravý, Střed / Levý / Pravý / Prostorový, ITU BS.775-1, 5.1 Prostorový a SDDS.
- **Preferovaná doba trvání IO bufferu výstupu zvuku** — nakonfigurujte dobu trvání vstupního / výstupního bufferu. Typická hodnota pro minimalizaci latence při přehrávání zvuku s vysokým rozlišením je přibližně **5 milisekund (0,005 sekundy)**. Otestujte různé doby na vašem cílovém zařízení, abyste našli nejlepší rovnováhu mezi nízkou latencí a přehráváním bez chyb.
- **Režim výstupu zvuku (pouze iOS)** — nakonfigurujte smíšený režim výstupu zvuku, aby se zvuk z Flacboxu prolínal s ostatními aplikacemi. Podrobné pokyny jsou [zde](/docs/howto/how-to-record-video-while-playing-music-on-iphone).
- **Uložit pozici přehrávání** — ukládá a obnovuje polohu přehrávání pro písně ve vaší hudební knihovně.
- **Uložit frontu přehrávání** — uloží frontu přehrávání před zavřením aplikace. Klepnutím na tlačítko přehrávání obnovíte naposledy uloženou frontu přehrávání a budete pokračovat tam, kde jste skončili.

Jakmile povolíte **Uložit pozici přehrávání** i **Uložit frontu přehrávání**, otevřete libovolnou složku, album, umělce nebo žánr a v horní části obrazovky uvidíte tlačítko **Pokračovat v přehrávání**.

### Personalizace

Personalizace vám umožňuje přizpůsobit vzhled obrazovky přehrávače zvuku, změnit dostupné ovládací prvky na hlavní obrazovce, zamykací obrazovce a liště stavu a nakonfigurovat ovládací prvky přeskočení času.

- **Styl obrazovky přehrávače zvuku** — nakonfigurujte umístění prvků na obrazovce přehrávače zvuku.
- **Styl posouvání obalů alb** — nakonfigurujte preferovaný styl posouvání pro obaly alb.
- **Další prvky** — aktivujte další prvky na obrazovce přehrávače zvuku. Informace o zvukovém formátu zobrazuje zvukové informace o aktuálně přehrávané skladbě nad obalem; Posuvník hlasitosti zvuku zobrazuje posuvník výstupu zvuku pod ovládacími prvky přehrávání.
- **Akce na hlavní obrazovce** — nakonfigurujte, která tlačítka by měla být ve výchozím nastavení viditelná na hlavní obrazovce přehrávače zvuku: Režim opakování a náhodného přehrávání, Další skladba, Předchozí skladba, Přeskočit čas zpět, Přeskočit čas vpřed, Časovač spánku, Google Chromecast, AirPlay a Bluetooth, Zvukový ekvalizér, Vyhledat, Záložky, Texty písní, Rychlost, Přidat záložku, Přidat do oblíbených a další.
- **Ovládání přehrávání na uzamčené obrazovce** — zvolte, které ovládací prvky se zobrazují na zamykací obrazovce. Možné hodnoty: Přeskočit čas zpět, Přeskočit čas vpřed, Přidat záložku, Přidat do oblíbených.
- **Přeskočit čas vpřed** a **Přeskočit čas zpět** — zvolte časový interval pro každé tlačítko přeskočení času.

### Načítání souborů

Během načítání souborů můžete změnit typ sítě používaný pro načítání písní. Dostupné možnosti: **Wi-Fi**, **Wi-Fi a mobilní data**.

- **Doba přednačítání** — nastavte časový interval ukládání do vyrovnávací paměti. Zvyšte tuto hodnotu, pokud máte slabé síťové připojení.
- **Použít přímou URL** — pokud je povoleno, pro načtení písně se použije přímá URL, pokud to server podporuje. Může to zrychlit načítání písní, ale může ovlivnit stabilitu přehrávání.

### Zvukový ekvalizér

Nakonfigurujte 10-pásmový zvukový ekvalizér, předvolby a předzesilovač. Více o konfiguraci zvukového ekvalizéru si můžete přečíst [zde](/docs/howto/how-to-use-the-audio-equalizer-on-your-iphone-ipad-mac-with-evermusic-and-flacbox).

### Rychlost přehrávání

Nastavte rychlost přehrávání zvukového přehrávače od **0,02× do 3,00×**. Klepnutím na ikonu konfigurace v pravém horním rohu přepněte do **přesného režimu** pro jemnější úpravy.

### Korekce výšky tónu

Změňte nastavení korekce výšky tónu pomocí předdefinovaných hodnot nebo přepněte do **přesného režimu** klepnutím na tlačítko v pravém horním rohu. Korekce výšky tónu je k dispozici s přehrávacími moduly Univerzální a Zvukové efekty s rozsahem od **-1000 do +1000**.

### Mezipaměť přehrávání

Písně ve frontě přehrávače zvuku jsou automaticky staženy, aby bylo zajištěno plynulé přehrávání. Pokud zvukové soubory stahujete ručně, můžete toto zakázat, abyste předešli duplicitám. Zde můžete také nakonfigurovat velikost mezipaměti přehrávače zvuku.

### Časovač spánku

Aktivujte časovač pro automatické zastavení přehrávání po zadané době. Klepnutím na ikonu konfigurace v pravém horním rohu aktivujte **přesný režim** s granularitou po minutách.

## Knihovna

Nastavení vaší hudební knihovny — automatická synchronizace, čtení metadat, načítání obalů alb, seznamy skladeb, nedávné a oblíbené — jsou zde.

### Skenování metadat

Když přidáte skladby do knihovny, **čtenář metadat** se pustí do práce. Tento proces na pozadí čte všechna metadata z vašich skladeb a organizuje je podle Umělce, Alba, Žánru a Skladatele. Můžete upravit rychlost čtení metadat pro rychlejší načítání dat (za cenu větší spotřeby baterie). Čtenáře metadat lze také zakázat a zobrazovat názvy souborů místo informací z tagů.

Čtenář metadat **aktualizuje pouze metadata ve vaší hudební knihovně** a nemění soubory uložené v cloudovém účtu nebo místním úložišti. Chcete-li upravit metadata v samotných zvukových souborech, použijte vestavěný **editor tagů** prostřednictvím odpovídající akce v nabídce možností.

Když je zapnuto **Skenování na pozadí**, čtenář pokračuje v práci v režimu na pozadí. Pokud aplikace spotřebovává příliš mnoho energie při přehrávání zvuku, iOS ji může pozastavit.

Pokud máte velkou hudební sbírku, proveďte synchronizaci metadat na desktopové verzi aplikace a přeneste synchronizovanou hudební knihovnu do iOS pomocí **Zálohovat a obnovit**.

Když je povoleno **Normalizovat kódování metadat**, aplikace automaticky normalizuje kódování metadat pro všechny písně. Tím se opraví poškozená kódování tagů (například po úpravě souborů na PC s Windows) a zabrání se zobrazování nesprávných znaků v informacích o skladbě.

**Znovu načíst metadata** označí každý soubor ve vaší hudební knihovně jako mající chybějící metadata, což způsobí, že čtenář metadat obnoví každý záznam.

**Spustit skenování metadat** spustí čtenáře metadat ručně. Průběh je zobrazen pod akcí.

### Skenování cloudového úložiště

Automatická online synchronizace hudby přidává skladby z připojených cloudových služeb do hudební knihovny automaticky. Chcete-li ji aktivovat, otevřete **Nastavení → Knihovna → Skenování cloudového úložiště** a vyberte **Cloudové složky**.

S touto možností povolenou aplikace prohledá vybrané složky, identifikuje podporované zvukové soubory a přidá je do vaší knihovny. Skenování spusťte nebo zastavte akcí **Spustit skenování** / **Zastavit skenování**.

Online synchronizace se spouští pouze v případě, že je aplikace v popředí, takže synchronizace velké knihovny může chvíli trvat. Chcete-li věci urychlit, nechejte Flacbox otevřený, připojte zařízení k napájení a povolte **Nastavení → Okno → Zabránit uzamčení obrazovky**.

Případně proveďte online synchronizaci na desktopové verzi aplikace a přeneste výsledek do iOS pomocí **Zálohovat a obnovit**.

Pomocí volby **Interval skenování** můžete také zvolit, jak často se skenování spouští. Nastavením intervalu na **Okamžitě** se synchronizace spustí pokaždé, když aplikaci otevřete.

### Skenování místního úložiště

Nakonfigurujte skenování místního úložiště a offline synchronizaci hudby.

#### Synchronizované offline složky

Když označíte online složku na cloudovém serveru jako dostupnou offline (pomocí volby **Povolit offline režim** v nabídce **Další akce**), zobrazí se zde. Obsah složky se stáhne do **Místní soubory → Offline složky**. Když se online složka změní (soubory přidány, odebrány nebo aktualizovány), aplikace zkontroluje změny a aktualizuje místní kopii na vašem zařízení. Seznam offline složek se nachází v **Nastavení → Správce souborů → Synchronizované offline složky**.

Na této obrazovce můžete ručně spustit synchronizaci offline složky, odhalit offline složku v nadřazené složce a zakázat offline režim pro složku. Zakázání offline režimu odstraní všechny místní kopie souborů z vašeho zařízení.

#### Časový interval

Zvolte, jak často aplikace kontroluje offline složky na změny. Tato možnost se nachází v **Nastavení → Správce souborů → Interval synchronizace offline složek**.

#### Skenování místních složek

Klepnutím na **Spustit skenování** prohledáte všechny místní složky v adresáři **Dokumenty** aplikace pro podporované zvukové soubory. Nalezené soubory jsou automaticky přidány do hudební knihovny. Soubory umístěné na vašem zařízení mimo adresář Dokumenty aplikace musí být přidány do hudební knihovny ručně, protože k nim aplikace nemůže přistupovat kvůli bezpečnostním omezením iOS / macOS.

**Důležité:** Doporučuje se pravidelně zahajovat offline synchronizaci hudby, aby byla vaše hudební knihovna aktuální s místními soubory.

### Personalizace

Nakonfigurujte styl obrazovky hudební knihovny. Jsou k dispozici dvě možnosti: **Jednoduchá nabídka** a **Záložkové menu**. Můžete také aktivovat nebo deaktivovat obaly alb na obrazovce detailů alba.

### Obaly alb

Nakonfigurujte, jak aplikace načítá a ukládá obaly alb.

- **Typ sítě** — zvolte **Wi-Fi** nebo **Wi-Fi a mobilní data** pro stahování obalů.
- **Načíst obaly alb pro online soubory** — pokud je povoleno, vložené obaly alb se načítají pro soubory uložené v cloudovém úložišti. To může spotřebovávat další síťová data.
- **Hledat ve složce** — pokud je povoleno a skladba nemá vložený obal, aplikace vyhledá obrázky JPEG nebo PNG ve stejné složce a použije je jako obal alba.
- **Kvalita** — vyberte kvalitu obalů alb uložených na vašem zařízení.
- **Zobrazit ve složce** — otevřete složku, kde jsou dočasně uloženy obaly alb.
- **Smazat vše** — smažte dočasně uložené obaly alb, abyste uvolnili úložný prostor a přinutili aplikaci je znovu načíst na vyžádání.

### Playlisty

Povolte možnost přidat stejnou píseň do seznamu skladeb dvakrát. Ve výchozím nastavení je tato možnost zakázána.

### Nedávné

Spravujte seznam vašich nedávno přehrávaných písní.

- **Smazat seznam** — smažte celý seznam nedávno přehrávaných písní.
- **Počet položek v seznamu** — nastavte počet položek zobrazených v seznamu.
- **Exportovat seznam** — exportujte seznam nedávno přehrávaných písní jako M3U, CSV nebo TXT. Podrobné pokyny jsou k dispozici [zde](/docs/howto/export-tracks-collection-from-evermusic-flacbox-to-m3u-csv-txt/).

### Oblíbené

Spravujte seznam vašich oblíbených písní.

- **Současné úpravy** — pokud je povoleno, přidání písně do oblíbených ji přidá současně v hudební knihovně i v sekci souborů.
- **Smazat seznam** — smažte celý seznam oblíbených písní.
- **Exportovat seznam** — jako u Nedávných, exportujte oblíbené jako M3U, CSV nebo TXT.

### Smazat knihovnu

Vymažte databázi hudební knihovny. Vaše hudební soubory v úložišti zůstanou nedotčeny.

## Přístupový kód

Aktivujte obrazovku přístupového kódu pro ochranu dat aplikace 4místným číselným přístupovým kódem. Pokud je povoleno, budete vyzváni k zadání přístupového kódu při každém spuštění aplikace. Zkombinujte ho s Face ID / Touch ID iOS na zařízení pro extra ochranu.

## Správce souborů

Sekce Správce souborů řídí způsob přenosu, ukládání a náhledu souborů.

### Typ sítě pro přenosy souborů

Zvolte síťové předvolby pro stahování souborů na vaše zařízení.

### Limit paralelního přenosu souborů

Nastavte počet paralelních stahovaných vláken. Vyšší číslo zrychluje stahování, ale spotřebovává více baterie.

### Úlohy přenosu souborů

Zobrazuje aktuálně aktivní úlohy nahrávání a stahování.

### Přenosy na pozadí

Povolte stahování, když je aplikace na pozadí. Pokud přenosy na pozadí spotřebovávají hodně energie, iOS může aplikaci pozastavit.

### Uložit stažené soubory do

Zvolte výchozí adresář stahování nebo nechejte aplikaci, aby vás pokaždé vyzvala.

### Synchronizované offline složky

Spravujte offline synchronizaci vybraných složek. Chcete-li aktivovat offline synchronizaci, klepněte na tlačítko tří teček u složky a vyberte **Povolit offline režim**. Nové soubory přidané do cloudové složky se automaticky stahují na vaše zařízení. Přečtěte si více o offline režimech [zde](/docs/howto/play-offline-music-in-evermusic-flacbox-download-sync-from-cloud-to-local-files/).

### Interval synchronizace offline složek

Zvolte, jak často se offline složky synchronizují. **Okamžitě** spustí synchronizaci pokaždé, když otevřete aplikaci.

### Zobrazit všechny přípony názvů souborů

Zobrazit úplné názvy souborů, včetně přípon, ve správci souborů.

### Upravit online soubory

Zakažte online úpravy souborů pro přepnutí do režimu pouze pro čtení pro připojené cloudové služby a zabránění náhodným smazáním. Tato akce odstraňuje operace úprav souborů z uživatelského rozhraní.

### Při otevření externích souborů v této aplikaci

Určete, jak aplikace zpracovává importované soubory z jiných aplikací.

### Úložiště miniatur

Spravujte a mažte vygenerované miniatury souborů pro uvolnění úložného prostoru.

### Dočasné soubory

Vyčistěte složku mezipaměti aplikace pro uvolnění úložného prostoru.

## Editor audio tagů

Nakonfigurujte vestavěný editor audio tagů — šikovný pro hromadné opravy problémů s umělcem / albumem / rokem / žánrem / obalem alba v cloudových a místních souborech.

### Škálování obalu alba

Zvolte metodu škálování použitou při uložení obalu alba do audio tagů.

### Aktualizovat online soubory

Pokud je povoleno, aplikace automaticky aktualizuje metadata souboru na cloudovém serveru po dokončení jeho úprav.

### Upravit online soubory

Zvolte, zda má aplikace smazat staženou kopii po dokončení úpravy online souboru na cloudovém serveru: **Vždy smazat stažený soubor** nebo **Nemazat stažený soubor**.

### Tlačítka na hlavní obrazovce

Zvolte, která tlačítka jsou viditelná na hlavní obrazovce editoru audio tagů.

Pro hlubší hromadné úpravy mnoha souborů najednou nainstalujte naši doprovodnou aplikaci **Evertag**.

## Widgety

Aktivujte widgety, aby aplikace aktualizovala data widgetů během přehrávání. Aktualizace widgetů vyžadují další energii, takže přepínač je ve výchozím nastavení vypnutý — aktivujte ho pouze pokud widgety na domovské obrazovce nebo zamykací obrazovce skutečně používáte.

Widgety Flacboxu přidáte dlouhým stisknutím domovské obrazovky nebo zamykací obrazovky, klepnutím na **+**, vyhledáním **Flacbox** a výběrem velikosti widgetu. Widgety zobrazují aktuální obal, název skladby a umělce a klepnutím přejdou přímo na přehrávač na celou obrazovku. Widgety fungují také na macOS v Centru oznámení.

## CarPlay

Zde změňte nastavení CarPlay. Tato nabídka je dostupná také uvnitř rozhraní CarPlay, takže si zážitek můžete upravit i při jízdě.

### Řazení

Nakonfigurujte možnosti řazení pro všechny obrazovky CarPlay.

### Počet položek na stránku

Zvolte, zda aplikace používá stránkování na obrazovce CarPlay. Stránkování udržuje nabídky responzivní na velkých knihovnách.

### Barevné schéma

Vyberte barevné schéma pro domovskou obrazovku CarPlay.

### Zobrazit obrázky

Zakažte obrázky na obrazovce CarPlay pro optimalizaci rychlosti načítání a snížení spotřeby paměti na velkých knihovnách.

## Wi-Fi Drive

Aktivujte **Wi-Fi Drive** pro přenos souborů z počítače na zařízení pomocí desktopového webového prohlížeče, Finderu nebo Průzkumníka souborů. Podrobné pokyny k použití Wi-Fi Drive jsou k dispozici [zde](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive).

## Personalizace

Přizpůsobte uživatelské rozhraní podle svých preferencí.

### Barevné schéma

Vyberte téma uživatelského rozhraní a aktivujte tmavý režim. Při výběru **Automatický** aplikace následuje nastavení vzhledu celého zařízení.

### Styl pozadí

Upravte styl pozadí aplikace. Momentálně je jedinou možností **Rozmazaný obal alba**, který používá grafiku aktuálně přehrávané skladby jako rozmazané pozadí aplikace.

### Vzhled položek v seznamu

Nastavte, jak jsou položky zobrazeny v seznamech. Užitečné na malých obrazovkách — můžete nechat aplikaci automaticky upravovat výšku řádku podle obsahu nebo zobrazovat menší ikony v buňkách seznamu, aby byl pro text více prostoru.

### Počet položek na stránku

Ve výchozím nastavení aplikace používá stránkování pro urychlení načítání obsahu. Stránkování lze zakázat a načíst vše najednou.

### Styl obrazovky místních souborů

Změňte styl prezentace sekce **Místní soubory**.

### Styl obrazovky knihovny

Přizpůsobte vzhled obrazovky **Knihovna**. Tato možnost se nachází v **Nastavení → Knihovna → Personalizace**.

### Styl obrazovky přehrávače zvuku

Nakonfigurujte vzhled obrazovky **Audio přehrávač**. Tato možnost se nachází v **Nastavení → Audio přehrávač → Personalizace**.

### Styl kontextové nabídky

Vyberte styl kontextové nabídky zobrazené po klepnutí na tlačítko **Další akce**.

## Okno

Nakonfigurujte předvolby okna.

### Nové okno

Otevřete další okno aplikace a pracujte ve více zobrazeních vedle sebe (k dispozici na zařízeních, která podporují více oken).

### Zabránit uzamčení obrazovky

Zvolte, zda má obrazovka zůstat aktivní, když aplikaci používáte. Užitečné při prohledávání velkých knihoven nebo při rozsáhlé práci s úpravou tagů.

## Přístupnost

Aktivujte **Textový režim** pro skrytí všech obrázků v uživatelském rozhraní. Textový režim se aktivuje automaticky při aktivním VoiceOver a je také užitečný pro velmi malá nebo pouze textová nastavení.

## Jazyk

Změňte jazyk aplikace a přepište výchozí nastavení systému. Změna se projeví po úplném ukončení a opětovném otevření Flacboxu. Aktuálně podporované lokalizace zahrnují: afrikánštinu, akanštinu, albanštinu, amharštinu, arabštinu, arménštinu, asámštinu, ajmarštinu, ázerbájdžánštinu, bambaru, bengálštinu, baskičtinu, běloruštinu, bosenštinu, bulharštinu, barmštinu, katalánštinu, cebuánštinu, čínštinu (zjednodušenou), čínštinu (tradiční), korsiččinu, chorvatštinu, češtinu, dánštinu, divehi, dogri, holandštinu, angličtinu, esperanto, estonštinu, ewe, filipínštinu, finštinu, francouzštinu, galicijštinu, gandu, gruzínštinu, němčinu, řečtinu, guaraní, gudžarátštinu, haitskou kreolštinu, hausu, havajštinu, hebrejštinu, hindštinu, hmong, maďarštinu, islandštinu, igbo, ilocano, indonéštinu, irštinu, italštinu, japonštinu, jávánštinu, kannadštinu, kazaštinu, khmerštinu, kinyarwandu, korejštinu, krio, kurdštinu, kurdštinu sorani, kyrgyzštinu, laoštinu, latinu, lotyštinu, lingalu, litevštinu, lucemburštinu, makedonštinu, maithili, malgaštinu, malajštinu, malajálamštinu, maltézštinu, maorštinu, maráthštinu, mizo, mongolštinu, nepálštinu, severní sotho, norskou bokmål, nyanju, odii, oromo, paštštinu, perštinu, polštinu, portugalštinu, paňdžábštinu, rumunštinu, ruštinu, samojštinu, sanskrt, skotskou gaelštinu, srbštinu, shona, sindhštinu, sinhálštinu, slovenštinu, slovinštinu, somálštinu, jižní sotho, španělštinu, sundánštinu, svahilštinu, švédštinu, tádžičtinu, tamilštinu, tatarštinu, telugštinu, thajštinu, tsonga, turečtinu, turkmenštinu, ukrajinštinu, urdštinu, ujgurštinu, uzbekštinu, vietnamštinu, velštinu, xhosa, jidiš, jorubštinu, zulštinu.

## Zálohovat a obnovit

Tuto funkci použijte k zálohování všech dat aplikace nebo jejich migraci na jiné zařízení. Můžete zvolit, co zahrnout:

- **Databáze** — všechny vaše skladby v hudební knihovně, včetně seznamů skladeb. Offline skladby nejsou zahrnuty, aby byl soubor zálohy přiměřeně velký.
- **Obaly alb** — všechny vaše dočasně uložené obaly alb.
- **Nastavení** — všechna nastavení vaší aplikace.

Klepnutím na **Zálohovat data aplikace** zahájíte zálohu. Data aplikace jsou zapsána do jednoho souboru, který můžete použít k obnovení stavu aplikace na novém zařízení nebo po přeinstalování aplikace.

Chcete-li obnovit data aplikace na novém zařízení, přesuňte záložní soubor na nové zařízení pomocí připojené cloudové služby nebo iCloudu a otevřete ho na novém zařízení.

Podrobné pokyny krok za krokem: [Jak přenést hudební knihovnu mezi zařízeními: Průvodce krok za krokem](/docs/howto/how-to-transfer-your-music-library-between-devices-in-evermusic-step-by-step-guide).

## Uživatelská příručka

Přistupte k průvodci aplikací pro pomoc a pokyny k efektivnímu používání aplikace.

## Frequently Asked Questions

Najděte odpovědi na běžné otázky v sekci FAQ.

## Odeslat zpětnou vazbu

Máte zpětnou vazbu nebo potřebujete pomoc? Odešlete svou zpětnou vazbu přímo z aplikace podpůrnému týmu.

## Sdílet tuto aplikaci

Sdílejte aplikaci se svými přáteli, aby se o ní dozvěděli.

## Získat více aplikací

Prozkoumejte další aplikace od Everappz.

## Podmínky a podmínky

Popisuje podmínky použití aplikace. Před použitím aplikace si je prosím přečtěte.

## Zásady ochrany soukromí

Navštivte stránku zásad ochrany soukromí, abyste porozuměli našim postupům zpracování dat. Před použitím aplikace si je prosím přečtěte.

## Analytika a sběr dat

Zkontrolujte, které služby jsou povoleny pro analytiku a sběr dat, a deaktivujte ty, které nechcete.

## Právní upozornění

Obsahuje informace o každé knihovně použité v aplikaci spolu s číslem verze aplikace a informacemi o sestavení.
