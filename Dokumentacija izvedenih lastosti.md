Skozi semester smo pri projektu veliko delali samostojno, pa tudi v okviru semestrskih projektov. Nekateri izdelki, ki smo jih ustvarili pri predmetih, so nam zelo koristili in smo jih vključili v končno aplikacijo, medtem ko drugi niso bili tako uporabni.

V tem delu bomo podrobneje predstavili vse lastnosti, ki smo jih razvili v Jiri in pri ostalih predmetih.

## SIS: Predobdelava in augmentiranje podatkov
Pri predmetu **Signali in slike** smo najprej zbirali podatke. V našem primeru smo zbirali videoposnetke in podatke iz giroskopa.

Za to projektno delo je moral vsak član ekipe pripraviti Python modul **augmentacija**, ki vsebuje funkcijo `transform()`, v kateri je definirano zaporedje izbranih augmentacij za naše podatke.

Vsak član ekipe je moral izbrati nekaj augmentacij za naše podatke. Večinoma smo se vsi strinjali, da uporabimo augmentaciji `flip_image()` in `add_noise()`. Vendar pa v našem projektu nismo uporabili nobene izmed teh augmentacij, ki smo jih ustvarili. Edina augmentacija, ki nam je bila pri projektu uporabna, je bila `resize_image()`.

Pri tej nalogi je moral vsak član ekipe ustvariti svojo implementacijo, zato so nastale tri različne, vendar podobne funkcionalnosti.

V **Jiri** lahko najdemo Epic s projektnim delom na [PRIM-63](https://primorci.atlassian.net/browse/PRIM-63) s naslovom:
> SIS: Projektno delo - Predobdelava in augmentiranje podatkov.

V Epicu so ustvarjeni posamezni taski za vsakega člana ekipe.

## UI: Projektna naloga 1
Pri predmetu **Umetna inteligenca** smo morali implementirati detekcijo in prepoznavo slik, videa ali zvoka s pomočjo nevronske mreže. V našem primeru smo morali razviti sistem za detekcijo objektov na slikah, pri čemer smo video posnetke razdelili na posamezne sličice in procesirali vsako sličico, ki se je pojavila ob vsaki polni sekundi.

Za detekcijo objektov na cestišču in prepoznavanje tipa cestišča smo uporabili algoritem `YOLOv5`, ki smo si ga nalozili s pomocjo njihovega [repositorja](https://github.com/ultralytics/yolov5). Ker smo se s tem algoritmom šele spoznavali, smo razvili "demo" različico aplikacije, ki je že vključevala predhodno treniran `YOLOv5` algoritem. Preko te aplikacije smo obdelali video posnetke, ki smo jih pridobili pri predmetu Signali in slike, algoritem pa je označil objekte, ki jih je že poznal.

<div style="display: flex; justify-content: space-between;">
  <img src="images/demoYolo1.jpg" alt="Demo Applikacija - YOLO 1" style="width: 40%;"/>
  <img src="images/demoYolo2.jpg" alt="Demo Applikacija - YOLO 2" style="width: 40%;"/>
</div>

*Slika 1: Demo Applikacija - YOLO*

Poleg tega smo ustvarili tudi "demo" aplikacijo, ki bere in prepoznava podatke iz giroskopa z vnaprej določenimi pragovi za dobro, normalno in slabo os y giroskopa.

![Demo Applikacija - Giroskop](images/demoQualityApp.png)

*Slika 2: Demo Applikacija - Giroskop*

V **Jiri** lahko najdemo Epic s projektnim delom na [PRIM-71](https://primorci.atlassian.net/browse/PRIM-71) s naslovom:
> UI: 1. projektno delo - Demo aplikacija

V Epicu so ustvarjeni posamezni taski za obe "demo" aplikaciji.

## URG: 3D Konveksna lupina
Pri predmetu **Uvod v računalniško geometrijo** smo se pri tej projektni nalogi soočili z ustvarjanjem konveksne lupine s pomočjo algoritma `QuickHull` nad naključno generiranimi točkami v 3D okolju.

Delo smo si razdelili na naslednje korake: začetno generiranje naključnih točk v 3D okolju, tvorba tetraedra, implementacija razreda Triangle in konstruiranje konveksne lupine.

Najprej smo morali generirati naključne točke v 3D okolju. Za to smo uporabili tri koordinate `x`, `y` in `z`, ki smo jih določili z `np.random.rand()`. Na koncu smo vse točke shranili v polje points.

Nato smo morali ustvariti tetraeder. To smo storili tako, da smo poiskali šest ekstremnih točk z minimalnimi in maksimalnimi vrednostmi koordinat na vsaki osi. Med temi šestimi točkami smo izbrali dve, ki sta si med seboj najbolj oddaljeni. Ti dve točki tvorita prvi rob tetraedra. Med preostalimi štirimi ekstremnimi točkami smo poiskali tisto, ki je najbolj oddaljena od prvega roba (izračunali smo razdaljo med točko in daljico). Ta točka skupaj z dvema izbranima točkama iz prejšnjega koraka tvori začetni trikotnik, za katerega smo nato izračunali normalo. Med vsemi točkami v množici smo poiskali tisto, katere vektor od enega oglišča trikotnika ima največjo absolutno vrednost skalarnega produkta z normalo trikotnika. Ta točka postane četrta točka tetraedra. Tako smo dobili tetraeder, sestavljen iz štirih točk, izbranih po zgoraj opisanih korakih.

Po tvorbi tetraedra smo morali ustvariti podatkovno strukturo, ki bi hranila trikotnike, potrebne za konstrukcijo konveksne lupine. Podatkovna struktura mora hraniti vsaj indekse oglišč v seznamu točk in normalo trikotnika, ki mora biti vedno usmerjena izven objekta.

Na koncu smo morali ustvariti konveksno lupino. Na začetku smo si pomagali z obstoječim tetraedrom. Njegovim trikotnikom smo izračunali normale in jih postavili na sklad. Iz sklada smo jemali trikotnike, dokler sklad ni bil prazen. Poiskali smo točko, ki daje največji skalarni produkt z normalo trikotnika. Če nobena točka ni dala pozitivnega skalarnega produkta, smo zaključili iteracijo za ta trikotnik. Če je točka dala pozitiven skalarni produkt, smo identificirali trikotnike, katerih normale so dajale pozitiven skalarni produkt s to točko. Nato smo ustvarili nove trikotnike iz robov, ki so se pojavili samo enkrat, in nove točke. Nove trikotnike smo dodali na sklad. Ta postopek smo ponavljali, dokler sklad ni bil prazen.

<div style="display: flex; justify-content: space-between;">
  <img src="images/3dHull1.png" alt="Primer QuickHull 3D 1" style="width: 45%;"/>
  <img src="images/3dHull2.png" alt="Primer QuickHull 3D 2" style="width: 45%;"/>
</div>

*Slika 3: Primer QuickHull 3D*

V **Jiri** lahko najdemo Epic s projektnim delom na [PRIM-72](https://primorci.atlassian.net/browse/PRIM-72) s naslovom:
> URG: 1. projektno delo - 3D Hull

V Epicu je ustvarjen task s podtaski za vsako implimentacijo.

## URG: Projektno delo
V okviru tega projektnega dela smo morali ustvariti konveksno lupino okrog zaznanih objektov. Najprej smo morali predprocesirati sliko, kar je vključevalo odstranitev ozadja okoli objekta. Nato smo s pomočjo algoritma `Graham scan`obhodili objekt in ustvarili konveksno lupino.

Vendar pa te metode v končnem projektu nismo uporabili, saj je bilo oznanjevanje zaznanih objektov s `YOLOv5` zadostno.

V **Jiri** lahko najdemo Epic s projektnim delom na [PRIM-73](https://primorci.atlassian.net/browse/PRIM-73) s naslovom:
> URG: 2. projektno delo - Yolo konveksna lupina

V Epicu je ustvarjen task s podtaski za vsako implimentacijo.

## UI: Projektna naloga 2

V prejšnji projektni nalogi za **Umetno inteligenco** smo za detekcijo objektov uporabili algoritem `YOLOv5`. Algoritem smo morali naučiti z našimi podatki, ki smo jih zbrali pri predmetu **Signali in slike**. Sprva smo načrtovali označevanje objektov z orodjem [Label Studio](https://labelstud.io/), vendar smo ugotovili, da za ustvarjanje dataset-a ne moremo uporabiti Label Studio-ja, zato smo prešli na [RoboFlow](https://roboflow.com/).

Na RoboFlow-u smo enostavno označili potrebne slike. Po končanem označevanju smo lahko dataset izvozili v formatu, ki ga zahteva `YOLOv5`.

![RoboFlow Dataset](images/roboFlowDataset.png)
*Slika 4: RoboFlow Dataset*

Ko smo imeli dataset pripravljen, smo natrenirali `YOLOv5` algoritem. To smo storili s pomočjo naslednjega ukaza:
```bash
python train.py --img 640 --batch 16 --epochs 100 --data data.yaml --weights yolov5s.pt
```
#### Opis ukaza:

- **train.py** je že v naprej pripravljena skripta katero smo dobili od [YOLOv5](https://github.com/ultralytics/yolov5) repositorja
- **img** definira velikost slik, ki bodo bile testirane
- **batch** definira velikost serij, ki bodo obdelane
- **epochs** definira števolo epoch-ov
- **data** definira kakšni so podatki in kje se nahaja podatkovna baza z slikami
- **weights** začne z vnaprej pripravljenimi utežmi za boljšo začetno zmogljivost

Na spodnjih dveh slikah so prikazani rezultati treniranja modela `YOLOv5`. Sliki prikazujeta različne metrike, kot so izguba okvirjev, izguba objektov, izguba klasifikacije, natančnost, priklic in povprečna natančnost (mAP).

![rezultati treniranja - Nevarnosti](images/resultsDanger.png)

*Slika 5: Rezultati treniranja - Nevarnosti*

![rezultati treniranja - Tip](images/resultsType.png)

*Slika 6: Rezultati treniranja - Tip*

#### Opis Grafa:

- **Train/Box Loss, Train/Obj Loss, Train/Cls Loss:** Prikazujejo zmanjšanje izgub pri treniranju za okvirje, objekte in klasifikacijo skozi epohe.
- **Val/Box Loss, Val/Obj Loss, Val/Cls Loss:** Prikazujejo zmanjšanje izgub pri validaciji za okvirje, objekte in klasifikacijo skozi epohe.
- **Metrics/Precision:** Natančnost modela se je s treniranjem znatno izboljšala.
- **Metrics/Recall:** Priklic modela se je prav tako znatno izboljšal.
- **Metrics/mAP 0.5, Metrics/mAP 0.5:0.95:** Povprečna natančnost modela pri različnih vrednostih IoU (Intersection over Union) je pokazala visoko zmogljivost modela.

Na prvi sliki opazimo, da se vse metrike skozi treniranje izboljšujejo, kar kaže, da se model skozi epohe učinkovito in hitro uči ter je na koncu pripravljen za uporabo v realnih situacijah pri snemanju. Na drugi sliki pa vidimo, da se model skozi epohe ne uči tako učinkovito kot na prvi sliki. Ugotovili smo, da je razlog za to uporaba precej manjšega števila slik za učenje tipa cestišča ter dejstvo, da je bilo označevanje slik za ta tip veliko bolj zahtevno in zamudno delo v primerjavi z označevanjem slik za nevarnosti na cestišču. Kljub temu to ne pomeni, da model ne deluje pravilno.

Za določitev kakovosti smo izvedli več meritev in testiranj pravilnih pragov za Y-os. Opravili smo teste z aktivnimi vožnjami po različnih vrstah in kakovosteh cestišč ter ugotovili, da bomo prag razdelili na tri dele. Najnižja kakovost, označena z rdečo barvo, se začne pri Y-os 2 in naprej. Oranžni prag ustreza povprečni kakovosti cestišč in se razteza od 0,25 do 2 Y-osi. Zeleni prag pa predstavlja najvišjo kakovost in je definiran z območjem od 0 do 0,25 v Y-osi. 

Nato smo razvili aplikacijo, ki uporablja dva modela algoritma `YOLOv5`. Prvi model zaznava nevarnosti na cestišču, drugi pa določa tip cestišča. V začetni fazi smo omogočili le nalaganje videoposnetkov, ki jih je algoritem `YOLOv5` nato označil.

Kasneje smo dodali tudi funkcionalnost za branje in klasifikacijo podatkov giroskopa. Pri tem smo se srečali s težavo, saj videoposnetek in podatki giroskopa nista bila sinhronizirana, saj se nista čakala, da bi se oba popolnoma naložila. To smo rešili z implementacijo funkcije za arhiviranje (`ZIP`). Namesto da bi ločeno nalagali videoposnetek in `CSV` datoteko z giroskopskimi podatki, moramo zdaj naložiti datoteko `.zip`, ki vsebuje tako videoposnetek kot CSV datoteko z giroskopskimi podatki. Program samodejno razpakira datoteko `.zip` in nato naloži videoposnetek ter `CSV` datoteko z giroskopskimi podatki. Videoposnetek in `CSV` datoteka z giroskopskimi podatki se izvajata v ločenih nitih, zato smo dodali funkcionalnost, da se počakata, dokler se oba ne naložita.

Med razvojem smo dodali tudi `"debug način"`, v katerem smo integrirali tri gumbe: eden za označevanje nevarnosti, drugi za določanje tipa cestišča in tretji za prikaz pragov za os Y giroskopa.

Posodobili smo tudi videz aplikacije, kjer smo vključili meni z zavihkoma `File` in `Help`. Zavihek `File` vsebuje možnosti `Import ZIP` in `Exit`, zavihek `Help` pa vsebuje le možnost `About`. Pri posodobitvi videza smo dodali tudi funkcionalnosti za boljšo komunikacijo z uporabnikom. Aplikacija zdaj izpisuje vse objekte, ki jih zazna na posameznem posnetku, ter z barvami določa kakovost cestišča. Uporabniku posreduje tudi sporočila o napakah preko okenskih sporočil (messageBox) in vrstici stanja v aplikaciji.

Naleteli pa smo tudi na težavo sinhronizacije hitrosti videoposnetka in grafa giroskopskih podatkov. Uspešno smo ju približno sinhronizirali, vendar je graf vedno nekoliko hitrejši od videoposnetka. Videoposnetek je prikazan s frekvenco enega posnetka na sekundo, medtem ko se graf premika enkrat na sekundo. Kljub temu je sekunda v videoposnetku nekoliko počasnejša kot pri grafu, kar nam ni uspelo popraviti.

V **Jiri** lahko najdemo Epic s projektnim delom na [PRIM-76](https://primorci.atlassian.net/browse/PRIM-76) s naslovom:
> UI: 2. projektna naloga

V Epicu so ustvarjeni taski, ki smo jih morali koncati.

## SPO: 2. prjektno delo - Nadgrandja MQTT
Pri predmetu **Sistemska programska oprema** smo se pri projektu osredotočili na strežniško plat. Postavili smo lasten strežnik, pri čemer smo uporabili `vmWare ESXi` za ustvarjanje virtualnega stroja z operacijskim sistemom Ubuntu, na katerem smo zagnali strežnik `MQTT`. Poleg tega smo vzpostavili povezavo preko `VPN` s pomočjo `OpenVPN` ter preverili delovanje `VPN`-a in `MQTT`-ja tako, da smo se s drugega računalnika povezali na strežnik `MQTT`.To smo uspešno izvedli v okviru prvega projektnega dela.

V **Jiri** lahko najdemo Epic s projektnim delom na [PRIM-45](https://primorci.atlassian.net/browse/PRIM-45) s naslovom:
> SPO: 1. projektno delo - MQTT broker

V Epicu so ustvarjeni taski, ki smo jih morali koncati.

Zdaj pa smo imeli nalogo da to nadgradimo s uporabo `Grafana`, `Prometheus`-a in `Mosquitto MQTT Exporter`

Najprej smo morali spostaviti povezavo med `Grafana`-o, `Prometheus`-u in `MQTT`-om. To smo storili tako da smo najprej vklopili in zagnali `Docker` potem odprli port *5555*. Nato smo morali odpreti `Prometheus`(http://localhost:9090). Ko smo videli da sta `MQTT` in `producer` vspostavljena smo morali nadaljevat na `Grafana`(http://localhost:3000) stani. Tam smo potem `Grafana`-o povezali s `Prometheus`-om in ko smo naredili to smo lahko sestavili svoj dashboard. 


Nato smo nadgradili sistem z dodatkom `Grafana`, `Prometheus`-a in `Mosquitto MQTT Exporter`.

Najprej smo vzpostavili povezavo med `Grafana`, `Prometheus`-om in `MQTT`. Začeli smo z zagonom `Docker` kontejnerjev in odprtjem vrata *5555*. Nato smo zagnali `Prometheus` na naslovu http://localhost:9090. Ko smo preverili, da sta `MQTT` in `producer` pravilno delovala, smo nadaljevali na strani `Grafana` na http://localhost:3000. Tam smo povezali `Grafana` s `Prometheus`-om ter sestavili svojo nadzorno ploščo.

V **Jiri** lahko najdemo Epic s projektnim delom na [PRIM-78](https://primorci.atlassian.net/browse/PRIM-78) s naslovom:
> SPO: 2. projektno delo - Nadgradnja MQTT

V Epicu so ustvarjeni taski, ki smo jih morali koncati.

Ko smo imeli vse postavljeno, smo integrirali povezavo in pošiljanje podatkov preko `MQTT` z našo aplikacijo. Najprej smo se morali povezati na `MQTT`:

```python
producer = mqtt.Client(client_id="producer_1", callback_api_version=mqtt.CallbackAPIVersion.VERSION2)

try:
    # Connect to MQTT broker
    producer.connect(broker, port, 60)
    producer.loop_start()  
except Exception as e:
    print(f"Error connecting to MQTT: {e}")
```

Nato smo morali določiti, kaj bomo pošiljali na `Prometheus`-a ter zagnati strežnik na vratih *5555*:
```python
# Prometheus metrics
FRAME_PROCESSING_RATE = Counter('frame_processing_rate', 'Number of frames processed per second')
DETECTION_COUNT = Counter('detection_count', 'Number of objects detected')
DETECTION_LATENCY = Summary('detection_latency_seconds', 'Time taken to process each frame')
AVERAGE_CONFIDENCE = Summary('average_confidence', 'Average confidence score of detections')

MEMORY_USAGE = Gauge('memory_usage_percent', 'Memory usage of the YOLO algorithm')
CPU_USAGE = Gauge('cpu_usage_percent', 'CPU usage of the YOLO algorithm')
ERROR_COUNT = Counter('error_count', 'Number of frames that failed to process')

PROCESSING_TIME = Summary('processing_time_seconds', 'Time spent processing a frame')
SEGMENT_COLOR = Gauge('segment_color', 'Color of the segment', ['color'])
SEGMENT_DATA_MIN = Gauge('segment_data_min', 'Minimum value of the segment data')
SEGMENT_DATA_MAX = Gauge('segment_data_max', 'Maximum value of the segment data')

# Start Prometheus metrics server
start_http_server(5555)
```
Zdaj pa je samo se treba zbirati podatke v aplikaciji:

### Counters (Števci)
Števci se uporabljajo za štetje pojavov dogodkov. V nači kodi imamo definiranih več števcev, kot so FRAME_PROCESSING_RATE, DETECTION_COUNT in ERROR_COUNT. Takole deluje zbiranje podatkov za števce:

#### FRAME_PROCESSING_RATE:
Ta števec spremlja število obdelanih sličic na sekundo.
Zbiranje podatkov: Znotraj funkcije `detect_objects()` se `FRAME_PROCESSING_RATE.inc()` pokliče vsakič, ko je okvir obdelan. To poveča števec za eno za vsak obdelan okvir.

#### DETECTION_COUNT:
Ta števec spremlja število odkritih predmetov.
Zbiranje podatkov: v `detect_objects()` se `DETECTION_COUNT.inc(len(results_danger.pred[0]))` in `DETECTION_COUNT.inc(len(results_road.pred[0]))` uporablja za povečanje števila predmetov, zaznanih v vsak okvir, obdelan z modeli `YOLOv5`.

#### ERROR_COUNT:
Ta števec šteje število okvirjev, ki jih obdelava ni uspela.
Zbiranje podatkov: Če pride do izjeme med obdelavo okvirja (razen Izjema kot blok e: v `detect_objects()`), se kliče `ERROR_COUNT.inc()`, da se poveča število napak.

### Summaries (Povzetki)
Povzetki merijo porazdelitev opazovanih vrednosti skozi čas. V naši kodi imamo DETECTION_LATENCY in AVERAGE_CONFIDENCE kot povzetke:

#### DETECTION_LATENCY:
Ta povzetek spremlja čas, potreben za obdelavo posameznega okvirja.
Zbiranje podatkov: Znotraj `detect_objects()`, `DETECTION_LATENCY.observe(time.time() - start_time)` beleži pretečeni čas za obdelavo posameznega okvirja. To opazovanje pomaga razumeti variabilnost v časih obdelave.

#### AVERAGE_CONFIDENCE:
Ta povzetek spremlja povprečno oceno zaupanja zaznav.
Zbiranje podatkov: Znotraj `detect_objects()` se za vsak zaznan predmet uporablja `AVERAGE_CONFIDENCE.observe(detection[-2])` za opazovanje in zbiranje rezultatov zaupanja. To omogoča spremljanje stopnje zaupanja med zaznavami skozi čas.

### Gauges (Merilniki)
Merilniki merijo zadnjo opazovano vrednost. V kodi imamo definiranih več merilnikov:

#### MEMORY_USAGE in CPU_USAGE:
Ti merilniki spremljajo porabo pomnilnika in procesorja algoritma `YOLOv5`.
Zbiranje podatkov: V funkciji `update_system_metrics()`, ki se izvaja v ločeni niti, se `MEMORY_USAGE.set(mem_percent)` in `CPU_USAGE.set(cpu_percent)` uporabljata za posodobitev teh merilnikov s trenutnim odstotkom porabe pomnilnika in procesorja.

#### SEGMENT_COLOR, SEGMENT_DATA_MIN, SEGMENT_DATA_MAX:
Ti merilniki se uporabljajo za spremljanje meritev, povezanih s segmenti, iz obdelave podatkov CSV.
Zbiranje podatkov: V funkciji `update()`, ki posodobi graf s podatki segmenta, meritve, kot so `SEGMENT_COLOR.labels(color=color).set(1)`, `SEGMENT_DATA_MIN.set(np.min(segment_data))` in `SEGMENT_DATA_MAX.set (np.max(segment_data))` se posodabljajo na podlagi obdelanih podatkov segmenta, kar zagotavlja vpogled v značilnosti segmenta v realnem času.

V **Jiri** lahko najdemo Epic s projektnim delom na [PRIM-83](https://primorci.atlassian.net/browse/PRIM-83) s naslovom:
> Povezava MQTT okolja z projektom

V Epicu so ustvarjeni taski, ki smo jih morali koncati. V tasku [PRIM-84](https://primorci.atlassian.net/browse/PRIM-84) pa imamo podtaske, ki smo jih mogli koncat za integracijo kode.