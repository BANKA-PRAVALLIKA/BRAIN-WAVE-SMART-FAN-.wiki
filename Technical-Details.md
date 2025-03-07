
# 🛠️ Brainwave-Controlled Smart Fan - Technical Details  

This section explains the **working principles, architecture, and components** used in the **Brainwave-Controlled Smart Fan**.  

---

## 🧠 Brainwave Signal Processing  
The system uses an **EEG headset** to measure **electrical brain activity** and translate it into fan speed control.  

### 🔹 **EEG Signal Types Used**  
✔️ **Alpha Waves (8-12 Hz)** – Relaxed, calm state  
✔️ **Beta Waves (12-30 Hz)** – Active thinking, problem-solving  
✔️ **Gamma Waves (30-100 Hz)** – High focus, cognitive processing  

**Processing Flow:**  
1️⃣ The EEG headset detects real-time brainwave data.  
2️⃣ Signals are transmitted via **Bluetooth/USB** to a computer.  
3️⃣ The **Python script** processes the EEG data and extracts focus levels.  
4️⃣ Based on the threshold, commands are sent to the **ESP32/Arduino** to control the fan.  

---

## ⚡ Hardware Architecture  
### 🔹 **Key Components**  
✔️ **EEG Headset** – Captures brainwave activity (NeuroSky MindWave/OpenBCI).  
✔️ **ESP32/Arduino** – Controls the fan speed based on received signals.  
✔️ **Relay Module** – Acts as a switch for controlling high-power fans.  
✔️ **Cooling Fan** – DC/AC fan that adjusts based on brain activity.  

### 🔹 **Circuit Diagram**  
📌 The system uses **GPIO pins on ESP32/Arduino** to control the **relay module** connected to the fan.  
```
EEG Headset → Computer (Python Processing) → ESP32/Arduino → Relay → Fan  
```  

---

## 🔗 Software Components  
### 🔹 **Python Scripts**  
✔️ `main.py` – Reads EEG data, processes it, and sends signals to ESP32/Arduino.  
✔️ `eeg_test.py` – Tests EEG headset connectivity and signal reception.  
✔️ `fan_test.py` – Manually tests fan activation via relay.  

### 🔹 **Configuration File** (`config.py`)  
```python
FOCUS_THRESHOLD_HIGH = 70  # Adjusts when the fan speeds up  
FOCUS_THRESHOLD_LOW = 30   # Adjusts when the fan slows down  
SERIAL_PORT = "/dev/ttyUSB0"  # Change based on OS  
```

---

## 🔄 Data Flow Diagram  
```plaintext
[EEG Headset] → (Bluetooth/USB) → [Python Processing] → (Serial Communication) → [ESP32/Arduino] → [Relay] → [Fan]
```

---

## 🏆 Performance Optimization  
✔️ **Signal Filtering** – Uses a bandpass filter to remove noise.  
✔️ **Response Time** – Processes signals in real-time (~100-200 ms delay).  
✔️ **Energy Efficiency** – Fan operates only when needed, reducing power consumption.  

---

## 📌 Future Enhancements  
🔹 AI-based adaptive control for smarter response.  
🔹 Mobile app integration for manual override.  
🔹 More EEG signal analysis for detailed control.  

🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

