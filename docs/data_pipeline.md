# End-to-End Data Pipeline

The flow of information represents the core circulatory system of the monitoring platform.

## 1. Local Acquisition
- **Sensors to Edge**: The ESP32 polls the INA219 (I2C) and DS18B20 (1-Wire) alongside the local ADC. Data is subjected to signal normalization locally to remove high-frequency noise.
  
## 2. Ingress
- **Edge to Broker**: The ESP32 formats the validated, cleaned reading into a minimized JSON payload and publishes it to the local MQTT broker at a rigid 5 Hz interval.

## 3. Processing
- **Broker to Backend**: The Node.js worker subscribes to the MQTT topic. It ingests the JSON, authenticates the payload, and passes the parsed object to the State Engine. 
- **State Evaluation**: The backend assesses the payload against the current FSM state. Coincidence logic transitions generate internal event objects.

## 4. Egress and Archival
- **Backend to Database**: Salient state changes, alarms, and periodic rollups are written to the audit log for historical tracking and accountability.
- **Backend to Dashboard**: The original telemetry envelope, appended with the freshly calculated systemic state and risk score, is broadcast continuously over WebSocket to all registered React clients for live visualization.
