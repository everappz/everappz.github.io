---
title: "Postavke"
date: 2026-08-20
description: "Potpuni pregled Everdisk postavki: profil uređaja (naziv i avatar), pet poslužitelja za povezivanje, kontrole pristupa, SMB šifriranje (SMB3/AES), kvaliteta fotografija i videa, prilagođeni portovi, DLNA sličice, opcije mreže i prijenosa, opcije upravitelja datoteka i Premium."
keywords: ["Everdisk postavke", "naziv i avatar uređaja", "poslužitelji za povezivanje", "kvaliteta fotografija i videa", "prilagođeni portovi HTTP WebDAV FTP", "DLNA sličice", "usporedni prijenosi", "trajno brisanje datoteka", "predmemorija sličica", "Everdisk Premium"]
tags: ["everdisk", "vodič", "postavke"]
readingTime: 12
---


Kartica **Postavke** grupira sve u pet područja - **Dijeljenje**, **Mreža**, **Upravitelj datoteka**, **Preglednici** i **Izgled** - uz Premium, obavijesti, pomoć, povratne informacije i pravne poveznice. Ova stranica detaljno objašnjava postavke dijeljenja, mreže i upravitelja datoteka; **Preglednici** određuju koji preglednik otvara PDF, Word, proračunske tablice, prezentacije i OpenDocument datoteke, a **Izgled** postavlja svijetli/tamni način i boju isticanja. Ova stranica objašnjava svaku postavku i njezinu zadanu vrijednost.

## Premium

Na vrhu Postavki vidite svoj Premium status ili gumb **Nadogradi na Premium**. Everdisk je besplatan za korištenje uz nekoliko ograničenja; jednokratna kupnja **Premium Lifetime** ih uklanja. Pogledajte [Premium](#premium-lifetime) na kraju ove stranice.

## Postavke dijeljenja

### Općenito

- **Automatski pokreni dijeljenje uređaja** - pokrenite dijeljenje čim otvorite aplikaciju. *(Premium.)*
- **Dijeli mapu Dokumenti** - dijelite vlastitu mapu Dokumenti aplikacije. Uključeno prema zadanim postavkama.
- **Obavijesti prije prekida veze** - podsjeti vas da ponovno otvorite aplikaciju prije nego što je sustav obustavi u pozadini. Isključeno prema zadanim postavkama; prvi put traži dopuštenje za obavijesti.

### Profil uređaja

- **Naziv uređaja** - naziv koji drugi uređaji vide za vas na mreži. Dodirnite za uređivanje. *(Premium.)*
- **Avatar uređaja** - ikona i boja pozadine vašeg uređaja. Možete odabrati ikonu, gradijent pozadine ili **odabrati avatar iz Fotografija**. *(Premium.)*
- **Generiraj naziv i avatar** i **Generiraj novi avatar** - dobijte novi nasumični naziv i/ili avatar. *(Besplatno.)*

### Pristup

- **Prijava** i **Lozinka** - zahtijevajte prijavu za veze Preglednik, Računalo i Ostale aplikacije.
- **Uređivanje datoteka** - dopustite povezanim uređajima prijenos, preimenovanje i brisanje. Uključeno prema zadanim postavkama.
- **Blokirani uređaji** - upravljajte uređajima koje ste blokirali.

Za pojedinosti pogledajte [Pristup i privatnost](/docs/guide/everdisk/everdisk-guide-access).

### Veze

Uključite ili isključite svaki poslužitelj. Svih pet je uključeno prema zadanim postavkama, a svaki ima gumb info (ⓘ) s uputama za povezivanje:

- **TV i medijski centar** (DLNA)
- **Preglednik** (HTTP)
- **Računalo** (WebDAV)
- **Druge aplikacije i uređaji** (FTP)
- **Računalo (napredno)** (SMB) - mrežni disk za Mac, Windows i Linux; na Macu se sam pojavljuje u bočnoj traci Findera. Jedina veza koju se može šifrirati.

### Fotografije

- **Format** - Izvorni ili Najkompatibilniji (JPEG).
- **Kvaliteta** - Izvorna, Visoka, Srednja ili Niska.

Sve osim Izvorne pretvara fotografije dok se dijele, što je sporije. Pretvorba je Premium značajka.

### Videozapisi

- **Format** - Izvorni ili Najkompatibilniji (H.264 MP4).
- **Kvaliteta** - Izvorna, Visoka, Srednja ili Niska.

Ista ideja kao kod Fotografija: Izvorna je najbrža, a pretvorba je Premium. Smanjite kvalitetu ako stariji TV ne može reproducirati video.

### Napredno

- **HTTP port** (zadano 80), **WebDAV port** (zadano 8080), **SMB priključak** (zadano 4455), **FTP port** (zadano 2121). DLNA svoj port bira automatski. *(Mijenjanje portova je Premium; besplatni korisnici mogu vidjeti vrijednosti.)*

### SMB šifriranje

- **Zahtijevaj SMB šifriranje** - šifrirajte svaki SMB prijenos **SMB3 šifriranjem (AES)** tako da nitko drugi na mreži ne može čitati vaše datoteke. Isključeno prema zadanim postavkama. Zahtijeva postavljene **prijavu i lozinku** iznad (šifrirane veze ne mogu biti anonimne) i klijent koji podržava SMB3, poput Findera na modernom Macu ili Windowsa 10 i novijeg. Promjene stupaju na snagu pri sljedećem pokretanju dijeljenja. *(Premium.)*

### DLNA sličice

- **Prikaži minijature** - objavljujte slike za pregled na televizorima. Uključeno prema zadanim postavkama (besplatno).
- Odaberite koje veličine objavljivati: **Malo (160 px)**, **Srednje (640 px)**, **Veliko (1024 px)**, **Vrlo veliko (4096 px)**.

## Postavke mreže

- **Prijenosi datoteka** - koristite samo **Wi-Fi** ili **Wi-Fi i mobilni podaci** za preuzimanja i prijenose. Zadano Wi-Fi.
- **Ograničenje paralelnih prijenosa** - koliko se prijenosa izvodi odjednom. Zadano 5.
- **Prijenosi u pozadini** - održavajte prijenose u tijeku dok koristite druge zaslone. Uključeno prema zadanim postavkama.
- **Sličice datoteka** - hoće li se sličice za datoteke na drugim uređajima dohvaćati samo preko Wi-Fi mreže ili i preko mobilnih podataka. Zadano Wi-Fi.

## Postavke upravitelja datoteka

- **Trajno izbriši datoteke** - izbrišite odmah bez smeća. Isključeno prema zadanim postavkama. Pogledajte [Pristup i privatnost](/docs/guide/everdisk/everdisk-guide-access).
- **Predmemorija sličica** - pogledajte koliko prostora zauzimaju predmemorirane sličice i **Očisti predmemoriju sličica**.

## Obavijesti

- **Poništi sve poruke obavijesti** - vratite savjetodavne natpise koje ste zatvorili. Nalazi se na glavnom zaslonu Postavki, pod **Obavijesti**.

## Povratne informacije i pravno

Na dnu se nalaze **Ocijenite ovu aplikaciju**, **Pošalji povratne informacije**, **Nabavi više aplikacija**, **Uvjeti i odredbe** i **Pravila o privatnosti**.

## Premium Lifetime

Everdisk je besplatan za korištenje. Jedinstvena kupnja **Premium Lifetime** - jednokratno plaćanje, a ne pretplata - otključava:

- **Neograničeno mapa** - dijelite više od 5 mapa.
- **Neograničene veze** - spremite više od 10 poslužitelja na kartici Uređaji.
- **Pretvaranje fotografija i videozapisa** - dijelite u bilo kojoj kvaliteti osim Izvorne.
- **Napredna konfiguracija poslužitelja** - postavite vlastite HTTP, WebDAV, SMB i FTP portove i zahtijevajte SMB3 šifriranje (AES) za SMB prijenose.
- **Automatsko pokretanje dijeljenja** - pokrenite dijeljenje automatski kad otvorite aplikaciju.
- **Prilagodba uređaja** - prilagođeni naziv uređaja, ikona avatara, gradijent pozadine ili avatar s fotografijom.

Premium je vezan uz vaš Apple ID. Upotrijebite **Obnovi kupnje** da biste ga otključali na drugim uređajima prijavljenima s istim Apple ID-jem.

## Sljedeći koraci

- [Dijeljenje](/docs/guide/everdisk/everdisk-guide-sharing) - zaslon Dijeljenje detaljno.
- [Pristup i privatnost](/docs/guide/everdisk/everdisk-guide-access) - lozinke, uređivanje i blokiranje.
- [Česta pitanja](/docs/faq/everdisk) - brzi odgovori na uobičajena pitanja.
