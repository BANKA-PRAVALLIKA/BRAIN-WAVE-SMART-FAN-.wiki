# 🛠️ Brainwave-Controlled Smart Fan - Troubleshooting Guide  

Having issues with the **Brainwave-Controlled Smart Fan**? This guide helps diagnose and fix common problems.  

---

## ❌ Problem 1: EEG Headset Not Connecting  
### 🔹 Possible Causes & Solutions  
✔️ **Bluetooth Not Enabled** – Check if Bluetooth is turned on and functioning.  
✔️ **Headset Not in Pairing Mode** – Restart the headset and reconnect.  
✔️ **Incorrect COM Port** – Run the following command to check available ports:  
   ```sh
   python -m serial.tools.list_ports
   ```  
✔️ **Linux Users:** Try using `bluetoothctl` to manually connect the headset.  

---

## ❌ Problem 2: Fan Not Responding to Brainwaves  
### 🔹 Possible Causes & Solutions  
✔️ **Loose Wiring** – Double-check all hardware connections.  
✔️ **ESP32/Arduino Not Flashing Correctly** – Re-upload the firmware using Arduino IDE.  
✔️ **Threshold Settings Too High/Low** – Adjust `config.py`:  
   ```python
   FOCUS_THRESHOLD_HIGH = 70  # Decrease if fan doesn’t speed up  
   FOCUS_THRESHOLD_LOW = 30   # Increase if fan doesn’t slow down  
   ```  
✔️ **Run a Fan Test:**  
   ```sh
   python fan_test.py
   ```
   If the fan works, the issue is with EEG signal processing.  

---

## ❌ Problem 3: Fan Speed Too Fast or Too Slow  
### 🔹 Possible Causes & Solutions  
✔️ **Brainwave Sensitivity Too High** – Adjust focus detection settings in `config.py`.  
✔️ **Delay in Response** – Increase the sampling rate in `main.py`:  
   ```python
   EEG_SAMPLE_RATE = 512  # Adjust based on EEG headset specs
   ```  
✔️ **Fan Power Issues** – Ensure the relay and fan are properly powered.  

---

## ❌ Problem 4: Script Errors or Crashes  
### 🔹 Possible Causes & Solutions  
✔️ **Missing Dependencies** – Install required Python libraries:  
   ```sh
   pip install -r requirements.txt
   ```  
✔️ **Incorrect Serial Port** – Manually specify the port in `config.py`:  
   ```python
   SERIAL_PORT = "/dev/ttyUSB0"  # Change based on your system
   ```  
✔️ **Restart Everything** – Reboot the **computer, headset, and ESP32/Arduino**.  

---

## 🛠️ Still Not Working?  
📌 Check the **error messages** and logs for additional details.  
📌 Refer to the [Installation Guide](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/Installation) to verify setup.  
📌 Post your issue in the **GitHub Discussions** or **Issues** section for help.  

🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

