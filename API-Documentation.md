# 📡 Brainwave-Controlled Smart Fan - API Documentation  

This documentation provides details about the **APIs and communication protocols** used in the **Brainwave-Controlled Smart Fan** project.  

---

## 🔗 **Overview**  
The system processes EEG brainwave data and sends commands to an ESP32/Arduino, which controls the fan via a relay. The **API endpoints** allow communication between the EEG processor, microcontroller, and external applications.  

---

## 🖥️ **1. EEG Data Processing API**  
The EEG headset streams brainwave signals, which are processed by Python scripts.  

### 📌 **Endpoint: EEG Signal Acquisition**  
- **URL:** `localhost:5000/eeg`  
- **Method:** `GET`  
- **Description:** Fetches real-time EEG data (Alpha, Beta, Gamma waves).  
- **Response Format (JSON):**  
```json
{
  "alpha": 8.5,
  "beta": 14.2,
  "gamma": 32.0,
  "attention_level": 75
}
```

---

## 🛠️ **2. Fan Control API**  
The processed EEG data determines the fan's speed and state.  

### 📌 **Endpoint: Set Fan Speed**  
- **URL:** `localhost:5000/fan`  
- **Method:** `POST`  
- **Description:** Adjusts fan speed based on EEG data.  
- **Request Body (JSON):**  
```json
{
  "speed": 70
}
```
- **Response:**  
```json
{
  "status": "Fan speed set to 70%"
}
```

### 📌 **Endpoint: Get Fan Status**  
- **URL:** `localhost:5000/fan/status`  
- **Method:** `GET`  
- **Response Format (JSON):**  
```json
{
  "speed": 70,
  "state": "ON"
}
```

---

## 🔄 **3. Serial Communication with ESP32/Arduino**  
The Python script sends serial commands to ESP32/Arduino to control the fan.  

### 📌 **Serial Commands Sent to ESP32**  
- **Command to turn ON the fan (70% speed):**  
  ```sh
  "FAN:70"
  ```
- **Command to turn OFF the fan:**  
  ```sh
  "FAN:0"
  ```

### 📌 **Python Serial Communication Code Example**  
```python
import serial

ser = serial.Serial('/dev/ttyUSB0', 9600)

def set_fan_speed(speed):
    command = f"FAN:{speed}\n"
    ser.write(command.encode())
    
set_fan_speed(70)  # Example: Set fan to 70%
```

---

## 🔗 **API Usage Example (Python)**  
```python
import requests

# Fetch EEG Data
eeg_data = requests.get("http://localhost:5000/eeg").json()
attention_level = eeg_data["attention_level"]

# Adjust Fan Speed Based on Attention Level
fan_speed = int(attention_level * 1.2)  # Scale EEG data to fan speed
requests.post("http://localhost:5000/fan", json={"speed": fan_speed})
```

---

## 📅 **Future API Enhancements**  
🔹 Web-based dashboard for real-time monitoring 🌐  
🔹 AI-powered EEG signal analysis for adaptive control 🤖  
🔹 Mobile app integration with RESTful API 📱  

🔗 **[Back to Home](https://github.com/BANKA-PRAVALLIKA/BRAIN-WAVE-SMART-FAN-.wiki)**  

