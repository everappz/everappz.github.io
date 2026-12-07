---
title: "Kapcsolatok"
date: 2020-01-01
description: "Ismerje meg, hogyan csatlakoztathat felhőszolgáltatásokat, számítógépeket, NAS eszközöket, és hogyan kezelheti zenefájljait az Evermusicban. Lépésről lépésre útmutató a Wi-Fi Drive, SMB, DLNA, WebDAV, iTunes File Sharing és egyéb funkciókhoz."
keywords: [
  "Evermusic", "felhőalapú zenei lejátszó", "NAS streaming", "Wi-Fi Drive",
  "SMB", "WebDAV", "DLNA", "iTunes File Sharing",
  "felhőtárhely csatlakoztatása", "zenei átvitel iPhone", "fájlkezelő iOS"
]
tags: ["evermusic", "útmutató", "kapcsolatok"]
readingTime: 11
---


A Kapcsolatok képernyőn csatlakoztathatja az összes zenetárhelyét — népszerű felhőszolgáltatások, saját hosztolt médiaszerverek, Macje vagy PC-je, személyes NAS, Apple Time Capsule, WD My Cloud Home, még USB flash meghajtó is —, és mindet egyetlen egységes felületen kezelheti. A Kapcsolatok képernyőn állíthatja be a Gyors hozzáférést a mélyebben beágyazott felhőmappákhoz is, és itt hitelesítheti a Last.fm-et a scrobblinghoz.

A képernyő egyértelműen jelölt szakaszokra van felosztva, így akár egyetlen iCloud Drive fióktól egészen több felhő- és NAS-eszközre kiterjedő könyvtárig skálázható: Gyors hozzáférés a tetején (kedvenc felhőmappái), Felhőtárhely (hozzáadott fiókok), Helyi hálózat (Bonjour-felderített eszközök), Számítógép (Wi-Fi Drive, iTunes File Sharing, SMB), Külső kiegészítők (csatlakoztatott USB flash meghajtók) és Egyéb szolgáltatások (Last.fm és hasonlók).

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Evermusic Kapcsolatok képernyő" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-main.webp" >}}
{{< /cards >}}

## Csatlakozás felhőtárhelyhez

- Nyissa meg a Kapcsolatok lapot.
- Válassza a Felhőtárhely csatlakoztatása menüpontot.
- Válasszon egy felhőtárhely-szolgáltatást a listából.
- Jelentkezzen be a szolgáltató hivatalos engedélyezési oldalán (az Evermusic soha nem látja a jelszavát).
- Koppintson a Kész gombra.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Felhőtárhely-szolgáltató kiválasztó" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-add-storage.webp" >}}
{{< /cards >}}

Ha bármilyen problémába ütközik, ellenőrizze az internetkapcsolatot és a bejelentkezési adatokat, és győződjön meg arról, hogy a kétfaktoros hitelesítés megfelelően van konfigurálva az adott szolgáltatásnál.  
Az alkalmazás Premium verziójában korlátlan számú szolgáltatást adhat hozzá. Az ingyenes felhasználók egyszerre egyetlen felhőfiókot csatlakoztathatnak.

## Támogatott felhőtárhely-szolgáltatások

Az Evermusic a népszerű felhő- és saját hosztolt szolgáltatások teljes kínálatát támogatja. Az ingyenes felhasználók ugyanazt a szolgáltatói katalógust kapják, de egy fiók korláttal; a Premium korlátlan fiókokat nyit meg és eltávolítja a legtöbb más korlátot.

- **Személyes felhőfiókok:** iCloud Drive · Google Drive · Dropbox · OneDrive · Box · MEGA · Yandex.Disk · pCloud · MediaFire · WD My Cloud Home · InfiniCLOUD (TeraCLOUD) · HiDrive · OpenDrive · MyDrive · Put.io · Cloud Mail.ru · Icedrive · Koofr · Proton Drive · Internxt · AliDrive (阿里云盘) · Baidu Pan (百度网盘).
- **Saját hosztolt szerverek és médiakönyvtárak:** Plex · Jellyfin · Emby · Subsonic (és minden Subsonic-kompatibilis szerver — Airsonic, Funkwhale, Gonic, Logitech Media Server, Ampache) · Navidrome · Nextcloud (és Owncloud, a megosztott API-n keresztül) · Synology Drive · QNAP.
- **NAS és fájlmegosztási protokollok:** SMB (SMB1, SMB2, Auto), WebDAV (HTTP / HTTPS), FTP / FTPS, SFTP (jelszó vagy nyilvános kulcs alapú hitelesítés), NFS, és DLNA (csak olvasható — lejátszás és letöltés).
- **S3-kompatibilis objektumtároló:** AWS S3, Backblaze B2, Wasabi, Cloudflare R2, MinIO, DigitalOcean Spaces, Linode Object Storage, IBM Cloud Object Storage, vagy bármely S3-API végpont.
- **Helyi hálózati felfedezés:** az Elérhető eszközök szakasz automatikusan listázza azokat az eszközöket a Wi-Fi hálózaton, amelyek Bonjour / mDNS-en keresztül hirdetik magukat — Plex, Jellyfin, Emby szerverek, Synology, QNAP, WD My Cloud Home, Apple Time Capsule, csatolt meghajtójú AirPort routerek stb.

## Biztonság és adatvédelem

Csak hivatalos SDK-t és biztonságos kapcsolatot használunk a csatlakoztatott felhőszolgáltatásokkal való interakcióhoz. A bejelentkezési neve és jelszava nem érhető el az alkalmazás számára. Az alkalmazás és a felhőszolgáltatás közötti összes kérés titkosított.

Amikor megadja a bejelentkezési adatokat, az alkalmazás a felhőszolgáltató által biztosított hivatalos engedélyezési oldalt jeleníti meg, és az összes engedélyezési folyamat az alkalmazáson kívül zajlik. A felhőszolgáltató sikeres engedélyezés után auth-tokent küld az alkalmazásnak, amelyet API-hívásokhoz használ.

Az auth-token egy digitális kulcs, amely lehetővé teszi harmadik fél alkalmazások számára a felhőtárhellyel való interakciót. Az auth-token az eszközén a Keychain nevű biztonságos rendszertárhelyen van tárolva. A csatlakoztatott felhőszolgáltatásból letöltheti fájljait az eszközre, és azok az alkalmazás „Dokumentumok" könyvtárába kerülnek. Ezeket a fájlokat bármikor törölheti a beépített fájlkezelővel.

Az alkalmazás nem oszt meg semmilyen információt a csatlakoztatott felhőfiókból. A felhőfiókjához való hozzáférést bármikor visszavonhatja a fiókbeállítások megnyitásával a webböngészőben.

## Auth-token visszavonása

Jelentkezzen be fiókjába a webböngészőben, és navigáljon a beállítások oldalra. Ott megtalálja az összes felhőfiókjához csatlakoztatott harmadik féltől származó alkalmazást, és eltávolíthatja azokat, amelyeket nem szeretne tovább használni. Részletes utasítások [itt](/docs/howto/how-to-disconnect-third-party-app-from-your-google-account) találhatók.

A csatlakoztatott felhőfiókokat az alkalmazásban is leválaszthatja, és az auth-token is törlődik az eszközéről. Ha eltávolítja az alkalmazást az eszközéről, az összes letöltött adat és hozzáférési token szintén törlődik.

## Felhőtárhely leválasztása vagy konfiguráció módosítása

- Felhőtárhely-beállítások elérése: először keresse meg a kezelni kívánt felhőtárhelyet az alkalmazás felületén.
- Koppintson a '...' gombra: a szolgáltatás neve melletti '...' gombra koppintva érheti el a további beállításokat.
  - **Átnevezés**: ha meg szeretné változtatni a felhőszolgáltatás nevét a listában, válassza az „Átnevezés" lehetőséget.
  - **Beállítások**: a felhőszolgáltatás konfigurációjának vagy hitelesítési adatainak módosításához válassza a „Beállítások" lehetőséget. Néha szükség lehet a csatlakoztatott felhőszolgáltatás újbóli engedélyezésére, ha az engedélyezési token lejárt.
  - **Leválasztás**: ha teljesen meg szeretné szüntetni az alkalmazás és a felhőszolgáltatás közötti kapcsolatot, válassza a „Leválasztás" lehetőséget. Figyelem: ez a lehetőség eltávolítja az ehhez a felhőszolgáltatáshoz tartozó összes dalt az alkalmazás zenei könyvtárából, de a szerveren megmaradnak.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Csatlakoztatott felhőtárhely további műveletek menüje" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-storage-more-actions.webp" >}}
{{< /cards >}}

## Csatlakozás számítógéphez vagy NAS-hoz

Csatlakoztathatja számítógépét, személyes NAS-át vagy más hálózati eszközöket SMB, DLNA vagy WebDAV protokoll segítségével.

## Csatlakozás számítógéphez SMB-n keresztül

- Koppintson a „Felhőtárhely csatlakoztatása" → SMB lehetőségre.
- Adja meg a számítógép IP-címét és a megosztott mappa nevét az URL mezőben, a következő formátumban: smb://computer-ip-address/shared-folder-name
- Válasszon protokollverziót: Auto, SMB1, SMB2
- Adja meg a bejelentkezési nevet és jelszót (ha szükséges)
- Koppintson a „Kész" gombra.

Ha a kapcsolat sikeres, a csatlakoztatott tárhely megjelenik a „Felhőtárhely" szakaszban.  
A Mac vagy PC SMB-n keresztüli csatlakoztatásáról szóló teljes oktatóanyag [itt](/docs/howto/stream-your-music-from-mac-or-pc-to-iphone-using-smb/) érhető el.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="SMB kapcsolat beállításai" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-smb-settings.webp" >}}
{{< /cards >}}

## Csatlakozás NAS-hoz WebDAV-on keresztül

Minden lépés azonos, kivéve az URL mezőt.  
Az URL formátuma http://server-name legyen, vagy https://server-name, ha a szerver SSL-t támogat.
A NAS WebDAV protokollon keresztüli csatlakoztatásáról szóló teljes oktatóanyag [itt](/docs/howto/how-to-connect-nas-storage-using-webdav-and-listen-to-music-on-your-iphone-or-mac) érhető el.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="WebDAV kapcsolat beállításai" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-webdav-settings.webp" >}}
{{< /cards >}}

## Csatlakozás számítógéphez vagy NAS-hoz DLNA-n keresztül

Megoszthatja a Windows PC-jén vagy személyes NAS-án lévő zenei könyvtárat a DLNA protokoll segítségével, és az alkalmazásban elérheti azt a [itt](/docs/howto/how-to-enable-dlna-media-server-on-windows-10-and-play-your-music-on-iphone) leírtak szerint. A DLNA népszerű és széles körben használt protokoll, de csak a zene lejátszását vagy letöltését teszi lehetővé. Nem tölthet fel fájlokat, és nem hozhat létre új mappákat a szerveren.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="DLNA kapcsolat beállításai" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-dlna-settings.webp" >}}
{{< /cards >}}

## Elérhető eszközök

Ez a szakasz megjeleníti a helyi hálózaton lévő összes eszközt, amelyhez az alkalmazáson keresztül csatlakozhat.  
Eszközhöz való csatlakozáshoz kövesse ezeket a lépéseket:

- Nyissa meg az alkalmazást, és lépjen az „Elérhető eszközök" szakaszba.
- Koppintson a listában arra az eszközre, amelyhez csatlakozni szeretne.
- Ha szükséges, adja meg a bejelentkezési adatokat a kapcsolat befejezéséhez.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Elérhető eszközök a helyi hálózaton" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-available-devices.webp" >}}
{{< /cards >}}

## Wi-Fi Drive

A Wi-Fi Drive egy kényelmes technológia, amely lehetővé teszi a vezeték nélküli fájlátvitelt a számítógépről az iOS-eszközre egy asztali böngészőn keresztül.  
A funkció hatékony használatához győződjön meg arról, hogy az eszköze és a számítógépe ugyanahhoz a Wi-Fi hálózathoz csatlakozik.  
Íme egy lépésről lépésre útmutató a Wi-Fi Drive használatához.

## Wi-Fi Drive engedélyezése

- Nyissa meg az alkalmazást, és lépjen a „Kapcsolatok" lapra.
- Válassza a „Csatlakozás Wi-Fi-n keresztül" lehetőséget a Wi-Fi Drive főképernyőjének eléréséhez.
- Koppintson a „Wi-Fi Drive indítása" gombra a Wi-Fi Drive engedélyezéséhez.

## Wi-Fi Drive elérése a számítógépről

- A számítógépén (asztali vagy laptopszámítógépen) nyisson meg egy webböngészőt (pl. Chrome, Firefox vagy Safari).
- A böngésző címsorában adja meg az alkalmazás által megadott URL-t.

## Fájlok vezeték nélküli átvitele

Amint az iOS-eszközéhez tartozó weboldal megnyílik a böngészőben, egyszerűen drag-and-drop módszerrel húzhatja a fájlokat a számítógépről a weboldalra.  
A drag-and-drop-pal áthelyezett fájlok megkezdik az átvitelt az iOS-eszközre, és elérhetővé válnak az alkalmazáson belül.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Wi-Fi Drive szerver beállításai" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-wifidrive-settings.webp" >}}
{{< /cards >}}

Részletes utasítások arról, hogyan lehet fájlokat vezeték nélkül átvinni a WiFi-Drive segítségével, [itt](/docs/howto/how-to-transfer-files-wirelessly-from-a-computer-to-an-iphone-using-wifi-drive) érhetők el.

## iTunes File Sharing

Az iTunes File Sharing egy másik technológia, amely lehetővé teszi fájlok átvitelét számítógépről eszközre a Mac Finder alkalmazásával és lightning-kábellel.  
- Csak csatlakoztassa az eszközt a számítógéphez kábellel, majd futtassa a Finder alkalmazást a Macen.
- Nyissa meg a „Helyek" → „Csatlakoztatott eszköze" → „Fájlok" elemet → és keresse meg az Evermusic alkalmazást.
- Koppintson az alkalmazás ikonjára az összes megosztott mappa megtekintéséhez.
- Másolja a fájlokat a számítógépről az eszközön lévő megosztott mappába drag-and-drop segítségével.

Részletes utasítások az iTunes file sharing használatáról [itt](/docs/howto/how-to-play-local-itunes-files-on-my-iphone/) érhetők el.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="iTunes / Finder File Sharing Macon" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-itunes-file-sharing.webp" >}}
{{< /cards >}}

## USB flash meghajtó csatlakoztatása

Ha van SD-kártyája, lightning kártyaolvasóval csatlakoztathatja. Az alkalmazás jelenleg az Apple Certified kártyaolvasókat és az iXpand Flash Drive-okat támogatja. Ha iXpand Flash Drive-ja van, helyezze be a lightning portba, és nyissa meg az alkalmazást. Megjelenik egy „Eszköz csatlakoztatva" üzenet és az eszköz adatai. Egyszerűen koppintson a flash meghajtó ikonjára a zenei mappa eléréséhez, majd koppintson bármely hangfájlra a lejátszás megkezdéséhez. Részletes utasítások arról, hogyan csatlakoztathat USB flash meghajtót az iPhone-hoz és hallgathat zenét, vagy kezelheti a rajta lévő fájlokat, [itt](/docs/howto/how-to-connect-a-usb-flashcard-to-the-iphone-and-listen-to-music-or-manage-files-located-on-it) érhetők el.

## Fájlkezelő

Miután csatlakoztatott egy felhőtárhely-szolgáltatást, koppintson az ikonjára az összes elérhető fájl és mappa megtekintéséhez. A beépített fájlkezelővel dolgozhatja fel ezeket a fájlokat — letöltés, átnevezés, áthelyezés és más műveletek. Amikor elindít egy letöltést, a fájl megjelenik az átviteli várólistában. Az átviteli várólista megtekintéséhez lépjen a „Helyi fájlok" lapra, és koppintson a bal felső sarokban lévő forgó nyilakra. Az összes letöltött fájl és mappa a „Helyi fájlok" szakaszban érhető el.

## Felső eszköztár

A felső eszköztár a navigációs sáv alatt található, és számos hasznos műveletet kínál könnyű hozzáféréshez. Ezt az eszköztárat egyszerű lefelé húzó mozdulattal jelenítheti meg vagy rejtheti el. Íme az elérhető műveletek:

- **Keresés**: ez a lehetőség lehetővé teszi a gyors keresést az aktuális könyvtárban, megkönnyítve az adott fájlok vagy mappák megtalálását.
- **Lejátszás folytatása**: ha engedélyezve van az alkalmazás beállításaiban, ez a funkció visszaállítja a hanglejátszó várólistáját és az aktuális mappa utolsó médiahelyzetét. Ez egy praktikus módja a zenei könyvtárban való folytatásnak.
- **Összes lejátszása**: ha kiválasztja ezt a műveletet, az alkalmazás megvizsgálja az aktuális mappát és almappáit, és az összes talált hangfájlt hozzáadja egy új lejátszóvárólistához. Ez akkor hasznos, ha egy adott könyvtárban lévő összes zenét le szeretné játszani.
- **Összes keverése**: hasonló az „Összes lejátszása" funkcióhoz, de a fájlokat megkeveri, mielőtt hozzáadja őket a hanglejátszó várólistájához. Ez egy remek módja a zene véletlen sorrendben való élvezetének.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Felső eszköztár egy felhőmappán belül" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-top-toolbar.webp" >}}
{{< /cards >}}

## Mappabeállítások

Amikor megnyit egy mappát az alkalmazásban, a képernyő jobb felső sarkában lévő „..." gombra koppintva hasznos műveletek állnak rendelkezésre.  
Íme ezeknek a műveleteknek a leírása:

- **Kiválasztás**: fájlkijelölési mód aktiválása. Ez a mód lehetővé teszi, hogy egy vagy több fájlt válasszon ki a mappán belül, megkönnyítve a kijelölt elemeken végzett műveleteket.
- **Új mappa**: új mappa létrehozása az aktuális mappán belül. Ez a funkció lehetővé teszi fájljai rendezését és a könyvtár jó szervezésének megőrzését.
- **Offline mód engedélyezése**: az offline mód bekapcsolása az aktuális mappához. Az offline mód az egyszerű letöltésen túl aktívan figyeli a mappa változásait. Ha online új fájlokat ad hozzá a mappához, az alkalmazás automatikusan letölti ezeket az eszközre. Ez biztosítja, hogy a helyi könyvtár naprakész maradjon a szerveren lévő változásokkal.
- **Fájlok feltöltése**: fájlok feltöltése az eszközről az online mappába. Ez a művelet lehetővé teszi fájlok átvitelét a felhőbe vagy szerverre, hogy bárhonnan elérhetők legyenek.
- **Keresés**: keresés adott fájlok között az aktuális mappán belül. Ez különösen hasznos az adott elemek gyors megtalálásához egy nagy gyűjteményben.
- **Rendezés**: fájlok rendezése a mappán belül kritériumok szerint, például név, méret vagy szerkesztési dátum alapján. Az alapértelmezett rendezési mód általában tükrözi a szerveren lévő rendezési sorrendet, de megváltoztathatja saját preferenciái szerint.
- **Rács/lista nézet**: váltás a két nézeti mód között: táblázatos nézet és bélyegkép nézet. A táblázatos nézet listában jeleníti meg a fájlokat, míg a bélyegkép nézet vizuális ábrázolásokat mutat, megkönnyítve a tartalom azonosítását egy pillantással.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Aktuális mappa további műveletek menüje" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-folder-options.webp" >}}
{{< /cards >}}

## Online fájlok szerkesztése

Amikor több fájlt kell kezelnie az Evermusicban lévő felhőtárhelyén, a kijelölési módot használhatja a műveletek egyszerűsítéséhez. Kövesse ezeket a lépéseket a hatékony fájlkezeléshez:

- **Kijelölési mód aktiválása**: nyissa meg az alkalmazást az eszközén, és navigáljon a felhőtárhelyet tartalmazó szakaszhoz. Keresse a jobb felső sarokban a „..." (ellipszis) gombot. Koppintson rá, és válassza a „Kiválasztás" menüpontot a kijelölési mód aktiválásához.
- **Fájlok kiválasztása**: jelölőnégyzetek jelennek meg minden listázott fájl vagy mappa mellett. Válasszon egy vagy több fájlt vagy mappát, egyszerűen koppintva a mellettük lévő jelölőnégyzetekre.
- **Különböző műveletek végrehajtása**: miután kiválasztotta a kezelni kívánt fájlokat vagy mappákat, hozzáférhet az igényeinek megfelelő számos művelethez.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Kijelölési mód online fájlokhoz" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-selection-mode.webp" >}}
{{< /cards >}}

## Fájlműveletek

A fájl neve mellett egy ellipszis szimbólumot „..." (három pont) láthat — ez a műveletek menüje.  
Koppintson rá az elérhető műveletek listájának megjelenítéséhez:

- **Következő lejátszása**: válassza ezt a műveletet, hogy a kiválasztott fájlt a lejátszóvárólista tetejére helyezze, biztosítva, hogy az éppen lejátszott elem után azonnal lejátssza.
- **Lejátszás később**: ez a lehetőség hozzáadja a fájlt a lejátszóvárólista aljához, biztosítva, hogy a meglévő várólista után játssza le.
- **Hozzáadás a zenei könyvtárhoz**: ez a művelet lehetővé teszi a fájl beillesztését a zenei könyvtárba, könnyen elérhetővé és előadó, album, műfaj vagy zeneszerző szerint rendezetten teszi.
- **Hozzáadás a lejátszási listához**: ezzel a művelettel hozzáadhatja a fájlt egy meglévő lejátszólistához, vagy létrehozhat egy újat.
- **Audiocímkék szerkesztése**: ha kiválasztja ezt a lehetőséget, hozzáférhet az Evermusic beépített tag-szerkesztőjéhez, lehetővé téve a kiválasztott fájl audio-tagjainak módosítását. A fájl ideiglenesen letöltődik egy ideiglenes könyvtárba, majd a változtatások megerősítése után feltöltődik a tárhelyre.
- **Hozzáadás a kedvencekhez**: ez a művelet hozzáadja a fájlt a kedvenc fájlok listájához a gyors és kényelmes hozzáférés érdekében.
- **Letöltés**: válassza ezt a műveletet, hogy letöltse a fájlt vagy mappát az eszközre, offline használatra.
- **Átnevezés**: ez a lehetőség lehetővé teszi a fájl közvetlen átnevezését a távoli tárhelyen, egyéni fájlelnevezés céljából.
- **Áthelyezés**: válassza ezt a műveletet, hogy egy másik mappába helyezze a fájlt a felhőtárhelyen belül, elősegítve a rendezett fájlstruktúra fenntartását.
- **Megnyitás itt:** ezzel a művelettel exportálhatja a fájlt egy másik kompatibilis alkalmazásba. A fájl letöltődik az eszközre, majd megjelenik a Megosztás párbeszédpanel a további megosztáshoz vagy interakcióhoz.
- **Törlés**: legyen óvatos ezzel a művelettel, mivel véglegesen eltávolítja a fájlt a felhőtárhelyről. Ez a törlés nem vonható vissza.

{{< cards cols="1">}}
  {{< ls-card title="" subtitle="Egyetlen fájl további műveletek menüje" image="/docs/guide/evermusic/evermusic-guide-connections/img/connect-single-folder-more-options.webp" >}}
{{< /cards >}}

Ha a műveletek listája meghaladja a rendelkezésre álló képernyőterületet, görgessen le a műveletek menüjén belül a további lehetőségek eléréséhez.

## Mappaműveletek

A felhőtárhelyén lévő minden mappához különböző műveletek érhetők el. Ezek eléréséhez egyszerűen koppintson a mappa neve melletti „..." ellipszis ikonra. Ha nem látja az összes műveletet, görgessen le a további lehetőségek megjelenítéséhez. Íme az elérhető műveletek:

- **Összes lejátszása**: a jelenlegi lejátszóvárólistát lecseréli a kiválasztott mappában lévő összes elemre.
- **Következő lejátszása**: az egész mappát hozzáadja a lejátszóvárólista tetejéhez, közvetlenül az éppen lejátszott elem után.
- **Lejátszás később**: hozzáfűzi a mappa tartalmát a lejátszóvárólista aljához.
- **Hozzáadás a zenei könyvtárhoz**: ez a művelet zökkenőmentesen beilleszti a mappa tartalmát a zenei könyvtárba, könnyen elérhetővé és előadó, album, műfaj vagy zenszerző szerint rendezetten teszi.
- **Hozzáadás a lejátszási listához**: az egész mappát belefoglalhatja egy lejátszólistába. Lehetősége van új lejátszólista létrehozására is, és a mappa neve automatikusan hozzárendelődik.
- **Hozzáadás a kedvencekhez**: ezzel a művelettel hozzáadhatja a mappát a kedvenc fájlok listájához a gyors és kényelmes hozzáférés érdekében.
- **Offline mód engedélyezése**: ha engedélyezi az offline módot a kiválasztott mappához, az alkalmazás az egyszerű letöltésen túl folyamatosan figyeli a változásokat, és ha új fájlokat adnak hozzá az online mappához, azok automatikusan letöltődnek az alkalmazásba.
- **Letöltés**: az összes mappa tartalmának letöltése az eszközre offline hozzáférés céljából.
- **Átnevezés**: a mappa közvetlen átnevezése a távoli tárhelyen.
- **Áthelyezés**: a mappa más helyre való áthelyezése a felhőtárhelyen belül.
- **Törlés**: legyen óvatos ezzel a művelettel, mivel véglegesen eltávolítja a mappát és tartalmát a felhőtárhelyről. Ez a művelet nem vonható vissza.


## Gyors hozzáférés

A Gyors hozzáférés szakasz a képernyő tetején található. Gyors hozzáférést biztosít a csatlakoztatott felhőszolgáltatásokból kedvenc és nemrég megnyitott fájljaihoz.
Amikor megnyit egy fájlt vagy mappát a felhőből, az hozzáadódik a „Legutóbbiak" listához. A lista törléséhez nyissa meg a „Legutóbbiak" részt, koppintson a „További műveletek" gombra, és válassza a „Lista törlése" lehetőséget. A mélyen beágyazott mappákat is megjelölheti kedvencként, hogy gyorsan hozzáférhessen hozzájuk a könyvtárstruktúra böngészése nélkül.

## Egyéb szolgáltatások

Ez a szakasz olyan extra funkciókat jelenít meg, amelyek javítják a felhasználói élményt. Jelenleg az alkalmazás támogatja a Last.fm scrobblingot. Csatlakoztatáskor a lejátszási statisztikái automatikusan elküldésre kerülnek a Last.fm-fiókjába. Később meglátogathatja Last.fm-profilját, ahol megtekintheti a hallgatási elemzéseket, és személyre szabott zenei ajánlásokat kaphat. Részletes beállítási utasítások [itt](/docs/howto/how-to-scrobble-your-music-history-from-evermusic-or-flacbox-to-last-fm) érhetők el.
