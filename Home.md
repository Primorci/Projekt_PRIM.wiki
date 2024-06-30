# Overview

Dobrodošli v projektu Sistem za zaznavanje nevarnosti in kakovosti na cesti! Namen tega projekta je izboljšati varnost v cestnem prometu z odkrivanjem nevarnosti na cesti, prepoznavanjem vrst cest in ocenjevanjem kakovosti cest z uporabo video in giroskopskih podatkov.

V sklopu projekta "Umetna inteligenca v avtonomni vožnji" smo se člani skupine odločili razviti aplikacijo, ki bo preverjala nevarnosti na cestišču, vrsto cestišča (asfalt ali makadam) in kakovost cestišča. Ker skupino sestavljamo trije člani, je vsak prevzel eno od omenjenih preverjanj.

Projekt smo začeli z izvedbo potrebnih snemanj, ki smo jih nato uporabili pri razvoju aplikacije. Za potrebe projekta smo posneli aktivno vožnjo z avtomobilom, pri čemer smo telefonsko kamero namestili v smeri vožnje. Poleg tega smo zabeležili tudi tresljaje med vožnjo, saj je ocena kakovosti cestišča temeljila na teh podatkih. Tresljaje smo beležili s pomočjo telefonskega žiroskopa in na podlagi teh posnetkov določili ustrezne pragove za oceno kakovosti cestišča v intervalih.

Kakovost cestišča delimo v tri razrede: slabo (rdeče), srednje (oranžno) in dobro (zeleno). Pragove smo določili glede na število vrhov v 2D signalu Y-osi žiroskopa, pri čemer smo upoštevali večjo količino posnetkov.

Pri preverjanju nevarnosti in vrste cestišča smo morali v vseh teh posnetkih označiti predmete, ki jih želimo, da jih program preverja. To smo sprva storili s programom LabelStudio, ki ga je kasneje nadomestil program Roboflow, saj smo ga lažje uporabili v algoritmu YOLO.

Nadaljevali smo z raziskovanjem algoritmov, ki bi bili najbolj primerni za prepoznavanje objektov na slikah. Zaključili smo, da uporabimo YOLO v5, in po uspešnem testiranju smo bili z njegovim delovanjem dovolj zadovoljni, da smo ga uporabili v aplikaciji. Algoritem je bilo najprej treba natrenirati, kar je vzelo precej časa. Za približno 800 slik je računalnik porabil približno 11 ur. Želeli smo uporabiti čim več slik, saj to omogoča bolj zanesljivo in natančno uporabo.

Na spodnjih dveh slikah so prikazani rezultati treniranja modela YOLO v5. Sliki prikazujeta različne metrike, kot so izguba okvirjev, izguba objektov, izguba klasifikacije, natančnost, priklic in povprečna natančnost (mAP).

![rezultati treniranja - Nevarnosti](images/resultsDanger.png)
![rezultati treniranja - Tip](images/resultsType.png)
### Opis Grafov

- **Train/Box Loss, Train/Obj Loss, Train/Cls Loss:** Prikazujejo zmanjšanje izgub pri treniranju za okvirje, objekte in klasifikacijo skozi epohe.
- **Val/Box Loss, Val/Obj Loss, Val/Cls Loss:** Prikazujejo zmanjšanje izgub pri validaciji za okvirje, objekte in klasifikacijo skozi epohe.
- **Metrics/Precision:** Natančnost modela se je s treniranjem znatno izboljšala.
- **Metrics/Recall:** Priklic modela se je prav tako znatno izboljšal.
- **Metrics/mAP 0.5, Metrics/mAP 0.5:0.95:** Povprečna natančnost modela pri različnih vrednostih IoU (Intersection over Union) je pokazala visoko zmogljivost modela.

Na prvi sliki opazimo, da se vse metrike skozi treniranje izboljšujejo, kar kaže, da se model skozi epohe učinkovito in hitro uči ter je na koncu pripravljen za uporabo v realnih situacijah pri snemanju. Na drugi sliki pa vidimo, da se model skozi epohe ne uči tako učinkovito kot na prvi sliki. Ugotovili smo, da je razlog za to uporaba precej manjšega števila slik za učenje tipa cestišča ter dejstvo, da je bilo označevanje slik za ta tip veliko bolj zahtevno in zamudno delo v primerjavi z označevanjem slik za nevarnosti na cestišču. Kljub temu to ne pomeni, da model ne deluje pravilno.

# Purpose and Objectives

The main goal of this project is to enhance road safety for various user groups by providing real-time detection of road hazards, identification of road types, and assessment of road quality. The objectives include:

- **Hazard Detection:** Identifying potential road hazards such as obstacles, potholes, and road damage.
- **Road Type Identification:** Differentiating between asphalt and gravel roads.
- **Quality Assessment:** Assessing road quality using gyroscopic data to categorize it into three levels: bad, average, and good.

## Key Features

- **Real-Time Hazard Detection:** Utilizing YOLO v5 models to detect and highlight road hazards in video feeds.
- **Road Type Classification:** Identifying whether the road is asphalt or gravel using image processing techniques.
- **Road Quality Assessment:** Using gyroscopic data to evaluate and categorize road quality.

## Target User Groups

The project is designed to benefit the following user groups:

- **Truck Drivers:** To avoid road hazards and ensure safe transportation.
- **Motorcyclists:** To navigate safely by identifying road types.
- **Road Maintenance Workers:** To quickly identify and repair damaged roads.
- **Parents:** To ensure the safety of children by detecting road hazards.
- **Delivery Drivers:** To optimize routes and avoid poor road conditions.
- **Rescuers:** To navigate safely and quickly to emergency sites.

## Project Status

The project is currently in the development phase. The following milestones have been achieved:

- Completed the initial setup and installation.
- Implemented basic hazard detection.
- Developed the road type classification module.
- Started the integration of gyroscopic data for road quality assessment.

Future plans include:
- Enhancing the accuracy of hazard detection.
- Improving the user interface.
- Conducting extensive testing and validation.

## Getting Started

To get started with the Road Hazard and Quality Detection System, please refer to the following sections:

- [Project Specifications](Project-Specifications)
- [Installation and Login Instructions](Installation-and-Login-Instructions)
- [Key Use Cases](Key-Use-Cases)
- [Implemented Features Documentation](Implemented-Features-Documentation)

## Contributing

We welcome contributions from the community! If you are interested in contributing to this project, please refer to our [Contributing Guidelines](Contributing-Guidelines) for more information.

## License

This project is licensed under the MIT License. For more details, please see the [LICENSE](LICENSE) file.
