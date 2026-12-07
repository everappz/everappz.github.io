---
title: "Beállítások"
date: 2026-08-20
description: "Teljes körű bemutató az Everdisk beállításairól: eszközprofil (név és avatar), az öt kapcsolati kiszolgáló, hozzáférés-vezérlők, SMB-titkosítás (SMB3/AES), fotó- és videóminőség, egyéni portok, DLNA-bélyegképek, hálózati és átviteli beállítások, fájlkezelő beállítások és a Premium."
keywords: ["Everdisk beállítások", "eszköznév avatar", "kapcsolati kiszolgálók", "fotó videó minőség", "egyéni portok HTTP WebDAV FTP", "DLNA-bélyegképek", "párhuzamos átvitelek", "fájlok végleges törlése", "bélyegkép-gyorsítótár", "Everdisk Premium"]
tags: ["everdisk", "guide", "settings"]
readingTime: 12
---


A **Beállítások** fül mindent öt területbe csoportosít - **Megosztás**, **Hálózat**, **Fájlkezelő**, **Megjelenítők** és **Megjelenés** -, kiegészítve a Premiummal, az értesítésekkel, a súgóval, a visszajelzéssel és a jogi hivatkozásokkal. Ez az oldal a Megosztás, a Hálózat és a Fájlkezelő beállításait mutatja be részletesen; a **Megjelenítők** azt határozza meg, melyik megjelenítő nyissa meg a PDF-, Word-, táblázat-, bemutató- és OpenDocument-fájlokat, a **Megjelenés** pedig a világos/sötét módot és a kiemelőszínt állítja be. Ez az oldal minden beállítást és annak alapértékét elmagyarázza.

## Premium

A Beállítások tetején látja Premium állapotát, vagy egy **Frissítés Premiumra** gombot. Az Everdisk néhány korláttal ingyenesen használható; egy egyszeri **Premium Lifetime** vásárlás eltávolítja ezeket. Lásd a [Premium](#premium-lifetime) részt az oldal végén.

## Megosztási beállítások

### Általános

- **Eszközmegosztás automatikus indítása** - a megosztás elindul, amint megnyitja az alkalmazást. *(Premium.)*
- **Dokumentumok mappa megosztása** - megosztja az alkalmazás saját Dokumentumok mappáját. Alapértelmezés szerint be van kapcsolva.
- **Értesítés a lekapcsolódás előtt** - emlékeztet, hogy nyissa meg újra az alkalmazást, mielőtt a rendszer a háttérben felfüggeszti. Alapértelmezés szerint ki van kapcsolva; első alkalommal értesítési engedélyt kér.

### Eszközprofil

- **Eszköznév** - a név, amelyen a többi eszköz látja Önt a hálózaton. Érintse meg a szerkesztéshez. *(Premium.)*
- **Eszköz avatarja** - az ikon és a háttérszín az eszközéhez. Választhat egy ikont, egy háttérszínátmenetet, vagy **kiválaszthat egy avatart a Fotókból**. *(Premium.)*
- **Név és avatar újragenerálása** és **Avatar újragenerálása** - új, véletlenszerű nevet és/vagy avatart kap. *(Ingyenes.)*

### Hozzáférés

- **Felhasználónév** és **Jelszó** - bejelentkezést követel meg a Böngésző, a Számítógép és a Más appok kapcsolatokhoz.
- **Fájlszerkesztés** - lehetővé teszi, hogy a csatlakozott eszközök feltölthessenek, átnevezhessenek és törölhessenek. Alapértelmezés szerint be van kapcsolva.
- **Letiltott eszközök** - a blokkolt eszközök kezelése.

A részletekért lásd a [Hozzáférés és adatvédelem](/docs/guide/everdisk/everdisk-guide-access) oldalt.

### Kapcsolatok

Kapcsolja be vagy ki az egyes kiszolgálókat. Mind az öt alapértelmezés szerint be van kapcsolva, és mindegyikhez tartozik egy info (ⓘ) gomb csatlakozási utasításokkal:

- **TV és médiaközpont** (DLNA)
- **Böngésző** (HTTP)
- **Számítógép** (WebDAV)
- **Más appok és eszközök** (FTP)
- **Számítógép (speciális)** (SMB) - hálózati meghajtó Machez, Windowshoz és Linuxhoz; Macen magától megjelenik a Finder oldalsávjában. Az egyetlen kapcsolat, amely titkosítható.

### Fotók

- **Formátum** - Eredeti vagy Legkompatibilisebb (JPEG).
- **Minőség** - Eredeti, Magas, Közepes vagy Alacsony.

Az Eredetitől eltérő bármely beállítás megosztás közben alakítja át a fotókat, ami lassabb. Az átalakítás Premium funkció.

### Videók

- **Formátum** - Eredeti vagy Legkompatibilisebb (H.264 MP4).
- **Minőség** - Eredeti, Magas, Közepes vagy Alacsony.

Ugyanaz az elv, mint a Fotóknál: az Eredeti a leggyorsabb, és az átalakítás Premium. Csökkentse a minőséget, ha egy régebbi TV nem tud lejátszani egy videót.

### Speciális

- **HTTP-port** (alapértelmezett 80), **WebDAV-port** (alapértelmezett 8080), **SMB-port** (alapértelmezett 4455), **FTP-port** (alapértelmezett 2121). A DLNA automatikusan választja meg a portját. *(A portok módosítása Premium; az ingyenes felhasználók láthatják az értékeket.)*

### SMB-titkosítás

- **SMB-titkosítás megkövetelése** - minden SMB-átvitel titkosítása **SMB3-titkosítással (AES)**, hogy senki más a hálózaton ne tudja elolvasni az Ön fájljait. Alapértelmezés szerint ki van kapcsolva. Ehhez a fent beállított **bejelentkezési név és jelszó** szükséges (a titkosított kapcsolatok nem lehetnek névtelenek), valamint egy olyan kliens, amely támogatja az SMB3-at, például a Finder egy modern Macen vagy a Windows 10 és újabb. A módosítások a megosztás következő elindításakor lépnek életbe. *(Premium.)*

### DLNA bélyegképek

- **Bélyegképek megjelenítése** - előnézeti képek közzététele a TV-k számára. Alapértelmezés szerint be van kapcsolva (ingyenes).
- Válassza ki, mely méreteket teszi közzé: **Kicsi (160 px)**, **Közepes (640 px)**, **Nagy (1024 px)**, **Nagyon nagy (4096 px)**.

## Hálózati beállítások

- **Fájlátvitelek** - csak **Wi-Fi**-t, vagy **Wi-Fi és mobiladatot** használjon a le- és feltöltésekhez. Alapértelmezett a Wi-Fi.
- **Párhuzamos átvitelek korlátja** - egyszerre hány átvitel fusson. Alapértelmezett az 5.
- **Háttérben futó átvitelek** - folyamatban tartja az átviteleket, miközben más képernyőket használ. Alapértelmezés szerint be van kapcsolva.
- **Bélyegképek a fájlokhoz** - a más eszközökön lévő fájlok bélyegképeit csak Wi-Fi-n vagy mobiladaton keresztül is lehívja-e. Alapértelmezett a Wi-Fi.

## Fájlkezelő beállítások

- **Fájlok végleges törlése** - azonnali törlés kuka nélkül. Alapértelmezés szerint ki van kapcsolva. Lásd [Hozzáférés és adatvédelem](/docs/guide/everdisk/everdisk-guide-access).
- **Bélyegkép-gyorsítótár** - nézze meg, mennyi helyet foglalnak a gyorsítótárazott bélyegképek, és használja a **Bélyegkép-gyorsítótár ürítése** lehetőséget.

## Értesítések

- **Összes értesítési üzenet visszaállítása** - visszahozza a bezárt tippbannereket. A fő Beállítások képernyőn, az **Értesítések** alatt találja.

## Visszajelzés és jogi információk

Az oldal alján elérhető az **Alkalmazás értékelése**, a **Visszajelzés küldése** és a **További alkalmazások**, valamint megnyithatja az **Általános szerződési feltételek** és az **Adatvédelmi irányelvek** oldalt.

## Premium Lifetime

Az Everdisk ingyenesen használható. Egyetlen **Premium Lifetime** vásárlás - egyszeri fizetés, nem előfizetés - feloldja a következőket:

- **Korlátlan mappák** - 5-nél több mappa megosztása.
- **Korlátlan kapcsolatok** - 10-nél több kiszolgáló mentése az Eszközök fülön.
- **Fénykép- és videóátalakítás** - megosztás az Eredetitől eltérő bármilyen minőségben.
- **Speciális kiszolgálóbeállítás** - állítsa be saját HTTP-, WebDAV-, SMB- és FTP-portjait, és követelje meg az SMB3-titkosítást (AES) az SMB-átvitelekhez.
- **Automatikus megosztásindítás** - a megosztás automatikusan elindul, amikor megnyitja az alkalmazást.
- **Eszköz testreszabása** - egyéni eszköznév, avatarikon, háttérszínátmenet vagy fotóavatar.

A Premium az Ön Apple ID-jához van kötve. Használja a **Vásárlások visszaállítása** lehetőséget, hogy feloldja a többi olyan eszközén is, amelyen ugyanazzal az Apple ID-val van bejelentkezve.


## Következő lépések

- [Megosztás](/docs/guide/everdisk/everdisk-guide-sharing) - a Megosztás képernyő részletesen.
- [Hozzáférés és adatvédelem](/docs/guide/everdisk/everdisk-guide-access) - jelszavak, szerkesztés és blokkolás.
- [GYIK](/docs/faq/everdisk) - gyors válaszok a gyakori kérdésekre.
