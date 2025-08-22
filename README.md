# ⚡ Implementation of ADC Driver for Secure Data Logging in STM32 (ARM Cortex-M4F)

[![Made with STM32](https://img.shields.io/badge/Made%20with-STM32-blue)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This project implements an **ADC (Analog-to-Digital Converter) driver** on an **ARM Cortex-M4F (STM32F446RE)** microcontroller for **secure data logging**.  
It demonstrates **real-time data acquisition**, **password-protected access**, and **UART-based communication**, making it suitable for embedded and IoT applications.  

---

## ✨ Features
- ✅ Custom ADC driver for precise analog-to-digital conversion  
- ✅ Password-protected user interface with keypad & LCD  
- ✅ Continuous ADC sampling with 12-bit resolution  
- ✅ Secure data logging with UART communication  
- ✅ Modular firmware design for scalability  
- ✅ Proteus simulation for testing & debugging  

---

## 🛠️ Tech Stack

| Component        | Technology Used |
|------------------|-----------------|
| **Microcontroller** | STM32F446RE (ARM Cortex-M4F) |
| **UI**           | 4x3 Keypad, 16x2 LCD |
| **Data Logging** | UART Transmission, SD Card (FATFS) |
| **Simulation**   | Proteus Design Suite |
| **Firmware**     | Keil µVision5, STM32CubeIDE |
| **RTOS (Concept)** | FreeRTOS for task scheduling |

---

## 🚀 Setup & Usage
1. Connect peripherals (LCD, Keypad, ADC input, UART).  
2. Configure STM32 project in **Keil µVision** or **STM32CubeIDE**.  
3. Upload firmware to STM32F446RE.  
4. Enter password → If correct, ADC sampling & logging begins.  
5. View data on **LCD** or via **UART terminal (PuTTY/Proteus)**.  

---

## 🔮 Future Scope
- Multi-channel ADC integration with DMA  
- IoT connectivity (Wi-Fi/Bluetooth)  
- Cloud storage & predictive analytics  
- Integration with SCADA/industrial systems  

---

## 📜 License
This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.  

---
