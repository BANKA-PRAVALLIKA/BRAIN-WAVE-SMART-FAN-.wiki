# 🛠️ Brainwave-Controlled Smart Fan - Installation Guide  

## 📌 Prerequisites  
Before installing, ensure you have the following:  
✔️ **Hardware:**  
- EEG Headset (NeuroSky MindWave, OpenBCI, or similar)  
- ESP32/Arduino board  
- Relay module  
- Cooling fan (DC/AC)  
- Jumper wires & power source  

✔️ **Software:**  
- Python 3.x  
- Arduino IDE  
- Required Python libraries (`numpy`, `serial`, `pybluez`, etc.)  
- Git  

---

## 🔹 Step 1: Clone the Repository  
Open a terminal/command prompt and run:  
```sh
git clone https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.git
cd BRAIN-WAVE-SMART-FAN-
```

---

## 🔹 Step 2: Install Dependencies  
Run the following command to install the required Python libraries:  
```sh
pip install -r requirements.txt
```

---

## 🔹 Step 3: Flash the ESP32/Arduino  
1️⃣ Open **Arduino IDE**  
2️⃣ Install the **ESP32/Arduino Board Manager** if not already installed  
3️⃣ Connect your **ESP32/Arduino** to the computer  
4️⃣ Open the `.ino` firmware file from the repo  
5️⃣ Select the correct **board & port**, then click **Upload**  

---

## 🔹 Step 4: Connect the EEG Headset  
1️⃣ Ensure your **EEG headset** is powered on  
2️⃣ Pair it via **Bluetooth** (for wireless models)  
3️⃣ Run the Python script to check connectivity:  
```sh
python eeg_test.py
```
If the connection is successful, you’ll see real-time brainwave data.  

---

## 🔹 Step 5: Start the Smart Fan System  
Run the main script to control the fan using brain signals:  
```sh
python main.py
```
If properly set up, the **fan speed will change based on your focus levels**.  

---

## 🛠️ Troubleshooting  
🔹 If **ESP32/Arduino is not detected**, check the USB connection and drivers.  
🔹 If **EEG headset doesn’t connect**, verify Bluetooth settings.  
🔹 If **fan speed doesn’t change**, check the relay wiring and power connections.  

📌 Refer to the [Troubleshooting Guide](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/Troubleshooting) for detailed fixes.  

🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

