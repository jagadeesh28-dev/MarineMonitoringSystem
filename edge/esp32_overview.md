# Edge Layer: ESP32

The edge architecture prioritizes deterministic real-time reliability and rapid, localized data conditioning.

## Hardware Interfaces
- **INA219**: Communicates via I2C to monitor both high-side DC current and shunt bus voltage simultaneously.
- **DS18B20**: A 1-Wire protocol digital temperature sensor mounted to critical electrical junctions to detect terminal heating.
- **Internal ADC**: Secondary voltage measurements and resistor divider validation.

## Core Functions
- **Multi-Sensor Data Acquisition**: Orchestrating polling routines efficiently without blocking the core task scheduler.
- **Signal Normalization**: Applies basic low-pass software filtering to effectively eliminate RF and electrical noise typical of dense marine environments.
- **Local Diagnostics**: Evaluates sensor saturation and physical I2C disconnects at the hardware level, flagging health issues locally before transmitting.
- **MQTT Ticking**: Manages the Wi-Fi/network stack to ensure a stable, uninterrupted 5 Hz data broadcast.
