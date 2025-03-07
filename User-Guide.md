# 📖 Brainwave-Controlled Smart Fan - User Guide  

Welcome to the **Brainwave-Controlled Smart Fan**! This guide will walk you through the setup, usage, and troubleshooting steps to get your fan running with EEG control.  

---

## 🔌 **1. System Requirements**  

### ✅ **Hardware Required**  
- **EEG Headset** (NeuroSky MindWave/OpenBCI)  
- **ESP32/Arduino Board**  
- **Relay Module** (to control the fan)  
- **Cooling Fan** (AC/DC based on your setup)  
- **USB Cable** (to connect ESP32/Arduino to PC)  

### ✅ **Software Requirements**  
- **Python 3.x** (for EEG signal processing)  
- **Flask** (for API communication)  
- **PySerial** (for ESP32/Arduino communication)  
- **Requests** (for HTTP requests)  

---

## 🛠️ **2. Installation & Setup**  

### **Step 1: Clone the Repository**  
```sh
git clone https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.git
cd BRAIN-WAVE-SMART-FAN-
```

### **Step 2: Install Dependencies**  
```sh
pip install -r requirements.txt
```

### **Step 3: Connect the Hardware**  
- Connect **EEG headset** via Bluetooth/USB.  
- Connect **ESP32/Arduino** to your PC.  
- Wire the **relay module** to control the fan.  

### **Step 4: Run the System**  
```sh
python main.py
```
🚀 Your smart fan is now **listening to your brainwaves!**  

---

## 🎛️ **3. How to Use the Smart Fan?**  

| Brain State       | Fan Behavior |
|------------------|-------------|
| **Relaxed Mind**  | Fan speed decreases 🌬️ |
| **Focused Mind**  | Fan speed increases ⚡ |
| **High Concentration** | Fan runs at max speed 🔥 |
| **Distracted**  | Fan turns off 🛑 |

### **🧠 Test Your EEG Signals**  
Run this command to monitor EEG brainwaves:  
```sh
python eeg_test.py
```
🔹 You will see values like **Alpha, Beta, Gamma waves & Attention Level**.  

### **🌀 Adjust Fan Speed Manually**  
You can override the fan speed manually using API:  
```sh
curl -X POST http://localhost:5000/fan -H "Content-Type: application/json" -d '{"speed": 50}'
```
🔹 This sets the fan speed to **50%**.  

---

## ⚠️ **4. Troubleshooting**  

### ❌ **EEG Headset Not Detected?**  
✔️ Ensure Bluetooth is **ON** and paired properly.  
✔️ Run `python eeg_test.py` to check connectivity.  
✔️ Restart the headset and try again.  

### ❌ **Fan Not Responding?**  
✔️ Check ESP32/Arduino is connected to the correct port (`/dev/ttyUSB0` or `COM3`).  
✔️ Run `python fan_test.py` to test relay functionality.  

### ❌ **Fan Speed is Inaccurate?**  
✔️ Adjust sensitivity in `config.py`.  
✔️ Increase signal filtering to reduce noise.  

---

## 🔗 **Additional Resources**  
📖 **[API Documentation](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/APIDocumentation)**  
⚡ **[Project Roadmap](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/Roadmap)**  
🤝 **[How to Contribute](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/ContributorsGuide)**  

🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

