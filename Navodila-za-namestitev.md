# Predpogoji

Preden začnete z namestitvijo, se prepričajte, da imate naslednje predpogoje:

### Operacijski sistem
- Windows 10 ali novejši
- macOS Catalina ali novejši
- Ubuntu 18.04 ali novejši

### Programske zahteve
- Python 3.8+
- Zahtevane knjižnice Python:
    1. Windows:

        Če želite namestiti zahtevane knjižnice v sistem Windows, morate na splošno uporabiti samo pip za pakete Python.

        ```bash
        pip install pillow torch opencv-python numpy matplotlib psutil paho-mqtt prometheus-client
        ```
    2. MacOS:

        Če želite namestiti zahtevane knjižnice v macOS, morate na splošno uporabiti samo pip za pakete Python. Vendar pa boste morda morali namestiti tudi nekaj dodatnih odvisnosti, zlasti za knjižnice, kot je OpenCV.

        Namestite zahtevane sistemske odvisnosti (za OpenCV):

        ```bash
        brew install cmake
        brew install pkg-config
        brew install jpeg libpng libtiff openexr
        brew install eigen tbb
        ```

        Namestite pakete Python:

        ```bash
        pip install pillow torch opencv-python numpy matplotlib psutil paho-mqtt prometheus-client
        ```

    3. Ubuntu:

        Če želite namestiti zahtevane knjižnice v Ubuntu, boste morda morali namestiti nekaj dodatnih odvisnosti, zlasti za knjižnice, kot sta OpenCV in Tkinter.

        Posodobite seznam paketov in namestite sistemske odvisnosti:

        ```bash
        sudo apt-get update
        sudo apt-get install -y python3-pip python3-dev python3-tk
        sudo apt-get install -y libjpeg-dev libtiff-dev libjasper-dev libpng-dev
        sudo apt-get install -y libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
        sudo apt-get install -y libxvidcore-dev libx264-dev
        sudo apt-get install -y libgtk-3-dev
        sudo apt-get install -y libatlas-base-dev gfortran
        sudo apt-get install -y cmake
        ```

        Namestite pakete Python:

        ```bash
        pip3 install pillow torch opencv-python numpy matplotlib psutil paho-mqtt prometheus-client
        ```

### Zahteve za strojno opremo
- Najmanj 4 GB RAM (priporočeno 8 GB)
- GPE (neobvezno, vendar priporočljivo za hitrejšo obdelavo)

### Omrežne zahteve
- Stabilna internetna povezava

# Koraki namestitve
Za namestitev aplikacije sledite tem korakom:

### 1. Prenesite projekt

Klonirajte repozitorij iz GitHub:

```bash
git clone https://github.com/Primorci/Projekt_PRIM.git
cd Projekt_PRIM
```

### 2. Namestitev odvisnosti

Namestite zahtevane knjižnice Python.

### 3. Algoritem YOLO5
Sledite korakom za namestitev in namestite [YOLOv5](https://github.com/ultralytics/yolov5).

### 4. Zagon aplikacije

Za zagon aplikacije zaženite naslednji ukaz:
```bash
python main.py
```