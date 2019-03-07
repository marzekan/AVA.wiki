## 1. Sadržaj  

[1. Sadržaj](#1.-sadržaj)  
[2. Specifikacija korisničkih zahtjeva](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#specifikacija-korisni%C4%8Ckih-zahtjeva)  
[2.1 Osnovne funkcionalnosti aplikacije za administratora](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#21-osnovne-funkcionalnosti-aplikacije-za-administratora)  
[2.2 Osnovne funkcionalnosti aplikacije za glasača](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#22-osnovne-funkcionalnosti-aplikacije-za-glasa%C4%8Da)  
[3. Definiranje projektnog tima](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#3-definiranje-projektnog-tima)  
[3.1 Član_tima1](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#31-filip-%C5%A0kledar)  
[3.2 Član_tima2](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#32-marko-zekan)  
[3.3 Član_tima3](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#33-benjamin-%C5%BDitnjak)  
[4. Ciljani korisnici](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#4-ciljani-korisnici)  
[5. Odabir tehnologije i metodike razvoja](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#5-odabir-tehnologije-i-metodike-razvoja)  
[5.1 SRS Minimalni tehnički zahtjevi](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#51-srs-minimalni-tehni%C4%8Dki-zahtjevi-)  
[6. Proračun i budžet projekta](https://github.com/foivz/r18007/wiki/Projektna-dokumentacija#6-prora%C4%8Cun-i-bud%C5%BDet-projekta)

## 2. SPECIFIKACIJA KORISNIČKIH ZAHTJEVA
Potrebno je razviti aplikaciju koja će omogućiti alternativno glasanje. Ova desktop aplikacija zamišljena je tako da omogućuje glasaču glasanje o raznim događajima. Kada čuju riječ glasanje većina ljudi pomisli na parlamentarne izbore ili nešto u političkoj sferi. APAG nije aplikacija samo za takvo glasanje. Aplikacija ima dvije vrste korisnika, a to su administrator i glasač. Prije nego što se glasač može prijaviti u aplikaciju, administrator ga treba dodati u bazu podataka i dodijeliti mu podatke za prijavu. Podaci za prijavu ovisi o tipu glasanja, te ih podešava sam administrator kojemu je ta funkcija dodijeljena. Administrator također dodaje kandidate/opcije za koje će glasanje biti omogućeno, vrijeme trajanja glasanja, datum glasanja. Kada  administrator završi sa dodavanjem opcija, postavki i glasača, glasač se može prijaviti u aplikaciju. Kako što možemo vidjeti na Skica 1. 
![Skica 1.](https://github.com/marzekan/AVA/blob/master/images/prva.png)
**Skica 1.**

glasač se prijavljuje u aplikaciju, te na prvoj stranici vidi pravila glasanja i objašnjenje sustava. Kada glasač potvrdi da je pročitao i razumio navedeno, odlazi na sljedeću formu u kojoj se glasač vidi trenutnu izlaznost, te ponuđene kandidate/opcije. Potom odlazi na formu gdje se izvršava samo glasanje te je on izvršio svoju dužnost i završio sa svojim djelom posla.
![Skica 2.](https://github.com/marzekan/AVA/blob/master/images/druga.png)
**Skica 2.**

Na Skica 2. vidljivo je kako funkcionira administratorski način rada. Glavni izbornik administratora razlikuje se od glasačevoga, jer on mora biti u mogućnosti dodati glasača, kandidata i postaviti postavke glasanja. Administrator klikom na dodavanje kandidata dodaje ime, prezime, i slično. Dodadavanje korsinika(glasača) sličan je proces kao i proces dodavanja kandidata. Naposljetku, postavlja postavke glasanja,kao što su vrijeme i datum, te informacije sa kojima će se glasač prijaviti za izbore.
![Skica 3.](https://github.com/marzekan/AVA/blob/master/images/treca.png)
**Skica 3.**

Na Skica 3. prikazana je forma za prikaz statistike, koja omogućuje uvid u statistike za određeno glasanje.
### 2.1 Osnovne funkcionalnosti aplikacije za administratora: 
•	mogućnost prijave u aplikaciju putem dobivenih podataka od održavatelja softwarea

•	dodavanje glasača

•	dodavanje kandidata/opcija

•	uređivanje postavka glasanja 

•	pregled statistika, uključujući trenutno stanje na glasanju (vodeći kandidat/opcija) 

###  2.2 Osnovne funkcionalnosti aplikacije za glasača:
•	mogućnost prijave u aplikaciju putem dobivenih podataka od administratora

•	upoznavanje sa samim sustavom i načinom glasanja

•	pregled kandidata/opcija

•	prikaz određenih statističkih podataka

•	glasanje za željnoga kandidata/opciju

Aplikacija će podatke spremati i dohvaćati iz jedne centralizirane baze koja će biti pohranjena na serveru.  

## 3. DEFINIRANJE PROJEKTNOG TIMA  
Za uspješni projektni zadatak, ključan je kvalitetan i marljiv tim ljudi koji će zajedno rješavati probleme. Nakon prvog sastanka trojice kolega, a to su redom Filip Škledar, Marko Zekan i Benjamin Žitnjak odlučeno je kako tim ne posjeduje vođu, već da ćemo zajedničkim planiranjem i dogovaranjem uspješno raspodijeliti poslove. Dogovorene su i raspodijeljene zadaće između članove, te definirane funkcionalnosti koje svaki član tima treba izvršavati. 
### ULOGE I AKTIVNOSTI ČLANOVA
### 3.1 Član_tima1
•	Izrada administratorskog sučelja 

-ova funkcionalnost omogućuje administratoru
dodavanje kandidata za koje će se glasati (u bazu podataka).

-unos glasača 

-administratorske postavke (vrijeme glasanja ,blokiranje glasača
  ukoliko dođe do problema).

•	Provjera valjanosti glasova

-provjera točnog identiteta glasača, sprječavanje duplog glasanja

### 3.2 Član_tima2

•	Izrada prijave 
-omogućuje glasaču/administratoru prijavu u software, provjera korisničkih podataka potrebnih za prijavu

•	Izrada algoritma za biranje pobjednika

-kao što je vidljivo iz dijagrama Biranje pobjednika, potrebno je izraditi algoritam koji radi sve navedeno, što znači umjesto davanja svog glasa jednom kandidatu, glasač bira (npr.) 3 kandidata te im pridijeljuje brojke 1., 2., i 3. (broj 1. je za koga želi glasati, zatim drugi izbor, te treći izbor) ovisno o osobnim preferencijama.

### 3.3 Član_tima3
•	 Funkcionalnosti korisničkog sučelja

-pregled popisa kandidata, pravila glasanja, prikaz trenutne izlaznosti,
      te prikaz pobjednika

-glasanje – forma na kojoj će korisnik moći odraditi glasanje.

•	Prikaz statističkih podataka o izborima

-prikupljanje podataka o određenim izborima iz baze te izrada grafova i
	dijagrama za prikaz statističkih podataka o izborima

## 4. CILJANI KORISNICI

Aplikacija je osmišljena i funkcionlna za sva glasanja. Moguće ju je koristiti kao službenu aplikaciju za glasanje na primjer na parlamentarnim izborima, izborima za članove uprave i slično.

## 5. ODABIR TEHNOLOGIJE I METODIKE RAZVOJA

U fazi projektiranja koristiti ćemo Visual Paradigm 15.0 u kojemu ćemo izrađivati dijagrame, te MS Project za izradu projektnog plana. Za izradu aplikacije koristiti će se Microsoft Visual Studio 2015/2017 razvojno okruženje. Za implementiranje ERA modela i izradu baze koristiti ćemo MS SQL, a projektna dokumentacija biti će praćena u MS Wordu. Svaki napredak u razvoju aplikacije će biti update-an na GitHub-u na privatni repozitorij. Statistika će se izrađivati putem Google Analytics.
Metodika razvoja koju ćemo korisiti je vodopadni (waterfall) model razvoja IS-a. To je klasični model razvoja IS-a jer se provodi slijedno napredovanje iz faze u fazu projekta IS, gdje nisu dozvoljene naknadne promjene rezultata prethodnih faza.  

Projekt će biti provođen Vodopadnom metodikom razvoja definiranom na sljedeći način:

* Definiranje zahtjeva

* Dizajn sustava

* Implementacija

* Testiranje

* Primjena i održavanje

Definiranje zahtjeva prva je faza projekta u kojoj nastaje slika o potrebama korisnika koje informacijski sustav mora ispuniti. Definirani zahtjevi su prikazani i detaljno opisani u Korisničkim zahtjevima. U fazi Dizajn sustava na temelju opisanih zahtjeva iz prethodne faze biti će izrađeni prikazi arhitekture sustava, strukture sustava, dijagrami podataka, dijagrami klasa i dijagrami aktivnosti. U ovoj fazi definiramo dijelove sustava, njihove međusobne veze i veze sa okolinom, gledano kroz potrebe prema software-u i hardware-u. Implementacija je faza koja se svodi na stvaranje proizvoda na temelju dizajna iz prošle faze. U Testiranju ćemo pratiti rad sustava za slučajeve korištenja, kako bi se eliminirale eventualne pogreške. Primjena i održavanje je faza u kojoj je sustav za prodaju potencijalnom kupcu. Cilj nam je stvoriti sustav koji je jasan i jednostavan za korištenje, čije funkcionalnosti doprinose radu poslovnog sustava koji on podržava, te koji ima jasnu svrhu primjene. Održavanje software-a vršiti ćemo zbog zahtjeva korisnika da se program prilagodi njihovoj radnoj okolini. Nakon prve verzije software-a ostaje mjesta za rad na nadogradnjama koje bi ubrzale njegov rad ili proširile funkcionalnost.

**Terminski plan i zaduženja**
picture_removed

**Gantogram**
picture_removed





### 5.1 SRS Minimalni tehnički zahtjevi : 
•	Windows XP, Vista,  7, 8, 8.1, 10

•	min. 1 gb RAM

•	min 1 GB interne memorije dostupno

•	preporučljivo: najmanje 2 GHz 32-bitni procesor



## 6. PRORAČUN I BUDŽET PROJEKTA

Trajanje projekta je od 26.2.2018. do 21.6.2018. godine, za to vrijeme svi članovi tima raditi će podjednako na projektu, a njihova satnica iznosi 1000 kn/h. Drugim riječima trajanje projekta je 103 dana, za vrijeme kojih će svi članovi tima raditi u prosjeku 1h dnevno na projektu.
Osim radnih sati članova u cijenu projekta ulazi i cijena opreme koja je korištena. Oprema na ovom projektu su bila 3 prijenosna računala u zajedničkom iznosu od 30.000,00 HRK.
Slijedi prikaz navedenih iznosa.
Marko Zekan:
103 dana * 1h dnevno 1000 kn/h = 103.000,00 HRK
Filip Škledar
103 dana * 1h dnevno * 1000 kn/h = 103.000,00 HRK
Benjamin Žitnjak
103 dana * 1h dnevno * 1000 kn/h = 103.000,00 HRK

Oprema:

3 * prijenosno računalo = 30.000,00 HRK

Ukupno:

3*103.000,00 + 30.000,00 = 339.000,00 HRK

Projekt nije financijski ograničen, ali završava 21. Lipnja 2018. godine bez mogućnosti produljenja roka.

**PONUDA NARUČITELJU**  

Kroz dosadašnju projektnu dokumentaciju jasno je vidljivo koji su ciljevi i zamisli samog projekta.  

picture_removed
