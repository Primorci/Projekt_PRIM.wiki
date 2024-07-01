# Predpogoji

Preden začnete z namestitvijo, se prepričajte, da imate naslednje predpogoje:

### Operacijski sistem
- Windows 10 ali novejši

### Programske zahteve
- Python 3.8+
- Zahtevane knjižnice Python:
    1. Windows:

        Če želite namestiti zahtevane knjižnice v sistem Windows, morate na splošno uporabiti samo pip za pakete Python.

        ```bash
        pip install pillow torch opencv-python numpy matplotlib psutil paho-mqtt prometheus-client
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