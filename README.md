# 🌈 Arduino RGB LED Controller

<div align="center">

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Wokwi](https://img.shields.io/badge/Wokwi-00979D?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

**Dynamic RGB LED color cycling with smooth PWM transitions**

[Live Simulation](https://wokwi.com/) • [Download Code](#) • [Report Issue](#)

</div>

---

## 📋 Overview

Project Arduino yang mengontrol RGB LED dengan efek color cycling menggunakan PWM (Pulse Width Modulation). LED akan berganti warna secara smooth antara merah, hijau, dan biru dengan delay 1 detik antar transisi.

---

## 🎨 Simulation Preview

<div align="center">
  <img src="assets/RGB1.png" alt="RGB LED Wokwi Simulation" width="800"/>
  <p><em>Wokwi simulation: RGB LED connected to Arduino Uno</em></p>
</div>

---

## ✨ Features

🎨 **RGB Color Cycling** - Automatic color transitions between Red, Green, and Blue  
⚡ **PWM Control** - Smooth brightness control using analogWrite()  
🔄 **Continuous Loop** - Non-stop color animation  
📱 **Wokwi Ready** - Test online before building physically  
🎯 **Beginner Friendly** - Simple code structure for learning

---

## 🔌 Hardware Components

| Component | Quantity | Specification |
|-----------|----------|---------------|
| 🎛️ Arduino Uno | 1 | Rev3 or compatible |
| 💡 RGB LED | 1 | Common cathode, 5mm |
| ⚡ Resistor 220Ω | 3 | Current limiting resistors |
| 🔗 Jumper Wires | 4 | Male-to-male |
| 🔌 Breadboard | 1 | Optional |

---

## 📐 Wiring Diagram

```
         Arduino Uno
      ┌──────────────┐
      │              │
      │   Pin 9 (R)  ├─[220Ω]─┐
      │              │         │
      │   Pin 10(G)  ├─[220Ω]─┤── RGB LED
      │              │         │
      │   Pin 11(B)  ├─[220Ω]─┘
      │              │
      │   GND        ├─────── Cathode (-)
      └──────────────┘
```

### Pin Configuration

| Arduino Pin | RGB LED Pin | Color |
|-------------|-------------|-------|
| Digital 9 (PWM) | Red Anode | 🔴 Red |
| Digital 10 (PWM) | Green Anode | 🟢 Green |
| Digital 11 (PWM) | Blue Anode | 🔵 Blue |
| GND | Common Cathode | Ground |

---

## 💻 Code Explanation

```cpp
// Pin definitions
int red = 9;    // PWM pin for Red
int green = 10; // PWM pin for Green  
int blue = 11;  // PWM pin for Blue

void setup() {
  pinMode(red, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(blue, OUTPUT);
}

void loop() {
  // Cycle 1: Red ON, Green & Blue OFF
  analogWrite(red, 255);
  analogWrite(green, 0);
  analogWrite(blue, 0);
  delay(1000);
  
  // Cycle 2: Green ON, Red & Blue OFF
  analogWrite(red, 0);
  analogWrite(green, 255);
  analogWrite(blue, 0);
  delay(1000);
  
  // Cycle 3: Blue ON, Red & Green OFF
  analogWrite(red, 0);
  analogWrite(green, 0);
  analogWrite(blue, 255);
  delay(1000);
  
  // Cycle 4: Red OFF, Green & Blue ON (Cyan)
  analogWrite(red, 0);
  analogWrite(green, 255);
  analogWrite(blue, 255);
  delay(1000);
  
  // Additional color combinations...
}
```

### Key Concepts

- **analogWrite()**: Menghasilkan sinyal PWM (0-255)
- **pinMode()**: Set pin sebagai OUTPUT
- **delay()**: Pause eksekusi dalam milliseconds
- **PWM**: Pulse Width Modulation untuk kontrol brightness

---

## 🚀 Getting Started

### Prerequisites

```
✓ Arduino IDE (1.8.x or later)
✓ Arduino Uno board
✓ USB cable for programming
✓ Basic electronics knowledge
```

### Installation Steps

1. **Clone Repository**
   ```bash
   git clone https://github.com/renaiy0/arduino-rgb-led.git
   cd arduino-rgb-led
   ```

2. **Open in Arduino IDE**
   ```
   File → Open → sketch.ino
   ```

3. **Select Board & Port**
   ```
   Tools → Board → Arduino Uno
   Tools → Port → [Your Arduino Port]
   ```

4. **Upload Code**
   ```
   Click Upload button (→) or Ctrl+U
   ```

5. **Watch the Magic! ✨**

---

## 🎨 Color Sequence

The LED cycles through these colors automatically:

| Step | Color | RGB Values | Duration |
|------|-------|------------|----------|
| 1 | 🔴 Red | (255, 0, 0) | 1s |
| 2 | 🟢 Green | (0, 255, 0) | 1s |
| 3 | 🔵 Blue | (0, 0, 255) | 1s |
| 4 | 🟦 Cyan | (0, 255, 255) | 1s |
| 5 | 🔴 Red (dim) | (255, 0, 0) | 1s |
| 6 | 🟢 Green (dim) | (0, 255, 0) | 1s |
| 7 | 🔵 Blue (max) | (0, 0, 255) | 1s |
| 8 | 🟢 Green (max) | (0, 255, 255) | 1s |

---

## 🔧 Customization Ideas

### Change Speed
```cpp
delay(500);  // Faster transitions (0.5s)
delay(2000); // Slower transitions (2s)
```

### Add Custom Colors
```cpp
// Purple (Red + Blue)
analogWrite(red, 255);
analogWrite(green, 0);
analogWrite(blue, 255);
delay(1000);

// Yellow (Red + Green)
analogWrite(red, 255);
analogWrite(green, 255);
analogWrite(blue, 0);
delay(1000);
```

### Fade Effects
```cpp
// Smooth fade in
for(int i = 0; i <= 255; i++) {
  analogWrite(red, i);
  delay(10);
}
```

---

## 🧪 Testing & Troubleshooting

### LED Not Lighting Up?
- ✅ Check polarity (common cathode to GND)
- ✅ Verify resistor connections (220Ω each pin)
- ✅ Ensure PWM pins used (9, 10, 11)
- ✅ Test individual colors by setting one to 255

### Wrong Colors?
- 🔄 Swap wire connections to match pin assignments
- 🔍 Verify RGB vs BGR LED pinout

### Dim LED?
- ⚡ Check resistor value (220Ω recommended)
- 🔋 Ensure adequate power supply
- 💡 Try reducing resistor to 150Ω (careful!)

---

## 📊 Project Stats

```
Lines of Code    : 28
PWM Pins Used    : 3
Color Variations : 8+
Cycle Time       : ~8 seconds
Power Draw       : ~60mA max
```

---

## 🎓 Learning Outcomes

- ✅ PWM signal generation
- ✅ Analog output control with analogWrite()
- ✅ RGB color mixing theory
- ✅ Timing and delay management
- ✅ Multi-pin coordination

---

## 🚀 Advanced Projects

Level up your skills:
- 🎵 **Music Reactive RGB** - Sync colors to sound input
- 📱 **Bluetooth Control** - Control via smartphone app
- 🌡️ **Temperature RGB** - Change color based on temperature
- 🎮 **RGB Strip** - Scale to WS2812B LED strips
- 🖥️ **Serial Control** - Control colors via Serial Monitor

---

## 📁 Project Structure

```
arduino-rgb-led/
├── sketch.ino           # Main Arduino sketch
├── assets/
│   └── RGB1.png        # Wokwi simulation screenshot
├── diagram.json        # Wokwi circuit diagram
└── README.md           # This file
```

---

## 🤝 Contributing

Contributions welcome! To contribute:

1. Fork the repository
2. Create feature branch (`git checkout -b feature/NewEffect`)
3. Commit changes (`git commit -m 'Add rainbow effect'`)
4. Push to branch (`git push origin feature/NewEffect`)
5. Open Pull Request

---

## 📄 License

This project is licensed under the MIT License - free to use for learning and projects.

---

## 👨‍💻 Author

**renaiy0**

💡 Questions? Open an issue!  
⭐ Like this project? Give it a star!  
🔗 Share with fellow makers!

---

<div align="center">


</div>
