# 👋 Hand Gesture Recognition System
### Arduino + Ultrasonic Sensors + Bluetooth + Mobile App

[![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=Arduino&logoColor=white)](https://www.arduino.cc/)
[![MIT App Inventor](https://img.shields.io/badge/MIT%20App%20Inventor-FF9800?style=for-the-badge&logo=android&logoColor=white)](https://appinventor.mit.edu/)
[![Bluetooth](https://img.shields.io/badge/Bluetooth-0082FC?style=for-the-badge&logo=bluetooth&logoColor=white)](https://www.bluetooth.com/)

> A contactless gesture recognition system that detects hand movements using dual ultrasonic sensors and communicates wirelessly via Bluetooth to a mobile application.

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Features](#-features)
- [Hardware Requirements](#-hardware-requirements)
- [Circuit Diagram](#-circuit-diagram)
- [Software Setup](#-software-setup)
- [Gesture Types](#-gesture-types)
- [Mobile App](#-mobile-app)
- [How It Works](#-how-it-works)
- [Installation](#-installation)
- [Usage](#-usage)
- [Troubleshooting](#-troubleshooting)
- [Future Improvements](#-future-improvements)
- [Contributors](#-contributors)
- [License](#-license)

---

## 🎯 Overview

This project implements a **contactless gesture recognition system** using Arduino and ultrasonic sensors. The system can detect five different hand gestures and communicate them wirelessly to a mobile application via Bluetooth.

**Developed for:** Arduino Programming Course Assignment  
**Date:** October 2025  
**Institution:** [Your University/Institution]

---

## ✨ Features

- ✅ **5 Gesture Types**: Left, Right, Swipe Closer, Swipe Away, Hold
- ✅ **Dual Sensor System**: Enhanced accuracy with left/right sensors
- ✅ **Real-time Detection**: Fast response time (<100ms)
- ✅ **Bluetooth Communication**: Wireless data transmission to mobile app
- ✅ **LED Feedback**: Visual indication through 4-color LED system
- ✅ **PWM Brightness Control**: Distance-based LED intensity adjustment
- ✅ **Mobile App Interface**: User-friendly Android application
- ✅ **Serial Monitor Output**: Debug information and gesture display

---

## 🔧 Hardware Requirements

### Components:
| Component | Quantity | Specification |
|-----------|----------|---------------|
| Arduino Uno/Nano | 1 | ATmega328P |
| HC-05/HC-06 Bluetooth Module | 1 | Baud rate: 9600 |
| Ultrasonic Sensor (HC-SR04) | 2 | Detection range: 2-400cm |
| Red LED | 1 | 5mm, 20mA |
| Yellow LED | 1 | 5mm, 20mA |
| Green LED | 1 | 5mm, 20mA |
| Blue LED | 1 | 5mm, 20mA (PWM capable) |
| Resistors (220Ω) | 4 | For LED current limiting |
| Breadboard | 1 | Standard size |
| Jumper Wires | ~20 | Male-to-male |
| Power Supply | 1 | 5V, 500mA min |

### Optional:
- USB Cable (for Arduino programming)
- 9V Battery + Connector (for portable operation)

---

## 📐 Circuit Diagram

### Pin Configuration:

#### Ultrasonic Sensors:
```
Left Sensor:
- Trig → Pin 10
- Echo → Pin 11
- VCC  → 5V
- GND  → GND

Right Sensor:
- Trig → Pin 8
- Echo → Pin 7
- VCC  → 5V
- GND  → GND
```

#### LEDs:
```
Red LED    → Pin 4  → 220Ω → GND
Yellow LED → Pin 5  → 220Ω → GND
Green LED  → Pin 6  → 220Ω → GND
Blue LED   → Pin 9  → 220Ω → GND (PWM)
```

#### Bluetooth Module (HC-05/HC-06):
```
VCC → 5V
GND → GND
TXD → Pin 2 (Arduino RX)
RXD → Pin 3 (Arduino TX)
```

**⚠️ Important:** Use a voltage divider (1kΩ and 2kΩ resistors) for RXD pin if using 5V Arduino to protect the 3.3V Bluetooth module.

### Wiring Diagram:
```
         Arduino Uno
    ┌──────────────────┐
    │                  │
    │ Pin 10 ────────→ Trig (Left Sensor)
    │ Pin 11 ────────→ Echo (Left Sensor)
    │ Pin 8  ────────→ Trig (Right Sensor)
    │ Pin 7  ────────→ Echo (Right Sensor)
    │                  │
    │ Pin 4  ────────→ Red LED
    │ Pin 5  ────────→ Yellow LED
    │ Pin 6  ────────→ Green LED
    │ Pin 9  ────────→ Blue LED (PWM)
    │                  │
    │ Pin 2  ←──────── TXD (Bluetooth)
    │ Pin 3  ────────→ RXD (Bluetooth)
    │                  │
    │ 5V ─────────────→ VCC (All modules)
    │ GND ────────────→ GND (All modules)
    └──────────────────┘
```

---

## 💻 Software Setup

### 1. Arduino IDE Setup:
1. Download and install [Arduino IDE](https://www.arduino.cc/en/software)
2. Install `SoftwareSerial` library (Built-in)
3. Open `gesture_recognition.ino`
4. Select correct board: **Tools → Board → Arduino Uno**
5. Select correct port: **Tools → Port → COM X**
6. Upload code to Arduino

### 2. Bluetooth Module Configuration:
```cpp
// Default HC-05/HC-06 settings:
- Baud Rate: 9600
- Name: HC-05 (or HC-06)
- PIN: 1234 or 0000
```

To change settings (Optional):
```
// Enter AT command mode
AT+NAME=GestureSystem
AT+BAUD4  // Set 9600 baud
AT+PIN1234
```

### 3. Mobile App Setup:
1. Open [MIT App Inventor](https://appinventor.mit.edu/)
2. Create new project: "GestureRecognition"
3. Follow the app design guide (provided separately)
4. Build APK: **Build → Android App (.apk)**
5. Install on Android phone

---

## 🤚 Gesture Types

| Gesture | Description | Detection Criteria | LED Response |
|---------|-------------|-------------------|--------------|
| **MOVE_LEFT** | Hand moves to the left side | Left sensor < Right sensor (diff > 5cm) | Yellow blinks |
| **MOVE_RIGHT** | Hand moves to the right side | Right sensor < Left sensor (diff > 5cm) | Yellow blinks |
| **SWIPE_CLOSER** | Quick movement toward sensors | Distance decreases rapidly (>5cm/read) | Green blinks |
| **SWIPE_AWAY** | Quick movement away from sensors | Distance increases rapidly (>5cm/read) | Red blinks |
| **HOLD** | Hand held steady in front | Both sensors stable (<3cm difference) | Blue fades based on distance |

### Detection Parameters:
- **Maximum Detection Range**: 30 cm
- **Swipe Speed Threshold**: 5 cm per reading
- **Direction Difference**: 5 cm minimum
- **Stable Hold Tolerance**: 3 cm
- **Gesture Cooldown**: 500 ms

---

## 📱 Mobile App

### Features:
- 🔵 **Bluetooth Connection**: Easy pairing with HC-05/HC-06
- 📊 **Real-time Display**: Shows detected gesture and distance
- 🎨 **Visual Feedback**: Animated gesture indicators on canvas
- 📳 **Vibration Alerts**: Haptic feedback on gesture detection
- 💡 **LED Control**: Remote ON/OFF buttons
- 📈 **Status Monitor**: Query current sensor readings

### App Interface:
```
┌─────────────────────────────────┐
│  🤚 Gesture Recognition         │
├─────────────────────────────────┤
│  [📡 Connect Bluetooth]         │
│  Status: ✓ Connected            │
├─────────────────────────────────┤
│  ┌───────────────────────────┐  │
│  │     ← [Gesture Arrow]     │  │
│  │   [Distance Indicator]    │  │
│  └───────────────────────────┘  │
│                                 │
│  Gesture: SWIPE_CLOSER          │
│  Distance: 15.3 cm              │
├─────────────────────────────────┤
│  [💡 LED ON]   [🔴 LED OFF]     │
│  [📊 Get Status]                │
└─────────────────────────────────┘
```

### Data Protocol:
```
// From Arduino to App:
GESTURE:MOVE_LEFT,DIST:15.3
GESTURE:SWIPE_CLOSER,DIST:8.7

// From App to Arduino:
LED_ON
LED_OFF
STATUS
```

---

## ⚙️ How It Works

### Working Principle:

1. **Ultrasonic Sensing**:
   - Sensors emit 40kHz ultrasonic pulses
   - Measure time for echo return
   - Calculate distance: `Distance = (Time × Speed of Sound) / 2`
   - Speed of sound: ~343 m/s (0.034 cm/μs)

2. **Gesture Detection Algorithm**:
   ```
   ┌─────────────────────────────┐
   │  Read Left & Right Sensors  │
   └──────────┬──────────────────┘
              │
              ▼
   ┌─────────────────────────────┐
   │   Calculate Average Distance│
   │   & Distance Change Rate    │
   └──────────┬──────────────────┘
              │
              ▼
   ┌─────────────────────────────┐
   │  Analyze Sensor Differences │
   │  - Left vs Right (Direction)│
   │  - Speed of Change (Swipe)  │
   │  - Stability (Hold)         │
   └──────────┬──────────────────┘
              │
              ▼
   ┌─────────────────────────────┐
   │   Identify Gesture Type     │
   └──────────┬──────────────────┘
              │
              ▼
   ┌─────────────────────────────┐
   │  Send via Serial & Bluetooth│
   │  Update LEDs                │
   └─────────────────────────────┘
   ```

3. **LED Feedback System**:
   - **RGB LEDs**: Brightness inversely proportional to distance
   - **Blue LED**: Active only in 10-25cm range (sweet spot)
   - **PWM Control**: Smooth brightness transitions

4. **Bluetooth Communication**:
   - **Baud Rate**: 9600 bps
   - **Protocol**: Text-based, newline-terminated
   - **Latency**: <100ms end-to-end

---

## 🚀 Installation

### Step 1: Hardware Assembly
1. Connect components according to circuit diagram
2. Double-check all connections
3. Ensure proper voltage levels for Bluetooth module

### Step 2: Arduino Code Upload
```bash
# Clone repository
git clone https://github.com/yourusername/gesture-recognition.git
cd gesture-recognition

# Open Arduino IDE
# File → Open → gesture_recognition.ino
# Tools → Board → Arduino Uno
# Tools → Port → [Select your port]
# Upload (Ctrl+U)
```

### Step 3: Mobile App Installation
1. Download `GestureRecognition.apk` from releases
2. Enable "Install from Unknown Sources" on Android
3. Install the APK
4. Grant Bluetooth permissions

### Step 4: Bluetooth Pairing
1. Power on Arduino
2. Open phone Bluetooth settings
3. Pair with "HC-05" or "HC-06" (PIN: 1234)
4. Open the app and connect

---

## 📖 Usage

### Basic Operation:
1. **Power On**: Connect Arduino to power source
2. **Open App**: Launch mobile application
3. **Connect**: Select Bluetooth device from list
4. **Perform Gestures**: Move hand in front of sensors (5-30cm range)
5. **Observe**: Watch app display and LED feedback

### Gesture Testing Tips:
- Start at 15-20cm for best results
- Move hand smoothly for direction gestures
- Use quick movements for swipe detection
- Hold hand steady for HOLD gesture
- Maintain distance within 5-30cm range

### LED Indicators:
- **Red**: Intensity increases as hand gets closer
- **Yellow**: Same as red
- **Green**: Same as red
- **Blue**: Only active in 10-25cm "sweet spot"

---

## 🐛 Troubleshooting

### Common Issues:

**1. Bluetooth Won't Connect**
```
Problem: App can't find/connect to module
Solutions:
  - Check HC-05/HC-06 is powered (LED blinking)
  - Verify Bluetooth is enabled on phone
  - Try unpairing and re-pairing
  - Check baud rate matches (9600)
  - Verify TX/RX connections
```

**2. Gestures Not Detected**
```
Problem: No gesture recognition
Solutions:
  - Check sensor connections (Trig/Echo)
  - Verify 5V power to sensors
  - Test sensors in Serial Monitor
  - Adjust THRESHOLD value
  - Check hand distance (5-30cm)
```

**3. Erratic Readings**
```
Problem: Unstable distance measurements
Solutions:
  - Ensure sensors are firmly mounted
  - Check for reflective surfaces nearby
  - Increase delay between readings
  - Verify GND connections
```

**4. LEDs Not Working**
```
Problem: LEDs don't light up
Solutions:
  - Check resistor values (220Ω)
  - Verify LED polarity (longer leg = +)
  - Test each LED individually
  - Check pin assignments in code
```

### Debug Commands:
```cpp
// Add to Serial Monitor for testing:
Serial.println(distanceLeft);   // Check left sensor
Serial.println(distanceRight);  // Check right sensor
Serial.println(currentGesture); // Check detected gesture
```

---

## 🔮 Future Improvements

### Planned Features:
- [ ] Add more complex gestures (circle, wave)
- [ ] Machine learning gesture recognition
- [ ] Multiple user profiles
- [ ] Gesture customization in app
- [ ] Data logging and analytics
- [ ] WiFi connectivity option
- [ ] Voice feedback
- [ ] Integration with smart home devices

### Hardware Upgrades:
- [ ] Use ToF sensors for better accuracy
- [ ] Add IMU for 3D gesture tracking
- [ ] Implement camera-based recognition
- [ ] Battery management system
- [ ] 3D printed enclosure

---

## 👥 Contributors

- **[Your Name]** - Lead Developer & Hardware Design
- **[Team Member 2]** - Mobile App Development
- **[Team Member 3]** - Testing & Documentation

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Arduino Community for libraries and support
- MIT App Inventor for mobile development platform
- Course Instructor: [Instructor Name]
- University: [Your University]

---

## 📞 Contact

For questions or collaboration:
- **Email