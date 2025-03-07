# 💻 Brainwave-Controlled Smart Fan - Software Setup Guide  

This guide explains how to install and configure the software for the **Brainwave-Controlled Smart Fan**. Follow the steps below to set up the system on your computer.  

---

## 📌 **1. Prerequisites**  

Before installing, ensure you have the following:  

✔️ **Operating System**: Windows, Linux, or macOS  
✔️ **Python** (version 3.7 or later)  
✔️ **Pip** (Python package manager)  
✔️ **Arduino IDE** (if using an Arduino-based system)  
✔️ **Flask** (for API control)  
✔️ **EEG Headset Drivers** (if required)  

---

## 🔽 **2. Installation Steps**  

### **Step 1: Install Python & Pip**  
🔹 Check if Python is installed:  
```sh
python --version
```
🔹 If not installed, download & install it from [Python.org](https://www.python.org/downloads/).  

🔹 Ensure `pip` is installed:  
```sh
pip --version
```

### **Step 2: Clone the Repository**  
```sh
git clone https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.git
cd BRAIN-WAVE-SMART-FAN-
```

### **Step 3: Install Required Libraries**  
```sh
pip install -r requirements.txt
```

### **Step 4: Upload Code to ESP32/Arduino**  
🔹 Open **Arduino IDE** and install these libraries:  
- `ESP32Servo`
- `WiFi`
- `AsyncTCP`
- `ESPAsyncWebServer`  

🔹 Open the file `esp32_fan_control.ino` and upload it to your ESP32/Arduino.  

### **Step 5: Set Up the Flask API**  
Run the following command to start the API:  
```sh
python main.py
```
If successful, you should see:  
```
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```

---

## 🌐 **3. API Endpoints**  

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/fan` | `POST` | Adjust fan speed |
| `/eeg` | `GET` | Retrieve EEG data |
| `/status` | `GET` | Check system status |

Example API call to set fan speed:  
```sh
curl -X POST http://127.0.0.1:5000/fan -H "Content-Type: application/json" -d '{"speed": 50}'
```

---

## 🔍 **4. Troubleshooting Software Issues**  

### ❌ **Flask API Not Starting?**  
✔️ Run `python main.py` in the project directory.  
✔️ If port `5000` is occupied, try changing it:  
```sh
python main.py --port 5001
```

### ❌ **ESP32 Not Detected?**  
✔️ Check serial port using:  
```sh
ls /dev/ttyUSB*  # Linux/macOS  
```
✔️ Ensure correct COM port is selected in Arduino IDE.  

---

## 📎 **5. Additional Resources**  
📖 **[Hardware Setup Guide](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/HardwareSetupGuide)**  
🛠️ **[Troubleshooting Guide](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/TroubleshootingGuide)**  
🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

