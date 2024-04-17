# Specifikacija softverskih zahtjeva za Softver za osobnu medicinu
> Kolegij: Programsko inženjerstvo <br>
> Akademska godina: 2023/24 <br>
> Autor: Filip Svetlečić <br>
> Datum: 22.3.2024 <br>
## 1.UVOD
### 1.1. Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za desktop aplikaciju pod internim nazivom „MyDoc“ koji omogućava uslugu online konzultacija s liječnikom opće prakse te mogućnost zakazivanja termina pregleda ili vađenja krvi. Specifikacija zahtjeva izrađena je na temelju inicijalnih korisničkih zahtjeva dostavljenih od strane liječnika. Ciljana skupina specifikacije zahtjeva su dizajneri i programeri koji trebaju napraviti programsko rješenje, testeri koji će to programsko rješenje testirati i osigurati da radi pravilno te projekt menadžeri koji će upravljati projektom. <br>

Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.
### 1.2. Opseg
U modernom svijetu gdje svi ljudi žive ubrzanim tempom, mnogi stavljaju svoje zdravlje sa strane sve dok nisu primorani kontaktirati liječnika opće prakse. Tu se nalazi problem koji bi ovo softversko rješenje riješilo. Mnogi odgađaju odlazak liječniku zbog dugih redova čekanja ili udaljenosti od svojeg liječnika. Desktop aplikacija „MyDoc“ bi riješila ovaj problem tako što bi korisnici mogli kontaktirati liječnika opće prakse iz udobnosti svojega doma. Aplikacija se temelji na principu mjesečne pretplate. U nastavku su prikazane cijene za odabrane usluge koje bi bile omogućene u aplikaciji. <br>
<p align="center">
Tablica 1. Cijena usluge aplikacije „MyDoc“
</p>

NAZIV USLUGE | OPIS | Cijena
-| -| -
Health basic* | Uključuje dvije mjesečne besplatne konzultacije s liječnikom obiteljske medicine | 20€
Health advanced* | Uključuje četiri mjesečne besplatne konzultacije s liječnikom obiteljske medicine | 35€
Health premium | Uključuje sedam mjesečnih besplatnih konzultacija s liječnikom obiteljske medicine te jednom mjesečno besplatno vađenje krvi | 70€
Konzultacije s liječnikom opće prakse | Jednokratne konzultacije s liječnikom opće prakse u predviđenom trajanju od 20 minuta | 25€
Usluga mobilnog vađenja krvi* | Naš stručan tim dolazi do pacijenta, obavlja vađenje krvi te dostavlja uzorak na potrebnu lokaciju | 30€
Izlazak na lokaciju korisnika** | Jedan od naših dostupnih ugovorenih liječnika izlazi na lokaciju korisnika te obavlja pregled uživo | 50€


Napomene: <br>
*Uz ove usluge studenti mogu ostvariti 10% popusta uz dostavu preslike važeće studentske iskaznice. <br>
**Izlazak na lokaciju korisnika samo je moguć u većim studentskim gradovima – Zagreb, Osijek, Rijeka, Split, Zadar i Varaždin. <br>


Kao što je već rečeno softver će biti baziran na sustavu mjesečnih pretplata. Važno je naglasiti da je zamišljeno da primarni korisnici aplikacije “MyDoc” budu student te zbog toga oni dobivaju dodatan popust od 10% ako pošalju presliku svoje iksice. <br>


Aplikacija “MyDoc” omogućava 3 primarne usluge. Prva od njih su konzultacija s liječnikom opće prakse. Za ovu uslugu postoje 4 mogućnosti: Health basic (2 mjesečne besplatne konzultacije), health advanced (4 mjesečne besplatne konzultacije), Health premium (sedam mjesečnih besplatnih konzultacija) te jednokratne konzultacije s liječnikom opće prakse. Druga primarna usluga je vađenje krvi. Ona se može izvršiti mobilno (stručan tim dolazi do pacijenta). Treća primarna usluga je da jedan od dostupnih ugovorenih liječnika izlazi na lokaciju korisnika te obavlja pregled uživo. <br>


Uvođenjem aplikacije “MyDoc” u praksu korisnici bi izbjegli redove čekanja te bi imali mogućnost puno bržeg odgovora pomoću online konzultacija s liječnikom opće prakse bez potrebe da odlaze do liječnika.

### 1.3. Definicije, akronimi i skraćenice
Iksica – nefomralni naziv za studentsku iskaznicu kojom se dokazuje status studenta. <br>

Desktop aplikacija – aplikacija koja se može samostalno izvoditi na računalu ili laptopu. <br>


SRCE – računski centar koji raspolaže značajnim računalnim sredstvima i podacima te je središte nacionalne e-infrastrukture. U tome centru mogu se pronaći svi podaci o studentu. <br>


E-građani – online sustav osmišljen radi brže komunikacije građana i javnog sektora. Sustav E-građanin je potreban kako bi se omogućila prijava u HZZO. <br>

HZZO – Hrvatski zavod za zdravstveno osiguranje sustav je u kojem korisnik može vidjeti povijest svih pregleda i dijagnoza. <br>

Zoom – aplikacija koja pruža uslugu video poziva. <br>

### 1.4. Reference
1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

### 1.5. Struktura dokumenta 

Poglavlje 2: Aplikaciju „MyDoc“ stavljamo u kontekst te opisujemo interakciju s korisnicima, ali i s ostalim tehnologijama. Nakon toga prolazimo sažet opis funkcija koje će aplikacija sadržavati, karakteristike korisnika, ograničenja, pretpostavke i ovisnosti.

Poglavlje 3: Za aplikaciju „MyDoc“ detaljno opisujemo funkcionalne zahtjeve te dinamiku realizacije zahtjeva.

Poglavlje 4: Za aplikaciju „MyDoc“ opisujemo nefunkcionalne zahtjeve u domenama izgleda softvera i izvođenja softvera i okruženje.

Poglavlje 5: Pomoću skica vizualiziramo funkcionalnost i izgled aplikacije „MyDoc“.


## 2. OPĆENITI OPIS
### 2.1.Perspektiva proizvoda
Aplikacija „MyDoc“ zamišljena je kao desktop aplikacija. Aplikacija će imati direktnu poveznicu prema SRCE-u kako bi se mogli provjeriti podaci o studentu kada student pošalje iksicu. Isto tako, aplikacija „MyDoc“ povezana je i sa sustavima E-građani i HZZO-om kako bi softver mogao pratiti koliko je puta pojedinac bio na online konzultacijama. Softver mora imati omogućen pristup kameri i mikrofonu na računalu kako bi bila omogućena komunikacija između doktora i pacijenta. Svi podaci vezani o pretplatama korisnika spremali bi se u bazu podataka nad kojom bi se radili upiti.

### 2.2. Funkcije proizvoda
Budući korisnici softverskog rješenja „MyDoc“ očekuju od softvera sljedeće mogućnosti: <br>
* Odabir pretplate u aplikaciji <br>
* Mogućnost plaćanja za odabranu pretplatu <br>
* Online konzultacije s liječnikom opće prakse <br>
* Mogućnost dobitka popusta u slučaju da je korisnik student <br>
* Ispis prijašnjih pregleda i nalaza <br>
* Evidencija koiko besplatnih konzultacija s doktorom opće prakse je iskorišteno <br>

### 2.3.Karakteristike proizvoda
Korisnici koji će se koristiti aplikacijom „MyDoc“ su primarno studenti (iako aplikaciju mogu koristiti svi) te doktori opće prakse. U aplikaciji će biti omogućene dvije uloge: Doktor i Pacijent. U ulogu doktora moći će se prijaviti samo doktori opće prakse sa korisničkim imenom i lozinkom koji će im dodijeliti sustav HZZO-a, a u ulogu Pacijenta svi ostali. Svi doktori, ali i pacijenti posjeduju naprednu razinu računalne i tehničke pismenosti.

### 2.4. Ograničenja
U aplikaciji „MyDoc“ mora biti omogućena privatnost u razgovoru između doktora i pacijenta. Isto tako, samo ulozi Doktor mora biti omogućeno slanje poruke u kojem se tumači dobiveni nalaz. I doktor opće prakse i pacijent moraju imati omogućen pristup kameri i mikrofonu te instaliranu aplikaciju Zoom preko koje bi se odvijao video poziv. Od izvođača se očekuje da razvoj softverskog rješenja „MyDoc“ bude u skladu sa dobrim praksama struke.

### 2.5. Pretpostavke i ovisnosti
U vremenskom periodu izrade softverskog rješenja „MyDoc“ ne očekuju se izmjene u zakonima koje bi izazvale promjene na razini softverskih zahtjeva.

### 2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 3. FUNKCIONALNI ZAHTJEVI

Identifikator |  FZ - 1
-| -
Zahtjev | Sustav će omogućiti korisnicima prijavu u sustav
Obrazloženje | Aplikacija „MyDoc“ mora omogućiti korisnicima prijavu u sustav na temelju čega će se odrediti uloga koju korisnik ima u sustavu.
Način provjere | Nakon uspješne prijave korisniku je omogućen rad s aplikacijom.
Prioritet [1 - 5] | 1
Izvor/Porijeklo | Dokument o specifikaciji sustava

Identifikator |  FZ - 2
-| -
Zahtjev | Sustav će omogućiti studentima da pošalju svoju iksicu
Obrazloženje | Aplikacija „MyDoc“ mora omogućiti studentima opciju da pošalju presliku svoje iksice kao dokaz da su student. Ako je iksica pravilno preslikana studentu će se dodijeliti 10% popusta na određene usluge.
Način provjere | Sustav je trajno zabilježio podatak da je preslika iksice poslana
Prioritet [1 - 5] | 2
Izvor/Porijeklo | Dokument o specifikaciji sustava

Identifikator |  FZ - 3
-| -
Zahtjev | Sustav će omogućiti korisniku odabir usluge
Obrazloženje | Aplikacija „MyDoc“ mora omogućiti korisniku da izabere koju uslugu želi. Popis svih usluga nalazi se u tablici 1.
Način provjere | U sustavu je trajno zapisan podatak koju je uslugu korisnik uzeo.
Prioritet [1 - 5] | 1
Izvor/Porijeklo | Dokument o specifikaciji sustava

Identifikator |  FZ - 4
-| -
Zahtjev | Sustav će omogućiti korisniku plaćanje pretplate
Obrazloženje | Aplikacija „MyDoc“ mora omogućiti korisniku mogućnost da plati određenu svotu koja je potrebna da bi se omogućila određena pretplata. To se čini pomoću salda koji korisnik ima na aplikaciji.
Način provjere | Nakon uspješnog plaćanja pretplate korisniku se iznos na saldu smanjio te mu je omogućen pristup pretplati i svim pogodnostima koje ona ima.
Prioritet [1 - 5] | 1
Izvor/Porijeklo | Dokument o specifikaciji sustava


Identifikator |  FZ - 5
-| -
Zahtjev | Sustav će omogućiti korisniku odabir jednog od ugovorenih liječnika
Obrazloženje | Aplikacija „MyDoc“ korisniku mora omogućiti odabir jednog od ugovorenih liječnika s kojim će obaviti video poziv preko aplikacije ZOOM.
Način provjere | Nakon uspješnog odabira jednog od liječnika, tome liječniku dolazi poruka u aplikaciji.
Prioritet [1 - 5] | 1
Izvor/Porijeklo | Dokument o specifikaciji sustava

Identifikator |  FZ - 6
-| -
Zahtjev | Sustav će omogućiti korisniku prikaz dijagnoze
Obrazloženje | Aplikacija „MyDoc“ korisniku mora omogućiti da vidi kakvu je dijagnozu liječnik napisao za taj pregled.
Način provjere | Nakon što je liječnik poslao dijagnozu, korisniku je ta ista dijagnoza vidljiva te je trajno zapisana u sustavu.
Prioritet [1 - 5] | 1
Izvor/Porijeklo | Dokument o specifikaciji sustava

Identifikator |  FZ - 7
-| -
Zahtjev | Sustav će omogućiti korisniku izvještaj svih pregleda na kojima je bio
Obrazloženje | Aplikacija „MyDoc“ pacijentu mora omogućiti prikaz izvještaja svih pregleda na kojima je bio kako bi znao koliko još besplatnih konzultacija ima.
Način provjere | Nakon odabira opcije ispisa svih proteklih pregleda pacijentu je na ekran ispisan izvještaj u kojem su ispisani svi pregledi na kojima je bio
Prioritet [1 - 5] | 4
Izvor/Porijeklo | Dokument o specifikaciji sustava

Identifikator |  FZ - 8 
-| -
Zahtjev | Sustav će omogućiti ispis svih korisnika s uslugama koje koriste
Obrazloženje | Aplikacija „MyDoc“ omogućiti će ispis svih korisnika te za svakog korisnika usluge koje koriste 
Način provjere | Na ekranu je ispisan popis svih korisnika i paketa koje koriste
Prioritet [1 - 5] | 4
Izvor/Porijeklo | Dokument o specifikaciji sustava

Identifikator |  FZ - 9 
-| -
Zahtjev | Sustav će omogućiti ispis svih usluga koje su se koristile, a da nisu bile obuhvaćene korisničkim paketom
Obrazloženje | Aplikacija „MyDoc“ omogućiti će ispis svih usluga koje su korisnici koristili, a da nisu bile obuhvaćene korisničkim paketom  
Način provjere | Na ekranu je ispisan popis svih usluga koje su korisnici koristili, a koji nisu bili obuhvaćeni korisničkim paketom.
Prioritet [1 - 5] | 4
Izvor/Porijeklo | Dokument o specifikaciji sustava

### 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)

U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. To su:
* FZ - 1 - Sustav će omogućiti korisnicima prijavu u sustav
* FZ - 2 - Sustav će omogućiti studentima da pošalju svoju iksicu
* FZ - 3 - Sustav će omogućiti korisniku odabir usluge
* FZ - 4 - Sustav će omogućiti korisniku plaćanje pretplate
* FZ - 5 - Sustav će omogućiti korisniku odabir jednog od ugovorenih liječnika
* FZ - 6 - Sustav će omogućiti korisniku prikaz dijagnoze

U narednim verzijama planirana je realizacija ostalih zahtjeva:
* FZ - 7 - Sustav će omogućiti korisniku izvještaj svih pregleda na kojima je bio
* FZ - 8 - Sustav će omogućiti ispis svih korisnika s uslugama koje koriste
* FZ - 9 - Sustav će omogućiti ispis svih usluga koje su se koristile, a da nisu bile obuhvaćene korisničkim paketom

## 4. NEFUNKCIONALNI ZAHTJEVI

### 4.1. Izgled softvera
NFZ - 1 – Sustav će korisničku interakciju omogućiti putem intuitivnog grafičkog sučelja

### 4.2. Izvođenje softvera i okruženje
NFZ - 2 – Sustav mora biti kompatibilan s računalima koji koriste operacijski sustav Windows 10 ili noviju verziju.

## 5. SKICE ZASLONA

### 5.1. Skica zaslona za prijavu u sustav
![Prijava u sustav](https://github.com/foivz/pi2024-zadace-fsvetleci22/assets/162346901/60cd4521-2c52-4cd6-b97d-d9c97e67b7d4)


### 5.2. Skica zaslona izvještaja o dostupnosti liječnika za video poziv
![Izvještaj](https://github.com/foivz/pi2024-zadace-fsvetleci22/assets/162346901/8835b74c-4f5d-466e-9af1-34dd589e3958)


### 5.3. Skica zaslona pri upisu kartičnih podataka
![Plaćanje karticom](https://github.com/foivz/pi2024-zadace-fsvetleci22/assets/162346901/aff35baf-3539-4830-b8d8-9ac05f7c6895)
