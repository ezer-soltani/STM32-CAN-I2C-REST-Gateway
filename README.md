# Distributed Acquisition System with CAN Bus & REST API

## Project Overview
This project implements a **Distributed Acquisition System** designed for industrial-like environments. It utilizes a multi-layered architecture where an **STM32 Nucleo-64** microcontroller handles real-time data acquisition and actuator control, while a **Raspberry Pi** acts as a communication gateway and web supervisor.

The system integrates environmental sensing, high-precision motor control via CAN bus, and remote monitoring through a Flask-based REST API.

---

## 🏗 System Architecture
The project is divided into three main components:
1.  **Sensor Node (STM32)**: Collects data from BMP280 (Temperature/Pressure) and MPU9250 (IMU) via I2C.
2.  **Actuator Node (CAN Bus)**: Controls a stepper motor based on processed sensor data or remote commands.
3.  **Gateway & Dashboard (Raspberry Pi)**: Bridges the MCU with the network, providing a REST API and a web interface.

![Architecture](images/architecture%20de%20syst%C3%A8me.PNG)

---

## 🛠 Technical Core

### 1. Industrial Protocols & Networking
*   **CAN Bus (Controller Area Network)**: Implemented for robust communication between the STM32 and the stepper motor controller.
*   **I2C (Inter-Integrated Circuit)**: High-speed communication with environmental and inertial sensors.
*   **UART**: Reliable serial bridge between the STM32 and Raspberry Pi.

| CAN Configuration (CubeMX) | UART Verification |
|---|---|
| ![CAN Config](images/config_can.png) | ![UART Test](images/stm32_cmd.png) |

### 2. Hardware Interfacing
*   **BMP280**: Robust driver implementation with Bosch-standard compensation algorithms.
*   **MPU9250**: 6-axis IMU interfacing for real-time orientation and motion tracking.

| BMP280 Telemetry | MPU9250 Accel/Gyro |
|---|---|
| ![BMP280 Data](images/temp.png) | ![IMU Data](images/temp_acc.png) |

### 3. Software Stack
*   **Firmware**: Developed in C using **STM32 HAL**.
*   **Gateway**: Python-based bridge using `pyserial`.
*   **Web API**: **Flask (REST API)** for real-time data exposure (JSON).
*   **Frontend**: Responsive dashboard for telemetry visualization.

| REST API (Curl Test) | Web Dashboard |
|---|---|
| ![API Test](images/Rest_api.PNG) | ![Dashboard](images/page_web.PNG) |

---

## ✨ Key Features
*   **Real-time Telemetry**: High-frequency acquisition of temperature, pressure, and acceleration.
*   **Remote Actuation**: Ability to drive the stepper motor and adjust control coefficients (`K-factor`) via RESTful endpoints.
*   **Fault Tolerance**: Implementation of error handling for sensor disconnects and communication timeouts.
*   **Interactive Dashboard**: Web-based interface for monitoring system health and historical data.

---

## 📁 Repository Structure
```text
├── stm32_firmware/    # STM32CubeIDE project (C source, headers, HAL)
├── rpi_gateway/       # Python/Flask server and UART communication scripts
├── docs/              # Datasheets (BMP280, MPU9250, CAN) and lab reports
├── images/            # Screenshots and architectural diagrams
└── README.md          # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
*   **STM32**: STM32CubeIDE for compiling and flashing the Nucleo-64.
*   **Raspberry Pi**: Python 3.x, Flask, and `pyserial`.

### Installation
1.  **STM32**: Import the `stm32_firmware` folder into STM32CubeIDE and flash your board.
2.  **Raspberry Pi**:
    ```bash
    cd rpi_gateway
    pip install -r requirement.txt
    python app.py
    ```
3.  **Access Dashboard**: Open your browser and navigate to `http://<rpi-ip>:5000`.

---

## 👥 Contributors
*   **Ezer SOLTANI**
*   **Fakhri MENJLI**

Project developed at **ENSEA** as part of the Industrial Protocols & Sensors module.
