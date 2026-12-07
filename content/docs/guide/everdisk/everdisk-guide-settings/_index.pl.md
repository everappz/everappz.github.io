---
title: "Ustawienia"
date: 2026-08-20
description: "Kompletny przegląd ustawień Everdisk: profil urządzenia (nazwa i awatar), pięć serwerów połączeń, kontrola dostępu, szyfrowanie SMB (SMB3/AES), jakość zdjęć i wideo, własne porty, miniatury DLNA, opcje sieci i transferów, opcje menedżera plików oraz Premium."
keywords: ["ustawienia Everdisk", "nazwa awatar urządzenia", "serwery połączeń", "jakość zdjęć wideo", "własne porty HTTP WebDAV FTP", "miniatury DLNA", "równoległe transfery", "trwałe usuwanie plików", "pamięć podręczna miniatur", "Everdisk Premium"]
tags: ["everdisk", "guide", "settings"]
readingTime: 12
---


Karta **Ustawienia** grupuje wszystko w pięć obszarów - **Udostępnianie**, **Sieć**, **Menedżer plików**, **Przeglądarki** i **Wygląd** - a także Premium, komunikaty, pomoc, opinie i linki prawne. Ta strona szczegółowo wyjaśnia ustawienia Udostępniania, Sieci i Menedżera plików; **Przeglądarki** określają, która przeglądarka otwiera pliki PDF, Word, arkusze kalkulacyjne, prezentacje i pliki OpenDocument, a **Wygląd** ustawia tryb jasny/ciemny i kolor akcentu. Ta strona wyjaśnia każde ustawienie i jego wartość domyślną.

## Premium

U góry Ustawień widzisz swój status Premium lub przycisk **Przejdź na Premium**. Everdisk jest darmowy z kilkoma limitami; jednorazowy zakup **Premium Lifetime** je znosi. Zobacz [Premium](#premium-lifetime) na końcu tej strony.

## Ustawienia udostępniania

### Ogólne

- **Uruchamiaj udostępnianie urządzenia automatycznie** - rozpocznij udostępnianie zaraz po otwarciu aplikacji. *(Premium.)*
- **Udostępnij folder Dokumenty** - udostępnij własny folder Dokumenty aplikacji. Domyślnie włączone.
- **Powiadom przed rozłączeniem** - przypomni Ci o ponownym otwarciu aplikacji, zanim system zawiesi ją w tle. Domyślnie wyłączone; za pierwszym razem prosi o uprawnienie do powiadomień.

### Profil urządzenia

- **Nazwa urządzenia** - nazwa, którą widzą dla Ciebie inne urządzenia w sieci. Dotknij, aby edytować. *(Premium.)*
- **Awatar urządzenia** - ikona i kolor tła Twojego urządzenia. Możesz wybrać ikonę, gradient tła lub **wybrać awatar ze Zdjęć**. *(Premium.)*
- **Wygeneruj nazwę i awatar** oraz **Wygeneruj nowy awatar** - uzyskaj nową losową nazwę i/lub awatar. *(Darmowe.)*

### Dostęp

- **Login** i **Hasło** - wymagaj logowania dla połączeń Przeglądarka, Komputer i Inne aplikacje.
- **Edycja plików** - pozwól podłączonym urządzeniom przesyłać, zmieniać nazwy i usuwać. Domyślnie włączone.
- **Zablokowane urządzenia** - zarządzaj urządzeniami, które zablokowałeś.

Szczegóły znajdziesz w [Dostęp i prywatność](/docs/guide/everdisk/everdisk-guide-access).

### Połączenia

Włącz lub wyłącz każdy serwer. Wszystkie pięć jest domyślnie włączone, a każdy ma przycisk informacji (ⓘ) z instrukcjami połączenia:

- **Telewizor i centrum multimedialne** (DLNA)
- **Przeglądarka** (HTTP)
- **Komputer** (WebDAV)
- **Inne aplikacje i urządzenia** (FTP)
- **Komputer (zaawansowane)** (SMB) - dysk sieciowy dla Maca, Windows i Linux; na Macu pojawia się sam na pasku bocznym Findera. Jedyne połączenie, które można zaszyfrować.

### Zdjęcia

- **Format** - Oryginalny lub Najbardziej zgodny (JPEG).
- **Jakość** - Oryginalna, Wysoka, Średnia lub Niska.

Wszystko poza Oryginalnym konwertuje zdjęcia w trakcie udostępniania, co jest wolniejsze. Konwersja to funkcja Premium.

### Filmy

- **Format** - Oryginalny lub Najbardziej zgodny (H.264 MP4).
- **Jakość** - Oryginalna, Wysoka, Średnia lub Niska.

Ta sama zasada co przy Zdjęciach: Oryginalny jest najszybszy, a konwersja to Premium. Obniż jakość, jeśli starszy telewizor nie może odtworzyć filmu.

### Zaawansowane

- **Port HTTP** (domyślnie 80), **Port WebDAV** (domyślnie 8080), **Port SMB** (domyślnie 4455), **Port FTP** (domyślnie 2121). DLNA wybiera swój port automatycznie. *(Zmiana portów to Premium; darmowi użytkownicy mogą zobaczyć wartości.)*

### Szyfrowanie SMB

- **Wymagaj szyfrowania SMB** - szyfruj każdy transfer SMB **szyfrowaniem SMB3 (AES)**, aby nikt inny w sieci nie mógł odczytać Twoich plików. Domyślnie wyłączone. Wymaga ustawionego powyżej **loginu i hasła** (szyfrowane połączenia nie mogą być anonimowe) oraz klienta obsługującego SMB3, takiego jak Finder na nowoczesnym Macu albo Windows 10 i nowszy. Zmiany zaczynają obowiązywać przy następnym rozpoczęciu udostępniania. *(Premium.)*

### Miniatury DLNA

- **Pokaż miniatury** - publikuj obrazy podglądu dla telewizorów. Domyślnie włączone (darmowe).
- Wybierz rozmiary do opublikowania: **Mały (160 px)**, **Średni (640 px)**, **Duży (1024 px)**, **Bardzo duży (4096 px)**.

## Ustawienia sieci

- **Transfery plików** - używaj tylko **Wi-Fi** albo **Wi-Fi i dane komórkowe** do pobrań i wysyłek. Domyślnie Wi-Fi.
- **Limit równoległych transferów** - ile transferów działa jednocześnie. Domyślnie 5.
- **Transfery w tle** - kontynuuj transfery, gdy korzystasz z innych ekranów. Domyślnie włączone.
- **Miniatury plików** - czy pobierać miniatury plików na innych urządzeniach tylko przez Wi-Fi, czy również przez sieć komórkową. Domyślnie Wi-Fi.

## Ustawienia menedżera plików

- **Trwale usuwaj pliki** - usuwaj od razu bez kosza. Domyślnie wyłączone. Zobacz [Dostęp i prywatność](/docs/guide/everdisk/everdisk-guide-access).
- **Pamięć podręczna miniatur** - sprawdź, ile miejsca zajmują buforowane miniatury, oraz **Wyczyść pamięć podręczną miniatur**.

## Komunikaty

- **Zresetuj wszystkie komunikaty** - przywróć banery ze wskazówkami, które zamknąłeś. Znajdziesz tę opcję na głównym ekranie Ustawień, w sekcji **Komunikaty**.

## Opinie i informacje prawne

Na dole możesz **Oceń tę aplikację**, **Wyślij opinię**, **Więcej aplikacji** oraz otworzyć **Regulamin** i **Politykę prywatności**.

## Premium Lifetime

Everdisk jest darmowy. Pojedynczy zakup **Premium Lifetime** - jednorazowa płatność, a nie subskrypcja - odblokowuje:

- **Nieograniczona liczba folderów** - udostępniaj więcej niż 5 folderów.
- **Nieograniczone połączenia** - zapisz więcej niż 10 serwerów na karcie Urządzenia.
- **Konwersja zdjęć i filmów** - udostępniaj w dowolnej jakości innej niż Oryginalna.
- **Zaawansowana konfiguracja serwera** - ustaw własne porty HTTP, WebDAV, SMB i FTP oraz wymagaj szyfrowania SMB3 (AES) dla transferów SMB.
- **Automatyczne uruchamianie udostępniania** - rozpoczynaj udostępnianie automatycznie po otwarciu aplikacji.
- **Personalizacja urządzenia** - własna nazwa urządzenia, ikona awatara, gradient tła lub awatar ze zdjęcia.

Premium jest powiązane z Twoim Apple ID. Użyj **Przywróć zakupy**, aby odblokować je na innych urządzeniach zalogowanych na to samo Apple ID.

## Następne kroki

- [Udostępnianie](/docs/guide/everdisk/everdisk-guide-sharing) - ekran Udostępniania w szczegółach.
- [Dostęp i prywatność](/docs/guide/everdisk/everdisk-guide-access) - hasła, edycja i blokowanie.
- [FAQ](/docs/faq/everdisk) - szybkie odpowiedzi na częste pytania.
