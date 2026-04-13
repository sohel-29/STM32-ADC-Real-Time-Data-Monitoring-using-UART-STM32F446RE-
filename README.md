# STM32-ADC-Real-Time-Data-Monitoring-using-UART-STM32F446RE-
Real-time ADC data acquisition on STM32F446RE with UART transmission for live monitoring via serial terminal.

# STM32 ADC UART Monitoring (STM32F446RE)

This project demonstrates Analog-to-Digital Conversion (ADC) on STM32F446RE and real-time data transmission using UART.

## 🚀 Features

- Reads analog input using **ADC1 (Channel 1 - PA1)**
- 12-bit resolution (0–4095)
- Continuous conversion mode
- Sends ADC values over **USART2**
- Real-time monitoring using CoolTerm / Serial Terminal

---

## 🛠 Hardware Used

- STM32F446RE (Nucleo / Board)
- Potentiometer
- Jumper wires

---

## 🔌 Connections

| Component        | STM32 Pin |
|-----------------|----------|
| Potentiometer VCC | 3.3V     |
| Potentiometer GND | GND      |
| Potentiometer OUT | PA1 (ADC1_IN1) |
| UART TX          | PA2      |
| UART RX          | PA3      |

---

## ⚙️ Configuration

### ADC
- Resolution: 12-bit
- Channel: ADC1_IN1 (PA1)
- Mode: Continuous
- Sampling Time: 144 cycles (for stability)

### UART
- USART2
- Baud Rate: 115200
- 8N1 configuration

---

## 📟 Output Example
ADC: 120
ADC: 560
ADC: 1023
ADC: 2048
ADC: 3500


---

## 🧠 What I Learned

- ADC working and analog signal conversion
- Handling floating inputs and noise issues
- UART communication for debugging
- Real-time embedded data monitoring

---

## ⚠️ Common Issues

### 1. Garbage Output
- Cause: Wrong baud rate
- Fix: Set terminal to **115200**

### 2. Random ADC Values
- Cause: Floating input
- Fix: Ensure proper potentiometer wiring

---

## 📌 Future Improvements

- Convert ADC value to voltage
- Add filtering (moving average)
- Control LED brightness using PWM
- Integrate with sensors (LM35, LDR, etc.)

---

## 👨‍💻 Author

Sohel Mohammed
Embedded Systems Enthusiast
