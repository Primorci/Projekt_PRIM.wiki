# Namen projekta

V sklopu projekta "Umetna inteligenca v avtonomni vožnji" smo se člani skupine odločili razviti aplikacijo, ki bo preverjala nevarnosti na cestišču, vrsto cestišča (asfalt ali makadam) in kakovost cestišča. Ker skupino sestavljamo trije člani, je vsak prevzel eno od omenjenih preverjanj.

# Opis rešitve

Projekt smo začeli z izvedbo potrebnih snemanj, ki smo jih nato uporabili pri razvoju aplikacije. Za potrebe projekta smo posneli aktivno vožnjo z avtomobilom, pri čemer smo telefonsko kamero namestili v smeri vožnje. Poleg tega smo zabeležili tudi tresljaje med vožnjo, saj je ocena kakovosti cestišča temeljila na teh podatkih. Tresljaje smo beležili s pomočjo telefonskega žiroskopa in na podlagi teh posnetkov določili ustrezne pragove za oceno kakovosti cestišča v intervalih.

Kakovost cestišča delimo v tri razrede: slabo (rdeče), srednje (oranžno) in dobro (zeleno). Pragove smo določili glede na število vrhov v 2D signalu Y-osi žiroskopa, pri čemer smo upoštevali večjo količino posnetkov.

Pri preverjanju nevarnosti in vrste cestišča smo morali v vseh teh posnetkih označiti predmete, ki jih želimo, da jih program preverja. To smo sprva storili s programom LabelStudio, ki ga je kasneje nadomestil program Roboflow, saj smo ga lažje uporabili v algoritmu `YOLO` .

Nadaljevali smo z raziskovanjem algoritmov, ki bi bili najbolj primerni za prepoznavanje objektov na slikah. Zaključili smo, da uporabimo `YOLOv5`, in po uspešnem testiranju smo bili z njegovim delovanjem dovolj zadovoljni, da smo ga uporabili v aplikaciji. Algoritem je bilo najprej treba natrenirati, kar je vzelo precej časa. Za približno 800 slik je računalnik porabil približno 11 ur. Želeli smo uporabiti čim več slik, saj to omogoča bolj zanesljivo in natančno uporabo.

`YOLOv5` smo natrenirali z pomočjo naslednje kode:
```bash
python train.py --img 640 --batch 16 --epochs 100 --data data.yaml --weights yolov5s.pt
```
- **train.py** je že v naprej pripravljena skripta katero smo dobili od [YOLOv5](https://github.com/ultralytics/yolov5) repositorja
- **img** definira velikost slik, ki bodo bile testirane
- **batch** definira velikost serij, ki bodo obdelane
- **epochs** definira števolo epoch-ov
- **data** definira kakšni so podatki in kje se nahaja podatkovna baza z slikami
- **weights** začne z vnaprej pripravljenimi utežmi za boljšo začetno zmogljivost

Na spodnjih dveh slikah so prikazani rezultati treniranja modela `YOLOv5`. Sliki prikazujeta različne metrike, kot so izguba okvirjev, izguba objektov, izguba klasifikacije, natančnost, priklic in povprečna natančnost (mAP).

![rezultati treniranja - Nevarnosti](images/resultsDanger.png)

*Slika 1: Rezultati treniranja - Nevarnosti*

![rezultati treniranja - Tip](images/resultsType.png)

*Slika 2: Rezultati treniranja - Tip*

## Opis Grafov

- **Train/Box Loss, Train/Obj Loss, Train/Cls Loss:** Prikazujejo zmanjšanje izgub pri treniranju za okvirje, objekte in klasifikacijo skozi epohe.
- **Val/Box Loss, Val/Obj Loss, Val/Cls Loss:** Prikazujejo zmanjšanje izgub pri validaciji za okvirje, objekte in klasifikacijo skozi epohe.
- **Metrics/Precision:** Natančnost modela se je s treniranjem znatno izboljšala.
- **Metrics/Recall:** Priklic modela se je prav tako znatno izboljšal.
- **Metrics/mAP 0.5, Metrics/mAP 0.5:0.95:** Povprečna natančnost modela pri različnih vrednostih IoU (Intersection over Union) je pokazala visoko zmogljivost modela.

Na prvi sliki opazimo, da se vse metrike skozi treniranje izboljšujejo, kar kaže, da se model skozi epohe učinkovito in hitro uči ter je na koncu pripravljen za uporabo v realnih situacijah pri snemanju. Na drugi sliki pa vidimo, da se model skozi epohe ne uči tako učinkovito kot na prvi sliki. Ugotovili smo, da je razlog za to uporaba precej manjšega števila slik za učenje tipa cestišča ter dejstvo, da je bilo označevanje slik za ta tip veliko bolj zahtevno in zamudno delo v primerjavi z označevanjem slik za nevarnosti na cestišču. Kljub temu to ne pomeni, da model ne deluje pravilno.

Za določitev kakovosti smo izvedli več meritev in testiranj pravilnih pragov za Y-os. Opravili smo teste z aktivnimi vožnjami po različnih vrstah in kakovosteh cestišč ter ugotovili, da bomo prag razdelili na tri dele. Najnižja kakovost, označena z rdečo barvo, se začne pri Y-os 2 in naprej. Oranžni prag ustreza povprečni kakovosti cestišč in se razteza od 0,25 do 2 Y-osi. Zeleni prag pa predstavlja najvišjo kakovost in je definiran z območjem od 0 do 0,25 v Y-osi. 

# Funkcionalne zahteve

## Zaznavanje nevarnosti:

### Funkcionalnost

![Primer nevarnosti na cestišču - Panela](images/exampleDangerPanel.png)

*Slika 3: Primer nevarnosti na cestišču - Panela*

Funkcionalnost zaznavanja nevarnosti v naši aplikaciji uporablja `YOLOv5` algoritem za analizo video posnetkov in senzorskih podatkov v realnem času. Ta zmožnost omogoča prepoznavanje kritičnih razmer na cesti, in sicer plošč in smetnjakov. Z nenehnim spremljanjem okolice sistem povečuje varnost in zagotavlja uporabne vpoglede za različne skupine uporabnikov.

### Uporabljena tehnologija in modeli
Za zaznavanje nevarnosti uporabljamo `YOLOv5` (You Only Look Once, različica 5), ​​vrhunski model globokega učenja, znan po svoji hitrosti in natančnosti pri nalogah zaznavanja predmetov. `YOLOv5` je še posebej primeren za našo aplikacijo zaradi svoje zmožnosti učinkovitega zaznavanja več objektov znotraj enega okvira. Model je bil usposobljen na označenih naborih podatkov, kar zagotavlja zanesljivo delovanje v različnih scenarijih in okoljskih pogojih.

Aplikacija prav tako pošilja podatke posredniku `MQTT` in `Prometheusu`, kar izboljša našo sposobnost učinkovite analize in spremljanja ključnih meritev med delovanjem. Podatki, poslani `MQTT`, vključujejo ključne kazalnike uspešnosti, kot so hitrost obdelave okvirja, število zaznavanja, povprečno zaupanje in zakasnitev zaznavanja.

- **Hitrost obdelave okvirja**: Ta metrika je ključnega pomena za ocenjevanje učinkovitosti obdelave okvirjev v aplikaciji. Pomaga nam spremljati, kako hitro se obdelajo okvirji, kar je bistveno za aplikacije v realnem času, kjer pravočasna obdelava neposredno vpliva na zmogljivost in odzivnost.

- **Število zaznavanja**: Ta podatkovna točka označuje število zaznav, ki jih je opravila aplikacija v določenem časovnem okviru. Omogoča vpogled v pogostost in obseg zaznav, kar je dragoceno za razumevanje delovne obremenitve in trendov delovanja sistema za zaznavanje.

- **povprečno zaupanje**: Ta metrika meri povprečno stopnjo zaupanja zaznav, ki jih izvede aplikacija. Pomaga oceniti zanesljivost in natančnost zaznav skozi čas, kar nam omogoča, da prilagodimo pragove ali algoritme, če je potrebno, da ohranimo visoko natančnost zaznave.

- **zakasnitev zaznavanja**: Zakasnitev zaznavanja se nanaša na čas, ki je potreben, da aplikacija zazna in obdela dogodek od trenutka, ko se zgodi. Spremljanje zakasnitve zaznavanja je ključnega pomena za zagotavljanje pravočasnih odzivov in zmanjšanje zamud pri kritičnih aplikacijah.

S pošiljanjem teh metrik `MQTT` in `Prometheusu` lahko izvajamo spremljanje v realnem času, ustvarjamo pronicljive analitike in takoj prepoznamo ozka grla ali anomalije v delovanju. Ta pristop, ki temelji na podatkih, nam omogoča optimizacijo delovanja aplikacije, izboljšanje splošne zanesljivosti in izboljšanje uporabniške izkušnje z zagotavljanjem pravočasnih in natančnih zaznav.

## Identifikacija tipa cestišča:

### Funkcionalnost

![Primer tipa cestišča - Asfalt](images/exampleTypeAsphalt.png)

*Slika 4: Primer tipa cestišča - Asfalt*

Funkcionalnost identifikacije tipa cestišča v naši aplikaciji uporablja `YOLOv5` algoritem za analizo video posnetkov in senzorskih podatkov v realnem času. Ta zmožnost omogoča prepoznavanje različnih tipov cestišča, in sicer asfalt ali makedam. Z nenehnim spremljanjem okolice sistem povečuje varnost in zagotavlja uporabne vpoglede za različne skupine uporabnikov.

### Uporabljena tehnologija in modeli
Za zaznavanje nevarnosti uporabljamo `YOLOv5` (You Only Look Once, različica 5), ​​vrhunski model globokega učenja, znan po svoji hitrosti in natančnosti pri nalogah zaznavanja predmetov. `YOLOv5` je še posebej primeren za našo aplikacijo zaradi svoje zmožnosti učinkovitega zaznavanja več objektov znotraj enega okvira. Model je bil usposobljen na označenih naborih podatkov, kar zagotavlja zanesljivo delovanje v različnih scenarijih in okoljskih pogojih.

Aplikacija prav tako pošilja podatke posredniku `MQTT` in `Prometheusu`, kar izboljša našo sposobnost učinkovite analize in spremljanja ključnih meritev med delovanjem. Podatki, poslani `MQTT`, vključujejo ključne kazalnike uspešnosti, kot so hitrost obdelave okvirja, število zaznavanja, povprečno zaupanje in zakasnitev zaznavanja.

- **Hitrost obdelave okvirja**: Ta metrika je ključnega pomena za ocenjevanje učinkovitosti obdelave okvirjev v aplikaciji. Pomaga nam spremljati, kako hitro se obdelajo okvirji, kar je bistveno za aplikacije v realnem času, kjer pravočasna obdelava neposredno vpliva na zmogljivost in odzivnost.

- **Število zaznavanja**: Ta podatkovna točka označuje število zaznav, ki jih je opravila aplikacija v določenem časovnem okviru. Omogoča vpogled v pogostost in obseg zaznav, kar je dragoceno za razumevanje delovne obremenitve in trendov delovanja sistema za zaznavanje.
exampleQuality
- **povprečno zaupanje**: Ta metrika meri povprečno stopnjo zaupanja zaznav, ki jih izvede aplikacija. Pomaga oceniti zanesljivost in natančnost zaznav skozi čas, kar nam omogoča, da prilagodimo pragove ali algoritme, če je potrebno, da ohranimo visoko natančnost zaznave.

- **zakasnitev zaznavanja**: Zakasnitev zaznavanja se nanaša na čas, ki je potreben, da aplikacija zazna in obdela dogodek od trenutka, ko se zgodi. Spremljanje zakasnitve zaznavanja je ključnega pomena za zagotavljanje pravočasnih odzivov in zmanjšanje zamud pri kritičnih aplikacijah.

S pošiljanjem teh metrik MQTT in `Prometheusu` lahko izvajamo spremljanje v realnem času, ustvarjamo pronicljive analitike in takoj prepoznamo ozka grla ali anomalije v delovanju. Ta pristop, ki temelji na podatkih, nam omogoča optimizacijo delovanja aplikacije, izboljšanje splošne zanesljivosti in izboljšanje uporabniške izkušnje z zagotavljanjem pravočasnih in natančnih zaznav.

## Ocena kakovosti:

### Funkcionalnost

![Primer kvalitete cestišča](images/exampleQuality.png)

*Slika 5: Primer kvalitete cestišča*

Aplikacija v realnem času obravna podatke pridobljene iz žiroskopa in to hrani v .csv datoteko z 20Hz na sekundo. Iz .csv datoteke bere gibanje Y-osi katero sproti izrisuje na graf in barva signal glede na določen prag. Ima 3 razrede dobro (zeleno), vredu (rumeno) in slabo (rdeče). Za lažje predstavljanje kje je prag lahko uporabimo debug gumb, kateri bo nato izrisal pragove z (-------) črtami. 

Aplikacija prav tako pošilja podatke posredniku `MQTT` in `Prometheusu`, kar izboljša našo sposobnost učinkovite analize in spremljanja ključnih meritev med delovanjem. Podatki, poslani `MQTT`, vključujejo ključne kazalnike uspešnosti, kot so čas obdelave, barva segmenta, podatki segmenta min, podatki segmenta max.

- **Čas obdelave**: Ta metrika je ključnega pomena za ocenjevanje učinkovitosti obdelave podatkov v aplikaciji. Meri, kako hitro se podatki obdelajo od trenutka, ko vstopijo v sistem, do končne obdelave. To je ključno za zagotavljanje odzivnosti sistema in optimizacijo časovnih zamikov pri procesiranju.

- **Barva segmenta**: Ta podatkovna točka opisuje barvo segmenta, ki je zaznana s strani aplikacije v določenem časovnem obdobju. Zapisuje število posameznih barv segmentov, kar omogoča spremljanje sprememb v distribuciji barv in omogoča analizo trendov ter oceno obremenitve sistema.

- **Podatki segmenta min**: Ta metrika meri minimalne podatke, ki jih aplikacija zazna v posameznem segmentu. Pomaga pri ocenjevanju natančnosti in zanesljivosti zaznavanja ter omogoča prilagoditev pragov, da se ohrani visoka natančnost.

- **Podatki segmenta max**: Merjenje maksimalnih podatkov v segmentu je ključno za spremljanje največjih zakasnitev pri zaznavi dogodkov. S tem se zagotavlja pravočasnost odziva aplikacije na dogodke in zmanjšuje možnost zamud pri kritičnih operacijah.

S pošiljanjem teh metrik `MQTT` in `Prometheusu` lahko izvajamo spremljanje v realnem času, ustvarjamo pronicljive analitike in takoj prepoznamo ozka grla ali anomalije v delovanju. Ta pristop, ki temelji na podatkih, nam omogoča optimizacijo delovanja aplikacije, izboljšanje splošne zanesljivosti in izboljšanje uporabniške izkušnje z zagotavljanjem pravočasnih in natančnih zaznav.