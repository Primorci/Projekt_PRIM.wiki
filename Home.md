# Overview

Dobrodošli v projektu Sistem za zaznavanje nevarnosti in kakovosti na cesti! Namen tega projekta je izboljšati varnost v cestnem prometu z odkrivanjem nevarnosti na cesti, prepoznavanjem vrst cest in ocenjevanjem kakovosti cest z uporabo video in giroskopskih podatkov.

V sklopu projekta "Umetna inteligenca v avtonomni vožnji" smo se člani skupine odločili razviti aplikacijo, ki bo preverjala nevarnosti na cestišču, vrsto cestišča (asfalt ali makadam) in kakovost cestišča. Ker skupino sestavljamo trije člani, je vsak prevzel eno od omenjenih preverjanj.

Projekt smo začeli z izvedbo potrebnih snemanj, ki smo jih nato uporabili pri razvoju aplikacije. Za potrebe projekta smo posneli aktivno vožnjo z avtomobilom, pri čemer smo telefonsko kamero namestili v smeri vožnje. Poleg tega smo zabeležili tudi tresljaje med vožnjo, saj je ocena kakovosti cestišča temeljila na teh podatkih. Tresljaje smo beležili s pomočjo telefonskega žiroskopa in na podlagi teh posnetkov določili ustrezne pragove za oceno kakovosti cestišča v intervalih.

Kakovost cestišča delimo v tri razrede: slabo (rdeče), srednje (oranžno) in dobro (zeleno). Pragove smo določili glede na število vrhov v 2D signalu Y-osi žiroskopa, pri čemer smo upoštevali večjo količino posnetkov.

Pri preverjanju nevarnosti in vrste cestišča smo morali v vseh teh posnetkih označiti predmete, ki jih želimo, da jih program preverja. To smo sprva storili s programom LabelStudio, ki ga je kasneje nadomestil program Roboflow, saj smo ga lažje uporabili v algoritmu YOLO.

Nadaljevali smo z raziskovanjem algoritmov, ki bi bili najbolj primerni za prepoznavanje objektov na slikah. Zaključili smo, da uporabimo YOLO v5, in po uspešnem testiranju smo bili z njegovim delovanjem dovolj zadovoljni, da smo ga uporabili v aplikaciji. Algoritem je bilo najprej treba natrenirati, kar je vzelo precej časa. Za približno 800 slik je računalnik porabil približno 11 ur. Želeli smo uporabiti čim več slik, saj to omogoča bolj zanesljivo in natančno uporabo.

Na spodnjih dveh slikah so prikazani rezultati treniranja modela YOLO v5. Sliki prikazujeta različne metrike, kot so izguba okvirjev, izguba objektov, izguba klasifikacije, natančnost, priklic in povprečna natančnost (mAP).

![rezultati treniranja - Nevarnosti](images/resultsDanger.png)
*Slika 1: Rezultati treniranja - Nevarnosti*
![rezultati treniranja - Tip](images/resultsType.png)
*Slika 2: Rezultati treniranja - Tip*

### Opis Grafov

- **Train/Box Loss, Train/Obj Loss, Train/Cls Loss:** Prikazujejo zmanjšanje izgub pri treniranju za okvirje, objekte in klasifikacijo skozi epohe.
- **Val/Box Loss, Val/Obj Loss, Val/Cls Loss:** Prikazujejo zmanjšanje izgub pri validaciji za okvirje, objekte in klasifikacijo skozi epohe.
- **Metrics/Precision:** Natančnost modela se je s treniranjem znatno izboljšala.
- **Metrics/Recall:** Priklic modela se je prav tako znatno izboljšal.
- **Metrics/mAP 0.5, Metrics/mAP 0.5:0.95:** Povprečna natančnost modela pri različnih vrednostih IoU (Intersection over Union) je pokazala visoko zmogljivost modela.

Na prvi sliki opazimo, da se vse metrike skozi treniranje izboljšujejo, kar kaže, da se model skozi epohe učinkovito in hitro uči ter je na koncu pripravljen za uporabo v realnih situacijah pri snemanju. Na drugi sliki pa vidimo, da se model skozi epohe ne uči tako učinkovito kot na prvi sliki. Ugotovili smo, da je razlog za to uporaba precej manjšega števila slik za učenje tipa cestišča ter dejstvo, da je bilo označevanje slik za ta tip veliko bolj zahtevno in zamudno delo v primerjavi z označevanjem slik za nevarnosti na cestišču. Kljub temu to ne pomeni, da model ne deluje pravilno.

Za določitev kakovosti smo izvedli več meritev in testiranj pravilnih pragov za Y-os. Opravili smo teste z aktivnimi vožnjami po različnih vrstah in kakovosteh cestišč ter ugotovili, da bomo prag razdelili na tri dele. Najnižja kakovost, označena z rdečo barvo, se začne pri Y-os 2 in naprej. Oranžni prag ustreza povprečni kakovosti cestišč in se razteza od 0,25 do 2 Y-osi. Zeleni prag pa predstavlja najvišjo kakovost in je definiran z območjem od 0 do 0,25 v Y-osi. 

# Namen in cilji

Glavni cilj tega projekta je povečati varnost v cestnem prometu za različne skupine uporabnikov z zagotavljanjem sprotnega zaznavanja nevarnosti na cesti, prepoznavanja vrst cest in ocene kakovosti cest. Cilji vključujejo:

- **Zaznavanje nevarnosti:** Prepoznavanje morebitnih nevarnosti na cesti.
- **Identifikacija vrste ceste:** Razlikovanje med asfaltnimi in makadamskimi cestami.
- **Ocena kakovosti:** Ocenjevanje kakovosti ceste z uporabo giroskopskih podatkov za kategorizacijo v tri stopnje: slabo, povprečno in dobro.

## Ključne funkcije

- **Zaznavanje nevarnosti v realnem času:** Uporaba modelov YOLO v5 za zaznavanje in poudarjanje nevarnosti na cesti v video virih.
- **Razvrstitev po vrsti ceste:** Ugotavljanje, ali je cesta asfaltna ali makadamska, z uporabo tehnik obdelave slik.
- **Ocena kakovosti cest:** Uporaba giroskopskih podatkov za oceno in kategorizacijo kakovosti cest.

## Target User Groups

Projekt je zasnovan tako, da koristi vsem udeležencem v prometu, vključno z, vendar ne omejeno na:

- **Vozniki tovornjakov:** Da bi se izognili nevarnostim na cesti in zagotovili varen prevoz.
- **Motoristi:** Za varno navigacijo z prepoznavanjem vrst cest.
- **Vzdrževalci cest:** za hitro prepoznavanje in popravilo poškodovanih cest.
- **Starši:** Zagotoviti varnost otrok z zaznavanjem nevarnosti na cesti.
- **Dostavljavci:** Za optimizacijo poti in izogibanje slabim razmeram na cestah.
- **Reševalci:** Za varno in hitro navigacijo do nujnih mest.

## Kako začeti

Če želite začeti uporabljati sistem za zaznavanje nevarnosti na cesti in kakovosti, si oglejte naslednje razdelke:

- [Specifikacije projekta](Specifikacije-projekta)
- [Navodila za namestitev in prijavo](Navodila-za-namestitev-in-prijavo)
- [Ključni primeri uporabe](Key-Use-Cases)
- [Dokumentacija o implementiranih funkcijah](Dokumentacija-o-implementiranih-funkcijah)