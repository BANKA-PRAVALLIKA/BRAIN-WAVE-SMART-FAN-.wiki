# 🛠️ Brainwave-Controlled Smart Fan - Troubleshooting Guide  

This guide will help you **diagnose and fix common issues** with the Brainwave-Controlled Smart Fan. If your fan isn't responding correctly, follow these steps to troubleshoot hardware and software problems.  

---

## 🔍 **1. Common Issues & Fixes**  

### ❌ **1.1 EEG Headset Not Connecting**  
✅ **Possible Causes:**  
- Bluetooth connection issue  
- EEG headset is turned off  
- Incorrect COM port or device path  

✔️ **Solutions:**  
- Make sure the EEG headset is **fully charged** and turned ON.  
- Check Bluetooth pairing:  
  ```sh
  bluetoothctl devices
  ```
- Verify the correct serial port in `config.py` (e.g., `/dev/ttyUSB0` or `COM3`).  
- Restart the EEG headset and try again.  

---

### ❌ **1.2 Fan Not Responding to Brainwaves**  
✅ **Possible Causes:**  
- ESP32/Arduino not connected properly  
- Relay module not receiving signals  
- Incorrect API call  

✔️ **Solutions:**  
- Check if ESP32/Arduino is recognized by running:  
  ```sh
  ls /dev/ttyUSB*   # For Linux/macOS  
  ```
  ```sh
  mode COM3  # For Windows (check COM port)
  ```
- Run a **fan test**:  
  ```sh
  python fan_test.py
  ```
  If the fan doesn’t turn on, check wiring and relay connections.  
- Restart the system and run:  
  ```sh
  python main.py
  ```
- Manually set fan speed via API:  
  ```sh
  curl -X POST http://localhost:5000/fan -H "Content-Type: application/json" -d '{"speed": 50}'
  ```

---

### ❌ **1.3 Incorrect Fan Speed Control**  
✅ **Possible Causes:**  
- EEG signals are too noisy  
- Signal processing needs calibration  
- Incorrect threshold values  

✔️ **Solutions:**  
- Adjust sensitivity settings in `config.py`:  
  ```python
  ATTENTION_THRESHOLD = 60  # Increase if fan is too sensitive
  ```
- Filter noisy EEG signals by using signal smoothing:  
  ```python
  smoothed_signal = (previous_signal + new_signal) / 2
  ```
- Make sure the EEG headset is worn correctly and avoid movement while testing.  

---

### ❌ **1.4 API Not Responding**  
✅ **Possible Causes:**  
- Flask server not running  
- Incorrect API endpoint  
- Port conflict  

✔️ **Solutions:**  
- Start the API server:  
  ```sh
  python main.py
  ```
- Check if the server is running:  
  ```sh
  curl http://localhost:5000/eeg
  ```
  If you get no response, restart the server.  
- Ensure the correct port (`5000`) is **not in use** by another process:  
  ```sh
  netstat -tulnp | grep 5000  # Linux/macOS  
  ```
  ```sh
  netstat -ano | findstr :5000  # Windows  
  ```

---

## 📌 **2. Debugging Tips**  

✔️ **Check Log Files**: If the system crashes, check `logs/error.log`.  
✔️ **Use Serial Monitor**: If debugging ESP32/Arduino, open:  
  ```sh
  screen /dev/ttyUSB0 115200  # Linux/macOS  
  ```
✔️ **Use Print Debugging**: Add `print()` statements in Python to check variable values.  

---

## 💬 **3. Need More Help?**  

If the issue persists, you can:  
📌 **Check the Wiki:** [Brainwave-Controlled Smart Fan Wiki](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)  
📌 **Report an Issue:** [GitHub Issues](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-/issues)  

🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

