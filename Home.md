## Informacije o projektu
ReBIL što je skraćeno od "Razminiranje brzo i lako" je projekt kojem je cilj pojednostavniti upravljanje privatnim poduzećem koje se bavi humanitarnim razminiranjem, prema čijim potrebama je modelirana aplikacija.

**Članovi tima:**
* Domagoj Lunder
* Rudolf Krajačić
* Davor Kušić
* Petar Lacković

**Mentor : Marko Mijač**

***
## Opis aplikacijske domene
Naglasak u aplikaciji je stavljen na upravljanje radnim aspektima poduzeća, trenutno je za pregled: 
* statusa zaposlenika i njihovih učinaka
* lokacije i stanja zaduženih vozila poduzeća te trajanje polica osiguranja
* trenutno aktivnih projekata i već odrađenih
* smještaja i troškova
* statusa strojeva i njihovih dijelova

potrebno tražiti informacije od uključenih zaposlenika u proces te pretraživati registre s dokumentacijom projekata kako bi se našli podaci o zaposleniku, projektu ili vozilu jer ne postoji univerzalna digitalna lokacija u kojoj se podaci bilježe pa je stoga puno teže pratiti rokove i aktivnosti u menadžmentu s kasnijim datumima. Kod dogovaranja i organizacije logistike, menadžment poduzeća i odgovorna osoba za organizaciju logistike moraju iskomunicirati svoje informacije i konzultirati se više puta te naknadno prilagođavati planove sukladno kapacitetima i troškovima što utječe na razmještaj zaposlenika, odabir projekata i dodijelu opreme.
***
## Funkcionalnosti aplikacije
U aplikaciji se prema funkcionalnosti može izdvojiti nekoliko cjelina:
* Upravljanje zaposlenicima, vozilima, dijelovima i opremom
* Upravljanje projektima i logistika
* Upravljanje pronađenim sredstvima
* Statistika i dokumentacija
***
### Upravljanje zaposlenicima, vozilima, dijelovima i opremom
Administrator ima opciju pregledavati informacije o zaposlenicima te ih dodjeljivati u projekte. Može također vidjeti i vozila koja poduzeće posjeduje te dijelove koji su potrebni za strojeve, također ima mogućnost dodjeljivanja opreme zaposlenicima.

### Upravljanje projektima i logistika
Ova funkcionalnost omogućava administratoru da vidi sve projekte na kojima je poduzeće radilo ili trenutno radi i da planira logistički aspekt obavljanja projekata, to jest, odabir smještaja za zaposlenike.

### Upravljanje pronađenim sredstvima
Eksplozivna sredstva koja su rezultat obrađenih površina na projektu je potrebno evidentirati odnosno kategorizirati i kvantificirati. Administratoru je ponuđeno da odabire jednu od nekoliko tipova eksploziva koji se mogu pronaći na projektu.

### Statistika i dokumentacija
Za obavljanje poslova tj. dogovaranja projekata potrebno je predati traženu dokumentaciju pa ova funkcionalnost omogućava pregled statusa izrađene projektne dokumentacije te nudi neke statističke podatke na temelju informacija o obrađenim projektima.

## Korištene tehnologije
* C# (.NET Framework)
* MySQL
* Microsoft Office Word
* MySQL Workbench 6.3 CE
* Microsoft Project