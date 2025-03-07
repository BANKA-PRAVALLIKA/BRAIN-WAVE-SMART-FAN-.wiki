# 🔩 Brainwave-Controlled Smart Fan - Hardware Setup Guide  

This guide explains how to set up the hardware components of the **Brainwave-Controlled Smart Fan**. Follow the wiring diagram and instructions carefully to ensure proper functionality.  

---

## 🛠️ **1. Required Components**  

| Component             | Description |
|----------------------|-------------|
| 🧠 **EEG Headset**   | Captures brainwave signals (e.g., NeuroSky MindWave/OpenBCI) |
| 🖥️ **ESP32/Arduino** | Microcontroller for processing signals |
| 🔌 **Relay Module**  | Switches the fan on/off based on signals |
| 🌬️ **Cooling Fan**   | AC/DC fan controlled by the relay |
| 🔋 **Power Supply**  | 5V/12V power for components |
| 📡 **Bluetooth Module** | For EEG headset connectivity (if needed) |
| 🛠️ **Jumper Wires**  | For circuit connections |

---

## 🔗 **2. Wiring Diagram**  

### **📌 Connection Overview**
- **EEG Headset** → Sends brainwave data via Bluetooth/USB  
- **ESP32/Arduino** → Processes EEG data & controls the relay  
- **Relay Module** → Controls fan power based on ESP32 signals  
- **Fan** → Runs according to brainwave concentration levels  

### **🖼️ Wiring Diagram (Text-based Explanation)**  

| **ESP32/Arduino Pin** | **Connected To** |
|----------------------|-----------------|
| **GND** | GND of all components |
| **5V/3.3V** | Power for EEG headset module |
| **D4** | Relay Module IN Pin |
| **D2/RX** | EEG Headset TX (if using Serial) |
| **D3/TX** | EEG Headset RX (if using Serial) |

**Relay Module Wiring:**  
| Relay Pin | Connection |
|-----------|------------|
| **VCC** | **5V (ESP32/Arduino)** |
| **GND** | **GND (ESP32/Arduino)** |
| **IN** | **D4 (ESP32)** |
| **NO (Normally Open)** | **One wire of the fan** |
| **COM (Common)** | **Power supply wire** |

---

## 🏗️ **3. Assembly Steps**  

### **Step 1: Prepare the EEG Headset**  
- Ensure the **EEG headset is charged** and turned ON.  
- If using **NeuroSky MindWave**, pair it via Bluetooth.  
- If using **OpenBCI**, connect it to USB.  

### **Step 2: Connect the ESP32/Arduino**  
- Plug in the ESP32/Arduino to your PC using a **USB cable**.  
- If needed, install the required drivers.  
- Check the correct **serial port** (`COMx` for Windows, `/dev/ttyUSBx` for Linux/Mac).  

### **Step 3: Wire the Relay Module**  
- Connect the relay module’s **VCC** and **GND** to the ESP32/Arduino.  
- Connect the **IN pin** of the relay to **D4** on the ESP32.  
- Connect the **fan’s power wire** through the relay’s **NO (Normally Open) & COM (Common)** pins.  

### **Step 4: Connect the Fan**  
- If using a **DC fan**, ensure it operates at **5V/12V**.  
- If using an **AC fan**, be cautious when handling high voltage connections.  

### **Step 5: Power Up & Test**  
- Power the ESP32/Arduino.  
- Run a basic test to turn the relay ON/OFF manually:  
  ```sh
  python fan_test.py
  ```
- If the fan **switches ON/OFF**, your hardware is properly connected!  

---

## 🌀 **4. Fan Control Logic**  

| Brain State         | Fan Behavior |
|--------------------|-------------|
| **Relaxed Mind**   | Fan speed decreases 🌬️ |
| **Focused Mind**   | Fan speed increases ⚡ |
| **High Concentration** | Fan runs at max speed 🔥 |
| **Distracted**     | Fan turns off 🛑 |

---

## 🔍 **5. Troubleshooting Hardware Issues**  

### ❌ **Relay Not Working?**  
✔️ Check wiring: **D4 → Relay IN**  
✔️ Run a relay test:  
```sh
python relay_test.py
```

### ❌ **Fan Not Turning On?**  
✔️ Ensure the relay is **clicking** when activated.  
✔️ Use a multimeter to test the **NO & COM** relay output.  

### ❌ **EEG Data Not Received?**  
✔️ Check Bluetooth pairing with:  
```sh
bluetoothctl devices
```
✔️ Verify EEG headset is in **"connected"** mode.  

---

## 🔗 **6. Additional Resources**  
📖 **[Software Setup Guide](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/SoftwareSetupGuide)**  
🛠️ **[Troubleshooting Guide](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/TroubleshootingGuide)**  
🤝 **[Contributors Guide](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/ContributorsGuide)**  

🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

