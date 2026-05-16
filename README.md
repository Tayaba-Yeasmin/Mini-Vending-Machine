# Smart Arduino-Based Hygiene Product Mini Vending Machine

A cost-effective Arduino-powered vending machine prototype designed to improve access to female hygiene products in rural and underprivileged areas. The system uses a **TCS3200 Color Sensor** for currency detection and **servo motors** for automated product dispensing.

---

##  Project Overview

This project presents the design and development of a low-cost automated vending machine capable of:

- Detecting Bangladeshi currency notes using RGB color sensing
- Validating inserted currency
- Allowing users to select products through push buttons
- Dispensing products automatically using servo motors
- Displaying system messages on a 16×2 LCD

The system is especially focused on improving accessibility to female hygiene products in rural regions where traditional vending systems are expensive or unavailable.

---

##  Features

-  Currency detection using TCS3200 Color Sensor
-  Arduino Uno-based automation
-  LCD display for user interaction
-  Push-button product selection
-  Servo motor controlled dispensing mechanism
-  Portable battery-powered design
-  Low-cost and rural-friendly implementation

---

##  Hardware Components

| Component | Quantity |
|---|---|
| Arduino Uno | 1 |
| TCS3200 Color Sensor | 1 |
| SG90 Servo Motor | 2 |
| 16×2 LCD Display | 1 |
| Push Buttons | 2 |
| Breadboard | 1 |
| Jumper Wires | Multiple |
| 18650 Battery Pack | 1 |
| Female Hygiene Products | As needed |

---

##  System Architecture

The system consists of four main modules:

### 1. Input Sensing Module
- Detects inserted currency using the TCS3200 color sensor
- Product selection through push buttons

### 2. Processing & Control Module
- Arduino Uno processes RGB values
- Verifies currency validity
- Controls LCD and servo motors

### 3. Actuation Module
- SG90 servo motors dispense selected products

### 4. User Interface Module
- LCD displays:
  - Currency status
  - Product selection prompts
  - Dispensing notifications

---

##  Working Principle

1. User inserts a currency note in front of the color sensor
2. TCS3200 detects RGB values of the note
3. Arduino compares values with stored reference data
4. If valid:
   - LCD displays detected currency
   - Product selection buttons become active
5. User presses desired product button
6. Corresponding servo motor rotates
7. Product is dispensed automatically

---

##  Circuit Connections

### TCS3200 Sensor
- Connected to Arduino digital pins
- Sends RGB frequency signals for note detection

### LCD Display
- Displays system messages and prompts

### Servo Motors
- Powered using external 18650 battery pack
- Controlled through Arduino PWM pins

### Push Buttons
- Connected using internal pull-up configuration

---

## Demonstration

### Successfully Detects:
- 10 BDT note
- 20 BDT note

### Dispensing Process:
- Currency detected
- Corresponding button activated
- Servo rotates and dispenses product

---

##  Software & Programming

- **Language:** Arduino C/C++
- **IDE:** Arduino IDE

Main functionalities implemented:
- RGB color detection
- Currency verification logic
- LCD interfacing
- Servo motor control
- Push button handling

---

## Real-World Impact

This project aims to:

- Improve female hygiene accessibility
- Reduce social discomfort in purchasing sanitary products
- Provide affordable automation for rural communities
- Encourage hygienic practices through accessible technology

---

## Future Improvements

- Multi-currency support
- False note detection
- Inventory monitoring sensors
- Mobile payment integration
- RFID/NFC payment system
- IoT-based stock management

---

## Research Paper

**Title:**  
*Design and Development of a Cost-Effective Arduino Color Sensor Based Vending Machine for Improving Female Hygiene*

---

## Authors

Developed as an academic and social-impact embedded systems project focused on low-cost automation and rural healthcare accessibility.

---

## License

This project is intended for educational and research purposes.

---

## Acknowledgements

Special thanks to:
- Arduino Community
- Open-source hardware ecosystem
- Researchers working on affordable automation systems

---

## 🔗 Keywords

`Arduino` `Vending Machine` `Color Sensor` `TCS3200` `Servo Motor` `Embedded Systems` `Female Hygiene` `Automation` `IoT` `Rural Technology`
