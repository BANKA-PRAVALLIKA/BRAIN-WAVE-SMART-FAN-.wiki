# 📌 Brainwave-Controlled Smart Fan - Usage Instructions  

## 🧠 How It Works  
The **Brainwave-Controlled Smart Fan** adjusts fan speed based on your mental state. It uses an **EEG headset** to detect focus levels and wirelessly controls a fan through an **ESP32/Arduino** board.  

- **High Concentration →** Increases fan speed 🌬️  
- **Relaxed State →** Decreases fan speed 🌡️  

---

## 🚀 Step 1: Power On the System  
✔️ Turn on the **EEG headset** and ensure it’s fully charged.  
✔️ Power up the **ESP32/Arduino board**.  
✔️ Make sure the **fan is connected** and ready.  

---

## 🔹 Step 2: Connect the EEG Headset  
✔️ If using **Bluetooth**, pair the headset with your computer:  
- On **Windows**: Go to **Settings > Bluetooth & Devices > Add a Device**  
- On **Mac**: Open **System Preferences > Bluetooth**  
- On **Linux**: Use `bluetoothctl` to pair the device  

✔️ If using **a wired EEG headset**, plug it into the correct port.  

Run the following script to test the connection:  
```sh
python eeg_test.py
```
You should see **live EEG signal data** in the terminal.  

---

## 🔹 Step 3: Start the Brainwave Fan Control  
Run the main script:  
```sh
python main.py
```
If everything is working:  
✅ The system will start reading **brainwave activity**  
✅ The **fan speed will change** based on your focus levels  

---

## 🔹 Step 4: Adjust Sensitivity (Optional)  
If the fan is **too sensitive or unresponsive**, adjust the **threshold settings** inside the `config.py` file:  
```python
FOCUS_THRESHOLD_HIGH = 70  # Increase if fan is too fast  
FOCUS_THRESHOLD_LOW = 30   # Decrease if fan is too slow  
```
Restart the script after making changes:  
```sh
python main.py
```

---

## 🛠️ Troubleshooting  
🔹 **No EEG signal?** Restart the headset and reconnect.  
🔹 **Fan not responding?** Check the wiring and ESP32/Arduino logs.  
🔹 **Fan moving too fast or too slow?** Adjust the **threshold settings** in `config.py`.  

📌 Refer to the [Troubleshooting Guide](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki/Troubleshooting) for detailed fixes.  

🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

