# Prerequisites

Before you begin the installation, ensure you have the following prerequisites:

### Operating System
- Windows 10 or later
- macOS Catalina or later
- Ubuntu 18.04 or later

### Software Requirements
- Python 3.8+
- Required Python libraries:
    1. Windows:

        To install the required libraries on Windows, you generally only need to use pip for Python packages.

        ```bash
        pip install pillow torch opencv-python numpy matplotlib psutil paho-mqtt prometheus-client
        ```
    2. MacOS:

        To install the required libraries on macOS, you generally only need to use pip for Python packages. However, you may also need to install some additional dependencies, especially for libraries like OpenCV.

        Install required system dependencies (for OpenCV):

        ```bash
        brew install cmake
        brew install pkg-config
        brew install jpeg libpng libtiff openexr
        brew install eigen tbb
        ```

        Install the Python packages:

        ```bash
        pip install pillow torch opencv-python numpy matplotlib psutil paho-mqtt prometheus-client
        ```

    3. Ubunto:

        To install the required libraries on Ubuntu, you might need to install some additional dependencies, especially for libraries like OpenCV and Tkinter.

        Update package list and install system dependencies:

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

        Install the Python packages:

        ```bash
        pip3 install pillow torch opencv-python numpy matplotlib psutil paho-mqtt prometheus-client
        ```

### Hardware Requirements
- Minimum 4GB RAM (8GB recommended)
- GPU (optional but recommended for faster processing)

### Network Requirements
- Stable internet connection

# Installation Steps
Follow these steps to install the application:

### 1. Download the Project

Clone the repository from GitHub:

```bash
git clone https://github.com/Primorci/Projekt_PRIM.git
cd Projekt_PRIM
```

### 2. Install Dependencies

Install the required Python libraries.

### 3. YOLO5 Algorithm
Follow the installation steps and install [YOLOv5](https://github.com/ultralytics/yolov5).

### 4. Running the Application

To start the application, run the following command:
```bash
python main.py
```