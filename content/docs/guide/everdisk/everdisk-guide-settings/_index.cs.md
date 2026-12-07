---
title: "Nastavení"
date: 2026-08-20
description: "Kompletní průvodce nastavením Everdisku: profil zařízení (název a avatar), pět serverových připojení, ovládání přístupu, šifrování SMB (SMB3/AES), kvalita fotek a videa, vlastní porty, miniatury DLNA, síťové a přenosové možnosti, možnosti správce souborů a Premium."
keywords: ["nastavení Everdisk", "název zařízení avatar", "serverová připojení", "kvalita fotek videa", "vlastní porty HTTP WebDAV FTP", "miniatury DLNA", "paralelní přenosy", "trvalé mazání souborů", "mezipaměť miniatur", "Everdisk Premium"]
tags: ["everdisk", "guide", "settings"]
readingTime: 12
---


Karta **Nastavení** seskupuje všechno do pěti oblastí - **Sdílení**, **Síť**, **Správce souborů**, **Prohlížeče** a **Vzhled** - plus Premium, oznámení, nápověda, zpětná vazba a právní odkazy. Tato stránka podrobně vysvětluje nastavení Sdílení, Síť a Správce souborů; **Prohlížeče** určují, který prohlížeč otevírá soubory PDF, Word, tabulky, prezentace a OpenDocument, a **Vzhled** nastavuje světlý/tmavý režim a barvu zvýraznění. Tato stránka vysvětluje každé nastavení a jeho výchozí hodnotu.

## Premium

V horní části Nastavení vidíte svůj stav Premium, nebo tlačítko **Přejít na Premium**. Everdisk lze používat zdarma s několika omezeními; jednorázový nákup **Premium Lifetime** je odstraní. Viz [Premium](#premium-lifetime) na konci této stránky.

## Nastavení sdílení

### Obecné

- **Automaticky spustit sdílení zařízení** - spusťte sdílení hned, jakmile otevřete aplikaci. *(Premium.)*
- **Sdílet složku Dokumenty** - sdílejte vlastní složku Dokumenty aplikace. Ve výchozím nastavení zapnuto.
- **Upozornit před odpojením** - připomene vám, ať aplikaci znovu otevřete dřív, než ji systém na pozadí uspí. Ve výchozím nastavení vypnuto; při prvním použití si vyžádá oprávnění k oznámením.

### Profil zařízení

- **Název zařízení** - název, který ostatní zařízení vidí pro vás v síti. Klepnutím jej upravíte. *(Premium.)*
- **Avatar zařízení** - ikona a barva pozadí pro vaše zařízení. Můžete si vybrat ikonu, gradient pozadí nebo **zvolit avatar z Fotek**. *(Premium.)*
- **Vygenerovat název a avatar** a **Vygenerovat nový avatar** - získejte nový náhodný název a/nebo avatar. *(Zdarma.)*

### Přístup

- **Přihlašovací jméno** a **Heslo** - vyžadujte přihlášení pro připojení Prohlížeč, Počítač a Ostatní aplikace.
- **Úpravy souborů** - nechte připojená zařízení nahrávat, přejmenovávat a mazat. Ve výchozím nastavení zapnuto.
- **Zablokovaná zařízení** - spravujte zařízení, která jste zablokovali.

Podrobnosti viz [Přístup a soukromí](/docs/guide/everdisk/everdisk-guide-access).

### Připojení

Zapněte nebo vypněte každý server. Všech pět je ve výchozím nastavení zapnuté a každý má tlačítko info (ⓘ) s pokyny k připojení:

- **Televize a mediální centrum** (DLNA)
- **Prohlížeč** (HTTP)
- **Počítač** (WebDAV)
- **Ostatní aplikace a zařízení** (FTP)
- **Počítač (pokročilé)** (SMB) - síťový disk pro Mac, Windows a Linux; na Macu se objeví sám v postranním panelu Finderu. Jediné připojení, které lze šifrovat.

### Fotky

- **Formát** - Původní nebo Nejkompatibilnější (JPEG).
- **Kvalita** - Původní, Vysoká, Střední nebo Nízká.

Cokoli jiného než Původní převádí fotky při jejich sdílení, což je pomalejší. Převod je funkce Premium.

### Videa

- **Formát** - Původní nebo Nejkompatibilnější (H.264 MP4).
- **Kvalita** - Původní, Vysoká, Střední nebo Nízká.

Stejný princip jako u Fotek: Původní je nejrychlejší a převod je Premium. Snižte kvalitu, pokud starší televize nedokáže video přehrát.

### Pokročilé

- **HTTP port** (výchozí 80), **WebDAV port** (výchozí 8080), **Port SMB** (výchozí 4455), **FTP port** (výchozí 2121). DLNA volí svůj port automaticky. *(Změna portů je Premium; uživatelé zdarma vidí hodnoty.)*

### Šifrování SMB

- **Vyžadovat šifrování SMB** - šifrujte každý přenos SMB pomocí **šifrování SMB3 (AES)**, aby nikdo jiný v síti nemohl číst vaše soubory. Ve výchozím nastavení vypnuto. Vyžaduje **přihlašovací jméno a heslo** nastavené výše (šifrovaná připojení nemohou být anonymní) a klienta, který podporuje SMB3, například Finder na moderním Macu nebo Windows 10 a novější. Změny se projeví při příštím spuštění sdílení. *(Premium.)*

### Miniatury DLNA

- **Zobrazit miniatury** - publikujte náhledové obrázky pro televize. Ve výchozím nastavení zapnuto (zdarma).
- Zvolte, které velikosti publikovat: **Malý (160 px)**, **Střední (640 px)**, **Velký (1024 px)**, **Velmi velký (4096 px)**.

## Nastavení sítě

- **Přenosy souborů** - používejte pouze **Wi-Fi**, nebo **Wi-Fi a mobilní data** pro stahování a nahrávání. Výchozí Wi-Fi.
- **Limit paralelních přenosů** - kolik přenosů běží najednou. Výchozí 5.
- **Přenosy na pozadí** - nechte přenosy běžet, zatímco používáte jiné obrazovky. Ve výchozím nastavení zapnuto.
- **Náhledy souborů** - zda načítat miniatury souborů na jiných zařízeních pouze přes Wi-Fi, nebo i přes mobilní data. Výchozí Wi-Fi.

## Nastavení Správce souborů

- **Trvale mazat soubory** - mažte okamžitě bez koše. Ve výchozím nastavení vypnuto. Viz [Přístup a soukromí](/docs/guide/everdisk/everdisk-guide-access).
- **Mezipaměť náhledů** - podívejte se, kolik místa zabírají miniatury v mezipaměti, a zvolte **Vymazat mezipaměť náhledů**.

## Oznámení

- **Resetovat všechna oznámení** - vraťte zpět bannery s tipy, které jste zavřeli. Najdete je na hlavní obrazovce Nastavení v části **Oznámení**.

## Zpětná vazba a právní informace

Dole můžete **Ohodnotit tuto aplikaci**, **Odeslat zpětnou vazbu**, **Získat další aplikace** a otevřít **Smluvní podmínky** a **Zásady ochrany soukromí**.

## Premium Lifetime

Everdisk lze používat zdarma. Jediný nákup **Premium Lifetime** - jednorázová platba, nikoli předplatné - odemkne:

- **Neomezený počet složek** - sdílejte více než 5 složek.
- **Neomezená připojení** - uložte více než 10 serverů na kartě Zařízení.
- **Převod fotek a videí** - sdílejte v jakékoli kvalitě jiné než Původní.
- **Pokročilá konfigurace serveru** - nastavte si vlastní porty HTTP, WebDAV, SMB a FTP a vyžadujte šifrování SMB3 (AES) pro přenosy SMB.
- **Automaticky spustit sdílení** - spusťte sdílení automaticky při otevření aplikace.
- **Přizpůsobení zařízení** - vlastní název zařízení, ikonu avataru, gradient pozadí nebo fotoavatar.

Premium je vázáno na vaše Apple ID. Pomocí **Obnovit nákupy** jej odemknete na svých dalších zařízeních přihlášených ke stejnému Apple ID.

## Další kroky

- [Sdílení](/docs/guide/everdisk/everdisk-guide-sharing) - obrazovka Sdílení podrobně.
- [Přístup a soukromí](/docs/guide/everdisk/everdisk-guide-access) - hesla, úpravy a blokování.
- [FAQ](/docs/faq/everdisk) - rychlé odpovědi na časté dotazy.
