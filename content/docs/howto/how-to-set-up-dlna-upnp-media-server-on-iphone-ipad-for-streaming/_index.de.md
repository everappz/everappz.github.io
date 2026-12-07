---
title: "DLNA/UPnP-Medienserver auf iPhone & iPad zum Streamen einrichten"
description: "Verwandle dein iPhone oder iPad mit Everdisk in einen DLNA/UPnP-Medienserver und streame Fotos, Videos und Musik über Wi-Fi auf einen Smart-TV, eine Spielkonsole, VLC oder Kodi. Komplette Einrichtung plus Anleitung zur Verbindung von Samsung-, LG- und Sony-TVs, Windows, Mac, Linux, Android und einem weiteren iPhone."
date: 2026-09-19
tags: ["everdisk", "dlna", "upnp", "medienserver", "streaming", "smart tv", "iphone", "ipad", "wifi"]
keywords: ["DLNA Server iPhone", "UPnP Server iPad", "DLNA auf iPhone einrichten", "vom iPhone auf Smart-TV streamen", "DLNA Medienserver iOS", "Videos ohne Kabel auf TV streamen", "iPhone Fotos auf TV abspielen", "Samsung TV DLNA iPhone", "LG TV DLNA iPhone", "Sony Bravia DLNA iPhone", "VLC DLNA iPhone", "Kodi DLNA Medienserver", "UPnP AV Medienserver iOS", "Musik vom iPhone auf TV streamen", "iPhone Medienserver App"]
readingTime: 9
---

{{< ls-author-byline >}}

DLNA (auch UPnP AV genannt) ist das stille Arbeitspferd hinter den meisten Smart-TVs. Es ist eine gemeinsame Sprache, die es einem TV oder Medienplayer erlaubt, eine Mediathek im selben Wi-Fi zu finden und daraus abzuspielen, ganz ohne etwas auf dem TV zu installieren. Wenn dein iPhone oder iPad als diese Mediathek fungieren kann, erscheinen deine Fotos, Videos und Musik von selbst auf dem großen Bildschirm.

Diese Anleitung zeigt, wie du dein iPhone oder iPad mit [Everdisk](/products/everdisk) in einen DLNA/UPnP-Medienserver verwandelst und wie du diese Mediathek von einem Smart-TV, einer Spielkonsole, VLC, Kodi, einem Computer, einem Android-Handy und sogar einem zweiten iPhone öffnest. Alles läuft über dein lokales Wi-Fi, sodass nichts irgendwohin hochgeladen wird.

## Was du brauchst

- Ein iPhone oder iPad mit installiertem [Everdisk](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8).
- Einen TV, Player oder Computer im **selben Wi-Fi-Netzwerk** wie dein Gerät.
- Die Fotos, Videos oder Musik, die du abspielen willst, bereits auf deinem iPhone (in der Fotos-App, der Musik-App oder im Everdisk-Ordner Dokumente).

## Den DLNA-Server in Everdisk einrichten

### Schritt 1: Wähle aus, was geteilt wird

Öffne Everdisk und gehe zum Tab **Teilen**. Tippe auf **Was geteilt wird** und wähle deine Inhalte aus:

- Aktiviere **Zugriff auf die gesamte Fotomediathek erlauben**, um jedes Album zu teilen, oder tippe auf **Fotos hinzufügen**, um einige auszuwählen.
- Aktiviere **Zugriff auf die gesamte Musikmediathek erlauben**, um deine Titel zu teilen, oder tippe auf **Titel hinzufügen** für eine Auswahl.
- Füge beliebige Ordner oder Dateien mit **Ordner hinzufügen** und **Datei hinzufügen** hinzu. Der eigene Ordner Dokumente der App wird standardmäßig geteilt.

Du musst mindestens ein Element ausgewählt haben, bevor das Teilen starten kann.

### Schritt 2: TV & Media Center (DLNA) einschalten

Gehe zu **Einstellungen**, dann **Teilen**, dann **Verbindungen**. Stelle sicher, dass **TV & Media Center** aktiviert ist. Es ist standardmäßig aktiviert und trägt die Kennzeichnung DLNA. Das ist der Server, nach dem TVs und Player suchen.

### Schritt 3: Teilen starten

Zurück im Tab **Teilen** tippe auf die große Schaltfläche **Start**. Dein Gerät ist jetzt ein Medienserver in deinem Wi-Fi. Es erscheint auf anderen Geräten unter seinem freundlichen Namen, dem, der in der App als dein Gerätename angezeigt wird (etwa "Speedy-Hare", bis du ihn änderst).

DLNA-Streaming ist immer offen, daher gibt es am TV kein Passwort einzugeben. Halte Everdisk beim Zusehen auf dem Bildschirm offen, denn iOS pausiert Apps, die vollständig in den Hintergrund geschoben werden.

## Auf einem Smart-TV abspielen

Das ist der häufigste Fall und dauert meist etwa dreißig Sekunden.

1. Bringe den TV ins **selbe Wi-Fi** wie dein iPhone.
2. Öffne den eingebauten Medienplayer des TVs. Der Name hängt von der Marke ab: **Media Player**, **Gallery**, **SmartShare** (LG), **AllShare** oder **SmartThings** (Samsung), **Content Share** oder **SimplyShare**.
3. Suche nach der Liste der Medienserver oder Quellen. Dein Gerät erscheint dort unter seinem Namen.
4. Wähle es aus, navigiere in deine Fotos, Videos oder Musik und drücke auf Wiedergabe.

Vorschau-Miniaturbilder erscheinen automatisch, sodass du das richtige Urlaubsalbum oder den richtigen Film ohne Raten findest.

### Welche TVs funktionieren

Die meisten TVs von **Samsung, LG, Sony BRAVIA, Panasonic (VIERA-Firmware), Philips und Hisense** haben DLNA eingebaut und funktionieren sofort. **PlayStation- und Xbox-Konsolen und die meisten AV-Receiver** ebenfalls.

Ein paar Plattformen lassen es weg: **Roku-TVs, Amazon Fire TV, Vizio SmartCast und schlichtes Google TV** ohne eine Medien-App des Herstellers. Wenn dein TV einer davon ist und dein Gerät nicht findet, ist das meist der Grund. Installiere auf diesen TVs eine DLNA-Player-App wie VLC oder Kodi oder erreiche deine Dateien stattdessen über einen Webbrowser mit der [WebDAV-Einrichtungsanleitung](/docs/howto/how-to-set-up-webdav-server-on-iphone-ipad-for-file-access-and-sharing/).

Manche Marken haben DLNA weiter funktionsfähig gehalten, selbst nachdem sie das offizielle DLNA-Logo entfernt haben. Wenn es also zu fehlen scheint, suche nach einem der oben genannten Medienplayer-Namen.

## In VLC oder Kodi unter Windows, Mac und Linux abspielen

VLC und Kodi sind kostenlos, laufen auf jedem Desktop-System und beherrschen DLNA gut. Sie sind der zuverlässige Weg, deine Everdisk-Mediathek auf einem Computer zu öffnen.

**VLC (Windows, Mac, Linux):**

1. Öffne VLC.
2. Zeige die Wiedergabeliste an (unter Windows und Linux drücke **Ctrl+L**, auf dem Mac öffne die **Playlist** über das Menü Ansicht).
3. Öffne in der Seitenleiste **Universal Plug'n'Play** unter Lokales Netzwerk.
4. Dein Gerät erscheint in der Liste. Klicke hinein und wähle eine Datei.

**Kodi (Windows, Mac, Linux):**

1. Gehe zu **Videos**, **Music** oder **Pictures**, dann **Files**, dann **Add source** (oder **Browse**).
2. Wähle **UPnP devices**.
3. Wähle dein Gerät aus und durchsuche deine Mediathek.

Unter Windows kannst du auch den **Windows Media Player** öffnen, in der Seitenleiste **Andere Bibliotheken** aufklappen und dein Gerät erscheint dort.

## Auf Android abspielen

Android-Handys und -Tablets haben keinen System-DLNA-Browser, nutze also eine App:

- **VLC für Android**: öffne das Seitenmenü, tippe auf **Lokales Netzwerk** und dein Gerät erscheint unter den UPnP-Servern.
- **BubbleUPnP** oder eine ähnliche UPnP-App: dein Gerät erscheint in der Serverliste, und diese Apps können die Wiedergabe auch an einen TV weiterreichen.

## Auf einem weiteren iPhone oder iPad abspielen

Zwei Geräte, eine Mediathek. Angenommen, die Fotos sind auf deinem iPhone und du willst sie auf deinem iPad ansehen.

- Der einfachste Weg ist Everdisks eigener Tab **Geräte** auf dem zweiten Gerät. Es funktioniert sowohl als DLNA-Client als auch als Server. Öffne Everdisk auf dem iPad, gehe zu **Geräte** und dein iPhone erscheint unter **Verfügbare Geräte**. Tippe darauf, um zu durchsuchen und abzuspielen.
- Jede DLNA-Player-App für iOS funktioniert ebenfalls, etwa VLC oder ein UPnP-Browser. Öffne ihre Ansicht des lokalen Netzwerks und wähle dein iPhone.

## Auf einer Spielkonsole abspielen

- **PlayStation 5 und 4**: öffne die App **Media** (Media Gallery) und dein Gerät erscheint als Medienserver, den du durchsuchen kannst.
- **Xbox**: nutze eine Medienplayer-App, die DLNA unterstützt, und wähle dann dein Gerät aus der Serverliste.

## Wenn dein Gerät nicht in der Liste erscheint

Manche Player erlauben, einen Medienserver per Adresse hinzuzufügen, statt zu warten, bis er erkannt wird. Auf dem Everdisk-Bildschirm **Teilen** zeigt die DLNA-Karte eine Gerätebeschreibungsadresse, die auf `/device-desc.xml` endet. Gib diese Adresse im Feld zum Serverhinzufügen des Players ein.

Wenn es immer noch nicht erscheint, prüfe drei Dinge: beide Geräte sind im selben Wi-Fi (nicht in einem Gastnetzwerk, das Gerät-zu-Gerät-Verkehr blockiert), Everdisk ist offen und das Teilen ist gestartet, und **TV & Media Center** ist in den Einstellungen aktiviert.

## Wenn ein Video nicht abspielt

DLNA gibt die Datei so, wie sie ist, an den TV weiter, und der TV muss sie dekodieren können. Wenn ein Clip die Wiedergabe verweigert, wird sein Format von diesem TV wahrscheinlich nicht unterstützt. Zwei Lösungen:

- Öffne **Einstellungen**, dann **Teilen**, dann **Videos** und verringere die **Qualität**. Everdisk konvertiert das Video dann beim Streamen in ein kompatibleres Format. (Die Konvertierung ist eine Premium-Funktion.)
- Oder öffne dieselbe Datei in einem Webbrowser über den Browser-Link von Everdisk, der mit Formaten nachsichtiger umgeht.

## So nutzen Menschen das im Alltag

- **Familienfilmabend.** Mit dem Handy gedrehte Videos laufen auf dem Wohnzimmer-TV, ohne Kabel oder Apple TV.
- **Urlaubsfotos auf dem großen Bildschirm.** Öffne deine Fotomediathek auf dem TV und wische mit allen im Raum durch die Reise.
- **Hintergrundmusik auf einer Party.** Richte einen DLNA-Lautsprecher oder AV-Receiver auf deine Musikmediathek und lass sie laufen.
- **Auf einem Hotel-TV zusehen**, der einen Medienplayer hat, sobald beide Geräte im Wi-Fi des Zimmers sind.

## Ein paar Tipps

- Halte Everdisk beim Streamen offen. Wenn du das Handy lange sperrst, kann iOS die App pausieren und die Wiedergabe stoppt.
- Schließe das Handy für lange Filmsitzungen an den Strom an.
- Für schnellstes Streaming halte **Format** und **Qualität** in den Einstellungen auf **Original** und verringere sie nur, wenn ein bestimmter TV mit einer Datei Mühe hat.
- DLNA dient nur dem Streamen. Niemand auf der TV-Seite kann deine Dateien ändern oder löschen. Für die Dateiübertragung in beide Richtungen nutze stattdessen den [SMB](/docs/howto/how-to-set-up-smb-server-on-iphone-ipad-for-file-sharing/)-, [WebDAV](/docs/howto/how-to-set-up-webdav-server-on-iphone-ipad-for-file-access-and-sharing/)- oder [FTP](/docs/howto/how-to-set-up-ftp-server-on-iphone-ipad-for-file-transfers/)-Server.

## Häufig gestellte Fragen

{{% ls-details title="Was ist der Unterschied zwischen DLNA und UPnP?" closed="true" %}}
Sie sind eng verwandt. UPnP ist der zugrunde liegende Netzwerkstandard und DLNA ist das darauf aufbauende Medienprofil, das TVs und Player nutzen, um Fotos, Videos und Musik zu teilen und abzuspielen. Im Alltag werden die Begriffe synonym verwendet. Wenn du TV & Media Center in Everdisk einschaltest, wird dein Gerät zu einem DLNA/UPnP-Medienserver, den jeder DLNA-Client durchsuchen kann.
{{% /ls-details %}}

{{% ls-details title="Muss ich etwas auf meinem TV installieren?" closed="true" %}}
Nein. Wenn dein TV DLNA unterstützt, hat er bereits einen Medienplayer, der dein Gerät im Wi-Fi finden kann. Du installierst Everdisk nur auf dem iPhone oder iPad, das die Inhalte enthält. Wenn dein TV DLNA nicht unterstützt, installiere einen Player wie VLC oder Kodi auf einem damit verbundenen Gerät.
{{% /ls-details %}}

{{% ls-details title="Warum erscheint mein iPhone nicht auf dem TV?" closed="true" %}}
Prüfe, ob beide Geräte im selben Wi-Fi-Netzwerk sind. Gastnetzwerke und manche Büro- oder Hotelnetzwerke verhindern, dass sich Geräte gegenseitig sehen, was DLNA stoppt. Bestätige dann, dass Everdisk offen und das Teilen gestartet ist und dass TV & Media Center in Einstellungen, Teilen, Verbindungen aktiviert ist. Wenn der TV es immer noch nicht findet, füge den Server von Hand mit der Gerätebeschreibungsadresse hinzu, die auf /device-desc.xml endet.
{{% /ls-details %}}

{{% ls-details title="Braucht DLNA-Streaming ein Passwort?" closed="true" %}}
Nein. DLNA ist, solange es aktiv ist, immer für jeden im selben Wi-Fi offen, weshalb es auf der TV-Seite kein Login gibt. In einem Heimnetzwerk, dem du vertraust, ist das in Ordnung. In einem Netzwerk, dem du nicht vertraust, schalte TV & Media Center aus, wenn du fertig bist, oder nutze stattdessen den SMB-Server mit Verschlüsselung.
{{% /ls-details %}}

{{% ls-details title="Kann ich auf einen Chromecast oder Roku streamen?" closed="true" %}}
Chromecast und Roku fungieren von Haus aus nicht als DLNA-Player, daher finden sie dein Gerät nicht direkt. Die Lösung ist, eine DLNA-App zu installieren, die casten kann, etwa VLC oder BubbleUPnP auf einem Handy, und die Wiedergabe von dort an den Chromecast oder Roku weiterzureichen. Auf den meisten anderen Smart-TVs funktioniert DLNA ohne all das.
{{% /ls-details %}}

{{% ls-details title="Ein Video spielt ohne Ton oder öffnet sich nicht. Was kann ich tun?" closed="true" %}}
Das ist ein Format, das der TV nicht dekodieren kann. Öffne Einstellungen, Teilen, Videos in Everdisk und verringere die Qualität, sodass die App das Video beim Streamen in ein kompatibleres Format konvertiert. Du kannst dieselbe Datei auch über den Browser-Link öffnen, der mehr Formate verarbeitet.
{{% /ls-details %}}

{{% ls-details title="Kann ich Musik streamen, nicht nur Video?" closed="true" %}}
Ja. Aktiviere Zugriff auf die gesamte Musikmediathek erlauben oder füge bestimmte Titel hinzu, dann starte das Teilen. Deine Titel erscheinen auf jedem DLNA-Lautsprecher, AV-Receiver oder TV, mit Cover und Titeldetails. Musik wird immer in Originalqualität geteilt.
{{% /ls-details %}}

{{% ls-details title="Muss die App offen bleiben, während ich zusehe?" closed="true" %}}
Ja. Dein iPhone fungiert als Server, und iOS pausiert Apps, die lange vollständig in den Hintergrund geschoben werden. Halte Everdisk beim Streamen auf dem Bildschirm und schließe für lange Sitzungen den Strom an.
{{% /ls-details %}}

{{% ls-details title="Wie streame ich von einem iPhone auf ein anderes iPad?" closed="true" %}}
Starte das Teilen auf dem iPhone, öffne dann Everdisk auf dem iPad und gehe zum Tab Geräte. Das iPhone erscheint unter Verfügbare Geräte als Medienserver. Tippe darauf, um zu durchsuchen und abzuspielen. Everdisk funktioniert als DLNA-Client und Server, du brauchst also keine weitere App.
{{% /ls-details %}}

{{% ls-details title="Ist Everdisk kostenlos?" closed="true" %}}
Ja, Everdisk ist ein kostenloser Download und der DLNA-Medienserver ist enthalten. Ein optionaler einmaliger Premium-Lifetime-Kauf fügt Extras hinzu, etwa Foto- und Videokonvertierung für ältere TVs, individuelle Ports und mehr. Du kannst DLNA-Streaming einrichten und nutzen, ohne zu zahlen.
{{% /ls-details %}}

Bereit, es auszuprobieren? [Lade Everdisk aus dem App Store](https://apps.apple.com/app/apple-store/id6751851132?pt=95781850&ct=everappzcom&mt=8) und streame dein erstes Album in wenigen Minuten auf den TV. Fragen oder Feedback? Schreib uns an **support@everappz.com**.
