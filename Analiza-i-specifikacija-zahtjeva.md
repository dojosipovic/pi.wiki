# Specifikacija softverskih zahtjeva za Help Desk

## 1. Uvod
### 1.1. Svrha
Ovaj dokument napravljen je kako bi se predstavile specifikacije softverskih zahtjeva za Help Desk, softver koji je namijenjen za slanje i primanje zahtjeva korisnika sustava te rješavanje samih zahtjeva. Softver je namijenjem za lakše praćenje kvarova ili sličnih zahtjeva *Centru za informatičku podršku* (CIP) na fakultetu. Specifikacije zahtjeva kreirane su prema opisu projektnog zadatka nastavnika na kolegiju *Programsko inženjerstvo* (PI) na Fakultetu organizacije i informatike u Varaždinu. Skupina ljudi kojima je ovaj dokument namijenjen su nastavnici kolegija koji će upravo pomoću ovog dokumenta moći pratiti napredak razvijanja dokumentacije projektnog zadatka i moći će pristupiti programskom kodu softverskog rješenja koji će biti napravljen prema kriterijima prema kojima se ovaj projektni zadatak mora napraviti.
Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu *[IEEE 830-1998 Recommended Practice for Software Requirements Specifications](https://ieeexplore.ieee.org/document/720574).*
### 1.2. Opseg
Cilj softvera Help Desk-a za Centar za informatičku podršku je pružanje učinkovite i djelotvorne podrške korisnicima uz održavanje jasne komunikacije i dokumentiranja procesa podrške. Softver se upotrebljava kako bi se evidentirali zahtjevi osoblja koji rade na fakultetu. Budući da je osoblje zahtjeve slalo putem e-maila CIP-u, Help Deskom će se ti zahtjevi nalaziti na jednom mjestu te se neće morati pregledavati sandučić e-maila koji čini pregledavanje zahtjeva neorganiziranim i kompleksnim. Help Desk će služiti za bržu komunikaciju osoblja fakulteta s djelatnicima CIP-a te će samim time i reakcija na zahtjeve osoblja biti brža i osoblje koje je poslalo zahtjev brže dobiti će povratnu informaciju o poslanom zahtjevu. Za razliku od komuniciranja e-mailom, korisnik koji je poslao zahjtev moći će pratiti njegovo stanje svaki puta kada se korisniik prijavi u sustav. Softver omogućava korisniku da napravi zahtjev kada se prijavi u sustav te na zahtjev upisuje opis koji zaposleniku CIP-a daje konkretnu informaciju o čemu se u kreiranom zahtjevu radi. Zaposlenik CIP-a pri pregledavanju zahtjeva procjenjuje vrijeme u kojem je potrebno reagirati na kreirani zahtjev te prema tome daje prioritet pojedinom zahtjevu. Korsnik sustava biti će obaviješten putem e-maila ukoliko je njegov zahtjev preuzet od strane djelatnika centra. Pomoću komentara, na kreirani zahtjev daje se povratna informacija korisniku koji je kreirao taj zahtjev što se točno događa kako bi se njegov zahtjev ispunio, po prilici može se napisati i uputa kako da sam korisnik riješi problem ukoliko zaposlenik CIP-a procijeni da bi korisnik mogao sam to riješiti. Prilikom zatvaranja zahtjeva, korisnik sustava također dobiva e-mail kako bi ga se o istom obavijestilo. U tablici 1. su prikazani primjeri zahtjeva korisnika. Osoblje fakulteta prijavljuje samo one zahtjeve isključivo koji imaju povezinicu sa fakultetom i djelatnici CIP-a rješavaju samo one zahtjeve koji se nalaze u domeni fakulteta na kojem se Help Desk koristi.

*Tablica 1. Primjeri zahtjeva u Help Desku*
Broj zahtjeva | Zahtjev podnio | Vrijeme kreiranja zahtjeva | Opis zahtjeva | Zahtjev preuzeo | Komentari | Prioritet | Status
-|-|-|-|-|-|-|-
1|Ivo Ivić|2023-03-14 16:30:23|Računalo 3 nema pristup internetu u dvorani 5, FOI 1|Marko Markić|Kupljen je novi ethernet kabel|Visok|Zatvoren
2|Ana Anić|2023-03-12 09:03:56|Projektor ne radi u dvorani 1, FOI 2|Pero Perić|Dolazim za 10 minuta|Visok|U postupku
3|Iva Ivić|2023-02-07 12:16:45|Utičnice u dvorani 6, FOI 1 ne rade|Luka Lukić|Provjerite sklopku u dvorani|Srednji|U postupku

Prioritet zahtjeva dodaje se prema kategorijama prioriteta prikazanima u tablici 2. Kategorija prioriteta dodana je od strane zaposlenika CIP-a te ovisi o hitnosti kreiranog zahtjeva. Ukoliko zaposlenik procijeni da na zahtjev treba reagirati unutar 24 sata od prijave, daje mu visok prioritet. Na zahtjev srednjeg prioriteta potrebno je reagirati unutar 48 sati od prijave te na zahtjev niskog prioriteta potrebno je reagirati unutar 7 dana od prijave.

*Tablica 2. Kategorije prioriteta zahtjeva*
Stupanj prioriteta|Opis
-|-
Visok|Zahtjev visokog prioriteta na koji treba reagirati unutar 24 sata od prijave
Srednji|Zahtjev srednjeg prioriteta na koji treba reagirati unutar 48 sata od prijave
Nizak|Zahtjev niskog prioriteta na koji treba reagirati unutar 7 dana od prijave

Kada korisnik kreira zahtjev, on ima status *"Zaprimljen"* i čeka da zaposlenik CIP-a reagira na njega. Ako zaposlenik CIP-a prihvatio zahtjev, njegov status će tada biti *"U postupku"* te će zaposlenik raditi na rješavanju tog zahtjeva. Ukoliko zaposlenik procijeni da na zahtjev ne treba reagirati onda odbija taj tahtjev tako da postavlja status zahtjeva u *"Odbijen"*. Nakon što je zaprimljen zahtjev riješen, zahtjev ima status *"Zatvoren"*. Svi statusi zahtjeva opisani su u tablici 3.

*Tablica 3. Opis statusa zahtjeva*
Status zahtjeva|Opis
-|-
Zaprimljen|Zahtjev kreiran od stranje korisnika
U postupku|Djelatnik CIP-a je preuzeo zahtjev i radi na njegovom rješavanju
Zatvoren|Zahtjev korisnika je riješen
Odbijen|Zahtjev korisnika je odbijen

Help Desk služi za evidenciju zahtjeva te njihovo praćenje i dokumentiranje u sustavu putem softverskog rješenja. Softversko rješenje će omogućiti kreiranje zahtjeva od strane djelatnika, reagiranje na zahtjev od strane zaposlenika CIP-a kao i mogućnost pregledavanja kreiranih zahtjeva i informacija koji svaki zahtjev sadrži. Komunikacija između djelatnika fakulteta i zaposlenika CIP-a nije predviđena ovim softverskim rješenjem.

### 1.3. Definicije, akronimi i skraćenice
 - *CIP* - Centar za informatičku podršku na fakultetu
 - *PI* - kolegij Programsko inženjerstvo
 - *Help Desk* - naziv softverskog rješenja
### 1.4. Reference
1. "830-1998 - IEEE Recommended Practice for Software Requirements Specifications" IEEE, 1998. \[Online\]. Available: https://ieeexplore.ieee.org/document/720574
### 1.5. Struktura dokumenta
## 2. Općeniti opis
### 2.1. Perspektiva proizvoda
Softversko rješenje zamišljeno je da zamijeni trenutni način slanja zahtjeva e-mailom te ne predstavlja dio nekog većeg sustava. Help Desk bi se trebao povezati sa bazom podataka u koju će se spremati podaci o svim zahtjevima koji će se kreirati i rješavati u softverskom rješenju dok će korisnici Help Deska koristiti klijentsku aplikaciju koja će se nalaziti na računalu krajnjeg korisnika. Baza podataka sustava bila bi centralizirana radi lakšeg pristupa i dijeljenja podataka između korisnika cijelog sustava. Korisnici sustava trebali bi moći pristupiti podacima preko aplikacije na računalu s bilo koje lokacije ukoliko im je dopušten pristup internetskoj mreži i ukoliko se mogu prijaviti u aplikaciju. Softversko rješenje biti će povezano s komunikacijskom tehnologijom e-mail preko koje će korisnici sustava dobivati obavijesti o preuzimanju njihovih zahtjeva.
Help Desk nema potrebu izravnog korištenja hardverskih komponenti. Predviđeno je da uporaba resursa za klijentsku aplikaciju Help Deska bude osigurana preko uporabe operacijskog sustava.

### 2.2. Funkcije proizvoda
Budući korisnici softverskog rješenja Help Deska očekuju od softvera sljedeće mogućnosti:
 - **Kreiranje i slanje zahtjeva** - asdfasdf
 - Pregledavanje vlastitih zahtjeva
 - Pregledavanje aktivnih zahtjeva u sustavu
 - Preuzimanje zahtjeva korisnika
 - Davanje povratnih informacija korisnicima
 - Izvještaji i analitika o zahtjevima korisnika

### 2.3. Karakteristike korisnika
### 2.4. Ograničenja
### 2.5. Pretpostavke i ovisnost
### 2.6. Ostalo