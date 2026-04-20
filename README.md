# industrial_machine_vibration_monitoring_and_failure_prediction
Industrial Machine Vibration Monitoring system using Python. Simulates real-time vibration, temperature, and load data with a live dashboard and simple failure-prediction logic. Designed for predictive maintenance and easy integration with real sensors.
# Desktop Vibration & Temperature Monitoring Dashboard

A simple and interactive monitoring system that tracks your system’s **CPU temperature** and **vibration levels** in real time. The dashboard updates dynamically and helps visualize your device’s thermal behavior and vibration patterns using only your PC and smartphone sensors.

---

## 📌 Features
- **Live CPU Temperature Monitoring**
- **Real-Time Vibration Tracking (via Android phone)**
- **Clean & Interactive Plotly Dash Dashboard**
- **Auto-updating line graphs**
- **No extra hardware required**

---

## 📱 Supported Sensor Apps (Android)
- Phyphox  
- Sensor Kinetics  
- Vibration Meter  
- Physics Toolbox Sensor Suite  

Use these apps to log *raw acceleration (X, Y, Z)* and export CSV via USB.

---

## 📂 Project Structure
├── app.py # Main dashboard
├── temperature.py # CPU temperature reading script
├── vibration.csv # Smartphone vibration data
└── README.md

---

## ⚙️ How It Works
### CPU Temperature
Uses `wmi` (Windows) or `psutil` to fetch live CPU temperature.

### Vibration
Your Android phone acts as the sensor. Export the acceleration data as CSV.  
The dashboard reads and visualizes the latest values.

---

## 🚀 How to Run
Install required libraries:

---

## 📊 Applications
- Detect abnormal system vibrations  
- Laptop thermal testing  
- Basic hardware health monitoring  
- Low-cost IoT-style sensing  

---

## 🧾 License
This project is open-source and free to modify.

