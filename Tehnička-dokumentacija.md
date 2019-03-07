##  1. Sadržaj  
[1. Sadržaj](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#1-sadr%C5%BEaj)  
[2. Uvod](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#2-uvod)  
[3. Arhitektura sustava ](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#3-arhitektura-sustava)  
[3.1 Aplikacija](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#31-aplikacija)  
[3.2 Rad s podacima (Baza podataka)](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#32-rad-s-podacima-baza-podataka)  
[3.3 Logika odabira pobjednika](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#33-logika-odabira-pobjednika)  
[3.4 Google Analytics API](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#34-google-analytics-api)  
[4. Use Case specifikacija](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#4-use-case-specifikacija)  
[5. Korišteni alati](https://github.com/foivz/r18007/wiki/Tehni%C4%8Dka-dokumentacija#5-kori%C5%A1teni-alati)
## 2. Uvod  
Ovaj dokument opisuje arhitekturu i dizajn sustava APAG (Aplikacija za Alternativno Glasanje) koju razvija Tim<AVA> za GONG (http://www.gong.hr/hr/). Svrha detaljnog opisa sustava je približiti unutarnju logiku i rad komponenti svim bitnim sudionicima koji će u nekom trenutku sudjelovati u održavanju, donošenju odluka, daljnjem razvoju ili samom korištenju aplikacije. APAG sustav je osmišljen kao potpora procesu glasanja, kako formalnih tako i neformalnih. Ovaj dokument će detaljno prikazati i objasniti sve bitne komponente, njihove uloge i plan implementacije APAG sustava, koji je detaljno opisan i objašnjen u [Projektnoj dokumentaciji](https://github.com/marzekan/AVA/wiki/Projektna-dokumentacija#2-specifikacija-korisniČkih-zahtjeva).  

Cilj dizajna sustava je minimizirati kompleksnost i olakšati implementaciju razvojnom timu. Za prikaz dizajna sustava korišteni su dijagrami klasa, aktivnosti, slijeda i slučajeva korištenja prema UML 2.0 specifikaciji, te ER dijagram podataka za prikaz međudjelovanja podataka u pripadnoj bazi podataka.  

## 3. Arhitektura sustava  
Specifikacija zahtjeva za koje APAG nudi rješenje nalazi se u Projektnoj dokumentaciji (na linku: link). Tamo  se nalazi skica koja pokazuje mogućnosti koje sustav nudi. Unutarnja logika i dizajn komponenata koje omogućuju takav rad bit će prikazati od visoke razine apstrakcije prema nižoj. Sada slijedi prikaz glavnih funkcionalnih komponenti sustava. Opis arhitekture i dizajna prvo ćemo u grubo prikazati dijagramom arhitekture visoke apstrakcije (eng._High-Level Design_).  

![High-Level Dizajn](https://github.com/marzekan/AVA/blob/master/images/APAG%20High-Level%20dizajn.png)  

Sustav možemo podijeliti na 4 glavne komponente. To su:  
* **Aplikacija** – odnosi se na unutarnju logiku aplikacije i korisničko sučelje. Implementira sve klase za administratorski i glasački način rada, predstavlja centralni dio sustava koji je povezan sa svim ostalim komponentama.  

* **Baza podataka** – predstavlja centralni repozitorij za pohranu podataka o korisnicima i glasanjima.  

* **Logika odabira pobjednika** – odnosi se na komponentu u kojoj se nalazi algoritam za biranje pobjednika prema principu alternativnog glasanja.  

* **Google Analytics API** – je Google-ov API za prikaz statističkih podataka. Ovoj komponenti će biti proslijeđeni podaci o glasanju, te će nakon obrade biti prikazani u aplikaciji.  

### 3.1 Aplikacija  

Ranije je rečeno kako komponenta Aplikacija implementira sve klase potrebne za rad aplikacije. Na sljedećoj slici nalazi se dijagram klasa na kojem su vidljive sve klase, te svojstva i metode koje one sadrže.  

![Dijagram klasa - APAG](https://github.com/marzekan/AVA/blob/master/images/APAG%20dijagram%20klasa%20-%20finalno.PNG)

Radi bolje preglednosti na sljedećem linku nalazi se dijagram klasa u [PDF obliku](https://github.com/foivz/r18007/blob/master/images/Dijagram%20klasa.pdf).  Klasa za koju bi se moglo reći da je centralna klasa sustava je klasa „Glasanje“. Ona sadrži sve atribute o jednom glasanju kao i metodu u kojoj će biti implementiran algoritam za odlučivanje pobjednika iz komponente „Logika odabira pobjednika“. Instance klase „Glasanje“ nastaju u klasi „FrmGlavniIzbornik_Admin“, gdje će se moći  vidjeti i sve ostale instance te klase.  

Sljedeća izrazito bitna klasa za rad aplikacije je „FrmGlavniIzbornik_Admin“. Ova klasa predstavlja Windows Formu koja je glavni izbornik administratora nekog glasanja. U njoj će biti implementirane metode za kreiranje novih „Glasanje“-a, prikaz svih glasanja u tijeku, te služi kao centralna forma za ostale administratorske postavke, kao što su:  

* **Dodavanje glasača** (FrmDodavanjeGlasaca) – Windows Forma na kojoj administrator kreira instance klase „Glasac“ za određeno glasanje. Klasa posjeduje metodu za dodavanje novo-kreiranog glasača u listu glasača u klasi „Glasanje“.  

* **Dodavanje kandidata** (FrmDodavanjeKandidata) – Windows Forma na kojoj administrator kreira instance klase „Kandidat“ za određeno glasanje. Klasa posjeduje metodu za dodavanje novo-kreiranog kandidata u listu kandidata u klasi „Glasanje“.  

* **Postavke glasanja** (FrmPostavkeGlasanja) – Windows Forma na kojoj administrator može postavljati/mijenjati razne postavke i informacije oko određenog glasanja. Klasa „FrmLogin“ je direktno ovisna o ovoj klasi zato što postavke koje se ovdje označe direktno utječu na podatke s kojima će se glasači prijavljivati u aplikaciju.  

Do sada smo vidjeli uglavnom samo klase koje implementiraju administratorske funkcionalnosti. Glavna klasa glasačke strane aplikacije je „FrmGlasanje“, Windows Forma na kojoj će glasači dat svoje glasove. Ova klasa implementira metodu za dodavanja izbora svakog glasača u listu, svaka instanca klase „Glasac“ sadrži listu odabira tog glasača.  

Klasa „FrmStatistike“ je jedina Windows Forma koju mogu vidjeti i administrator i glasač. Ova klasa će služiti kao posrednik između klase „Glasanje“ i komponente „Google Analytics API“, te će ovdje biti prikazani grafovi i dijagrami sa podacima o glasanju.  

### 3.2 Rad s podacima (Baza podataka)  

Podaci koje koristi aplikacija su spremljeni na serveru, ali su sinkronizirani lokalno tako da se mogu vršiti promjene nad njima. Baza podataka APAG sustava je relacijska baza podataka, te će biti realizirana koristeći MS SQL Server. Rad s podacima prikazan je dijagramom podataka na sljedećoj slici.  

![ER dijagram](https://github.com/marzekan/AVA/blob/master/images/APAG%20ERa%20-%20finalno.PNG)

Baza podataka APAG sadrži 6 entiteta. Svi entiteti sadrže primarne ključeve tipa integer, a njihova imena su određena na način da se ispred imena entiteta doda prefiks „ID“. Većina entiteta u bazi podataka ima svoj duplikat u samoj aplikaciji u obliku klase. Jedini entitet koji nema svoj duplikat u aplikaciji je entitet „Glas“ koji služi kao kontrolni entitet za praćenje vremena davanja glasova za određenog kandidata na određenom glasanju.  

Podaci u bazi podataka biti će kreirani i ažurirani prema akcijama podnesenim u Windows Formama definiranim u skici i dijagramu klasa.  

### 3.3 Logika odabira pobjednika  

Ranije je objašnjeno da će APAG aplikacija koristiti sustav za dobivanje pobjednika pod nazivom „Alternatie Vote“ sustav. Ova komponenta je izdvojena od ostatka aplikacije te će se u njoj definirati algoritam za dobivanje pobjednika na pojedinom glasanju. Algoritam je nešto kompleksniji od „običnog“ načina odlučivanja pobjednika na glasanjima, stoga će biti prikazan dijagramom aktivnosti na sljedećoj slici.  

![Logika odabira pobjednika - dijagram aktivnosti](https://github.com/marzekan/AVA/blob/master/images/APAG%20-%20odluka%20pobjednika%20dij.%20aktivnosti%20-%20finalno.PNG)

Algoritam za odlučivanje pobjednika je podijeljen na niz dobro definiranih koraka. Metoda koja će implementirati ovaj algoritam biti će oblika `OdabirPobjednika(List<Glasac> listaGlasaca)` s povratnim tipom `string`. 
Prvi korak - učitavanje liste glasača te prebrojavanje njenih članova. Ukupan broj članova liste je maksimalan broj mogućih dobivenih glasova na nekom glasanju. 

Drugi korak - pretraživanje liste glasača. Svaki objekt „Glasac“ sadrži listu tipa „`List<Kandidat> listaOdabranihKandidata` koja je fiksne veličine = 3, te u njoj glasač redom unese svoja 3 izbora na tom glasanju (kandidati se u listu unose tako da se 1. izbor unese na prvo mjesto s indeksom 0 i tako dalje). 
Lista glasača se pretražuje na način da se iz svake liste odabranih kandidata iz svih objekata „Glasac“ uzme njihov 1. izbor (element s indeksom 0) te se unese u neku pomoćnu listu (pomocnaLista1). Tu pomoćnu listu sada treba grupirati prema imenima kandidata, te ju sortirati. 

Treći korak - Broj glasova prvog kandidata iz pomoćne liste treba podijeliti sa ukupnim brojem mogućih glasova, te ako je broj veći ili jednak 50% tada je taj kandidat pobjednik, a ako je manji tada se glasanje nastavlja.

Četvrti korak – u pomoćnoj listi traži se kandidat s najmanjim brojem glasova (zadnji element liste). Treba pretražit listu glasača i pronaći koji su glasači tog kandidata izabrani kao 1. izbor, zatim pronaći 2. izbor tih glasača i sve 2. Izbore tih glasača treba unijeti u neku drugu pomoćnu listu (pomocnaLista2). U slučaju da je 2. izbor nekih od tih glasača kandidat koji je već izbačen iz prve pomoćne liste tada se u drugu pomoćnu listu upisuje 3. izbor tih glasača. Dugu pomoćnu listu (pomocnaLista2) treba grupirati prema imenima kandidata, sortirani, te pronaći onog s najviše glasova. Sada tom kandidatu ali u prvoj pomoćnoj listi treba pridodati glasove onog kandidata s najmanjim brojem glasova iz prve pomoćne liste, te kandidata s najmanjim brojem glasova u prvoj listi izbrisati iz liste. Na kraju, izbrisati sve elemente druge pomoćne liste.

Ovo je kraj prve iteracije algoritma, sada se ponavljaju svi koraci od Drugog koraka počevši s tim da se prva pomoćna lista nanovo sortira. Ovi postupci se vrše sve dok jedan kandidat nema više od 50% glasova ili dok ne ostane samo jedan kandidat. Metoda vraća ime i prezime pobjednika.



### 3.4 Google Analytics API  

Jedna od bitnih funkcionalnosti APAG sustava je prikaz statističkih podataka o glasanju. Ova funkcionalnost biti će realizirana putem Google Analytics API-a. Dizajn dohvaćanja, interpretiranja i prikaza podataka prikazan je dijagramom slijeda na sljedećoj slici.  

![APAG - dijagram prikaza statističkih podataka](https://github.com/marzekan/AVA/blob/master/images/APAG%20-%20Dijagram_slijeda_prikaza_statistike.PNG)

## 4. Use Case specifikacija  

Radi boljeg shvaćanja rada sustava slijedi specifikacija slučajeva korištenja. Na sljedećoj slici nalazi se dijagram slučajeva korištenja koji zornije prikazuje samu specifikaciju.  

![APAG - Use Case dijagram](https://github.com/marzekan/AVA/blob/master/images/APAG%20-%20Use%20Case_preview.png)  

Naziv sustava kojeg promatramo je APAG aplikacija. Sustav prepoznaje 2 tipa actora, tip „Administrator“ i tip „Glasač“, jednim nazivom ove tipove generaliziramo u tip „Korisnik“. Centralni slučaj korištenja za cijeli sustav je slučaj „Korištenje aplikacije“, oba tipa korisnika započinju svoju komunikaciju sa sustavom sa ovim slučajem. Također, oba tipa korisnika imaju pristup slučaju „Prikaz statistike“ gdje mogu vidjeti dijagrame i grafove sa prikazom statističkih podatka o glasanju. 
Sada će biti opisani zasebni slučajevi korištenja kojima imaju pristup samo _actor_ „Administrator“ ili _actor_ samo „Glasač“. Započnimo s „Glasačem“, taj _actor_ ima samo jednu opciju osim ranije navedenog prikaza statistike, a to je slučaj „Glasanje“. Taj slučaj korištenja podrazumijeva biranje sva 3 kandidata za koje glasač želi glasati. Sljedeći _actor_ je „Administrator“, on ima opciju kreiranje glasanja, dodavanja kandidata, dodavanja glasača i namještanja postavki glasanja za pojedino glasanje.


## 5. Korišteni alati  

Za izradu UML dijagrama klasa, slijeda, aktivnosti i slučajeva korištenja, te ER dijagram korišten je alat Visual Paradigm 15.0. Dijagram arhitekture je napravljen u web aplikaciji za modeliranje – draw.io. Aplikacija će biti razvijena u razvojnom okruženju Visual Studio u .NET okviru jezikom C#. Baza podataka biti će realizirana koristeći MS SQL Server sustav za upravljanje bazama podataka.