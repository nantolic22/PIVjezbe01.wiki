<h1 align="center"> Specifikacija dizajna programskog proizvoda Campify </h1>
<h2 align="center"> Softver za rezervaciju smještaja u kampu </h2>

<div align="right">
<p> Kolegij: Programsko inženjerstvo </p>

Akademska godina: 2021/2022

Autor: Karlo Previšić

Datum: 3/12/2022
</div>

## 2.1. Opis slučajeva korištenja
![Dijagram slučajeva korištenja](https://github.com/foivz/pi22-zadace-kprevisic20/blob/090ffd26fd6a48e46bdf7f0e11f0ca1d81d4136b/Documentation/CD-Campify.png)
1.Dijagram slučajeva korištenja

U dijagramu slučaja korištenja nalaze se svi prioritetni zahtjevi. Između "Unos rezervacije" i "Prikaz izračunate cijene smještajne jedinice" imamo vezu `<<include>>` jer se izračunata cijena može samo prikazati nakon unosa rezervacije. Također između "Unosa podataka o smještajnim jedinicama" i "Promjena podataka o smještajnim jedinicama", "Definiranje stavki cjenika smještajnih jedinica", "Pretraživanje slobodnih smještajnih jedinica" imamo veze `<<include>>` jer podatke smještajnih jedinica ne možemo promijeniti, pretraživati i definirati za njih cijene sve dok nisu prvo uneseni.


### 2.2. Specifikacija slučaja korištenja - Unos podataka o smještajnim jedinicama
#### 2.2.1. Detaljna specifikacija - Unos podataka o smještajnim jedinicama
Naziv|Opis
------|--------- 
Naziv| Unos podataka o smještajnim jedinicama
Kratki opis| Vlasnici smještaja trebaju moći samostalno unositi nove podatke o vrsti smještaja i broju smještajnih jedinica, te maksimalnom kapacitetu istih.
Sudionici| Vlasnik
Okidači| Vlasnik pristupa formi za unos podataka o smještajnim jedinicama
Preduvjet| Vlasnik je prijavljen u aplikaciju.
Stanje sustava nakon uspješnog izvršenja| Podaci su pohranjeni i vidljivi u aplikaciji.
Iznimke| Unos nedozvoljenih znakova
Stanje sustava nakon pojave iznimke| Sustav šalje poruku o grešci i podaci nisu pohranjeni
Standardni proces| (1) Vlasnik pristupa formi za unos podataka o smještajnim jedinicama <br/> (2) Sustav prikazuje formu za unos podataka<br/> (3) Vlasnik unosi nove podatke o smještajnim jedinicama<br/> (4) Sustav preuzima unesene podatke<br/> (5) Sustav provjerava ispravnost unesenih podataka<br/> (6) Podaci su pohranjeni i vidljivi u sustavu<br/> (7) Sustav šalje poruku o uspješnosti unosa<br/>
Alternativni procesi| (1-5) kao i standardni procesi<br/> (6') Podaci nisu pohranjeni<br/> (7') Sustav šalje poruku o grešci<br/>


#### 2.2.2. Skice ekrana uključenih - Unos podataka o smještajnim jedinicama
![Skica ekrana](https://github.com/foivz/pi22-zadace-kprevisic20/blob/2b27191cce7686dd427768d35d787da436e95373/Documentation/Skica-12-Unos.png)
2. Skica ekrana

#### 2.2.3. Dijagram slijeda - Unos podataka o smještajnim jedinicama
![Dijagram slijeda](https://github.com/foivz/pi22-zadace-kprevisic20/blob/c54d115fdc711638aeb7e129f96429dd0da6cdbd/Documentation/SD1-Unos.png)
3. Dijagram slijeda

U konkretan slučaj korištenja FormaUnosa predstavlja sučelje između sustava i nastavnika, te joj dodjeljujemo stereotip granice. Unositelj možemo promatrati kao kontrolni element koji upravlja tijekom interakcije i koordinacijom drugih objekata uključenih u slučaj korištenja, pa mu dodjeljujemo stereotip kontrole (engl. control). SmještajnaJedinica dobiva stereotip entiteta (engl. entity) jer ćemo u ovom spremištu podataka unositi nove smještajne jedinice.
Interakcija započinje tako što Vlasnik u FormaUnosa unosi nove podatke o smještajnoj jedinici, Unositelj preuzimati unesene podatke i provjerava njihovu ispravnost. Ako je unos neispravan, FormaUnosa će prikazati poruku o neispravnosti podataka inače će unositelj stvoriti nove smještajne jedinice na osnovu preuzetih podataka i pohraniti u spremište podataka SmještajnaJedinica

#### 2.2.4. Dijagram aktivnosti - Unos podataka o smještajnim jedinicama
![Dijagram aktivnosti](https://github.com/foivz/pi22-zadace-kprevisic20/blob/5cfbe27af165d76968e42e461d828a8070b93dca/Documentation/AD1-Unos.jpg)
4. Dijagram aktivnosti

U konkretan slučaj korištenja uključena su dva sudionika: vlasnik i Campify (sustav). Okidač slučaja korištenja je vlasnik pa početni čvor stavljamo u njegovu domenu odgovornosti. Vlasnik otvara formu za unos podataka i unosi odgovarajuće podatke o smještajnim jedinicama. Sustav preuzima unesene podatke i provjerava ih. Aktivnost _Provjeriti ispravnosti unesenih podataka_ odvija se tako da se dohvaća i ispituje svaki pojedinačni uneseni podatak, ako samo jedan podatak nije ispravan, sustav će označiti cijeli unos kao neispravan i aktivnost završava. Ako su dohvaćeni svi podaci i svaki uneseni podatak je bio ispravan sustav će unos označiti kao ispravan te aktivnost završava. Završetkom aktivnosti imamo grananje gdje se ispituje ispravnost unosa. Ako je unos neispravan sustav će prikazati poruku vlasniku o neispravnosti unesenih podataka inače će stvoriti nove smještajne jedinice, unijeti ih i prikazati poruku vlasniku o uspješnosti unosa.


#### 2.2.5. Dijagram klasa - Unos podataka o smještajnim jedinicama
![Dijagram klasa](https://github.com/foivz/pi22-zadace-kprevisic20/blob/c54d115fdc711638aeb7e129f96429dd0da6cdbd/Documentation/CD1-Unos.png)
5. Dijagram klasa

U konkretan slučaj korištenja imamo pet klasa. Između klase Osoba i Vlasnik imamo generalizaciju jer klasa Osoba poopćenje (generalizacija) onoga što se u stvarnosti pojavljuje u više oblika. Između klase Vlasnik i FormaUnosa, SmjestajnaJedinica imamo usmjerene asocijacije jer klasa Vlasnik zna za klasu FormaUnosa, SmjestajnaJedinica i može pristupiti njenim vidljivim atributima i operacijama, dok obrnuto ne vrijedi. Klasa FormaUnosa metodom btnUnesi dohvaća objekt klase Unositelj, pa između ovih dviju klasa crtamo vezu osnovne agregacije. Instanca klase SmještajnaJedinica uvijek nastaje unutar već postojeće instance klase Unositelj pa ćemo tu vezu prikazati kao kompoziciju.

### 2.3. Specifikacija slučaja korištenja - Pretraživanje slobodnih smještajnih jedinica
#### 2.3.1. Detaljna specifikacija - Pretraživanje slobodnih smještajnih jedinica
Naziv|Opis
------|---------
Naziv| Pretraživanje slobodnih smještajnih jedinica
Kratki opis| Vlasnicima treba biti omogućeno pretraživanje slobodnih smještajnih jedinica ovisno o željenom terminu i potrebnom kapacitetu smještajne jedinice kako bi prema tome mogli dati budućem gostu informacije za rezervaciju.
Sudionici| Vlasnik
Okidači|
Preduvjet| Vlasnik je prijavljen u aplikaciju, Postoje podaci o smještajnim jedinicama
Stanje sustava nakon uspješnog izvršenja| Sustav prikazuje slobodne smještajne jedinice koje odgovaraju zahtjevima vlasnika
Iznimke| Nema dostupni smještajnih jedinica
Stanje sustava nakon pojave iznimke| Sustav prikazuje poruku o nedostupnosti smještajnih jedinica
Standardni proces| (1) Vlasnik pristupa formi za pretraživanje slobodnih smještajnih jedinica<br/> (2) Sustav prikazuje formu za pretraživanje<br/> (3) Vlasnik unosi željeni termin, vrstu smještaja i potrebni kapaciteta za traženje slobodnih smještajnih jedinica<br/> (4) Sustav dohvaća sve smještajne jedinice<br/> (5) Sustav provjerava smještajne jedinice prema unesenim zahtjevima<br/> (6) Sustav prikazuje slobodne smještajne jedinice koje odgovaraju zahtjevima vlasnika<br/>
Alternativni procesi| (1-5) kao i standardni<br/> (6') Sustav prikazuje poruku o nedostupnosti smještajnih jedinica<br/>

#### 2.3.2. Skice ekrana uključenih - Pretraživanje slobodnih smještajnih jedinica
![Skica ekrana](https://github.com/foivz/pi22-zadace-kprevisic20/blob/2b27191cce7686dd427768d35d787da436e95373/Documentation/Skica-11-Pretrazivanje.png)
6. Skica ekrana

#### 2.3.3. Dijagram slijeda - Pretraživanje slobodnih smještajnih jedinica
![Dijagram klasa](https://github.com/foivz/pi22-zadace-kprevisic20/blob/090ffd26fd6a48e46bdf7f0e11f0ca1d81d4136b/Documentation/SD2-Pretrazivanje.png)
7. Dijagram slijeda

U konkretan slučaj korištenja FormaPretraživanja predstavlja sučelje između sustava i nastavnika, te joj dodjeljujemo stereotip granice. Pretraživač možemo promatrati kao kontrolni element koji upravlja tijekom interakcije i koordinacijom drugih objekata uključenih u slučaj korištenja, pa mu dodjeljujemo stereotip kontrole. SmještajnaJedinica dobiva stereotip entiteta jer ćemo iz ovog spremišta podataka dohvaćati smještajne jedinice. 
Interakcija započinje tako što Vlasnik u FormaPretraživanja unosi nove podatke za pretraživanje slobodnih smještajnih jedinica. FormaPretraživanja šalje zahtjev da se pretraže slobodne jedinice, Pretraživač iz spremišta podataka SmještajnaJedinica dohvaća sve smještajne jedinice i provjerava ih jesu li dostupne. Ako slobodne smještajne jedinice postoje FormaPretraživanja će prikazati iste inače će prikazati poruku o nedostupnosti smještajnih jedinica.

#### 2.3.4. Dijagram aktivnosti - Pretraživanje slobodnih smještajnih jedinica
![Dijagram aktivnosti korištenja](https://github.com/foivz/pi22-zadace-kprevisic20/blob/5cfbe27af165d76968e42e461d828a8070b93dca/Documentation/AD2-Pretrazivanje.jpg)
8. Dijagram aktivnosti

U konkretan slučaj korištenja uključena su dva sudionika: vlasnik i Campify (sustav). Okidač slučaja korištenja je vlasnik pa početni čvor stavljamo u njegovu domenu odgovornosti. Vlasnik otvara formu za pretraživanje slobodnih smještajnih jedinica. Sustav dohvaća sve smještajne jedinice i nakon toga slijedi aktivnost _Provjeriti dostupnost smještajne jedinice_. Aktivnost započinje dohvaćanjem smještajne jedinice. Sustav provjerava postoji li sljedeća smještajna jedinica čiju dostupnost treba provjeriti te ako ne postoji sljedeća smještajna jedinica, aktivnost se završava. Ako postoji, provjerava se je li dohvaćena smještajna jedinica dostupna. Smještajna jedinica koja je dostupna sustav će označiti kao slobodnu, te se dohvaća sljedeća smještajna jedinica. Ako smještajna jedinica nije dostupna, sustav će samo dohvatiti sljedeću ako postoji. Nakon izlaska iz aktivnosti, sustav prikazuje sve slobodne smještajne jedinice, a vlasnik ih pregledava.

#### 2.3.5. Dijagram klasa - Pretraživanje slobodnih smještajnih jedinica
![Dijagram klasa](https://github.com/foivz/pi22-zadace-kprevisic20/blob/1c3d06ebdabaa494934467a8c3c5774010e76f4a/Documentation/CD2-Pretrazivanje.png)
9. Dijagram klasa

U konkretan slučaj korištenja imamo pet klasa. Između klase Osoba i Vlasnik imamo generalizaciju jer klasa Osoba poopćenje (generalizacija) onoga što se u stvarnosti pojavljuje u više oblika. Između klase Vlasnik i FormaPretrazivanja, SmjestajnaJedinica imamo usmjerene asocijacije jer klasa Vlasnik zna za klasu FormaPretrazivanja, SmjestajnaJedinica i može pristupiti njenim vidljivim atributima i operacijama, dok obrnuto ne vrijedi. Klasa FormaPretrazivanja metodom btnPretrazi dohvaća objekt klase Pretrazivac, pa između ovih dviju klasa crtamo vezu osnovne agregacije. Također osnovnu agregaciju imamo između klase Pretrazivac i klase SmjestajnaJedinica jer metodom DohvatiSJ klasa Pretrazivac dohvaća sve objekte klase SmjestajnaJedinica.

### 2.4. Kompletan dijagram klasa
![Kompletan dijagram klasa](https://github.com/foivz/pi22-zadace-kprevisic20/blob/c54d115fdc711638aeb7e129f96429dd0da6cdbd/Documentation/CD0-Kompletan.png)
10. Kompletan dijagram klasa

U kompletnom dijagramu klasa imamo sedam klasa. Između klase Osoba i Vlasnik imamo generalizaciju jer klasa Osoba poopćenje (generalizacija) onoga što se u stvarnosti pojavljuje u više oblika. Između klase Vlasnik i FormaUnosa, FormaPretrazivanja, SmjestajnaJedinica imamo usmjerene asocijacije jer klasa Vlasnik zna za klasu FormaUnosa, FormaPretrazivanja, SmjestajnaJedinica i može pristupiti njenim vidljivim atributima i operacijama, dok obrnuto ne vrijedi. Klasa FormaUnosa metodom btnUnesi dohvaća objekt klase Unositelj, pa između ovih dviju klasa crtamo vezu osnovne agregacije, isti slučaj je kod klase FormaPretrazivanja i Pretrazivac. Također osnovnu agregaciju imamo između klase Pretrazivac i klase SmjestajnaJedinica jer metodom DohvatiSJ klasa Pretrazivac dohvaća sve objekte klase SmjestajnaJedinica. Instanca klase SmještajnaJedinica uvijek nastaje unutar već postojeće instance klase Unositelj pa ćemo tu vezu prikazati kao kompoziciju. 

### 2.5. Kompletan model podataka (ERA dijagram)
![Kompletan model podataka](https://github.com/foivz/pi22-zadace-kprevisic20/blob/884643ede46ec0d4d9d1befc677bb739c6abc2d4/Documentation/ERD-Kompletan.png)
9. Kompletan model podataka

U kompletnom modelu podatka (ERA dijagram) imamo pet entiteta, četiri jaka i jedan slabi entitet. Vezu između entiteta Vlasnici i Forme unosa je jedan naprema više veza jer vlasnik može imati vise formi unosa (može više puta unijeti podatke) dok forma unosa može imati samo jednog vlasnika (samo jedan vlasnik može unijeti podatke u trenutku). Isto vrijedi za vezu između entiteta Vlasnici i Forme Pretraživanja. Između entiteta Forme Unosa i Smještajne Jedinice je veza jedan naprema više jer jedna forma unosa može imati više smještajnih jedinica (u jednom unosu možemo imati više smještajnih jedinica) dok smještajna jedinica može imati samo jednu formu unosa (smještajnu jedinicu je stvorila samo jedna forma unosa). Veza između entiteta Smještajne Jedinice i Forme Pretraživanja je više naprema više jer forma pretraživanja mogu sadržavati više smještajnih jedinica dok ista smještajna jedinica se mogu pojaviti u više formi pretraživanja.