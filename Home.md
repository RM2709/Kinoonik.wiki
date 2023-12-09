# 1. Specifikacija korisničkih zahtjeva

## 1.1 Svrha dokumenta
Svrha ovog dokumenta je pobliže opisivanje percipiranih zahtjeva koje bi eventualni korisnici naše aplikacije imali. Dokument je namjenjen članovima razvojnog tima te svim ostalim zaposlenicima naše tvrtke koji imaju nekakav interes u pračenju našeg rada poput poslovnih analitičara, menadžera, itd.

## 1.2 Opis aplikacijske domene
Aplikacija Kinonik je namijenjena za kompanije koje pružaju kinoprikazivačke usluge, odnosno njihovim radnicima. Aplikacija će omogućiti jednostavan i intuitivan način prodaje kino karata. Velike kino kompanije imaju sustave slične ovome, no manja i nezavisna kina i dalje moraju prodavati karte na "tradicionalan" način gdje kupac jednostavno dođe na blagajnu i izda mu se karta za uslugu prikazivanja filma u obliku običnog računa. Taj način može izazvati probleme kao što su gubitak tog računa što može biti često pogotovo kod kupnje karata nekoliko dana unaprijed, a bez istog klijent nema dokaz da je kupio karte. Također, taj način prodaje karata ne omogućava odabir sjedala pa zapravo gledatelji mogu sjesti gdje god žele što može biti kaotično ako je gužva. S druge strane, javljaju se problemi i za kinoprikazivača jer načini dodavanja filmova u sustav za izdavanje računa mogu biti komplicirani te nemaju uvid u pokazatelje prodaje i gledanosti. To su problemi koje će aplikacija Kinonik riješiti. Imat će intuitivno sučelje koje će sve funkcionalnosti kao što su dodavanje filmova, prodaja karata, dodavanje zaposlenika, izdavanje računa, odabir sjedala i prikaz statističkih podataka činiti jednostavnima. U Kinoniku će zaposlenik jednostavno moći odabrati projekciju za koju se karte kupuju, na grafičkom sučelju odabrati sjedala koja klijent želi te izdati karte i račun. Također će imati mogućnost poslati karte kupcu na mail kako ih ne bi izgubio ili zaboravio. Osim toga će moći nadređenima pružiti statistiku prodaje i gledanosti.

## 1.3 Perspektiva proizvoda
Kao što je već navedeno, naša aplikacija se koristi za definiranje filmova koji se u određenom trenutku prikazuju u određenom kinu (uključuje dodavanje, uređivanje i brisanje filmova), definiranje kino dvorana u kojima će se filmovi prikazivati, definiranje termina prikazivanja filmova (povezivanje filma s kino dvoranom uz dodatak vremena prikazivanja) te rezervaciju sjedala za prikazivanja filmova. Iz navedenog se da zaključiti da naša aplikacija definitivno ne može funkcionirati neovisno o drugim sistemima te je njeno djelovanje potrebno nadopuniti s nekolicinom drugih aplikacija i servisa. Kako fokus ovog projekta nije na izradi kompletnog sustava potrebnog za izvođenje poslovne aktivnosti vođenja kino dvorane, nećemo ulaziti detaljno u funkcionalnosti svih popratnih aplikacija i servisa već ćemo samo navesti i kratko opisati neke od njih.
Prvenstveno nam je potreban sustav koji bi nam omogućio fiskalizaciju i izdavanje računa kupcima. Nismo previše upućeni u pravni aspekt fiskalizacije no iz tehničkog aspekta vjerujemo kako implementacija naše aplikacije s aplikacijom za fiskalizaciju ne bi bila kompliciranija od dodatka nekolicine sučelja i povezivanja baza podataka. Osim neophodnog sustava fiskalizacije, našu aplikaciju je također potrebno povezati s Windows servisom uz pomoć kojeg ćemo kupcima karata slati obavijest o njihovoj rezervaciji 24 sata prije početka prikazivanja filma. O ovom servisu više u detaljnom opisu funkcionalnosti.
Naposljetku je bitno spomenuti da naša aplikacija definitivno nije novost te na tržištu već postoje slične aplikacije. Veliki lanci kino dvorana poput Cinestar-a imaju svoje interno razvijene sustave koji su naravno superiorniji bilo čemu što mi možemo razviti, no bitno je napomenuti da s ekonomskog gledišta naša ciljana skupina svakako ne bi bili ogromni kino lanci već samostalna manja kina koja još nisu u potpunosti prihvatila 21. stoljeće i digitalizaciju (npr. varaždinsko kino Gaj).

## 1.4 Funkcije proizvoda
Osnovne funkcionalnosti sustava su:
1. Prikaz i uređivanje rasporeda projekcija
2. Unos novih filmova
3. Prodaja karata
4. Prikaz statistike prodaje i gledanosti 

## 1.5 Karakteristike korisnika
### 1.5.1 Karakteristike superadmina
Uloga čija primarna svrha je dodavanje administratora u sustav tj. odobravanje zahtjeva administratora za kreiranjem kina i korištenjem aplikacije. On kreira kino u sustavu te ispunjava osnovne podatke o kinu (tvrtka, adresa, vlasnik, kontakt). On prethodno odabranom administratoru šalje podatke za prijavu pomoću kojih se administrator može prijaviti u sustav. Ovu dužnost obnaša jedan član tima/zaposlenik naše tvrtke. 
### 1.5.2 Karakteristike administratora
Ulogu administratora ispunjava stvarni vlasnik kina, šef smjene ili nekakav drugi voditelj. Administrator koristi podatke koje mu je dao superadmin da bi se prijavio u sustav. Administrator može definirati broj kino dvorana koje kino posjeduje, broj sjedala, radno vrijeme, itd. te može registrirati zaposlenika u sustav. To čini tako da unese podatke o zaposlenicima kao što su ime, prezime, adresa, e-mail, korisničko ime i lozinka. Administrator također unosi i filmove u sustav tako što definira naziv i detalje pojedinog filma. Administrator je u stanju pregledati statistiku gledanosti (gledanost filmova) i izvještaje o prodaji (svih zaposlenika ili pojedinog zaposlenika). Administrator je naravno i u mogućnosti izvršavati sve akcije koje izvršava običan zaposlenik.
### 1.5.3 Karakteristike zaposlenika 
Uloga zaposlenika je najniža uloga u hijerarhiji ali i ona koju će većina korisnika imati. Ona se dodjeljuje običnom radniku u kinu. Zaposlenik je sa svojom razinom privilegije u stanju prijaviti se u sustav (s podacima koje mu je administrator dao), definirati termin prikazivanja filma (upariti film s kino dvoranom te dodati vremensku komponentu), rezervirati sjedalo za projekciju te izdati kartu i račun.

## 1.6 Korisnički zahtjevi 
U ovom poglavlju pobliže opisujemo sve funkcionalne i nefunkcionalne korisničke zahtjeve vezane za naš proizvod.

### 1.6.1 Funkcionalni zahtjevi
Funkcionalnosti koje sadrži aplikacija Kinonik navedene su u README.md datoteci, kao i u projektnoj dokumentaciji, a prikazane su i u tablici ispod.

Oznaka | Naziv | Kratki opis | 
------ | ----- | ----------- | 
F01 | Definicija kina | Superadmin unosi osnovne informacije o novom kinu koje se treba registrirati (kompanija, adresa, vlasnik, kontakt) te unosi administratora za to kino koji je prije dogovoren s kinom (voditelj, vlasnik...) te mu šalje njegove pristupne podatke koje sadrže korisničku oznaku i lozinku. Pri prvoj prijavi u sustav administrator mora unijeti ostatak informacija o kinu kao što je broj dvorana, broj sjedala i redova u dvorani, broj zaposlenika, radno vrijeme, cjenik projekcija i dodatni artikli koji nisu obavezni (hrana, piće). Administrator također može zaposlenicima davati određena prava kao što su definiranje termina prikazivanja filma i unos novog filma. Administrator kasnije može mijenjati informacije o kinu koje je unio pri prvoj prijavi, ali ne može završiti registraciju kina ako ne unese sve potrebne informacije koje se traže prii prvoj prijavi. 
F02 | Registracija | Administrator unosi sve potrebne informacije o novim zaposlenicima (Ime zaposlenika, Prezime, Adresa, e-mail,Korisničko ime i Lozinka te Pozicija kao combobox (Admin,zaposlenik). Administrator klikne na gumb Registriraj te je zaposlenik spremljen i vidljiv u listi zaposlenika. Postoji mogućnost i brisanja zaposlenika. Također, zaposlenici se mogu pretraživati prema ključnoj riječi. Novom zaposleniku automatski se šalje mail s podacima za prijavu. 
F03 | Prijava | Zaposlenik se prijavljuje u sustav uz pomoć svog korisničkog identiteta. Nakon što ga je administrator (u većini slučajeva njegov poslodavac ili šef smjene) registrirao u sustav te mu fizički ili putem elektroničke pošte proslijedio detalje njegovog korisničkog identiteta (tj. korisničko ime i lozinku), zaposlenik se u sustav prijavljuje koristeći te iste podatke (korisničko ime i lozinku). Zaposlenik se na početku svake smjene prijavljuje u aplikaciju na računalo koje mu je za tu smjenu dodijeljeno i na kojem će čitav dan izdavati karte kupcima. Sama prijava izgleda i funkcionira na sljedeći način: Prilikom paljenja računala se pokreće i aplikacija/program. Iskače početna forma za prijavu zaposlenika na kojoj se nalaze 2 labela, 2 textboxa te jedan gumb s natpisom "Prijavi se". U prvi textbox zaposlenik unosi svoje korisničko ime, a u drugi svoju lozniku (što je naravno naznačeno pripadajućim labelima). Nakon što je unio svoje podatke zaposlenik klikće na gumb te prijava s time završava.
F04 | Unos filma | Administrator unosi naziv i detalje (redatelj, trajanje, itd.) filma u bazu podataka. Administrator (u većini slučajeva vlasnik ili upravitelj kina te eventualno šef smjene) upravlja filmovima tako što unosi nove filmove u bazu podataka kada oni postanu dostupni za reprodukciju te iz baze briše filmove koji više nisu dostupni za reprodukciju. Upravljanje filmovima je zamišljeno kao posebna kartica u padajućem meniju u administratorovom pogledu na aplikaciju. Prilikom otvaranja stranice upravljanja filmovima prikazala bi se lista svih filmova koji su trenutno dostupni za reproduciranje u kinu. Ispod liste (ili sa strane liste) bi se nalazila tri gumba: Ukloni film (gumb koji služi za uklanjanje filmova koji više nisu dostupni za reprodukciju. Prilikom stiska na gumb bi se pojavio dijaloški prozor koji pita administratora je li siguran da želi ukloniti film, u svrhu sprječavanja pogrešaka), Uredi film (gumb koji služi za uređivanje podataka o postojećem filmu, npr. mijenjanje naziva, trajanja, glumačke postave, itd. Primarno bi se koristio za ispravljanje grešaka) te Dodaj film (gumb čija svrha je dodavanje novog filma). Klikom na gumb "Dodaj film" bi se otvorio novi prozor sa formom/obrascem za dodavanje novog filma koja bi sadržavala sve potrebne elemente (labele, textboxeve, comboboxeve, itd.) za opisivanje novog filma. 
F05 | Definiranje termina prikazivanja filma | Zaposlenik ili Administrator definira termin prikazivanja filma tako da odabere film, kino dvoranu, datum i vrijeme prikazivanja. Zaposlenik ili Administrator (npr. šef smjene ili najiskusniji zaposlenik prisutan) je dužan dodati termine za prikaz filmova tj. "upariti" filmove s kino dvoranama, datumima i vremenima. Zaposlenik u padajućem izborniku bira karticu "Raspored prikazivanja" (ili nešto slično) te mu se otvara novi prozor u kojem definira termine prikazivanja filmova. Ovo bi se moglo izvesti tako da se zaposleniku prikaže raspored (u početku prazan) na koji on može dodavati filmove tako što odabere naslov filma te datum i vrijeme prikazivanja (Zaposlenik ne unosi nove filmove već bira postojeće iz iz comboboxeva tj. padajućih lista!). Klikom na postojeći termin prikazivanja zaposlenik je u mogućnosti isti urediti ili obrisati (recimo da se klikom na termin u rasporedu otvara novi pop-up prozor sa navedenim mogućnostima "Uredi" i "Obriši"). Zaposlenik ima mogućnost mijenjanja pogleda između dnevnog i tjednog (dnevni pokazuje termine prikazivanja filmova samo za taj dan, dok tjedni prikazuje za cijeli tjedan). Prikaz termina bi se odnosio samo na jednu dvoranu i to onu koju zaposlenik bira u combobox-u/padajućem izborniku koji se također nalazi u prozoru s rasporedom. 
F06 | Rezervacija sjedala | Aministrator i zaposlenik ako su ulogirani u aplikaciju prilikom izdavanja karata i računa imaju formu koja im prikazuje grafički prikaz određene odabrane dvorane koji zatim mogu pokazati potencijalnom kupcu karata kako bi si on odabrao gdje želi sjediti. Nakon što kupac odabere sjedala zaposlenik ih označuje i potvrđuje te se vraća na formu za izdavanje karata i računa. Ovisno o tome koliko karata kupac želi kupiti tako se grupira odabir. Sama forma sadrži grafički prikaz sjedala u dvorani te ozanku platna. Sjedala su dručaije boje od defaultne ako su već prodana te su disableana ako su već prodana kako ih zaposlenik ne bi ponovo odabrao. Sjedala koja su trenutno odabrana, ali nisu još prodana su također drugačije boje. Forma se generira automatski na temelju broja redova i broja sjedala u redu koje unosi administrator pri početnoj prijavi te administrator može i urediti formu prikaza sjedala.
F07 | Izdavanje karata i računa | Zaposlenik otvara formu za prodaju karata, prikazuje mu se lista nadolazećih projekcija koja se može filtrirati po datumu i filmu te zaposlenik na toj listi odabire projekciju za koju kupac želi kupiti karte, zaposlenik također unosi mail kupca kako bi mu se račun i karte mogle poslati na isti u obliku PDF-a. Nakon odabira projekcije otvara se forma za odabir sjedala koja kupac želi iz F06. Nakon odabira sjedala, na temelju sjedala se otvara prikaz karata koji se pregledava od strane zaposlenika i ako je sve u redu se potvrđuje što ga automatski pretvori u PDF format te ga isprinta i označi sjedala kao kupljena u sustavu. Nakon što su se isprintale karte se prikazuju stavke računa te se mogu dodati dodatni kupljeni artikli ako postoje kao što su kokice i piće. Račun koji je automatski generiran na temelju podataka firme, cjenika, odabira sjedala i dodatnih artikala se generira u PDF format koji se ne mora spremiti već se samo printa i na zaslonu zaposlenika se prikazuje forma s podacima koje se nalaze na računu da bi zaposlenik mogao naplatiti karte. Na mail kupca se šalju račun i kupljene karte u obliku PDF-a. 
F08 | Statistika gledanosti | Administrator ima formu na kojoj može vidjeti statistiku gledanosti prošlih projekcija. Statistika prikazuje grafičke podatke o gledanosti kao što su gledanost prema danu u tjednu, vremenu u određenom danu u tjednu, najgledanijim filmovima u određenom razdoblju te gledanosti po filmu. Podaci se mogu prikazati i tabularno te se mogu ispisati. Prikaz podataka koje administrator želi na formi on sam odabire mijenjanjem defaultnih postavka pomoću opcija i filtera.
F09 | Izvještaji o prodaji | Administrator pregledava statistike prodaje svih zaposlenika te pojedinog zaposlenika. Administrator prema datumu može vidjeti sve prodane ulaznice. Prema podacima o prodanim ulaznicama dobiva se ukupan iznos prodaje. Također, potrebno je istaknuti "zaposlenika mjeseca,tjedna" koji je prodao najviše ulaznica. Statistika najgledanijeg filma ( prema prodanim ulaznicama ). Moguće je pogledati pregled ispisa izvještaja. 
F10 | Slanje obavijesti kupcu karte uz pomoć Windows servisa | Dvadeset i četiri sata prije početka projekcije filma za koju je kupljena karta se kupcu te karte uz pomoć Windows servisa na e-mail (koji je unesen prilikom kupnje karte) šalje obavijest. Obavijest izvršava svrhu podsjetnika te dokaza kupnje karte u slučaju da kupac svoju fizičku kartu izgubi ili se dogodi greška u sustavu pa se njegova rezervacija izbriše. Kao što je već spomenuto funkcionalnost se izvršava uz pomoć Windows servisa te se kao takva izvršava i kada je aplikacija ugašena (automatski, neovisno o akcijama zaposlenika). U samoj obavijesti se nalaze podaci kupca, broj karte, naslov filma, oznaka dvorane u kojoj se projekcija održava, oznaka rezerviranog/ih sjedala u dvorani, vrijeme početka projekcije te par ostalih sitnica poput odlomka u kojem se kupcu preporučuje da u kino dođe barem X minuta prije početka projekcije, itd. 

### 1.6.2 Nefunkcionalni zahtjevi
Nekunkcionalnim zahtjevima smatramo sve zahtjeve koji se tiču samog sustava. Njihova glavna zadaća je opisati kakav će sustav biti. 

1. Performanse 
Kako  bi aplikacija imala dobre performanse treba imati kratko vrijeme odziva na radnje korisnika i brzinu prilikom obrade podataka.

2. Dostupnost 
Usluge koje aplikacija pruža moraju biti dostupne bez prekida, odnosno 0-24h, 7 dana u tjednu. U slučaju pogreške isporučitelj se obvezuje da će iste ispraviti u najkraćem mogućem roku. Također, aplikacija mora biti dostupna na svim Windows platformama. 

3. UX/UI 
Omogućiti da interakcija korisnika s aplikacijom bude brza, laka i jednostavna.
Korisničko sučelje mora biti user-friendly, jednostavno za koristiti te dobro strukturirano. Sučelje mora biti funkcionalno,izgledati moderno, jednostavno te pružiti korisnicima što bolje iskustvo kad je riječ o navigaciji i performansama.

4. Skalabilnost
Sustav mora zadovoljiti zahtjeve za performansama i u slučaju povećanja broja korisnika

## 1.7 Skice zaslona


# 2. Specifikacija dizajna proizvoda

## 2.1 Svrha dokumenta 
Svrha ovog dokumenta je opisivanje planiranih funkcionalnosti koje su bazirane na korisničkim zahtjevima navedenim u prethodnom dokumentu. Dokument služi kao referenca našem timu te eventualnim budućim developerima koji će raditi na projektu. 

## 2.2 Slučajevi korištenja aplikacije
Cilj sljedećih slučajeva korištenja je da ilustriraju pogled iz vana na aktivnosti koje pojedina uloga korisnika obavlja unutar sustava. Slučajevi korištenja su opisani detaljnije u dva dijela podijeljena prema ulogama zato što uloga superadmina i ostale uloge nemaju zajedničkih točaka osim prijave u sustav. Razlog zašto nema puno zajedničkih slučajeva korištenja je što superadmin dolazi iz kompanije pružatelja usluga te je njegova zadaća dodavati kino kompanije s kojima je sklopljen ugovor o korištenju aplikacije, a ostale uloge su namijenjene za radnike kina.

![Slučajevi korištenja za cijeli sustav](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/Kinonik_Use_Case.jpg)

### 2.2.1 Slučaj korištenja superadmin
Superadmin je osoba koja radi za Kinonik, odnosno za pružatelja usluge. Prijavljuje se putem iste forme kao i svi drugi korisnici ali ga sustav prepoznaje kao superadmina te za njega otvara drugačiju formu od one za ostale korisnike. Na svojoj formi superadmin ima nekoliko opcija, za početak može dodati novo kino koje je naručilo aplikaciju te u formi za dodavanje novog kina unosi podatke o kinu i kompaniji koja je naručila aplikaciju pa se ona dodaje u bazu podataka. Tijekom dodavanja novog kina mora dodati početnog admina za to kino tako da unese njegove podatke i generira njegove podatke za prijavu. Nakon toga ima mogućnost da pošalje mailom podatke dodanom adminu. Na početnoj formi superadmin ima popis svih kina koja su u sustavu te može urediti podatke o bilo kojem kinu ili ga obrisati. 

![Slučajevi korištenja za superadmina](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/Superadmin_Use_Case.jpg)

### 2.2.2 Slučajevi korištenja administrator i zaposlenik
Prvi slučaj korištenja koji svaki zaposlenik, tj. korisnik sustava s ulogom zaposlenik, prolazi je prijava u sustav. U sklopu slučaja korištenja prijave u sustav se odvija i provjera podataka (bez provjere podataka nemoguće se prijaviti u sustav). Nakon što se zaposlenik prijavi u sustav on je u mogućnosti prodati kartu prateći slučaj korištenja "Prodaj kartu". U sklopu tog slučaja korištenja prolazi se i slučaj korištenja "Rezerviraj sjedalo" jer da bi prodali kartu za prikazivanje nekog filma moramo i rezervirati sjedalo na koje će karta glasiti. Posljednji slučaj korištenja koji je dostupan običnom zaposleniku je slučaj korištenja "Upravljanje terminom prikazivanja filma" u kojem on može pregledati sve trenutne termine prikazivanja filmova (u nekom danu, tjednu ili za određeni film). Slučaj korištenja "Upravljanje terminom prikazivanja filma" ima i tri proširenja koja služe za dodavanje, ažuriranje i brisanje termina prikazivanja.
Korisnik s ulogom administrator je specifikacija uloge zaposlenik, tj. njemu je omogućeno korištenje svih gore navedenih slučajeva korištenja no osim toga može i koristiti neke slučajeve koje običan zaposlenik ne može. Prvi od tih slučajeva je slučaj korištenja "Upravljanje zaposlenikom" u sklopu kojeg administrator vidi popis svih trenutno registriranih zaposlenika u kinu. On je uz pomoć proširenja ovog slučaja u stanju registrirati novog zaposlenika (slučaj korištenja "Registriraj zaposlenika), ažurirati postojećeg zaposlenika (slučaj korištenja "Ažuriraj zaposlenika") te obrisati zaposlenika (slučaj korištenja "Obriši zaposlenika"). Osim upravljanja zaposlenicima, administrator upravlja i filmovima koji se u kinu prikazuju. Slučaj korištenja "Upravljanje filmom" mu omogućuje pregledavanje svih filmova koji su trenutno upisani u bazu podataka tj. koji se trenutno prikazuju. Kao i kod upravljanja zaposlenicima, administrator je uz pomoć triju proširenja ovog slučaja u stanju dodavati, brisati i ažurirati filmove. Posljednja dva slučaja korištenja administratoru omogućuju pregledavanje statistike gledanosti (slučaj korištenja "Pregledaj statistiku gledanosti") i prodaje (slučaj korištenja pregledaj statistiku prodaje").

![Slučaj korištenja administrator + zaposlenik](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/08bcd7781887790e3135c8d8d2425b0193d87981/Documentation/UC_Complete_Administrator.jpg)


## 2.3 Detaljne specifikacije funkcionalnosti

### 2.3.1 Detaljna specifikacija definicije kina

Detaljna specifikacija ove funkcionalnosti je podijeljena u tri manje funkcionalnosti.

#### 2.3.1.1 Upravljanje kinima

Ova funkcionalnost je namijenjena isključivo za superadmina sustava. Superadmin je jedina uloga koja može upravljati kinima dok ostale uloge mogu upravljati podacima za samo svoja kina. Superadmin može pregledati sva kina koja su dodana u sustav i koja ga koriste te može dodavati nova kina s kojima se sklopi ugovor da će koristiti aplikaciju. Prilikom dodavanja novog kina superadmin mora dodati i admina za to kino, odnosno unijeti njegove podatke. Kada se doda admin njemu se ujedno šalju pristupni podaci na mail. Osim dodavanja novih kina, superadmin također može upravljati podacima prije unesenih kina. Može urediti njihove podatke ako su se promijenili i može obrisati kino.

![Use case upravljanja kinima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/UC_Definicija_kina_f01_1.jpg)

***

Kako bi superadmin dodao novo kino mora na formi "FrmKina" kliknuti na gumb "Dodaj kino" nakon čega će se pojaviti nova forma za unos podataka. Korisnik zatim mora unijeti sve podatke o kinu koje želi dodati u sustav te admina za to kino zajedno s njegovim podacima te kliknuti na gumb "Potvrdi". Sustav će zatim pozvati funkciju za generiranje pristupnih podataka za admina te će admina i kino pomoću klase "RepozitorijKino" dodati u bazu podataka. Nakon toga će automatski poslati mail osobi koja je uvedena kao admin u kojem će pisati njegovi pristupni podaci. Forma za dodavanje kina će se zatvoriti i korisnik će biti vraćen na osvježenu formu sa prikazom popisa kina. Kada korisnik želi urediti podatke nekog kina u dataGridViewu na formi mora odabrati kino koje želi urediti te kliknuti na gumb "Uredi kino". Zatim će se ponovo otvoriti forma za dodavanje kina ali sa već upisanim podacima. Korisnik tamo izmjeni podatke te potvrdi nakon čega će se pozvati naredba "UrediKino" koja će ažurirati podatke. Korisnik se opet vraća na ažuriranu formu s popisom kina. Na poslijetku za brisanje kina korisnik odabire kino te ga briše klikom na gumb "Ukloni kino".

![Dijagram slijeda za upravljanje kinima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/SD_Definicija_kina_f01_1.jpg) 

***

Kako bi se ostvarila ova funkcionalnost potrebno je nekoliko klasa. Klasa "BazaPodataka" služi za povezivanje sa bazom podataka te je koristi samo klasa "RepozitorijKina" koja sadrži naredbe koje koriste ostale klase kada trebaju raditi s podacima baze podataka. Također klasa RepozitorijKina koristi klasu "PodaciMail" za slanje maila sa pristupnim podacima. Potrebne su dvije klase za forme koje se koriste te klase Kino, Korisnik i Uloga koje preslikavaju podatke iz baze podataka. Zadnja klasa koja se koristi je statička klasa GeneratorPristupa koja sadrži metodu za generiranje pristupnih podataka za admina.

![Dijagram klasa za upravljanje kinima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/CD_Definicija_kina_f01_1.jpg) 

***

U bazi podataka su potrebne tri tablice koje bi sadržavale potrebne podatke za ovu funkcionalnost. Tablica "kina" služi za pohranu podataka o kinima koje korisnik u ovoj funkcionalnosti unosi, izmjenjuje i briše. Također je potrebna tablica korisnici u koju se unosi admin za uneseno kino, a tablica korisnici se povezuje sa tablicom za uloge korisnika kako bi mogla zapisati je li određeni korisnik superadmin, admin ili zaposlenik.

![ERA dijagram za upravljanje kinima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/ERA_Definicija_kina_f01_1.jpg)

#### 2.3.1.2 Upravljanje dodatnim proizvodima

Ova funkcionalnost omogućuje adminu kina da doda proizvode koji se mogu kupiti u sklopu kina. To se primarno odnosi na hranu i piće koje se prodaju na blagajni kina kao što su kokice, nachosi, čokoladice i sokovi. Admin može dodati nove proizvode, može urediti podatke za već dodane proizvode ako se na primjer promijeni cijena te može obrisati proizvode ukoliko oni izađu iz prodaje.

![Use case za upravljanje proizvodima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/UC_Definicija_kina_F01.2.jpg)

***

Kod ove funkcionalnosti se prvo otvara forma na kojoj se nalaze podaci o trenutnim proizvodima koje kino nudi. Ta forma će osvježiti listu proizvoda pri svakom pokretanju. Korisnik može dodati novi proizvod klikom na gumb za dodavanje proizvoda što će otvoriti novu formu na kojoj se nalaze polja koja korisnik mora upisati kako bi mogao dodati novi proizvod. Nakon što doda informacije o proizvodu klikne na gumb "Potvrdi" što će pozvati metodu DodajProizvod koja je dio RepozitorijProizvodi koja će dodati proizvod u bazu. Zatim će se forma za dodavanje proizvoda ugasiti te će se korisnik vratiti na formu s prikazom proizvoda koja će biti osvježena kako bi korisnik vidio novi proizvod. Kako bi uredio podatke o nekom proizvodu korisnik označuje proizvod koji želi urediti te klikne na gumb "Uredi proizvod" nakon čega mu se otvara ista forma kao i kod dodavanja novog proizvoda ali sa popunjenim poljima o proizvodu. Tamo korisnik izmjeni podatke koje želi izmijeniti i potvrdi kako bi se pozvala metoda koja će ažurirati podatke u bazi. Nakon što su podaci ažurirani korisnik se vraća na formu s prikazom ažuriranim proizvodima. Kada korisnik želi obrisati proizvod označuje ga te odabire gumb "Ukloni proizvod" što poziva metodu UkloniProizvod koja će taj proizvod obrisati u bazi podataka.

![Dijagram slijeda za upravljanje proizvodima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/SD_Definicija_kina_F01.2.jpg)

***

Za ovu funkcionalnost je potrebno pet klasa od kojih su dvije klase za forme pomoću kojih korisnik izvršava radnje nad proizvodima. Te forme koriste klasu RepozitorijProizvodi koja je povezana s klasom BazaPodataka te sadržava sve potrebne metode kako bi korisnik mogao upravljati proizvodima. Zadnja klasa je klasa proizvod koja sadrži atribute kao i tablica u bazi u podataka. Ona je važna za rad klase RepozitorijProizvodi koja ju agregira kako bi mogla prikazati podatke iz baze.

![Dijagram klasa za upravljanje proizvodima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/CD_Definicija_kina_F01.2.jpg)

***

Model podataka sadrži samo jednu tablicu u bazi podataka koja je potrebna kako bi se proizvodi koje kino prodaje pohranili trajno. To je jednostavna tablica proizvodi u kojoj se za svaki proizvod pohrane naziv i cijena proizvoda.

![ERA model za upravljanje proizvodima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/master/Documentation/ERA_Definicija_kina_F01.2.jpg)

### 2.3.3 Detaljna specifikacija prijave
Prije korištenja sustava svi korisnici su se dužni prijaviti u isti, neovisno o ulozi. Korisnik se prijavljuje u sustav uz pomoć slučaja korištenja "Prijavi se u sustav". Spomenuti slučaj korištenja uključuje i slučaj korištenja "Provjera podataka" jer se u sustav ne možemo prijaviti bez da se provjere unešeni korisnički podaci. Sljedeća slika prikazuje slučaj korištenja "Prijavi se u sustav".

![Dijagram slučaja korištenja prijave](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/08bcd7781887790e3135c8d8d2425b0193d87981/Documentation/UC_Prijava.jpg)

***

Sljedeći dijagram (dijagram slijeda) opisuje kronološkim redoslijedom akcije koje nas vode kroz prijavu korisnika u kontekstu klasa unutar programskog koda te korisničkog sučelja. Korisnik ponajprije unosi svoje podatke te klikne na gumb "Prijavi se". Potom se iz događaja u klasi forme "FrmPrijava" poziva funkcija "PrijaviSe" klase "Repozitorij" te joj se prosljeđuju parametri korisničko ime i lozinka koji su uneseni u formu. Klasa Repozitorij dalje poziva funkciju "ProvjeriKorisnickePodatke" svoje instance klase Autentifikator te tako provjerava ispravnost unesenih korisničkih podataka. Navedena funkcija nam vraća korisnika kojemu pripadaju uneseni podaci. U slučaju da ne postoji, vraća null ili grešku. Ako je primila valjanog korisnika (tj. nije primila null) funkcija "PrijaviSe" klasi "FrmPrijava" vraća istinu. U suprotnom vraća laž. 

![Dijagram slijeda prijave](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/561a2ec75d311501c76989b691210f3a711a12ae/Documentation/SD_Prijava.jpg)

***

Funkcionalnost prijave je zamišljena tako da koristi nekoliko različitih klasa u programskom rješenju. Prva i polazna klasa je klasa forme prijave koja se otvara pri pokretanju aplikacije. Naravno klasa forme nam služi kao sučelje te nećemo u njoj raditi s podacima. U tu svrhu pozivamo klasu "Repozitorij" koja, kao što naziv sugerira, sadrži razne druge klase i objekte koji su neophodni za rad sustava. Jedan od tih objekata je "autentifikator", koji je objekt istoimene klase te koji služi autentificiranju korisničkih podataka. Naposljetku imamo i klasu samog korisnika u kojoj se nalaze podaci o nekom korisniku te klasa enumeracije "Uloga" koja sadrži nazive mogućih uloga korisnika.

![Dijagram klasa prijave](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/91ffba61aa7c76552b3d007950c2951aa7ef6ac2/Documentation/CD_Prijava.jpg)

***

Jedina tablica iz modela podataka koja je relevantna za funkcionalnost prijave je tablica "korisnici" u kojoj se nalaze podaci o korisniku. Podaci o korisniku su nam naravno potrebni da bi autentificirali podatke unesene u aplikaciju. Primarno nas zanimaju atributi "korisnicko_ime" te "lozinka".

![ERA model prijave](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/d74776ebed1272497ba5a81ddfbf84d2b0195bc8/Documentation/ERA_Prijava.jpg)

***

Sama forma prijave u aplikaciji se sastoji od dva label-a te dva pripadajuća textbox-a u koja se unose korisničko ime i lozinka. Nadalje na formi su dva gumba, jedan za potvrdu prijave a drugi za odustajanje od prijave.

![Forma prijave](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/dafc4fa95827f240c89b59f5c3f3c2830a300c5e/Documentation/Form_Prijava.jpg)

### 2.3.4 Detaljna specifikacija upravljanja filmom
S obzirom na to da se naš sustav koristi u kinima, lako je za zaključiti da će morati imati nekakvu funkcionalnost koja služi upravljanju filmovima. Upravljanje filmova je zadaća administratora te joj kao takvoj samo korisnik s ulogom administratora može pristupiti.

***

Administrator na raspolaganju ima slučaj korištenja "Upravljanje filmom" koji podrazumijeva pregledavanje filmova koji trenutno postoje, te tri dodatna slučaja korištenja koji proširuju upravljanje filmom. To su "Unesi film", "Obriši film" i "Ažuriraj film" i u njima se obavljaju aktivnosti unosa, uređivanja i brisanja filmova. Dijagram slučaja korištenja je prikazan na sljedećoj slici.

![Slučaj korištenja upravljanja filmom](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/78a556e1faa279777a19fd82deccca2c47f0e3ae/Documentation/UC_UpravljanjeFilmom.jpg)

***

Dijagram slijeda funkcionalnosti upravljanja filmom nam prikazuje kronološki redoslijed akcija koje korisnik izvršava u svrhu dodavanja, uređivanja i uklanjanja filmova. U svrhu demonstracije su sva tri slučaja korištenja prikazana na istom dijagramu slijeda i to tako da se korisnik već nalazi na formi za upravljanje filmovima te prvo briše postojeći film, zatim uređuje postojeći film te naposljetku dodaje novi film na listu. Neposredno prije prve akcije tj. brisanja filma je prikazano pozivanje funkcije "OsvjeziFilmove" čija svrha je naravno osvježavanje liste filmova koja se prikazuje u formi upravljanja filmovima. Iako je "OsvjeziFilmove" privatna funkcija te se kao takva ne bi trebala prikazivati na dijagramu slijeda, unutar nje se poziva funkcija "DohvatiFilmove" klase "RepozitorijFilmovi" te sam stoga smatrao da vrijedi pokazati i tu vezu, barem pri prvom pozivanju funkcije. Sva pozivanja nakon prvog su samo označena rekurzivnom funkcijom "OsvjeziFilmove" u svrhu lakšeg razumijevanja i urednosti dijagrama. 

Ako želi obrisati film korisnik mora odabrati željeni film iz liste filmova te kliknuti na gumb "Obriši film". Nakon što korisnik klikne na gumb, forma "FrmUpravljanjeFilmovima" poziva funkciju "UkloniFilm" klase "RepozitorijFilmovi" te poziva svoju funkciju "OsvježiFilmove". 

U slučaju da korisnik želi urediti postojeći film on mora odabrati željeni film iz liste filmova te kliknuti na gumb "Uredi film". Nakon klika, forma "FrmUpravljanjeFilmovima" kreira novu formu "FrmDodajUrediFilm" koja se zatim korisniku prikazuje na ekranu u obliku dijaloga s već unesenim trenutnim informacijama o odabranom filmu. Korisnik tada izmjenjuje što god želi te potvrđuje klikom na "Potvrdi". Nakon klika na gumb "Potvrdi", forma "FrmDodajUrediFilm" poziva funkciju "UrediFilm" klase "RepozitorijFilmovi" te se zatvara. Forma "FrmUpravljanjeFilmovima" tada poziva svoju funkciju "OsvjeziFilmove" 

Ako korisnik pak želi dodati novi film postupak je gotovo identičan uređivanju postojećeg filma. Razlika je u tome što korisnik ne mora odabrati film iz liste filmova (jer kreira novi) te se forma "FrmDodajUrediFilm" naravno ne prikazuje s već postojećim podacima već su textbox-ovi prazni. Korisnik tada ispunjava sve podatke te klikom na gumb "Potvrdi" nastavlja. Nakon klika forma "FrmDodajUrediFilm" poziva funkciju "DodajFilm" klase "RepozitorijFilmovi" i zatvara se. Naposljetku forma "FrmUpravljanjeFilmovima" poziva funkciju "OsvjeziFilmove".

Sljedeća slika prikazuje opisan slijed.

![Dijagram slijeda upravljanja filmom](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/78a556e1faa279777a19fd82deccca2c47f0e3ae/Documentation/SD_UpravljanjeFilmom.jpg)

***

Da bi u potpunosti razumjeli funkcionalnost upravljanja filmom potrebno je sagledati klase koje ona sadrži. Početna klasa je forma "FrmUpravljanjeFilmovima" koja se otvara prilikom odabira sučelja za upravljanje filmovima. Osim nje potrebna je još jedna forma - "FrmDodajUrediFilm" koja kao što naziv sugerira služi za uređivanje i dodavanje filmova. Ni jedna ni druga forma naravno ne rade direktno s podacima već samo služe kao sučelja između programskog koda i korisnika, tako da nam je potrebna i klasa "RepozitorijFilmovi" u kojoj se nalaze sve metode izvršavanja funkcionalnosti. Sve tri klase se koriste klasom "Film" koja služi za opisivanje filma, a klasa "RepozitorijFilmovi" koristi i klasu "BazaPodataka" uz pomoć koje pristupa podacima iz baze podataka. Dijagram klasa je prikazana na sljedećoj slici.

![Dijagram klasa upravljanja filmom](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/08bcd7781887790e3135c8d8d2425b0193d87981/Documentation/CD_UpravljanjeFilmom.jpg)

***

Funkcionalnosti upravljanja filmovima su iz modela podataka potrebne tablice "filmovi" te "povijest_cijena".
Tablica "filmovi" sadrži sve osnovne informacije o filmu poput naziva, trajanja, imena i prezimena redatelja, kratkog opisa te cijene karte za film. Tablica "povijest_cijena" je pokušaj uvođenja temporalnosti u našu bazu podataka na primjeru mijenjanja cijene karte za određeni film kroz neki period vremena. U tablicu "povijest_cijena" zapisujemo identifikacijsku oznaku ("id_filma"), trenutnu cijenu karte te datum promjene cijene karte ("od_datum"). Ideja je da se atribut "do_datuma" ostavi prazan te se ispuni kod unošenja sljedeće promijene cijene. Isječak modela podataka relevantan za funkcionalnost upravljanja filmova se nalazi na sljedećoj slici.

![ERA model upravljanja filmom](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/78a556e1faa279777a19fd82deccca2c47f0e3ae/Documentation/ERA_UpravljanjeFilmom.jpg)

***

Forma upravljanja filmom se sastoji od elementa data grid view u kojem se prikazuje lista filmova te tri gumba koji služe za dodavanje, uređivanje i brisanje tih filmova. 

![Forma upravljanje filmom](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/561a2ec75d311501c76989b691210f3a711a12ae/Documentation/Form_UpravljanjeFilmom.jpg)


Forma dodavanje filma se otvara prilikom klika na gumb "Dodaj film" na formi upravljanja filmom te se sastoji on pet parova label-a i textbox-a u koji se unosi naziv filma, trajanje filma, redatelj, cijena karte te kratki opis. Na dnu forme se nalaze dva gumba - "Potvrdi" i "Odustani".

![Forma dodavanje filma](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/561a2ec75d311501c76989b691210f3a711a12ae/Documentation/Form_DodajFilm.jpg)


Forma uređivanja filma se otvara klikom na gumb "Uredi film" na na formi upravljanja filmom te je strukturno identična formi dodavanja filma. Jedina razlika je što su podaci već popunjeni te je omogućeno uređivanje istih.

![Forma uređivanje filma](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/561a2ec75d311501c76989b691210f3a711a12ae/Documentation/Form_UrediFilm.jpg)

Forme dodavanje i uređivanje filma su u biti dva različita stanja iste forme.

### 2.3.5 Detaljna specifikacija upravljanja terminom prikazivanja filma
Nakon što su definirane kino dvorane te filmovi, moguće je spojiti to dvoje i dodati vremenski element te tako definirati termine prikazivanja filmova. 

***

Zaposlenik, tj. Administrator kod funkcionalnosti upravljanja terminom prikazivanja filma ima mogućnost tri slučaja korištenja. Ta tri slučaja su, kao i kod upravljanja filmovima i korisnicima, "Dodaj", "Ažuriraj" i "Obriši termin prikazivanja". Dijagram slučaja korištenja je prikazan na sljedećoj slici.

![Slučaj korištenja upravljanja terminima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/fe375ec83c355ceb6d1cde999b6ed7906905bc69/Documentation/UC_UpravljanjeTerminima.jpg)

***

Dijagramom slijeda prikazujemo slijed korištenja funkcija i interakcija između klasa prilikom korištenja funkcionalnosti upravljanja terminima prikazivanja filma. Pretpostavka je da se korisnik već nalazi u sučelju za upravljanje terminima. Za početak prikazujemo funkciju "OsvjeziTermine" koja je privatna funkcija forme FrmUpravljanjeTerminima ali u sebi sadrži poziv javnih funkcija klase "RepozitorijTermini". U slučaju da je korisnik označio checkbox "samo danas" onda se poziva funkcija "DohvatiDanasnjeTermine" dok se u suprotnom poziva funkcija "DohvatiTermine". U oba slučaja se funkcije proslijeđuje parametar "idDvorane" što znači da prije nego što počne raditi s terminima, korisnik mora odabrati dvoranu za koju želi vidjeti termine. Nakon odabira se forma osvježava te se prikazuju termini. Korisnik tada može odabrati jedan od termina te klikom na "Ukloni termin" obrisati termin.
Termin se briše tako da forma poziva funkciju "UkloniTermin" iz klase "RepozitorijTermini" te joj kao parametar šalje objekt "Termin" iz dataGridView-a. Nakon izvršenja te metode se prikaz termina osvježava klasom "OsvjeziTermine".

U slučaju da korisnik želi urediti termin on također bira termin te klika na gumb "Uredi termin". Klikom na gumb se prikazuje forma "FrmDodajUrediTermin" s već ispunjenim podacima o odabranom terminu. Korisnik tada mijenja željene podatke te klika na gumb "Potvrdi". Ponovno se poziva funkcija klase "RepozitorijTermini" i ponovno joj se prosljeđuje objekt Termin, no ovaj put je to funkcija "UrediTermin". Nakon izlaska iz forme "FrmDodajUrediFilm" prikaz termina se osvježava.

Ako korisnik pak želi dodati novi termin tada samo klikne na gumb "Dodaj termin" te u formu "FrmDodajUrediTermin", koja se sada prikazuje bez unaprijed unesenih podataka, unosi potrebne podatke (odabire film, postavlja datum i vrijeme) i klikne na gumb "Potvrdi". Forma se potom zatvara te se prikaz termina osvježava.

![Dijagram slijeda upravljanja terminima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/fe375ec83c355ceb6d1cde999b6ed7906905bc69/Documentation/SD_UpravljanjeTerminima.jpg)

***

Skup klasa potreban za izvršavanje funkcionalnosti upravljanja terminima prikazivanja filma se sastoji od dvije forme - "FrmUpravljanjeTerminima" i "FrmDodajUrediTermin", jedne klase repozitorija u kojoj se nalaze metode za rad s podacima, jedne klase za spajanje na bazu podataka te tri klase potrebnih objekata - "Film", "Termin" i "Dvorana". Obe forme se koriste klasom repozitorija jer same ne rade direktno s podacima, a početna forma se koristi i formom za dodavanje/uređivanje termina. Klasa za bazu podataka je korištena samo od strane klase repozitorija dok su tri objektne klase korištene od strane klase repozitorija te obje forme.

![Dijagram klasa upravljanja terminima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/fe375ec83c355ceb6d1cde999b6ed7906905bc69/Documentation/CD_UpravljanjeTerminima.jpg)

***

Funkcionalnost upravljanja terminima prikazivanja filma se u bazi podataka koristi tablicama "kina", "filmovi", "dvorane" i "termini_prikazivanja", te dodatnom tablicom "prikazuje_se" koja služi kao veza više naprema više između tablica "filmovi" i "kina". Tablica "termini_prikazivanja" sadrži sve termine prikazivanja i podatke o njima te se može percipirati kao dodatna tablica veze između tablica "filmovi" i "dvorane" ali ona to nije pa tako ima svoj ne-kompozitni primarni ključ te vanjske ključeve na navedene tablice. Model podataka je prikazan na sljedećoj slici.

![Model podataka upravljanja terminima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/fe375ec83c355ceb6d1cde999b6ed7906905bc69/Documentation/ERA_UpravljanjeTerminom.jpg)

***

Početna forma istoimene funkcionalnosti na sebi sadrži dataGridView element u kojem se nalaze podaci o terminima prikazivanja filmova. Ispod tog elementa se nalaze tri gumba za dodavanje, uređivanje i uklanjanje termina, checkbox koji služi za prebacivanje pogleda između svih termina i termina samo na današnji dan te combobox-a u kojem je potrebno odabrati dvoranu za koju će se prikazivati termini.

![Poočetna forma upravljanja terminima](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/fe375ec83c355ceb6d1cde999b6ed7906905bc69/Documentation/Form_UpravljanjeTerminima.jpg)

***

Kao i kod funkcionalnosti upravljanja filmovima, forma za dodavanje/uređivanje termina ima dva moguća oblika.
Prvi oblik je onaj za dodavanje novog termina te se u njemu forma pojavljuje pritiskom na gumb "Dodaj termin". U ovom slučaju forma nema nikakve podatke unaprijed unesene.

![Forma dodaj termin](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/fe375ec83c355ceb6d1cde999b6ed7906905bc69/Documentation/Form_DodajTermin.jpg)

U slučaju da se pak klikne na gumb "Uredi termin", forma se prikazuje s unaprijed unesenim podacima odabranog termina.

![Forma uredi termin](https://github.com/foivz/pi22-mmihaljev-arados-rmilosevi/blob/fe375ec83c355ceb6d1cde999b6ed7906905bc69/Documentation/Form_UrediTermin.jpg)
