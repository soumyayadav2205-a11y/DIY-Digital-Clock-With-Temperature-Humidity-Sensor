# DIY-Digital-Clock-With-Temperature-Humidity-Sensor
DIY Digital Clock with Temperature &amp; Humidity Sensor using Arduino UNO, MAX7219 LED Matrix, DS1307 RTC, and DHT22. Displays real-time time, date, temperature, and humidity with scrolling text. A beginner-friendly IoT/ECE project for learning sensors, RTC modules, and LED matrix interfacing.

# 🕒 DIY Digital Clock with Temperature & Humidity Sensor

A smart digital clock built using **Arduino UNO**, **MAX7219 LED Matrix**, **DS1307 RTC Module**, and **DHT22 Temperature & Humidity Sensor**. The project displays the current time along with real-time temperature and humidity on a scrolling LED matrix.

---

## 📌 Features

- ⏰ Real-Time Clock using DS1307 RTC
- 🌡️ Live Temperature Monitoring
- 💧 Live Humidity Monitoring
- 📟 Scrolling Text on MAX7219 LED Matrix
- 🔄 Automatic Real-Time Updates
- 🎯 Beginner-Friendly Arduino Project

---

## 🛠️ Components Used

| Component | Quantity |
|-----------|----------|
| Arduino UNO | 1 |
| MAX7219 LED Matrix (4 Module) | 1 |
| DS1307 RTC Module | 1 |
| DHT22 Sensor | 1 |
| Jumper Wires | As Required |
| USB Cable | 1 |

---

## 🔌 Pin Connections

### MAX7219 LED Matrix

| MAX7219 | Arduino UNO |
|----------|-------------|
| VCC | 5V |
| GND | GND |
| DIN | D11 |
| CLK | D13 |
| CS | D10 |

### DHT22 Sensor

| DHT22 | Arduino UNO |
|--------|-------------|
| VCC | 5V |
| DATA | D2 |
| GND | GND |

### DS1307 RTC Module

| RTC | Arduino UNO |
|-----|-------------|
| VCC | 5V |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

---

## 📚 Libraries Used

- MD_Parola
- MD_MAX72XX
- SPI
- Wire
- RTClib
- DHT Sensor Library

---

## 🚀 How to Run

1. Open the project in Arduino IDE or Wokwi.
2. Install all the required libraries.
3. Connect the components as shown in the circuit.
4. Upload the code.
5. The LED matrix will display:
   - Current Time
   - Temperature
   - Humidity

---

## 🌐 Wokwi Simulation

👉 **Wokwi Project:**  
https://wokwi.com/projects/468368173350919169

---

## 📷 Project Preview

> Add your project screenshot here.

Example:

```
images/project.png
```

Then use:

```markdown
![Project Preview](images/project.png)
```

---

## 📂 Project Structure

```
├── sketch.ino
├── diagram.json
├── libraries.txt
├── README.md
└── images/
    └── project.png
```

---

## 🎯 Applications

- Smart Home Display
- Digital Desk Clock
- Weather Monitoring
- IoT Learning Project
- Arduino Practice Project
- ECE Mini Project

---

## 👩‍💻 Author

**Soumya Yadav**

**Electronics & Communication Engineering (ECE)**

Passionate about Embedded Systems, IoT, Arduino, PCB Design, and VLSI.
