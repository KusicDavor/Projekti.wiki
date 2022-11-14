# 1. Specifikacija korisničkih zahtjeva
## 1.1 Namjena dokumenta
Svrha ove dokumentacije je detaljnije opisati funkcioniranje aplikacije, pojasniti tip korisnika i njegove ovlasti, navesti funkcionalne zahtjeve i opisati njihovu zadaću te opisati nefunkcionalne zahtjeve koje planiramo isporučiti sa aplikacijom. U sklopu cijele aplikacije, dokument specificira dizajn kroz aspekte namjene aplikacije, opsega projekta, načina pohrane podataka i arhitekture sustava. Također je opisan osnovni način korištenja aplikacije iz uloge pretpostavljenog tipa korisnika "Administrator" nakon čega slijede detaljne specifikacije glavnih slučajeva korištenja izvedenih prema modulima postavljenim u "Funkcionalnim zahtjevima. Dokumentacija je namijenjena prvenstveno projektnom timu kako bi organizirano i planski mogli raditi na projektu te u konačnici i naručitelju aplikacije odnosno poduzeću.
## 1.2 Korisnici aplikacije
Kod korisnika aplikacije bitno je prepoznati kako se radi o aplikaciji za privatno poduzeće koje ne posluje s korisnicima i stoga ne postoji potreba za razvijanjem sustava u kojem nepovezani subjekti s radom poduzeća imaju pristup aplikaciji već je aplikacija namijenjena za internu uporabu u poduzeću, zaposlenicima odgovornima za planiranje i vođenje projekata. S obzirom da funkcionalnosti aplikacije nemaju velike razlike u svojoj važnosti (na primjer: dodavanje novog vozila i dodavanje projekata nisu toliko značajni da postoji potreba za razlikovanjem ovlasti korisnika). Kao praktično rješenje se nametnulo postavljanje jednog tipa korisnika kojeg smo nazvali "Administrator" i koji će imati kompletne ovlasti odnosno pristup svim dijelovima i mogućnostima aplikacije.
## 1.3 Funkcionalni zahtjevi
Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Prijava | Početna stranica u aplikaciji koja se otvara prilikom pokretanja aplikacije, a sadrži formu za unos podataka za prijavu. Omogućava pristup korisnicima tipa "Administrator" pristup drugim funkcionalnostima aplikacije, dok ostali korisnici ne mogu pristupiti bez ispravnih podataka za prijavu. | Domagoj Lunder
F02 | Registracija zaposlenika | Administrator ima mogućnost dodavati u bazu podataka nove zaposlenike ukoliko ih poduzeće zaposli. Kod dodavanja zaposlenika potrebno je dati podatke o OIB-u zaposlenika, njegovom imenu i prezimenu te datumu rođenja. Nakon što je zaposlenika registriran odnosno dodan u bazu, moguće je vidjeti sve zaposlenike u bazi i uređivati njihove informacije. | Domagoj Lunder
F03 | Podjela zaposlenika po projektima | Administrator ima pregled nad zaposlenicima poduzeća i može ih raspodijeliti po projektima na kojima poduzeće radi ili ukloniti zaposlenika sa projekta na koji je već dodijeljen. | Davor Kušić
F04 | Upravljanje transportnim vozilima | Forma koja prikazuje listu vozila koje poduzeće posjeduje, omogućava dodavanje, uređivanje i brisanje (postojećih) vozila. Kod dodavanja novog vozila potrebno je napisati registracija vozila koje se dodaje i pripadni broj police osiguranja. | Rudolf Krajačić
F05 | Upravljanje opremom | Administrator ima pristup popisu sve opreme koja se nalazi u poduzeću, oprema se identificira kroz ID broj svakog komada opreme te se svaki komad može dodijeliti jednom zaposleniku što se prati kroz OIB zaposlenika. | Rudolf Krajačić
F06 | Upravljanje dijelovima | Poduzeće posjeduje nekoliko kompleksnih strojeva za razminiranje i veliki broj transportnih vozila pa je potrebno redovito održavanje i popravljanje, administrator može dodati u bazu dijelove koji su potrebni, ima pregled dijelova koji su već traženi pa ih može obrisati ili urediti. | Rudolf Krajačić
F07 | Evidencija pronađenih eksplozivnih sredstava | Poduzeće je dužno voditi evidenciju o pronađenim sredstvima u toku obavljanja projekata pa se u ovoj funkcionalnosti omogućava administratoru dodavanje novih sredstava prosljeđivanjem informacija o dodijeljenom ID broju pronađenog eksploziva i oznaci eksploziva koja predstavlja o kakvom tipu se radi. | Domagoj Lunder
F08 | Upravljanje projektima | Administrator u ovoj formi ima pregled svih projekata koje je poduzeće radilo ili trenutno radi. U mogućnosti je dodati novi projekt na kojem će poduzeće početi rad. | Davor Kušić
F09 | Logistika | Funkcionalnost omogućava administratoru da planira logistiku projekta, administrator može odabrati jedan od ponuđenih već korištenih smještaja ili dodati novi gdje će navesti dodijeljeni ID smještaja, njegovo ime i cijenu noćenja. | Petar Lacković
F10 | Upravljanje voditeljima radilišta | Svaki projekt zahtijeva jednog voditelja radilišta pa je potrebno odlučiti koji od zaposlenika će biti voditelj za koji od projekata. | Davor Kušić
F11 | Upravljanje dokumentacijom i rokovima | Kako bi sva projektna dokumentacija bila izrađena i predana na vrijeme, administrator može voditi evidenciju o dokumentaciji koja potrebna, izrađena i roku do kojeg treba biti predana. | Petar Lacković
F12 | Statistika | Administrator može vidjeti statističke podatke o projektima poput broja zaposlenika na projektu, broja pronađenih eksplozivnih sredstava te broja rezervacija vezanih za projekt. | Petar Lacković
## 1.4 Nefunkcionalni zahtjevi
### Dizajn
* Aplikacija treba biti jednostavnog dizajna, sučelje treba biti pregledno i intuitivno za navigaciju
* U svakom trenutku je dostupna pomoć pritiskom F1 tipke

### Platformska dostupnost
* Aplikacija je namijenjena korištenju na novijim Windows operacijskim sustavima

### Stabilnost
* Od aplikacije se očekuje da radi bez neočekivanih prekida i pravilno obrađuje moguće iznimke koje korisnik može uzrokovati
* Nakon faze implementacije, posvećuje se pažnja testiranju i ispravljanju nedostataka aplikacije

### Sigurnost
* Ulaz u aplikaciju je ograničen, neovlašteni korisnici ne mogu pristupiti bez ispravnih podataka za prijavu

# 2. Specifikacija dizajna proizvoda
## 2.1 Namjena aplikacije
Aplikacija ReBIL namijenjena je potrebama privatnog poduzeća koje se bavi poslovima razminiranja u svrhu lakše organizacije i efikasnijeg menadžmenta.
## 2.2 Namjena dokumenta
Ovaj dokument je predviđen za skupljanje svih informacija o funkcionalnostima aplikacije i njihovim detaljnim opisom. Dokument pruža uvid u funkcioniranje pojedinih modula kako bi se olakšao pristup zajedničkim projektnim podacima članovima tima čime se pojednostavnjuje implementacija, a također služi i svima koji će u budućnosti raditi na aplikaciji za lakše razumijevanje protoka podataka i strukture aplikacije.
## 2.3 Opseg projekta
Opsegom projekta smatramo izradu dizajnom jednostavne aplikacije za pregled/uređivanje i dodavanja stavki s kojima poduzeće radi ili posjeduje. Nije predviđeno korištenje naprednih dizajnerskih koncepata niti kompleksne logike višeslojne arhitekture ali se predviđa korištenje centralizirane relacijske baze podataka.
## 2.4 Pohrana podataka
Podaci će biti pohranjeni u centraliziranu i relacijsku bazu, fizički smještenu na serveru kojoj pristup imaju članovi tima koji razvijaju ovaj projekt, te planirani korisnik tipa "Administrator" koji će moći pregledavati, uređivati i dodavati u bazu podataka. Neki od podataka koji će biti smješteni u bazu su podaci o zaposlenicima, projektima poduzeća, vozilima i dijelovima te logistici i opremi.
## 2.5 Arhitektura sustava
Prema zahtjevima je izrađen dijagram koji na apstraktnoj razini prikazuje vezu korisnika aplikacije i komunikaciju aplikacije s drugim subjektima. Korisnik aplikacije odnosno poduzeće, pristupa aplikaciji kroz računalo nakon čega aplikacija komunicira sa bazom podataka na serveru kako dostavila podatke korisniku te proslijedila podatke koje je korisnik unio u aplikaciji natrag u bazu.

<a href="https://user-images.githubusercontent.com/81571301/176060112-5c30040a-708d-40b7-8c3e-a973a3b5b30b.jpg" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/ArhitekturaSustava.jpg">
</a>

*Arhitektura sustava*

## 2.6 Korištenje aplikacije
Za tip korisnika "Administrator" je izrađen dijagram slučajeva korištenja koji opisuje kojim sve funkcionalnostima korisnik ima pristup. Istaknuti se može redoslijed gdje korisnik započinje interakciju s aplikacijom prijavom u aplikaciju nakon čega ima vezu do slučajeva korištenja u kojima ima pristup podacima te ih može dodavati, mijenjati i pregledavati.

### 2.6.1 Korištenje aplikacije - Administrator
Učesnik (Administrator) aktivira slučaj "Prijava" te unosi svoje podatke za prijavu nakon čega se izvršava slučaj "Provjera" koji unesene podatke uspoređuje s podacima iz baze podataka "BazaDB". Ukoliko su podaci ispravni, iz baze podataka se može aktivirati više slučajeva korištenja ovisno o želji korisnika. Ponuđeni slučaj korištenja "Upravljanje zaposlenicima" koristi slučajeve korištenje za dodavanje novih zaposlenika, vraća podatke o postojećim zaposlenicima korisniku, omogućuje izmjenu podataka zaposlenika te podjelu zaposlenika po projektima. Kod slučaja korištenja "Upravljanje resursima" kategorički su postavljeni slučajevi korištenja koji se odnose na neki od resursa poduzeća. Moguće je aktivirati slučajeve korištenja za upravljanje vozilima, opremom ili dijelovima unutar poduzeća. Slučajevi korištenja "Evidencija pronađenih sredstava" i "Upravljanje projektima" odnose se na aspekte projekta i omogućava pregled, dodavanje, uređivanje projekata te biranje voditelja radilišta za svaki projekt kao i vođenje evidencije eksplozivnih sredstava. "Logistika" daje priliku administratoru da organizira smještaj, a "Statistika" daje neke informativne podatke o poslovima poduzeća.

<a href="https://user-images.githubusercontent.com/81571301/176064375-9c882b85-63b6-4ab4-9d85-02b35bf42ca1.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/Dijagram%20UseCaseAdministrator.png">
</a>

*Dijagram slučaja korištenja za Administratora*

## 2.7 Detaljna specifikacija slučaja korištenja _Upravljanje zaposlenicima_ (Davor Kušić)
### 2.7.1 Naziv:
UC1. _Upravljanje zaposlenicima_
### 2.7.2 Opis:
Slučaj korištenja Upravljanje zaposlenicima u sebi sadržava funkcionalnosti aplikacije vezane uz zaposlenike pa sadrži slučajeve korištenja registracije zaposlenika, podjele zaposlenika po projektima i upravljanje voditeljima radilišta. Ovaj slučaj korištenja može aktivirati "Administrator".
### 2.7.3 Scenarij _Upravljanje zaposlenicima_
1. Korisnik (Administrator) pristupa formi za prikaz zaposlenika
2. Sustav prikazuje popis zaposlenika čije podatke dohvaća iz baze podataka
3. Korisnik može osim pregleda zaposlenika, odabrati registraciju novog korisnika, podjele zaposlenika po projektima, uređivanje podataka zaposlenika ili brisanje zaposlenika.

### 2.7.4 Iznimke:
a) ukoliko korisnik unese pogrešne informacije pri prijavi, prikazuje se poruka greške

b) ukoliko korisnik pri registraciji novog zaposlenika unese predugi podatak, prikazuje se poruka greške

c) ukoliko korisnik nije odabrao zaposlenika ili projekt nije u mogućnosti kliknuti na gumb da nastavi akciju

d) ukoliko korisnik ne unese sve potrebne podatke, ne može nastaviti s registracijom

e) ukoliko korisnik pokuša dodati zaposlenika koji je već registriran prikazuje se poruka greške

<a href="https://user-images.githubusercontent.com/81571301/176066604-fc8436bd-ba31-419a-85bb-8d8518a63bfb.png">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/Zaposlenici/Dijagram%20slu%C4%8Daja%20kori%C5%A1tenja%20Upravljanje%20zaposlenicima.png">
</a>

*Dijagram slučaja korištenja Upravljanje zaposlenicima*

**Dijagram aktivnosti**

U dijagramu aktivnosti se može kako korisnik pri pokretanju aplikacije, inicijalizira dohvat podataka iz baze podataka te pristupa glavnoj formi "Zaposlenici" u kojoj su prikazani svi zaposlenici poduzeća. Nakon toga odabirom gumba započinje aktivnost registracije novog zaposlenika čime unosi podatke o zaposleniku, te se u bazu podataka dodaje novi zaposlenik ako su podaci točno uneseni, odnosno prikazuje se poruka pogreške ako je došlo do pogreške prilikom unosa podataka. S već registriranim zaposlenicima možemo manipulirati u smislu da ih dodjeljujemo na projekte na kojima rade, potrebno je odabrati zaposlenika i projekt na koji ga želimo dodati te će aplikacija uputiti upit bazi podataka i zatvoriti formu. Moguće je u bilo kojem trenutku izmijeniti podatke o zaposleniku ili ga obrisati ukoliko više nije zaposlen u poduzeću.


<a href="https://user-images.githubusercontent.com/81571301/176060574-7ff529f9-ecb6-47b6-82d6-157b2e4e6b5c.jpg" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/Zaposlenici/Dijagram%20aktivnosti%20Zaposlenici.jpg">
</a>

*Dijagram aktivnosti Upravljanje zaposlenicima*

**Dijagram slijeda**

Dijagram slijeda detaljnije opisuje što se događa kad korisnik vrši interakciju s dijelom aplikacije temeljenom na slučaju korištenja "Upravljanje zaposlenicima". Bitno je istaknuti kako kod aktivacije slučaja korištenja, korisnik dolazi na formu koja prikazuje zaposlenike u poduzeću nakon čega klikom na gumb po odabiru aktivira uključene slučajeve korištenja, gdje će za odabranog korisnika (kojeg prosljeđuje klikom na gumb) moći urediti podatke ili obrisati. U slučaju registracije novog zaposlenika, otvara se nova forma koja kad se popuni podacima, aktivira proces dodavanja novog zaposlenika u bazu podataka dok klikom na gumb "Podjela zaposlenika" otvara novu formu u kojoj se vrši odabir projekta na koji se želi izvršiti dodavanje zaposlenika te odabir zaposlenika koji nisu dodijeljeni niti jednom projektu.

<a href="https://user-images.githubusercontent.com/81571301/176061495-eeed6ef6-af85-4760-975f-15b466c5534d.jpg" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/Zaposlenici/Dijagram%20slijeda%20-%20Zaposlenici.jpg">
</a>

*Dijagram slijeda Upravljanje zaposlenicima*

**Model podataka**

Podatke koji su potrebni za funkcioniranje slučaja korištenja dobiveni su iz ERA dijagrama koji prikazuje relacije i veze koji se tiču zaposlenika poduzeće. Koristimo relaciju "Zaposlenik" u kojoj pohranjujemo osobne podatke o zaposleniku, iz ove relacije kasnije možemo napraviti listu sa svim zaposlenicima koju ćemo prikazati u formi "Zaposlenici", te za dodavanje novih zaposlenika. Da bi mogli raspodijeliti zaposlenike po projektima treba nam relacija "Projekt" koja sadrži informacije o projektu te referencira relaciju "Zaposlenik" kako bi prikazala koji zaposlenici pripadaju kojim projektima.

<a href="https://user-images.githubusercontent.com/81571301/176061551-c5468c27-3c0b-4a46-92c8-f25d6e98f2d7.jpg" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/Zaposlenici/Model%20podataka%20Zaposlenici.jpg">
</a>

*Model podataka Upravljanje zaposlenicima*

**Dijagram klasa**

<a href="https://user-images.githubusercontent.com/81571301/176061617-a12701ea-70f1-44d4-aa3e-be044398fb7a.jpg" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/Zaposlenici/Dijagram%20klasa%20Zaposlenici.jpg">
</a>

*Dijagram klasa Upravljanje zaposlenicima*

### 2.7.5 Dodatni zahtjevi i poslovna pravila:
* Prikazani zaposlenici su poredani abecedno prema prezimenu
* Zaposlenik ne može biti registriran ako je mlađi od 18 godina

### 2.7.6 Preduvjeti
* Korisnik mora biti prijavljen u aplikaciju da bi mogao aktivirati slučaj korištenja Upravljanje zaposlenicima

### 2.7.7 Moguća rezultantna stanja
* Prikaz popisa zaposlenika i sa njihovim informacijama
* Otvaranje forme za registraciju novog zaposlenika
* Otvaranje forme za uređivanje podataka odabranog zaposlenika
* Otvaranje formi za dodjelu odabranog zaposlenika projektu
* Osvježavanje liste zaposlenika uslijed brisanja odabranog zaposlenika

### 2.7.8 Podatkovni skup
_Zaposlenik_
| Atribut | Tip podatka | Smije biti null? |
| ----------- | ----------- | ----------- |
| Oib | string | ne |
| Ime| string | ne |
| Prezime | string | ne |
| Datum | DateTime | ne |

_Projekt_
| Atribut | Tip podatka | Smije biti null? |
| ----------- | ----------- | ----------- |
| IDprojekta| int | ne |
| ImeProjekta| string | ne |
| VoditeljRadilišta | string | da |

### 2.7.9 Poruke
* Ako se kod registracije korisnika unese OIB koji već postoji prikazuje se poruka "Zaposlenik s tim OIB-om već postoji"
* Ako se kod registracije korisnika unese datum rođenja po kojem je zaposlenik maloljetan, prikazuje se poruka "Zaposlenik mora biti stariji od 18 godina"
* Ako je OIB dulji od 15 znamenki prikazuje se poruka "OIB je predugačak! Maksimalno 15 znamenki"
* Ako neko polje s podacima nije popunjeno prikazuje se poruka koja ukazuje da je potrebno upisati podatak u to polje

_Dizajn forme Zaposlenici_

<a href="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/Forma%20Zaposlenici.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/Forma%20Zaposlenici.png">
</a>

_Dizajn forme Registriraj zaposlenika_

<a href="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/Forma%20Registriraj%20zaposlenika.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/Forma%20Registriraj%20zaposlenika.png">
</a>

_Dizajn forme Podjela zaposlenika i poruka pogreške_

<a href="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/Forma%20Podjela%20zaposlenika%20-%20poruka.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/Forma%20Podjela%20zaposlenika%20-%20poruka.png">
</a>

## 2.8 Detaljna specifikacija slučaja korištenja _Prijavljivanje_ [Domagoj Lunder]
### 2.8.1 Naziv:
UC2. _Prijavljivanje_
### 2.8.2 Opis:
Slučaj korištenja Prijavljivanje sadrži funkcionalnosti aplikacije koje su vezane uz prijavu administratora u samu aplikaciju, odnosno prijavu administratora u aplikaciju kako bi mogao pristupiti upravljanju poduzećem.
### 2.8.3 Scenarij _Prijavljivanje_
1. Korisnik (Administrator) pristupa formi za prijavu
2. Aplikacija provjerava i autorizira korisnika
3. Aplikacija otvara formu koja je zapravo glavni izbornik te omogućava pristup svim ostalim funkcionalnostima aplikacije


### 2.8.4 Iznimke:
a) Ako se korisnik aplikacije pokušava prijaviti s nevažećim podacima, prikazuje se poruka o neuspjeloj prijavi

b) Ako korisnik posjeduje korisničko ime, ali ne i lozinku potrebno je nas kontaktirati radi dodjele nove lozinke

<a href="https://user-images.githubusercontent.com/85651124/176043357-e1e283f1-5c50-49d4-9bf6-ac744069a8ac.png" target="_blank" rel="noopener noreferrer">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/7d6b77cf62e2c35ed1c08adf11abacd77940b387/Documentation/images/UseCasePrijava.png">
</a>

*Dijagram slučaja korištenja Prijavljivanje*

**Dijagram aktivnosti**

Dijagram aktivnosti prijave započinje upisivanjem korisničkog imena i lozinke te pritiskom na gumb za prijavu. Nakon što korisnik aplikacije obavi navedenu radnju, aplikacija dohvaća korisničko ime iz baze podataka pomoću SQL upita. Nakon što aplikacija primi korisničko ime iz baze podataka provjerava ga s korisničkim imenom koje je upisano na formi za prijavu. Ako se korisnička imena ne podudaraju forma za prijavu izbacuje poruku o tome kako korisničko ime nije ispravno te se brišu podaci s forme za prijavu. Ako je korisničko ime ispravno aplikacija prelazi na dobavljanje lozinke iz baze podataka. Ako je upisana lozinka jednaka kao i ona dohvaćena iz baze podataka tada se korisniku zatvara forma za prijavu te se otvara forma glavnog izbornika. U suprotnom, ako lozinka ne odgovara korisniku se prikazuje poruka o neispravno unesenoj lozinki te se brišu podaci upisani u formu prijava.

<a href="https://user-images.githubusercontent.com/85651124/176043430-7a05505c-f526-4b99-9069-67322b4cfd33.png">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/7d6b77cf62e2c35ed1c08adf11abacd77940b387/Documentation/images/DijagramAktivnostiPrijava.png">
</a>

*Dijagram aktivnosti Prijave*

**Dijagram slijeda**

Dijagram slijeda prijave detaljno prikazuje koje se metode koriste kada se korisnik prijavljuje u aplikaciju. Funkcionalnost aplikacije za prijavu je već dovoljno objašnjenja unutar poglavlja **Dijagram aktivnosti**.

<a href="https://user-images.githubusercontent.com/85651124/176043799-5148617b-3484-4a2c-af2b-229c54e99218.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/7d6b77cf62e2c35ed1c08adf11abacd77940b387/Documentation/images/SlijedniDijagramPrijava.png">
</a>

*Dijagram slijeda Prijave*

**Model podataka**

Kada je u pitanju sama radnja prijave, model podataka je izrazito jednostavan. Ako uzmemo u obzir da našu aplikaciju koriste samo osobe s jednom ulogom, administrator, vidimo kako unutar naše aplikacije i unutar baze podataka za našu aplikaciju moraju biti jednaki podaci kako bi se korisnik mogao prijaviti. Prema tome možemo zaključiti kako je potrebno imati jedinstvenu vezu podataka aplikacije i baze podataka kada je riječ o prijavljivanju korisnika. Kako bi se očuvala osnovna pravila uz korisničko ime i lozinku dodan je jedinstven id administratora koji posjeduje ulogu primarnog ključa. Iz navedenog je nastala sljedeća slika.

<a href="https://user-images.githubusercontent.com/85651124/176043973-45415932-860c-472c-8013-94222a04e1f8.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/7d6b77cf62e2c35ed1c08adf11abacd77940b387/Documentation/images/ERAPrijava.png">
</a>

*ERA dijagram Prijave*

**Dijagram klasa**

<a href="https://user-images.githubusercontent.com/85651124/176044025-e01544d0-52f6-49cb-ad3b-a74e13b806ff.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/7d6b77cf62e2c35ed1c08adf11abacd77940b387/Documentation/images/DijagramKlasaPrijava.png">
</a>

*Dijagram Klasa Prijava*

### 2.8.5 Dodatni zahtjevi i poslovna pravila:
* Postoji samo jedan korisnik s ulogom administrator te je jednak za sve upravitelje unutar jednog poduzeća
### 2.8.6 Preduvjeti
* Korisnik mora biti prijavljen u aplikaciju kako bi mogao pristupiti glavnom izborniku
### 2.8.7 Moguća rezultantna stanja
* Ispis pogreške o pogrešno unesenom korisničkom imenu i brisnaje forme za prijavu
* Ispis pogreške o pogrešno unesenoj koriničkoj lozinki i brisnaje forme za prijavu
* Uspješna prijava u aplikaciju, zatvaranje forme za prijavu i otvaranje glavnog izbornika
### 2.8.8 Podatkovni skup

_Prijava(Baza Podataka)_
| Atribut | Tip podatka | Smije biti null? |
| ----------- | ----------- | ----------- |
| ID| int | ne |
| KorisnickoIme| string | ne |
| Lozinka| string | ne |
| Ime| string | ne |
| Prezime| string | ne |
### 2.8.9 Poruke
* Ako kod prijave se unese pogrešno korisničko ime prikazuje se poruka "Pogrešno korisničko ime!"
* Ako kod prijave se unese pogrešna korisnička lozinka prikazuje se poruka "Pogrešna lozinka!"

_Dizajn forme Prijava_

<a href="https://user-images.githubusercontent.com/85651124/167254728-9d65db02-a50a-45fd-8b76-9c09f875e8c7.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/images/DizajnPrijava.png">
</a>

_Dizajn forme Prijava i mogućih pogrešaka_

<a href="https://user-images.githubusercontent.com/85651124/167254740-8cece91a-009a-4e39-ac65-19ac6a767d8e.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/images/DizajnPrijavaGreskaLozinka.png">
</a>

<a href="https://user-images.githubusercontent.com/85651124/167254742-de4cd95b-e6af-4fa5-b893-c85c26a00d7b.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/images/DizajnPrijavaGreskaKorisnickoIme.png">
</a>

_Dizajn forme Glavni Izbornik_

<a href="https://user-images.githubusercontent.com/85651124/167254764-c13a3b83-dbc0-4be7-bbc8-d4b71dcef42d.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/b074f0037f6799fc81d8df5512055092bbb0ce1f/Documentation/images/DizajnGlavniIzbornik.png">
</a>


## 2.9 Detaljna specifikacija slučaja korištenja _Upravljanje resursima_ [Rudolf Krajačić]
### 2.9.1 Naziv:
UC3. _Upravljanje resursima_
### 2.9.2 Opis:
Slučaj korištenja Upravljanje resursima sastoji se od funkcionalnosti aplikacije povezane uz resurse te sadrži slučajeve korištenja upravljanje transportnim vozilima, upravljanje opremom te upravljanje dijelovima. Upravljanje slučajem provodi Administrator.
### 2.9.3 Scenarij _Zaposlenici_
1. Administrator otvara formu s izborom između transportnih vozila, opreme ili dijelova.
2. Otvaranjem odabrane forme dobivamo izbor mogućnosti dodavanja, pregleda i izmjene jednog od prethodnih slučajeva.
3. Administrator može dodavati, izmjenjivati i pregledavati informacije za izabrani slučaj
### 2.9.4 Iznimke:
* a) Korisnik prilikom upisivanja podataka u dodaj transportno vozilo izostavi neko polje nepopunjeno, prikazuje se greška o pogrešnom unosu 
* b) Korisnik prilikom upisivanja podataka u izmijeni informacije transportnog vozila izostavi neko polje nepopunjeno, prikazuje se greška o pogrešnom unosu 
* c) Korisnik prilikom upisivanja podataka u dodaj opremu izostavi neko polje nepopunjeno, prikazuje se greška o pogrešnom unosu 
* d) Korisnik prilikom upisivanja podataka u izmijeni informacije opreme izostavi neko polje nepopunjeno, prikazuje se greška o pogrešnom unosu 
* e) Korisnik prilikom upisivanja podataka u dodaj dijelove izostavi neko polje nepopunjeno, prikazuje se greška o pogrešnom unosu 
* f) Korisnik prilikom upisivanja podataka u izmijeni informacije o opremi izostavi neko polje nepopunjeno, prikazuje se greška o pogrešnom unosu 

<a href="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/images/UseCaseResursi.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/images/UseCaseResursi.png">
</a>

*Dijagram slučaja korištenja Upravljanje resursima*

**Dijagram aktivnosti**

Dijagram aktivnosti upravljanje resursima počinje klikom na gumb upravljanje resursima, poslije čega se dohvaćaju podaci o upravljanju resursima. Zatim se otvara nova forma u kojoj su tri moguće aktivnosti na izbor: "upravljanje transportnim vozilima", "upravljanje opremom" te "upravljanje dijelovima". Izborom upravljanja transportnim vozilima dohvaćaju se podaci o istim iz SQL baze. Poslije toga imamo ponovno tri mogućnosti na odabir: "dodavanje transportnih vozila", "izmjena informacija transportnih vozila" i "pregled informacija transportnih vozila". Klikom na dodavanje transportnih vozila otvara se nova forma u koju se opisuju informacije o novom vozilu, pri čemu provjerom unesenih informacija da se popune sva polja ispravno. Uostalom se pojavljuje poruka o grešci unesenih podataka. Forma se zatvara prilikom ispravno unešenih podataka. Ako odaberemo "izmjena informacija transportnih vozila" otvara se nova forma u kojoj se pretražuje baza i ispisuju se sva vozila u listi u istoj toj formi. Klikom na odabrano vozilo možemo promijeniti sve informacije koje smo upisivali i prilikom dodavanja istog. Uneseni podaci se provjeravaju te i ovdje treba paziti na ispravnost unešenih podataka jer će u suprotnom izbaciti grešku. Također forma se zatvara i vraća u prethodni izbornik. Zadnja mogućnost je "Pregled informacija transportnih vozila" u kojoj se iz baze dohvaćaju sva vozila i u listi koju ispiše nalaze se podaci, koje prilikom klika na Pregled vozila možemo detaljno provjeriti unesene podatke. U početnoj formi klikom na "upravljanje opremom" te se dohvaćaju podaci o svoj opremi i otvara se forma s tri mogućnosti na izbor: "dodavanje opreme", "izmjena informacija opreme" i "pregled informacija opreme". Klikom na prvu mogućnost otvara se forma u koju se upisuju sve informacije o opremi. Ako unesene informacije nisu točne izlazi poruka greške i vraća se na ponovan upis informacija, a ako su sve informacije točne unose se u bazu te se forma zatvara. Izborom "izmjena informacija opreme" dohvaća se sva oprema koja je u bazi te se ispisuje u listu. Klikom na jednu od ponuđenih oprema imamo mogućnost promjene upisanih informacija. Ako su ispravno upisane informacije forma se zatvara te se vraća u prethodni prozor, ako su neispravne javlja se pogreška o krivom upisu informacija te se vraća na ponovan upis. I zadnja mogućnost koju imamo je pregled informacija opreme u kojoj se otvara forma s podacima iz baze i pokazuju se u listi. Informacije možemo detaljnije pregledati klikom na gumb i iskazuju se u konkretnim poljima. Zadnja opcija koju imamo u prvotnoj formi je "upravljanje dijelovima". Klikom na nju otvara se forma s mogućnostima: "dodavanje dijelova", "izmjena informacija dijelova" i "pregled dijelova". Odabirom prve aktivnosti otvara se forma u kojoj se nalaze polja za popunjavanje informacijama o dijelu koji se dodaje. Poruka o grešci javlja se ako neka informacija nije točno upisana te se vraća na ponovan upis, a ukoliko je sve točno forma se zatvara i vraća se u prethodni izbornik. Klikom na "izmjena informacija opreme" dohvaćaju se podaci iz baze, otvara se forma i pokazuje se lista sa svim dijelovima u bazi. Klikom na određeni dio u listi možemo ga izmijeniti klikom na gumb, te se sve informacije mogu ponovo upisati. Ispravno upisane informacije se spremaju i forma se zatvara, a kod pogrešno unesene informacije se pojavi poruka o grešci. Posljednja mogućnost je pregled informacija te se klikom na tu mogućnost dohvaćaju se podaci iz baze podataka te se prikazuju u listi u novoj formi s mogućnošću pregleda informacija iz liste pritiskom na gumb "pregledaj" gdje se detaljno prikažu informacije u poljima za prikaz.

<a href="https://user-images.githubusercontent.com/101209079/167304293-35cd7074-4ff0-4552-8528-0206f561ba02.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/images/DijagramAktivnostiResursiNovo.png">
</a>

_Dijagram aktivnosti Upravljanje resursima_

**Model podataka** 

U modelu podataka nalaze se podaci koji su proizašli iz ERA modela. Relacija "transportno vozilo" sadržava informacije koje se pohranjuju o tom vozilu što se ujedno može i vidjeti prilikom otvaranja forme "pregled informacija transportnih vozila". Kako svako vozilo ima određene dijelove i opremu koja se veže na njega napravili smo relaciju "dijelovi" također sa informacijama za taj dio koja je u vezi 1:M sa transportnim vozilom i isto tako postoji relacija "Vozilo na projektu" koja se sadrži IDVozila te podatke o Zaposleniku na projektu. Uz to promijenjena je "Oprema" koja se veže na "Zaposlenik" koji zatim odlazi u "ZaposleniciNaProjektu".

<a href="https://user-images.githubusercontent.com/101209079/167304419-9e1f26e1-e622-4c83-871c-20a69c557805.png" rel="nofollow">
<img src="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/images/ERA.png">
</a>

_ERA dijagram Upravljanje resursima_

**Dijagram klasa**

<a href="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/images/DijagramKlasaUpravljanjeResursima.vpd.png">![DijagramKlasaUpravljanjeResursima vpd](https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/images/DijagramKlasaUpravljanjeResursima.vpd.png)</a>


### 2.9.5 Dodatni zahtjevi i poslovna pravila:
* Samo administrator može upravljati resursima

### 2.9.6 Preduvjeti:
* Administrator mora biti prijavljen u aplikaciju kako bi imao mogućnost upravljanja resursima

### 2.9.7 Moguća rezultantna stanja
* Uspješno dodavanje transportnog vozila, zatvaranje forme i vraćanje u izbornik upravljanje transportnim vozilima
* Uspješno dodavanje opreme, zatvaranje forme i vraćanje u izbornik upravljanje opremom
* Uspješno dodavanje dijelova, zatvaranje forme i vraćanje u izbornik upravljanje dijelovima
* Poruka pogreške o pogrešno unesenim informacijama za transportno vozilo
* Poruka pogreške o pogrešno unesenim informacijama za opremu
* Poruka pogreške o pogrešno unesenim informacijama za dijelove

### 2.9.8 Podatkovni stup
_Transportno vozilo_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDVozila| int | ne |
| BrojSasije| string | ne |
| GodinaKupnje | DateTime | ne |
| TablicaVozila | string | ne |
| Kilometraza | string | ne |
| BrojPoliceOsiguranja | int | ne |
| MjesecTehnickogPregleda| int | ne |
| Naziv | string | ne |

_Oprema_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDOpreme | int | ne | 
| NazivOpreme | string | ne |
| DatumKupnje | DateTime | ne | 
| ZaduzeniZaposlenik | string | ne | 
| KolicinaOpreme | int | ne |

_Dijelovi_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDDijela | int | ne |
| IDVozila | int | ne |
| SerijskiBrojDijela | string | ne |
| KolicinaDijelova | int | ne |
| ImeDijela | string | ne |
| NazivDijela | string | ne |
| DatumKupnje | DateTime | ne |

_Zaposlenik_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| OIB | string | ne |
| Ime | string | ne |
| Prezime | string | ne |
| Datum | datetime | ne |

_Vozila na projektu_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDVozila | int | ne |
| ZaposleniciNaProjektuIDProjekta | int | ne |
| ZaposleniciNaProjektuOIB | string | ne |

_ZaposleniciNaProjektu_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDProjekta | int | ne |
| OIB | int | ne |

_Projekt_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDProjekta | int | ne |
| ImeProjekta | string | ne | 
| VoditeljRadilista | string | ne |

### 2.9.9 Poruke
* U slučaju unosa krivih informacija prilikom dodavanja resursa u polje javlja se poruka "Pogrešno unesen informacije!" 

_Dizajn forme Upravljanje resursima_

<a href="https://user-images.githubusercontent.com/101209079/167315393-5a3adfc1-8fa5-4643-b591-51e00eab9ebc.PNG">![Upravljanje resursima](https://user-images.githubusercontent.com/101209079/167315393-5a3adfc1-8fa5-4643-b591-51e00eab9ebc.PNG)</a>

_Forma upravljanje resursima_

<a href="https://user-images.githubusercontent.com/101209079/167314595-64a85d60-f60b-48ac-89bc-e26c215661e5.PNG">![Forma upravljanje vozilima](https://user-images.githubusercontent.com/101209079/167314595-64a85d60-f60b-48ac-89bc-e26c215661e5.PNG)</a>

_Forma upravljanje transportnim vozilima_

<a href="https://user-images.githubusercontent.com/101209079/167314712-40e61c32-89d3-4026-b8f9-3c6696324600.PNG">![Forma dodavanje vozila](https://user-images.githubusercontent.com/101209079/167314712-40e61c32-89d3-4026-b8f9-3c6696324600.PNG)
</a>
<a href="https://user-images.githubusercontent.com/101209079/167314730-b29550cc-0701-475c-b969-c8ad4fba8167.PNG">![Forma dodavanje vozila pogreška](https://user-images.githubusercontent.com/101209079/167314730-b29550cc-0701-475c-b969-c8ad4fba8167.PNG)
</a>

_Forma dodavanje transportnih vozila i pogreška_


<a href="https://user-images.githubusercontent.com/101209079/167314788-f9ddb755-9c80-46d6-9ac6-63bdab63a2a2.PNG">![Izmjena informacija vozila](https://user-images.githubusercontent.com/101209079/167314788-f9ddb755-9c80-46d6-9ac6-63bdab63a2a2.PNG)
</a>
<a href="https://user-images.githubusercontent.com/101209079/167314809-57d37d6a-75a3-4cdb-a976-0a21408a51d3.PNG">![Izmjena informacija vozila pogreška](https://user-images.githubusercontent.com/101209079/167314809-57d37d6a-75a3-4cdb-a976-0a21408a51d3.PNG)
</a>

_Forma izmjena informacija transportnih vozila i pogreška_

<a href="https://user-images.githubusercontent.com/101209079/167314985-12c3f664-3981-4a82-be5e-bfc96aeca3a9.PNG">![Pregled informacija transportnih vozila](https://user-images.githubusercontent.com/101209079/167314985-12c3f664-3981-4a82-be5e-bfc96aeca3a9.PNG)</a>

_Forma pregled informacija transportnih vozila_

<a href="https://user-images.githubusercontent.com/101209079/167315016-856eca61-3dc9-494c-a8b7-5bbef58be3ba.PNG">![Upravljanje opremom](https://user-images.githubusercontent.com/101209079/167315016-856eca61-3dc9-494c-a8b7-5bbef58be3ba.PNG)</a>

_Forma upravljanje opremom_

<a href="https://user-images.githubusercontent.com/101209079/167315055-c37c8934-61cd-4af0-b382-5aa837e68c7c.PNG">![Dodavanje opreme](https://user-images.githubusercontent.com/101209079/167315055-c37c8934-61cd-4af0-b382-5aa837e68c7c.PNG)</a>
<a href="https://user-images.githubusercontent.com/101209079/167315072-af41d991-4c63-484f-b2fb-3bd0ac152a21.PNG">![Dodavanje opreme pogreška](https://user-images.githubusercontent.com/101209079/167315072-af41d991-4c63-484f-b2fb-3bd0ac152a21.PNG)</a>

_Forma dodavanje opreme i pogreške_

<a href="https://user-images.githubusercontent.com/101209079/167315124-057e0ef0-a20a-4af4-9b7f-1267131f27f0.PNG">![Izmjena informacija](https://user-images.githubusercontent.com/101209079/167315124-057e0ef0-a20a-4af4-9b7f-1267131f27f0.PNG)</a>
<a href="https://user-images.githubusercontent.com/101209079/167315172-2c8dd90d-91a7-4896-8bba-7de2e50423a0.PNG">![Izmjena informacija opreme pogreška](https://user-images.githubusercontent.com/101209079/167315172-2c8dd90d-91a7-4896-8bba-7de2e50423a0.PNG)</a>

_Forma izmjena informacija opreme i pogreške_

<a href="https://user-images.githubusercontent.com/101209079/167315185-cfb80c22-00a4-45ae-9680-e95efb5a7192.PNG">![Pregled informacija opreme](https://user-images.githubusercontent.com/101209079/167315185-cfb80c22-00a4-45ae-9680-e95efb5a7192.PNG)</a>

_Forma pregled informacija opreme_

<a href="https://user-images.githubusercontent.com/101209079/167315218-16d80a93-8444-4cb6-8fa5-df0ce315a82e.PNG">![Upravljanje dijelovima](https://user-images.githubusercontent.com/101209079/167315218-16d80a93-8444-4cb6-8fa5-df0ce315a82e.PNG)</a>

_Forma upravljanje dijelovima_


<a href="https://user-images.githubusercontent.com/101209079/167315245-b58e4729-a8c5-4408-9e77-90a1151ae8fe.PNG">![Dodavanje dijelova](https://user-images.githubusercontent.com/101209079/167315245-b58e4729-a8c5-4408-9e77-90a1151ae8fe.PNG)</a>
<a href="https://user-images.githubusercontent.com/101209079/167315269-9fec44b7-e4c5-485c-8d87-a22152030575.PNG">![Dodavanje dijelova pogreška](https://user-images.githubusercontent.com/101209079/167315269-9fec44b7-e4c5-485c-8d87-a22152030575.PNG)
</a>

_Forma dodavanje dijelova i pogreške_

<a href="https://user-images.githubusercontent.com/101209079/167315288-7da7a363-429f-454b-941d-0bbddfa2d07e.PNG">![Izmjena informacija dijelova](https://user-images.githubusercontent.com/101209079/167315288-7da7a363-429f-454b-941d-0bbddfa2d07e.PNG)</a>
<a href="https://user-images.githubusercontent.com/101209079/167315308-256fb074-816f-4e63-80f4-a5f192aaed14.PNG">![Izmjena informacija dijelova pogreška](https://user-images.githubusercontent.com/101209079/167315308-256fb074-816f-4e63-80f4-a5f192aaed14.PNG)
</a>

_Forma izmjena informacija dijelova i pogreške_

<a href="https://user-images.githubusercontent.com/101209079/167315341-c2652363-3128-4043-8d69-bd1bdcda1828.PNG">![Pregled informacija dijelova](https://user-images.githubusercontent.com/101209079/167315341-c2652363-3128-4043-8d69-bd1bdcda1828.PNG)</a>

_Forma pregled informacija dijelova_

## 2.10 Detaljna specifikacija slučaja korištenja _Upravljanje projektima_ [Petar Lacković]
### 2.10.1 Naziv:
UC4. _Upravljanje projektima_
### 2.10.2 Opis:
Slučaj korištenja Upravljanje projektima sadrži funkcionalnosti aplikacije koje su vezane uz projekte i sastavne dijelove projekata te omogućuje Administratoru stvaranje novih projekata te modifikaciju postojećih. Ovaj slučaj korištenja koristi UpravljanjeVoditeljimaRadilišta te sadrži ekstenzije Logistika, Statistika, Evidencija rokova te Evidencija eksplozivnih sredstava.
### 2.10.3 Scenarij _Upravljanje projektima_
1. Administrator otvara formu "Upravljanje projektima" te odabire postojeći projekt za modifikaciju ili odabire stvoriti novi projekt.
2. Administrator otvara statistiku postojećih projekata. 
3. Nakon stvaranja novog projekta, Administrator dodaje projektu rezervacije za zaposlenike na projektu, evidentira rokove do kojih je potrebno predati dokumentaciju vezanu za projekt i evidentira eksplozivna sredstva pronađena u sklopu projekta.
### 2.10.4 Iznimke:
* a) Korisnik prilikom unosa projekta ne dodijeli ime projektu, prikazuje se greška o pogrešnom unosu
* b) Korisnik prilikom unosa eksplozivnog sredstva pronađenog u sklopu projekta ne unese oznaku sredstva ili težinu, prikazuje se greška o pogrešnom unosu 
* c) Korisnik prilikom unosa  roka za predaju dokumentacije vezane uz projekt ne unese naziv dokumentacije, prikazuje se greška o pogrešnom unosu 
* d) Korisnik prilikom unosa novog smještaja za rezervaciju ne unese ime smještaja, lokaciju ili cijenu noćenja, prikazuje se greška o pogrešnom unosu 
* e) Korisnik prilikom unosa rezervacije ne dodijeli zaposlenike rezervaciji, prikazuje se greška o pogrešnom unosu
 


<a href="https://github.com/foivz/pi22-dlunder-rkrajacic-dkusic-plackovic/blob/master/Documentation/Dijagram%20slu%C4%8Daja%20kori%C5%A1tenja%20Upravljanje%20projektima.jpg?raw=true">![Use Case Upravljanje projektima](https://user-images.githubusercontent.com/45945550/176066367-ce6d000e-eea1-4d53-8c15-256a643fab83.png)</a>

*Dijagram slučaja korištenja Upravljanje projektima*

**Dijagram aktivnosti**
Otvaranjem forme "Upravljanje projektima" aplikacija dohvaća listu projekata iz baze podataka te ju prikazuje korisniku. Korisnik može odlučiti kliknuti gumb "Dodaj projekt" ili odabrati neki od projekata iz liste te nakon odabira kliknuti neku od ponuđenih opcija ("Uredi projekt", "Izbriši projekt", "Logistika", "Evidencija rokova", "Evidencija eksplozivnih sredstava") ili može odabrati kliknuti gumb "Statistika". 

Klikom na gumb "Dodaj projekt" korisniku se otvara forma za dodavanje novog projekta na kojoj je potrebno unijeti podatke vezane uz novi projekt. Novo kreiranom projektu se dodijeljuje automatski generiran ID koji je inkrementalan te je potrebno odabrati voditelja radilišta za projekt odabirom jednog od ponuđenih zaposlenika. Nakon provjere unesenih podataka, projekt se dodaje u listu projekata te se forma zatvara. Ukoliko je korisnik nije unio sve potrebne podatke prikazuje se poruka greške te korisnik treba napraviti ispravak podataka. 

Klikom na gumb "Uredi projekt" korisniku se otvara forma slična onoj za dodavanje projekta samo što su već uneseni podaci učitani na pripadajuća mjesta. Korisnik može napraviti izmjenu podataka nakon koje se provjerava ispravnost podataka te se promjene odraze na bazu podataka. 
Odabirom projekta iz liste te klikom na gumb "Izbriši projekt", projekt se briše iz liste projekata dok se odabirom projekta i pritiskom na jedan od ponuđenih opcija "Logistika", "Evidencija rokova" ili "Evidencija eksplozivih sredstava" otvara se pripadajuća forma za odabranu aktivnost.


<a href="https://user-images.githubusercontent.com/45945550/167309351-b0d68c6f-7e82-4fc9-b945-cc29576cff05.png">![Dijagram aktivnosti _Upravljanje projektima_](https://user-images.githubusercontent.com/45945550/176068969-473b5990-bfc8-4828-bd0d-6880dc16473c.png)</a> 

Odabirom projekta te opcije "Evidencija rokova" otvara se forma za upravljanje rokovima dokumentacije za odabrani projekt. Prikazuje se lista rokova vezanih za dokumentaciju projekta te korisnik može odabrati jedan od ponuđenih rokova i izmjeniti ga ili izbrisati ili može unijeti novi rok u listu. 

<a href="https://user-images.githubusercontent.com/45945550/167309487-65e66f54-c87f-4956-bd77-f26db2c1c605.png">![Dijagram aktivnosti _Upravljanje rokovima_](https://user-images.githubusercontent.com/45945550/167309487-65e66f54-c87f-4956-bd77-f26db2c1c605.png)</a>

Odabirom projekta te opcije "Logistika" otvara se forma za upravljanje logistikom rezervacije smještaja za odabrani projekt. Prikazuje se lista već korištenih smještaja te korisnik može odabrati neki od smještaja iz liste te ga izmjeniti ili izbrisati. Može dodati novi smještaj u listu. Klikom na gumb "Odaberi smještaj" otvara se forma za izradu nove rezervacije za odabrani smještaj. Odabirom gumba "Rezervacije" otvara se nova forma sa listom postojećih rezervacija te korisnik može izmjeniti ili izbrisati rezervacije iz liste. 

<a href="https://user-images.githubusercontent.com/45945550/167309186-92406545-dfb1-4fe6-8687-7038ede0ce84.png">![Dijagram aktivnosti _Logistika_v2](https://user-images.githubusercontent.com/45945550/167309186-92406545-dfb1-4fe6-8687-7038ede0ce84.png)</a>

Odabirom projekta iz liste te opcije "Evidencija eksplozivnih sredstava" otvara se forma za upravljanje evidencijom eksplozivnih sredstava pronađenih prilikom izvođenja odabranog projekta. Korisnik može dodati novo pronađeno eksplozivno sredstvo ili izmjeniti ili obrisati postojeći unos eksplozivnih sredstava. 

Klikom na gumb "Statistika" otvara se forma vezana koja prikazuje statistiku vezanu za projekte iz prikazane liste. 

<a href="https://user-images.githubusercontent.com/45945550/167309248-ebe09479-19be-4550-856b-8b410dc431d8.png">![Dijagram aktivnosti _Statistika_](https://user-images.githubusercontent.com/45945550/167309248-ebe09479-19be-4550-856b-8b410dc431d8.png)</a>

**Model podataka** 

Model podataka temeljen je na ERA modelu baze podataka koju koristi aplikacija. Ovaj slučaj korištenja obuhvaća 10 relacijskih tablica. One sadrže potrebne informacije o entitetima kojima se upravlja te sadrži tablice koje povezuju te entitete (ZaposleniciNaProjektu, DokumentacijaProjekta, ZaposleniciURezervaciji).


<a href="https://user-images.githubusercontent.com/45945550/167309736-b364742b-fb63-43dc-af83-9db8c8fa81f6.png">![Model Podataka _Upravljanje projektima_v2](https://user-images.githubusercontent.com/45945550/176068857-a9c46843-80e4-48fc-a89c-19db35d8adea.png)(https://user-images.githubusercontent.com/45945550/167309736-b364742b-fb63-43dc-af83-9db8c8fa81f6.png)</a>

_ERA dijagram Upravljanje projektima_

**Dijagram klasa**

<a href="https://user-images.githubusercontent.com/45945550/167309632-3d01e426-9d36-486f-b6d9-0424dff6650c.png">![Dijagram klasa Upravljanje projektima v2](https://user-images.githubusercontent.com/45945550/176058410-f80e9623-583e-4269-b282-9a138d312a6a.png)</a>

*Dijagram klasa Upravljanje projektima*

### 2.10.5 Dodatni zahtjevi i poslovna pravila:
* Samo administrator može upravljati projektima
* Svaki projekt mora imati postavljenog voditelja radilišta pri kreiranju

### 2.10.6 Preduvjeti:
* Administrator mora biti prijavljen u aplikaciju kako bi imao mogućnost upravljanja projektima

### 2.10.7 Moguća rezultantna stanja
* Uspješno dodavanje novog projekta, zatvaranje forme i vraćanje u izbornik upravljanja projektima
* Uspješno dodavanje eksplozivnog sredstva, zatvaranje forme i vraćanje u izbornik upravljanje eks. sredstvima
* Uspješno dodavanje smještaja, zatvaranje forme i vraćanje u izbornik logistike
* Uspješno dodavanje rezervacije, zatvaranje forme i vraćanje u izbornik logistike
* Uspješno dodavanje roka, zatvaranje forme i vraćanje u izbornik upravljanja rokovima
* Uspješna izmjena podataka o projektu
* Uspješno brisanje odabranog projekta
* Poruka pogreške o pogrešno unesenim informacijama za projekt
* Poruka pogreške o pogrešno unesenim informacijama za eks. sredstvo
* Poruka pogreške o pogrešno unesenim informacijama za smještaj
* Poruka pogreške o pogrešno unesenim informacijama za rezervaciju

### 2.10.8 Podatkovni stup
_Projekt_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDprojekta| int | ne |
| Naziv| string | ne |
| VoditeljRadilišta | string | da |

_Dokumentacija_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDDokumentacija| int | ne |
| Naziv| string | ne |
| Rok | DateTime | ne |
| Status | string | ne |

_Eksploziv_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDEksploziv| int | ne |
| Oznaka| string | ne |
| Status | string | ne |
| Vrsta | string | ne |
| Tezina | string | ne |
| IDProjekta | int | ne |

_Zaposlenik_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| Oib | string| ne |
| Ime | string | ne |
| Prezime | string | ne |
| Datum | DateTime | ne |
| Projekt | int | da |

_Rezervacija_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDRezervacija | int | ne |
| IDSmjestaj | int | ne |
| DatumOd | Datetime | ne |
| DatumDo | Datetime | ne |

_Smjestaj_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDSmjestaj | int | ne |
| Naziv | string | ne |
| Lokacija | string | ne |
| CijenaPoOsobi | double | ne |
| OznakaValute | string | ne |

_Valuta_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| OznakaValute | string | ne |
| NazivValute | string | ne |
| Tecaj | double | ne |

_DokumentacijaProjekta_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDDokumentacija | int | ne |
| IDProjekta | int | ne |

_ZaposleniciURezervaciji_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDRezervacija | int | ne |
| Oib | int | ne |

_ZaposleniciNaProjektu_
| Atribut | Tip podataka | Smije biti null?|
| ----------- | ----------- | ----------- |
| IDProjekta | int | ne |
| Oib | string | ne |

### 2.10.9 Poruke
* U slučaju unosa krivih informacija prilikom dodavanja resursa u polje javlja se poruka "Pogrešno unesene informacije!" 


<a href="https://user-images.githubusercontent.com/45945550/167316645-97732ad8-dbdd-4d26-aff2-305fbee37635.png">![FormDodajNovoEksplozivnoSredstvo_skica](https://user-images.githubusercontent.com/45945550/167316645-97732ad8-dbdd-4d26-aff2-305fbee37635.png)</a>

_Skica forme dodavanje novog eks. sredstva_

<a href="https://user-images.githubusercontent.com/45945550/167316663-295a23eb-f13d-4ec9-9cc5-9bcc11b53353.png">![FormDodajProjekt_skica](https://user-images.githubusercontent.com/45945550/167316663-295a23eb-f13d-4ec9-9cc5-9bcc11b53353.png)</a>

_Skica forme dodavanje novog projekta_


<a href="https://user-images.githubusercontent.com/45945550/167316681-60205ff1-2ac3-45c3-b596-fc675197a225.png">![FormDodajRok_skica](https://user-images.githubusercontent.com/45945550/167316681-60205ff1-2ac3-45c3-b596-fc675197a225.png)</a>

_Skica forme dodavanje novog roka_

<a href="https://user-images.githubusercontent.com/45945550/167316707-dee7371f-d1d4-486f-af2f-674c906e9549.png">![FormDodajSmjesta_skica](https://user-images.githubusercontent.com/45945550/167316707-dee7371f-d1d4-486f-af2f-674c906e9549.png)</a>

_Skica forme dodavanje novog smještaja_




<a href="https://user-images.githubusercontent.com/45945550/167316733-1f5ef0e7-f29b-4339-8330-1d91e5d931ac.png">![FormEvidencijaEksplozivnihSredstava_skica](https://user-images.githubusercontent.com/45945550/167316733-1f5ef0e7-f29b-4339-8330-1d91e5d931ac.png)</a>

_Skica forme evidencije eks. sredstava_



<a href="https://user-images.githubusercontent.com/45945550/167316745-436fae08-ce17-46c0-a912-4af6d754c02a.png">![FormLogistika_skica](https://user-images.githubusercontent.com/45945550/167316745-436fae08-ce17-46c0-a912-4af6d754c02a.png)</a>

_Skica forme logistika_



<a href="https://user-images.githubusercontent.com/45945550/167316769-4e31046f-ac41-458e-bbcb-19cc2e21d0b0.png">![FormRezervacija_skica](https://user-images.githubusercontent.com/45945550/167316769-4e31046f-ac41-458e-bbcb-19cc2e21d0b0.png)</a>

_Skica forme rezervacija_


<a href="https://user-images.githubusercontent.com/45945550/167316790-c11d87a7-236a-4ca2-aeb4-22ba07f0212a.png">![FormStatistika_skica](https://user-images.githubusercontent.com/45945550/167316790-c11d87a7-236a-4ca2-aeb4-22ba07f0212a.png)</a>

_Skica forme statistika_


<a href="https://user-images.githubusercontent.com/45945550/167316802-2928d266-a2b0-459c-a7a7-bc797c8a0792.png">![FormUpravljanjeProjektima_skica](https://user-images.githubusercontent.com/45945550/167316802-2928d266-a2b0-459c-a7a7-bc797c8a0792.png)</a>

_Skica forme upravljanje projektima_


<a href="https://user-images.githubusercontent.com/45945550/167316823-febc6005-861d-4d1d-afeb-c2712050b0fc.png">![FormUpravljanjeRokovima_skica](https://user-images.githubusercontent.com/45945550/167316823-febc6005-861d-4d1d-afeb-c2712050b0fc.png)</a>

_Skica forme upravljanje rokovima_


<a href="https://user-images.githubusercontent.com/45945550/167316846-2a3e1978-aba9-45d7-9397-7c2875213a65.png">![RezervacijeForm_skica](https://user-images.githubusercontent.com/45945550/167316846-2a3e1978-aba9-45d7-9397-7c2875213a65.png)</a>

_Skica forme rezervacije_


<a href="https://user-images.githubusercontent.com/45945550/167310010-32918f21-3903-4fb4-ba50-53a01b5fd88d.png">![Skica statisticke tablice](https://user-images.githubusercontent.com/45945550/167310010-32918f21-3903-4fb4-ba50-53a01b5fd88d.png)</a>

_Skica statističke tablice_

## 2.11 Podaci za prijavu u aplikaciju

| ID | KorisnickoIme | Lozinka | Ime | Prezime |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| 1 | TheLjunder | Master123 | Domagoj | Lunder |
| 2 | Rudi | 123456 | Rudolf | Krajacic |
| 3 | ropster | lozinka123 | Petar | Lackovic |
| 4 | mmijac | mmijac | Marko | Mijac |