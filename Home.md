## Podaci za prijavu
 - `mmarkic`:`mmarkic` (Marko Markic) - Korisnik (dodavanje podataka u bazu, čitanje podataka iz baze), ostali korisnici: `llukic`:`llukic` (Luka lukic)
 - `iivic`:`iivic` (Ivo Ivic) - Djelatnik CIP-a (ažuriranje, pretraživanje, čitanje, brisanje), ostali djelatnici: `lleic`:`lleic` (Leo Leic)
# Softver Help Desk za Centar za informatičku podršku (CIP)

## 1. Uvod
### 1.1. Svrha
Ovaj dokument napravljen je kako bi se predstavile specifikacije softverskih zahtjeva za Help Desk, softver koji je namijenjen za slanje i primanje zahtjeva korisnika sustava te rješavanje samih zahtjeva. Softver će omogućavati lakše praćenje kvarova ili sličnih zahtjeva *Centru za informatičku podršku* (CIP) na fakultetu. Specifikacije zahtjeva kreirane su prema opisu projektnog zadatka nastavnika na kolegiju *Programsko inženjerstvo* (PI) na Fakultetu organizacije i informatike u Varaždinu. Skupina ljudi kojima je ovaj dokument namijenjen su nastavnici kolegija koji će upravo pomoću ovog dokumenta moći pratiti napredak razvijanja dokumentacije projektnog zadatka i moći će pristupiti programskom kodu softverskog rješenja koji će biti napravljen prema kriterijima prema kojima se ovaj projektni zadatak mora napraviti.
Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu *[IEEE 830-1998 Recommended Practice for Software Requirements Specifications](https://ieeexplore.ieee.org/document/720574).*
### 1.2. Opseg
Cilj softvera Help Desk-a za Centar za informatičku podršku je pružanje učinkovite i djelotvorne podrške korisnicima uz održavanje jasne komunikacije i dokumentiranja procesa podrške. Softver se upotrebljava kako bi se evidentirali zahtjevi osoblja koji rade na fakultetu. Budući da je osoblje zahtjeve slalo putem e-maila CIP-u, Help Deskom će se ti zahtjevi nalaziti na jednom mjestu te se neće morati pregledavati sandučić e-maila koji čini pregledavanje zahtjeva neorganiziranim i kompleksnim. Help Desk će služiti za bržu komunikaciju osoblja fakulteta s djelatnicima CIP-a te će samim time i reakcija na zahtjeve osoblja biti brža i osoblje koje je poslalo zahtjev brže dobiti će povratnu informaciju o poslanom zahtjevu. Za razliku od komuniciranja e-mailom, korisnik koji je poslao zahtjev moći će pratiti njegovo stanje svaki puta kada se korisnik prijavi u sustav. Softver omogućava korisniku da napravi zahtjev kada se prijavi u sustav te na zahtjev upisuje opis koji zaposleniku CIP-a daje konkretnu informaciju o čemu se u kreiranom zahtjevu radi. Zaposlenik CIP-a pri pregledavanju zahtjeva procjenjuje vrijeme u kojem je potrebno reagirati na kreirani zahtjev te prema tome daje prioritet pojedinom zahtjevu. Korisnik sustava bit će obaviješten putem e-maila ako je njegov zahtjev preuzet od strane djelatnika centra. Pomoću komentara, na kreirani zahtjev daje se povratna informacija korisniku koji je kreirao taj zahtjev što se točno događa kako bi se njegov zahtjev ispunio, po prilici može se napisati i uputa kako da sam korisnik riješi problem ako zaposlenik CIP-a procijeni da bi korisnik mogao sam to riješiti. Prilikom zatvaranja zahtjeva, korisnik sustava također dobiva e-mail kako bi ga se o istom obavijestilo. U tablici 1. su prikazani primjeri zahtjeva korisnika. Osoblje fakulteta prijavljuje samo one zahtjeve isključivo koji imaju poveznicu s fakultetom i djelatnici CIP-a rješavaju samo one zahtjeve koji se nalaze u domeni fakulteta na kojem se Help Desk koristi.

*Tablica 1. Primjeri zahtjeva u Help Desku*
Broj zahtjeva | Zahtjev podnio | Vrijeme kreiranja zahtjeva | Opis zahtjeva | Zahtjev preuzeo | Komentari | Prioritet | Status
-|-|-|-|-|-|-|-
1|Ivo Ivić|2023-03-14 16:30:23|Računalo 3 nema pristup internetu u dvorani 5, FOI 1|Marko Markić|Kupljen je novi ethernet kabel|Visok|Zatvoren
2|Ana Anić|2023-03-12 09:03:56|Projektor ne radi u dvorani 1, FOI 2|Pero Perić|Dolazim za 10 minuta|Visok|U postupku
3|Iva Ivić|2023-02-07 12:16:45|Utičnice u dvorani 6, FOI 1 ne rade|Luka Lukić|Provjerite sklopku u dvorani|Srednji|U postupku
4|Toni Tonić|2023-02-04 15:12:45|Potrebno je zamijeniti HDMI kabel|Matko Matkić|Naručen je novi kabel|Nizak|U postupku

Prioritet zahtjeva dodaje se prema kategorijama prioriteta prikazanim u tablici 2. Kategorija prioriteta dodana je od strane zaposlenika CIP-a te ovisi o hitnosti kreiranog zahtjeva. Ukoliko zaposlenik procijeni da na zahtjev treba reagirati unutar 24 sata od prijave, daje mu visok prioritet. Na zahtjev srednjeg prioriteta potrebno je reagirati unutar 48 sati od prijave te na zahtjev niskog prioriteta potrebno je reagirati unutar 7 dana od prijave.

*Tablica 2. Kategorije prioriteta zahtjeva*
Stupanj prioriteta|Opis
-|-
Visok|Zahtjev visokog prioriteta na koji treba reagirati unutar 24 sata od prijave
Srednji|Zahtjev srednjeg prioriteta na koji treba reagirati unutar 48 sata od prijave
Nizak|Zahtjev niskog prioriteta na koji treba reagirati unutar 7 dana od prijave

Kada korisnik kreira zahtjev, on ima status *"Zaprimljen"* i čeka da zaposlenik CIP-a reagira na njega. Ako zaposlenik CIP-a prihvatio zahtjev, njegov status će tada biti *"U postupku"* te će zaposlenik raditi na rješavanju tog zahtjeva. Ako zaposlenik procijeni da na zahtjev ne treba reagirati onda odbija taj zahtjev tako da postavlja status zahtjeva u *"Odbijen"*. Nakon što je zaprimljen zahtjev riješen, zahtjev ima status *"Zatvoren"*. Svi statusi zahtjeva opisani su u tablici 3.

*Tablica 3. Opis statusa zahtjeva*
Status zahtjeva|Opis
-|-
Zaprimljen|Zahtjev kreiran od strane korisnika
U postupku|Djelatnik CIP-a je preuzeo zahtjev i radi na njegovom rješavanju
Zatvoren|Zahtjev korisnika je riješen
Odbijen|Zahtjev korisnika je odbijen

Help Desk služi za evidenciju zahtjeva te njihovo praćenje i dokumentiranje u sustavu putem softverskog rješenja. Softversko rješenje će omogućiti kreiranje zahtjeva od strane djelatnika, reagiranje na zahtjev od strane zaposlenika CIP-a kao i mogućnost pregledavanja kreiranih zahtjeva i informacija koji svaki zahtjev sadrži. Komunikacija između djelatnika fakulteta i zaposlenika CIP-a nije predviđena ovim softverskim rješenjem.

### 1.3. Definicije, akronimi i skraćenice
 - *CIP* - Centar za informatičku podršku na fakultetu
 - *PI* - kolegij Programsko inženjerstvo
 - *Help Desk* - naziv softverskog rješenja
 - *korisnici* - grupa korisnika u koju spada osoblje fakulteta
 - *djelatnici* - grupa korisnika u koju spadaju djelatnici CIP-a
 - *zahtjevi* - zahtjevi *korisnika* (engl. *tickets*) koje osoblje fakulteta kreira u sustavu
 - *GDPR* - "Opća uredba o zaštiti podataka kojoj je cilj zaštiti osobne podatke fizičkih osoba i pružiti kontrolu građanima nad njihovim osobnim podacima te stvoriti visoku i ujednačenu razinu zaštite podataka u Europskoj uniji." - prema Uredbi (EU) 2016/679 Europskog parlamenta i vijeća
### 1.4. Reference
1. "830-1998 - IEEE Recommended Practice for Software Requirements Specifications" IEEE, 1998. \[Online\]. Available: https://ieeexplore.ieee.org/document/720574
2. Dokument opisa problemske domene
3. "Opća uredba o zaštiti podataka" M. Schulz, J.A. Hennis-Plasschaert, 2016. \[Online\]. Available: https://eur-lex.europa.eu/legal-content/HR/TXT/?uri=CELEX:32016R0679
### 1.5. Struktura dokumenta
U poglavlju 2 softversko rješenje Help Desk stavljamo u kontekst te opisujemo karakteristike korisnika sustava. Softversko rješenje opisujemo na način da navodimo hardverske zahtjeve, povezanosti sustava s ostalim sustavima i komunikacijskim tehnologijama. Navedene će biti glavne funkcije proizvoda koje Help Desk nudi i biti će ukratko objašnjene. Objašnjena su moguća ograničenja koja mogu utjecati na rad i razvoj softverskog rješenja.

U poglavlju 3 navodimo funkcionalne zahtjeve koji su proširenje funkcija proizvoda iz poglavlja 2. Funkcionalni zahtjevi su detaljno opisani te smo naveli moguće provjere svakog zahtjeva i dodali im prioritet. Prema funkcionalnim zahtjevima razvojni programeri i dizajneri mogu početi s osmišljavanjem rješenja, a testeri mogu osmisliti testne slučajeve. Na kraju poglavlja navedeno je kada će pojedini funkcionalni zahtjevi biti realizirani u softverskom rješenju.

U poglavlju 4 naveli smo nefunkcionalne zahtjeve na koje programeri trebaju paziti prilikom odabira implementacije i izboru tehnologija. Dizajneri se moraju osvrnuti na nefunkcionalne zahtjeve kako bi na pravi način osmislili arhitekturu sustava.

U poglavlju 5 vizualiziramo Help Desk pomoću skica zaslona kako smo zamislili način interakcije korisnika sustava s aplikacijskim grafičkim sučeljem.

## 2. Općeniti opis
### 2.1. Perspektiva proizvoda
Softversko rješenje zamišljeno je da zamijeni trenutni način slanja zahtjeva e-mailom te ne predstavlja dio nekog većeg sustava. Help Desk bi se trebao povezati s bazom podataka u koju će se spremati podaci o svim zahtjevima koji će se kreirati i rješavati u softverskom rješenju dok će korisnici Help Deska koristiti klijentsku aplikaciju koja će se nalaziti na računalu krajnjeg korisnika. Baza podataka sustava bila bi centralizirana radi lakšeg pristupa i dijeljenja podataka između korisnika cijelog sustava. Korisnici sustava trebali bi moći pristupiti podacima preko aplikacije na računalu s bilo koje lokacije ako im je dopušten pristup internetskoj mreži i ako se mogu prijaviti u aplikaciju. Svo osoblje fakulteta i djelatnici CIP-a bit će uvezeni u bazu podataka sustava kako bi im se omogućila prijava pomoću korisničkog imena i lozinke u domeni fakulteta bez potrebe za registracijom. Softversko rješenje biti će povezano s komunikacijskom tehnologijom e-mail preko koje će korisnici sustava dobivati obavijesti o preuzimanju njihovih zahtjeva.
Help Desk nema potrebu izravnog korištenja hardverskih komponenti. Predviđeno je da uporaba resursa za klijentsku aplikaciju Help Deska bude osigurana preko uporabe operacijskog sustava.

### 2.2. Funkcije proizvoda
Budući korisnici softverskog rješenja Help Deska očekuju od softvera sljedeće mogućnosti:
 - **Kreiranje i slanje zahtjeva** - Korisnici sustava mogu kreirati svoje zahtjeve uz koje se piše opis kako bi se moglo znati koji je razlog kreiranja zahtjeva. Prilikom kreiranja zahtjeva korisnik odgovara za svoj zahtjev i smatra se odgovornim za njega.
 - **Pregledavanje vlastitih zahtjeva** - Korisnik koji se prijavio u sustav, može vidjeti svoje dosadašnje zahtjeve, ako ih ima. Ako korisnik kreira zahtjev, isti se prikazuje na listi zahtjeva.
 - **Pregledavanje aktivnih zahtjeva u sustavu** - Djelatnik CIP-a nakon prijave u sustav vidi nove pristigle zahtjeve od strane korisnika. Vide se i novi, pristigli zahtjevi i zahtjevi koje je djelatnik preuzeo.
 - **Preuzimanje zahtjeva korisnika** - Djelatnik CIP-a može preuzeti novokreirani zahtjev korisnika te se prilikom preuzimanja tog zahtjeva smatra da će taj djelatnik raditi na tom korisničkom zahtjevu. Prije preuzimanja zahtjeva moći će se vidjeti detalji zahtjeva, tko je napravio zahtjev te opis zahtjeva.
 - **Davanje povratnih informacija korisnicima** - Na svaki zahtjev koji je djelatnik CIP-a preuzeo, može pisati komentar kako bi se korisnik obavijestio o daljnjem postupku rješavanja zahtjeva te time dobiva povratnu informaciju i u svakom trenutku može vidjeti što se s njegovim zahtjevom događa, odnosno u kojem stanju se njegov zahtjev nalazi.
 - **Izvještaji i analitika o zahtjevima korisnika** - Softversko rješenje će pratiti rješavanje zahtjeva korisnika te će djelatnicima CIP-a davati analitičke i statističke podatke o provedenim zahtjevima kako bi se moglo vidjeti na kojim područjima bi se dalo unaprijediti sustav te općenito da bi se mogla vidjeti efikasnost CIP-a.

### 2.3. Karakteristike korisnika
Korisnici koji će koristiti softversko rješenje su osoblje fakulteta i djelatnici CIP-a. Osoblje fakulteta, bez obzira na njihovo radno mjesto, bit će svrstano u jednu grupu - *korisnici* koja će omogućavati kreiranje zahtjeva u Help Desku. Djelatnici CIP-a predstavljaju drugu grupu - *djelatnici* koja ima mogućnost zaprimanja novih zahtjeva te preuzimanja određenih zahtjeva korisnika koje se želi rješavati. Za osoblje fakulteta smatra se da je informatički i tehnički pismeno, barem toliko kako bi znali koristiti softversko rješenje te opisati problem koji prijavljuju kako bi djelatnicima CIP-a bio jasan i precizan. Djelatnik CIP-a ima visoku informatičku i tehničku pismenost kako bi mogao ispravno djelovati i rješavati zahtjeve korisnika. Help Desk najviše će biti korišten od strane djelatnika CIP-a budući da moraju reagirati na korisničke zahtjeve, osoblje fakulteta softversko rješenje će koristiti po potrebi, ovisno o situacijama koje će inzistirati na kreiranju zahtjeva djelatnicima CIP-a. Od svakog korisnika bilo koje grupe bit će obavezno prijaviti se u sustav kako bi se korisnici mogli razlikovati te kako bi se mogli pratiti zahtjevi korisnika da bi se znalo točno od kojeg korisnika je zahtjev kreiran, od kojeg djelatnika CIP-a je zahtjev preuzet. Svim korisnicima bit će omogućena prijava u sustav. Osoblje fakulteta moći će kreirati zahtjeve te pregled prethodno kreiranih zahtjeva i aktivnih zahtjeva. Djelatnici CIP-a moći će preuzeti zahtjeve korisnika te postavljati status zahtjeva prema svojoj procjeni, također moći će pisati komentar korisniku koji je kreirao zahtjev. Mogućnosti zatvaranja zahtjeva kao i odbijanja zahtjeva također će biti dodijeljene djelatnicima CIP-a

### 2.4. Ograničenja
Softversko rješenje Help Desk općenito ne radi s privatnim podacima korisnika, ali je za mogućnost slanja obavijesti putem e-maila potreban podatak o e-mail adresi korisnika prema čemu je osigurano da e-mail adresu korisnika nitko ne može vidjeti. Privatni podaci korisnika koji se pojavljuju u sustavu su ime i prezime korisnika na zahtjevima u sustavu kako bi se označilo tko je zahtjev kreirao, a tko je zahtjev preuzeo pri čemu se korisnici sustava moraju držati odredba GDPR-a. Osoblju fakulteta ograničeno je pregledavanje zahtjeva na način da u aplikaciji vide samo svoje zahtjeve. Djelatnici CIP-a moći će pregledavati nove aktivne zahtjeve u sustavu te preuzete zahtjeve koji nisu završeni ili odbijeni. Aplikacija Help Desk namijenjena je za stolna i prijenosna računala te ne zahtijeva posebna hardverska ograničenja, aplikacija bi se trebala moći pokretati na svim računalima specifikacija današnjih standarda. Postoji interakcija s vanjskim sustavom e-maila u svrhu obavještavanja korisnika tako da nema značajne utjecaje na softversko rješenje. Ograničenja sigurnosne kritičnosti aplikacija nema budući da aplikacija ne upravlja nikakvim opasnim niti medicinskim strojevima, također ne radi s osjetljivim podacima. Prema zahtjevu za pouzdanošću, gdje korisnik vidi svoje zahtjeve kad se prijavi u sustav, ako ih ima, potrebno je ograničiti da svaki uobičajen korisnik sustava može vidjeti samo svoje zahtjeve u Help Desku. Od izvođača se očekuje da softversko rješenje bude u skladu s dobrim praksama struke.

### 2.5. Pretpostavke i ovisnost
Prema zahtjevima korisnika za Help Desk nisu predviđene takve izmjene zahtjeva da bi se morala mijenjati arhitektura aplikacije budući da softversko rješenje služi za rješavanje korisničkih zahtjeva na repetitivni i jednostavan način, također se ne očekuju ni izvanredne izmjene zahtjeva povodom toga. U vremenskom periodu izrade softverskog rješenja ne očekuju se takve izmjene koje bi utjecale na prethodno definirane korisničke zahtjeve.

### 2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 3. Specifični korisnički zahtjevi
### Svi korisnici
Identifikator|FZ-1
:--------    |:--------
**Zahtjev** | Sustav će omogućiti pristup samo autentificiranim korisnicima
**Obrazloženje** | U Help Desk moći će se prijavljivati samo osoblje fakulteta i djelatnici CIP-a kako bi pristup bio omogućen samo osobama koje su vezane uz fakultet. Registracija korisnika nije predviđena, nego će računi osoblja fakulteta i djelatnika CIP-a biti uvezeni u bazu. Svaki korisnik moći će se prijaviti u sustav pokretanjem aplikacije te unosom korisničkih podataka u formu. Forma prijave zahtijevat će unos korisničkog imena u domeni organizacije fakulteta te pripadajuću zaporku korisnika koju je općenito koristio uz svoj domenski korisnički račun. Nakon unosa podataka korisnik mora pritisnuti gumb za prijavu kako bi ga sustav prijavio. Ako je uneseno krivo korisničko ime ili lozinka, korisniku će se na ekranu ispisati obavijest o pogrešno unesenom korisničkom imenu ili lozinki. Korisnik u tom slučaju ispravlja unesene podatke i ponovno se prijavljuje s ispravljenim korisničkim podacima za prijavu. Prilikom uspješne prijave korisnik će vidjeti promjenu sučelja i tako će znati da mu je dopušten pristup sustavu.
**Način provjere** | U pokušaju prijave u sustav, daljnji rad u Help Desku će biti omogućen unošenjem ispravnih korisničkih podataka i uspješnom autentifikacijom. U slučaju unosa neispravnih korisničkih podataka, autentifikacija je neuspješna i pristup sustavu bit će onemogućen.
**Prioritet [1-5]** | 1
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica zaslona prijave:

![Prijava](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prijava.png)

Identifikator|FZ-2
:--------    |:--------
**Zahtjev** | Sustav će omogućiti kreiranje zahtjeva samo onim korisnicima koji pripadaju osoblju fakulteta
**Obrazloženje** | Ako korisnički račun pripada grupi *korisnici* u koje spada osoblje fakulteta, korisničkom računu bit će omogućeno kreiranje zahtjeva. Korisnički račun koji pripada grupi *djelatnici* u koje spadaju djelatnici CIP-a, neće moći kreirati korisničke zahtjeve. Djelatnici CIP-a neće imati mogućnost kreiranja zahtjeva budući da je uloga djelatnika CIP-a rješavanje zahtjeva u sustavu. *Korisnici* će moći kreirati novi zahtjev pritiskom na odgovarajuću opciju u aplikaciji "Novi zahtjev" gdje će morati unijeti podatke koje ih sustav traži kako bi se zahtjev uspješno napravio. Nakon unosa traženih podataka biti će moguće napraviti zahtjev te će zahtjev *korisnici* moći vidjeti u svojim zahtjevima u aplikaciji. Grupa *korisnici* koji mogu kreirati zahtjeve, mogu pratiti status zahtjeva i informacije koje je djelatnik CIP-a upisao u korisnički zahtjev odabirom zahtjeva u listi te klikom na gumb "Detalji".
**Način provjere** | Nakon uspješne prijave u sustav, osoblje fakulteta imati će opciju kreiranja novog zahtjeva u Help Desku. Djelatnici CIP-a neće moći kreirati zahtjeve iz razloga što je njihova uloga rješavanje zahtjeva u sustavu od strane osoblja fakulteta. Prilikom kreiranja novog zahtjeva korisnik vidi svoj zahtjev u listu zahtjeva.
**Prioritet [1-5]** | 2
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica zaslona kojeg vidi osoblje fakulteta:

![Zaslon osoblja fakulteta](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/korisnik.png)

### Osoblje fakulteta
Identifikator|FZ-3
:--------    |:--------
**Zahtjev** | Sustav će omogućiti kreiranje zahtjeva uz uvjet da je ispunjen opis zahtjeva
**Obrazloženje** | Korisnici koji spadaju u grupu djelatnika fakulteta, prilikom kreiranja zahtjeva ispunjavaju polje opisa zahtjeva koje je nužno ispuniti kako bi djelatnik CIP-a prilikom pregledavanja zahtjeva dobio informaciju koji je razlog kreiranja zahtjeva te bolje shvatio zahtjev korisnika. Zahtjev koji nema opis ne daje nikakvu informaciju o tome što je djelatnik fakulteta htio te bi se takav zahtjev smatrao nevažećim. Prilikom kreiranja zahtjeva korisniku će se otvoriti prozor u kojem mora ispuniti polje opisa zahtjeva u koje mora opisati zahtjev kojeg želi kreirati. U opisu zahtjeva korisnik mora navesti objašnjenje zahtjeva i lokaciju kako bi djelatnik CIP-a mogao ispravno reagirati na zahtjev. Ukoliko korisnik ne napiše zadovoljavajuće informacije o zahtjevu, djelatnik neće moći razumjeti što korisnik želi kreiranjem zahtjeva. Prilikom kreiranja zahtjeva korisnik neće moći kreirati zahtjev ako je polje opisa neispunjeno, odnosno ostavljeno prazno. Prilikom pokušaja kreiranja zahtjeva bez ispunjenja polja opisa, sustav će korisniku generirati poruku kako je izostavio polje opisa te mu se neće dozvoliti kreiranje takvog zahtjeva i sustav će mu ispisati poruku na ekran kako nije popunio polje opisa. Ukoliko korisnik napiše nerazumljiv ili neshvatljiv opis, djelatnik CIP-a može odbiti zahtjev korisnika. U tom slučaju ako korisnik smatra da se prema njegovom zahtjevu nije ispravno pristupilo, kreira novi zahtjev u kojem detaljnije objašnjava problem.
**Način provjere** | Prilikom izrade zahtjeva, korisnik ispunjava polje opisa zahtjeva. Ako je opis zahtjeva ostao prazan, korisniku se ne dozvoljava kreiranje takvog zahtjeva i obavještava se kako je izostavio polje opisa prazno. Korisnik ima mogućnost odustati od izrade zahtjeva ili ispuniti polje opisa zahtjeva i kreirati svoj zahtjev.
**Prioritet [1-5]** | 2
**Izvor** | Autor projekta

Skica zaslona kreiranja zahtjeva:

![Kreiranje zahtjeva](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/korisnik_novizahtjev.png)

Identifikator|FZ-4
:--------    |:--------
**Zahtjev** | Sustav će omogućiti pregledavanje vlastitih zahtjeva ukoliko ih korisnik posjeduje
**Obrazloženje** | Korisnik će imati mogućnost pregledavanja svojih zahtjeva. Korisniku će biti prikazani zahtjevi koje je napravio. Moći će vidjeti sve svoje zahtjeve, zahtjeve koji su u toku rješavanja kao i zahtjeve koji su završeni ili odbijeni. Nakon prijave, korisniku se u sustavu prikazuje polje u kojem se nalaze zahtjevi koje je korisnik napravio i u toku su rješavanja. Iznad polja u kojem se zahtjevi nalaze biti će naznačeno kako je riječ o polju neriješenih zahtjeva. Na svaki zahtjev u polju korisnik će moći označiti zahtjev i kliknuti na gumb "Detalji" gdje će moći vidjeti hitnost zahtjeva koju je postavio djelatnik CIP-a kao i komentar koji je dodijeljen zahtjevu. Davanje komentara na zahtjev od strane djelatnika CIP-a nije obavezno. U detaljima zahtjeva prikazani će biti status zahtjeva kako bi korisnik mogao pratiti rješavanje kreiranog zahtjeva. U slučaju da je stanje zahtjeva postavljeno u "Zatvoren" ili "Odbijen", zahtjev se više neće nalaziti u polju aktivnih zahtjeva.
**Način provjere** | Nakon prijave u sustav, korisniku će biti prikazani svi zahtjevi koji je napravio i korisnik će ih moći pregledavati. Ukoliko korisnik nije napravio nikakve zahtjeve u Help Desku, neće moći ništa vidjeti jer će lista zahtjeva biti prazna. Korisnik ne bi smio vidjeti zahtjeve ostalih korisnika.
**Prioritet [1-5]** | 1
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica zaslona detalja zahtjeva osoblja fakulteta:

![Skica zaslona detalja zahtjeva osoblja fakulteta](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/korisnik_zahtjev_detalj.png)

### Djelatnici CIP-a
Identifikator|FZ-5
:--------    |:--------
**Zahtjev** | Sustav će omogućiti pregledavanje novih zahtjeva djelatnicima CIP-a 
**Obrazloženje** | Djelatnici CIP-a moći će vidjeti sve nove zahtjeve koji su pristigli u sustav od strane djelatnika fakulteta. Prikazani će biti zahtjevi koje nitko od djelatnika CIP-a nije preuzeo za rješavanje. Svaki zahtjev prikazan u polju novih zahtjeva moći će se označiti te pritiskom na gumb "Detalji", odabrani zahtjev može se preuzeti. Zahtjevi koji su vidljivi moći će se preuzeti za rješavanje te se nakon preuzimanja zahtjev više ne prikazuje ostalim djelatnicima CIP-a. U sučelju aplikacije djelatnik CIP-a imati će polje novih zahtjeva u sustavu gdje će biti prikazani zahtjevi korisnika koje nitko od djelatnika CIP-a nije preuzeo. Svakim kreiranjem novog zahtjeva korisnika, djelatnicima će se novi zahtjev prikazati u popisu novih zahtjeva.
**Način provjere** | Novokreirani zahtjev kreiran od strane člana korisnika osoblja fakulteta vidljiv je svim djelatnicima CIP-a u aplikaciji. Korisnik prilikom kreiranja zahtjeva vidi da zahtjev nema djelatnika koji je zahtjev preuzeo. Djelatnik može preuzeti korisnički zahtjev te se nakon preuzimanja zahtjeva uklanja s liste slobodnih zahtjeva i drugi djelatnici CIP-a ne vide više taj zahtjev na svojim listama.
**Prioritet [1-5]** | 1
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica zaslona kojeg vide djelatnici CIP-a:

![Skica zaslona kojeg vide djelatnici CIP-a](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/djelatnici.png)

Identifikator|FZ-6
:--------    |:--------
**Zahtjev** | Sustav će omogućiti preuzimanje zahtjeva samo djelatnicima CIP-a
**Obrazloženje** | Kreirani zahtjev koji nije preuzet vidljiv je djelatnicima CIP-a i korisniku koji je taj zahtjev kreirao. Samo djelatnici CIP-a preko sustava mogu preuzimati zahtjeve napravljene od strane osoblja fakulteta. U polju novih zahtjeva, koje nitko od djelatnika nije preuzeo, djelatnik CIP-a moći će označiti zahtjev *korisnika* te klikom na gump "Detalji" otvara mu se prozor u kojem može vidjeti detalje o zahtjevu u kojima će biti prikazano ime korisnika koji je zahtjev kreirao, broj zahtjeva i opis zahtjeva. Djelatnik može preuzeti zahtjev klikom na gumb "Preuzmi". Preuzeti zahtjev više nije prikazan u polju novih zahtjeva i ostalim djelatnicima CIP-a u aplikaciji nije vidljiv. Korisnik koji je kreirao zahtjev na e-mail dobiva obavijest da je zahtjev preuzet od strane djelatnika CIP-a. Djelatnik u polju preuzetih zahtjeva bidi zahtjeve koje je preuzeo. Odabirom željenog zahtjeva te klikom na gumb "Detalji" otvara mu se prozor u kojem može mijenjati detalje zahtjeva kao što su komentar, prioritet i status.
**Način provjere** | Nakon što netko od korisnika osoblja fakulteta napravi novi zahtjev, neće sadržavati ime djelatnika CIP-a sve dok ga djelatnik ne preuzme. Preuzimanje zahtjeva omogućeno je samo djelatnicima CIP-a. Korisnicima koji spadaju u grupu osoblja fakulteta ne bi smjeli preuzeti svoj zahtjev niti bilo koji drugi zahtjev u sustavu. Nakon što djelatnik preuzme zahtjev, ostali djelatnici CIP-a ga ne mogu više vidjeti među novim zahtjevima u sustavu. Korisnik koji je kreirao zahtjev nakon preuzimanja zahtjeva od strane djelatnika CIP-a trebao bi u svojim zahtjevima vidjeti ime djelatnika koji je zahtjev preuzeo.
**Prioritet [1-5]** | 2
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica zaslona detalja novog zahtjeva:

![Skica zaslona detalja novog zahtjeva:](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/djelatnici_zahtjev_detalji.png)

Identifikator|FZ-7
:--------    |:--------
**Zahtjev** | Sustav će omogućiti pregledavanje preuzetih zahtjeva djelatnika CIP-a ukoliko ih ima
**Obrazloženje** | Djelatnih CIP-a će moći pregledavati zahtjeve korisnika koje je preuzeo. Preuzeti zahtjevi nalaziti će se u polju preuzetih zahtjeva. Svaki djelatnik može vidjeti zahtjeve koje je preuzeo. Svaki zahtjev djelatnik CIP-a će moći odabrati pojedini zahtjev u polju. Odabrani zahtjev moći će uređivati klikom na gumb "Detalji" otvara mu se prozor u kojem može vidjeti ime korisnika koji je zahtjev kreirao i opis zahtjeva. Djelatnik će imati polje u koje će moći unositi komentar na zahtjev. Moći će dodjeljivati status zahtjevu i mijenjati prioritet zahtjevu. Nakon napravljenih promjena na otvorenom prozoru promjene se spremaju klikom na gumb "Spremi". Postavljanje statusa zahtjeva u stanje "Zatvoren" ili "Odbijen" prilikom spremanja klikom na gumb "Spremi", zahtjev se više neće nalaziti u polju preuzetih zahtjeva. Ukoliko djelatnik nije preuzeo niti jedan zahtjev, lista prikazanih preuzetih zahtjeva biti će prazna.
**Način provjere** | Djelatnik pregledava preuzete zahtjeve. Ukoliko djelatnik nije preuzeo niti jedan zahtjev ne bi smio vidjeti niti jedan zahtjev na listi. U listu novih zahtjeva može preuzeti zahtjev kojeg želi. Preuzeti zahtjev odabran s liste novih zahtjeva u sustavu trebao bi mu se sada prikazivati u listi preuzetih zahtjeva. Svaki novi zahtjev kojeg djelatnik CIP-a preuzme, trebao bi se dodati u listu preuzetih zahtjeva. U listi preuzetih zahtjeve ne bi se smjeli nalaziti zahtjevi preuzeti od strane drugih djelatnika CIP-a.
**Prioritet [1-5]** | 3
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica zaslona djelatnika CIP-a na kojem se vide preuzeti zahtjevi:

![Skica zaslona djelatnika CIP-a na kojem se vide preuzeti zahtjevi](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/djelatnici.png)

Identifikator|FZ-8
:--------    |:--------
**Zahtjev** | Sustav će omogućiti dodjeljivanje prioriteta zahtjeva djelatniku koji je zahtjev preuzeo
**Obrazloženje** | Svaki djelatnik koji je preuzeo zahtjev može postavljati prioritet zahtjeva koji odabire po vlastitoj procjeni. Zahtjeve koje je djelatnik preuzeo može vidjeti u listi preuzetih zahtjeva. U listi preuzetih zahtjeva djelatnik CIP-a odabire zahtjev kojemu želi promijeniti prioritet. Klikom an gumb "Detalji" otvara mu se prozor u kojem su prikazani atributi zahtjeva. Djelatnik mijenja prioritet zahtjeva klikom na padajući izbornik prioriteta i izabire prioritet po procjeni. Nakon odabira prioriteta, potrebno je kliknuti gumb "Spremi" kako bi se unesene promjene primijenile i spremile u sustav.
**Način provjere** | Prilikom preuzimanja zahtjeva djelatnik postavlja prioritet zahtjevu. Zahtjev koji je preuzet može se vidjeti u listi preuzetih zahtjeva u kojoj može izmjenjivat podatke o pojedinom zahtjevu. Prilikom mijenjanja podataka zahtjeva korisnik treba vidjeti ažurirane podatke u zahtjevu kojeg je kreirao.
**Prioritet [1-5]** | 4
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica dodjeljivanja prioriteta zahtjevu:

![Skica dodjeljivanja prioriteta zahtjevu](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/djelatnici_zahtjev_preuzet_detalji.png)

Identifikator|FZ-9
:--------    |:--------
**Zahtjev** | Sustav će omogućiti promjenu statusa zahtjeva onom djelatniku koji je zahtjev preuzeo
**Obrazloženje** | Svakom preuzetom zahtjevu, djelatnik koji je zahtjev preuzeo, može ažurirati status zahtjeva po potrebi. Kako obrada korisničkog zahtjeva napreduje, djelatnik CIP-a mijenja statuse zahtjeva iz razloga da evidentira napredak zahtjev kako bi ga i korisnik mogao vidjeti. Djelatnik mijenja status zahtjeva zahtjevima koje je preuzeo, odnosno zahtjevima koji se nalaze na listu preuzetih zahtjeva. Zahtjev kojemu se želi promijeniti status odabire se iz polja preuzetih zahtjeva. Klikom na gumb "Detalji" otvara se prozor u kojemu djelatnik može promijeniti status zahtjevu klikom na izbornik u kojem odabire novi status zahtjeva. Zahtjev može biti u statusu "Zaprimljen" ako je kreiran od strane korisnika. "U postupku" je stanje zahtjeva kada djelatnik CIP-a preuzme zahtjev. Djelatnik CIP-a pridružuje status zahtjevu "Zatvoren" kada je zahtjev završen ili status "Odbijen" ako je zahtjev odbijen. Korisnik koji je kreirao zahtjev dobiva obavijest e-mailom kada je zahtjev zatvoren. Promjene koje su napravljene spremaju se i evidentiraju u sustavu klikom na gumb "Spremi".
**Način provjere** | Djelatnik pregledava sve zahtjeve koje je preuzeo i odabire zahtjev kojemu želi promijeniti status. zahtjev kojem je promijenio status se ažurira te prilikom ponovnog otvaranja zahtjeva prikazan je novi status koji je prethodno odabran. Korisnik koji je kreirao zahtjev na listi svojih zahtjeva također vidi ažuriran status na zahtjevu.
**Prioritet [1-5]** | 4
**Izvor**

Skica promjena statusa zahtjeva:

![Skica promjena statusa zahtjeva](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/djelatnici_zahtjev_preuzet_detalji2.png)

Identifikator|FZ-10
:--------    |:--------
**Zahtjev** | Sustav će omogućiti pisanje komentara na zahtjev djelatniku koji je zahtjev preuzeo
**Obrazloženje** | Djelatnik na preuzetim zahtjevima može pisati komentar kao davanje povratne informacije korisniku koji je kreirao zahtjev. Komentar je opcionalan i djelatnik CIP-a ne mora pisati nikakve komentare na zahtjeve. U polju preuzetih zahtjeva djelatnik s liste zahtjeva odabire zahtjev. Klikom na gumb "Detalji" otvara se prozor s detaljima zahtjeva u kojemu djelatnik može izmjenjivati detalje zahtjeva. U polje za komentar biti će prikazan komentar korisnika ukoliko je već bio dodijeljen. Ako djelatnik nije upisivao komentar na odabrani zahtjev, polje komentara biti će prazno. Djelatnik će moći izmjenjivati i upisivati komentar na zahtjev unosom teksta u polje komentara. Klikom na gumb "Spremi" sve primjene napravljene na zahtjevu se spremanu i evidentiraju u sustavu. Korisnik koji je zahtjev napravio moći će čitati komentar djelatnika.
**Način provjere** | Prilikom izmjene ili dodavanja komentara na zahtjev, djelatnik ponovnim odabirom zahtjeva vidi napisan komentar. Korisnik koji je kreirao zahtjev, na zahtjevu vidi dodani komentar od djelatnika CIP-a. 
**Prioritet [1-5]** | 3
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica upisa komentara na zahtjev:

![Skica upisa komentara na zahtjev](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/djelatnici_zahtjev_preuzet_detalji3.png)

Identifikator|FZ-11
:--------    |:--------
**Zahtjev** | Sustav će omogućiti pregledavanje i izradu izvještaja sustava djelatnicima CIP-a
**Obrazloženje** | Svaki djelatnik CIP-a može generirati izvještaje o trenutnom stanju zahtjeva u sustavu. Na izvještajima će se moći vidjeti ispis podataka o svim zahtjevima trenutno dostupnima u sustavu. U izvještaju će zahtjevi biti prikazani na različite načine. Prikazana će biti grupa zahtjeva koja je grupirana prema statusu, grupa zahtjeva koja će biti grupirana prema prioritetu, grupa zahtjeva koji su preuzeli djelatnici CIP-a i grupa zahtjeva koje nitko nije preuzeo. Podaci u izvješću biti će dostupni svim djelatnicima CIP-a. Izvješće se neće moći ručno izmjenjivati.
**Način provjere** | U aplikaciji djelatnik CIP-a može generirati izvještaj na kojem se nalaze podaci evidentirani u sustavu. Validacija izvješća može se provesti pregledom podataka na izvještaju i usporediti ih s podacima evidentiranim u sustavu. Na izvještaju bi se trebali nalaziti i zahtjevi koje je djelatnik preuzeo.
**Prioritet [1-5]** | 5
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica izvještaja zahtjeva:

![Skica izvještaja zahtjeva](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/djelatnici_izvjestaj.png)

Identifikator|FZ-12
:--------    |:--------
**Zahtjev** | Sustav će omogućiti prikaz statističkih podataka o zahtjevima djelatnicima CIP-a
**Obrazloženje** | U aplikaciji djelatnici CIP-a mogu vidjeti statističke podatke o zahtjevima koje su preuzeli kao i podatke o zahtjevima na razini cijelog sustava. U statističkim podacima biti će prikazano prosječno vrijeme reagiranja na zahtjev, najduže vrijeme reagiranja na zahtjev i najmanje vrijeme reagiranja na zahtjev. Prikazivati će se koliko koji djelatnik trenutno ima aktivnih zahtjeva koje rješava. U obliku tortnog dijagrama prikazani će biti podaci uspješnosti rješavanja korisničkih zahtjeva gdje će se prikazivati statusi zahtjeva u sustavu. U podacima će moći vidjeti odnose između stanja zahtjeva, utrošenog vremena na rješavanje zahtjeva, vremena odaziva i opterećenost djelatnika CIP-a.
**Način provjere** | Statistički podaci imaju neizravnu povezanost s izvještajima koji mogu biti kreirani. Usporedbom podataka na izvještajima i na statistici, može se provjerili validnost podataka.
**Prioritet [1-5]** | 5
**Izvor** | Nastavnici na kolegiju Programsko inženjerstvo

Skica statistike zahtjeva:

![Skica statistike zahtjeva](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/djelatnici_statistika.png)

### 3.1 Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera biti će realizirani zahtjevi koji ne spadaju u domenu statistike i izvještaja sustava. To uključuje:
 - **FZ-1** - Sustav će omogućiti pristup samo autentificiranim korisnicima
 - **FZ-2** - Sustav će omogućiti kreiranje zahtjeva samo onim korisnicima koji pripadaju osoblju fakulteta
 - **FZ-3** - Sustav će omogućiti kreiranje zahtjeva uz uvjet da je ispunjen opis zahtjeva
 - **FZ-4** - Sustav će omogućiti pregledavanje vlastitih zahtjeva ukoliko ih korisnik posjeduje
 - **FZ-5** - Sustav će omogućiti pregledavanje novih zahtjeva djelatnicima CIP-a
 - **FZ-6** - Sustav će omogućiti preuzimanje zahtjeva samo djelatnicima CIP-a
 - **FZ-7** - Sustav će omogućiti pregledavanje preuzetih zahtjeva djelatnika CIP-a ukoliko ih ima
 - **FZ-8** - Sustav će omogućiti dodjeljivanje prioriteta zahtjeva djelatniku koji je zahtjev preuzeo
 - **FZ-9** - Sustav će omogućiti promjenu statusa zahtjeva onom djelatniku koji je zahtjev preuzeo
 - **FZ-10** - Sustav će omogućiti pisanje komentara na zahtjev djelatniku koji je zahtjev preuzeo

U narednim verzijama planirana je realizacija ostalih zahtjeva:
 - **FZ-11** - Sustav će omogućiti pregledavanje i izradu izvještaja sustava djelatnicima CIP-a
 - **FZ-12** - Sustav će omogućiti prikaz statističkih podataka o zahtjevima djelatnicima CIP-a

## 4. Nefunkcionalni zahtjevi
### 4.1 Izgled softvera
**NFZ-1** - Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja (Metrika: pokretanje i korištenje aplikacije)

**NFZ-2** - Sustav će pratiti formalan stil grafičkog sučelja. (Metrika: analiza grafičkog sučelja aplikacije)

### 4.2 Upotrebljivost softvera
**NFZ-3** - Sustav će ponuditi mehanizme koji će smanjiti mogućnost grešaka prilikom odabira stanja zahtjeva te statusa zahtjeva od strane djelatnika CIP-a. (Metrika: korištenje padajućih izbornika za definiranje stanja i statusa)

### 4.3 Performanse softvera
**NFZ-4** - Sustav će biti dostupan 24 sata na dan 365 dana u godini. (Metrika: provjeriti dostupnost sustava u nasumično odabranim vremenima te pregledavanje zapisnika poslužitelja)

**NFZ-5** - Sustav će osigurati mogućnost simultanog korištenja minimalno 2 korisnika. (Metrika: Praćenje rada sustava kada ga koriste dva ili više korisnika istovremeno)

### 4.4 Izvođenje softvera i okruženje
**NFZ-6** - Sustav treba raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom. (Metrika: prikupiti podatke o ispravnom radu aplikacije od korisnika putem ankete)

### 4.5 Sigurnost i privatnost
**NFZ-7** - Sustav će samo osoblju fakulteta i djelatnicima CIP-a omogućiti pristup (Metrika: Provjera dodanih korisnika aplikacije u bazi podataka)

**NFZ-8** - Sustav će upotrebljavati podatke o osoblju fakulteta i djelatnika CIP-a u skladu sa odredbama GDPR-a. (Metrika: Provesti anketu korisnicima jesu li mogli doprijeti do privatnih podataka ostalih korisnika)

### 4.6 Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

## 5. Skice zaslona
### 5.1 Interaktivni prototip
Interaktivni prototip za grupu *korisnici* (osoblje fakulteta) dostupan je na [linku](https://www.figma.com/proto/6to1eYSfMbkIKB7twHGajn/Untitled?node-id=1-4&scaling=min-zoom&page-id=0%3A1&starting-point-node-id=1%3A4).

Interaktivni prototip za grupu *djelatnici* (djelatnici CIP-a) dostupan je na [linku](https://www.figma.com/proto/6to1eYSfMbkIKB7twHGajn/Untitled?node-id=31-81&scaling=min-zoom&page-id=3%3A15&starting-point-node-id=31%3A81)

### 5.2 Skica zaslona prijave u sustav
![Prijava](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_prijava.jpg)
### 5.3 Skica zaslona osoblja fakulteta
![Zaslon osoblja](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_korisnik.jpg)
### 5.4 Skica zaslona kreiranja zahtjeva
![Novi zahtjev](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_korisnik_novizahtjev.jpg)
### 5.5 Skica zaslona detalja zahtjeva *korisnika*
![Detalji korisnik](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_korisnik_detalji.jpg)
### 5.6 Skica zaslona djelatnika CIP-a
![Zaslon djelatnika](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_djelatnik.jpg)
### 5.7 Skica zaslona detalja novog zahtjeva
![Detalji novog zahtjeva](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_djelatnik_nepreuzeti.jpg)
### 5.8 Skica zaslona detalja preuzetog zahtjeva
![Detalji preuzetog zahtjeva](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_djelatnik_preuzeti.jpg)
### 5.9 Skica zaslona statističkih podataka
![Skica statističkih podataka](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_djelatnik_statistika.jpg)
### 5.10 Skice zaslona izvještaja
![Izvještaj 1](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_djelatnik_izvjestaj1.jpg)
![Izvještaj 2](https://github.com/foivz/pi2023-zadace-djosipovi21/blob/master/Documentation/prototip_djelatnik_izvjestaj2.jpg)