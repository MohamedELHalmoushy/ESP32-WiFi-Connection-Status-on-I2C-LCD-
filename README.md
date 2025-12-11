# ESP32-WiFi-Connection-Status-on-I2C-LCD-
# 📡 ESP32 WiFi Connection Status on I2C LCD  
### Display WiFi connection status & IP address on 16x2 I2C LCD

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Display-I2C%20LCD-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Language-C++-yellow?style=for-the-badge">
</p>

## 📌 Overview  
This project connects the ESP32 to a WiFi network and displays:

- **WiFi connection progress**
- **"WiFi Connected" message**
- **The ESP32 IP address**

All information appears on a **16x2 I2C LCD** using pins **SDA = 32** and **SCL = 33**.

Perfect for:
- IoT device debugging  
- Smart home projects  
- Network monitoring  
- ESP32 device provisioning  

---

## 🚀 Features  
✔️ Connects ESP32 to WiFi  
✔️ Shows "Connecting..." on LCD  
✔️ Shows ESP32 IP address after connection  
✔️ Clean I2C communication (0x27 address)  
✔️ Works with all ESP32 Dev Kits  

---

## 🛠️ Hardware Requirements  

| Component | Description |
|----------|-------------|
| ESP32 Dev Module | WiFi-enabled microcontroller |
| 16x2 I2C LCD (0x27) | Displays connection info |
| Jumper Wires | For LCD I2C lines |
| USB Cable | For power & uploading code |

---

## 🔌 Wiring Diagram  

| ESP32 Pin | LCD Pin |
|-----------|---------|
| GPIO 32   | SDA |
| GPIO 33   | SCL |
| 5V        | VCC |
| GND       | GND |

---

## 📡 WiFi Settings  

| Parameter | Value |
|----------|--------|
| SSID | `DESKTOP-1GQ0MNO 1520` |
| Password | `0v6863C*` |
| IP on LCD | Assigned by your router |

---
🖥️ Serial Monitor Output
Connecting....
Connected!
IP Address: 192.168.x.x
🚀 How to Run

Install ESP32 boards in Arduino IDE

Install LiquidCrystal_I2C library

Select board:
Tools → Board → ESP32 Dev Module

Upload the code

LCD will show:

"Connecting..."

"WiFi Connected"

IP Address

🔮 Future Improvements

Show WiFi signal strength (RSSI)

Auto-reconnect detection

Add LCD animation

Add sensor readings to second line

👨‍💻 Author

Mohamed EL-Halmoushy
Embedded Systems | IoT | ESP32 Engineering
⭐ Support

If this project helped you, give the repo a ⭐!
void loop() {
}
