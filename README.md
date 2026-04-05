# Adaptive Supervisory Marine Monitoring System

> **Disclaimer**: This repository contains architectural documentation and structural overviews for an IoT-based marine monitoring system. Full production source code is retained privately to protect intellectual property.

## Overview

The Adaptive Supervisory Marine Monitoring System is a mission-critical IoT platform designed for deterministic electrical fault detection in marine environments. The system provides real-time telemetry, logic-driven diagnostics, and centralized alarm management, ensuring the safety and operational continuity of marine electrical infrastructure.

## Problem Statement

Marine environments present unique challenges for electrical fault detection. High-vibration, corrosive, and thermally dynamic conditions naturally induce benign electrical transients that trigger false positives in traditional threshold-based systems. There is a critical need for a system capable of discerning between environmental transients and genuine electrical degradation using multi-parameter validation, without sacrificing real-time detection latency.

## System Architecture

The architecture is explicitly decoupled, spanning edge hardware, a centralized message broker, a real-time event-driven backend, and a reactive frontend.

```text
[ Sensors ]      [ Edge Node ]        [ Message Broker ]      [ Backend Services ]             [ Frontend ]
   V, I, T  --->    ESP32      ------->      MQTT      ======>       Node.js       ======>        React
                 (Acquisition)          (Telemetry Stream)    (State Engine & Logging)  (WebSocket) (Web Dashboard)
```
*Architecture flow: ESP32 → MQTT → Backend → WebSocket → Dashboard*

## Edge Layer (ESP32)

Operates at the asset level, serving as the primary data acquisition and local diagnostic node.
- **Microcontroller**: ESP32
- **Sensors**: INA219 (Current), DS18B20 (Temperature), internal ADC (Voltage).
- **Functionality**: Performs multi-sensor data acquisition, signal normalization, early-stage anomaly detection, and publishes synchronized telemetry at 5 Hz over MQTT.

## Backend Layer (Node.js)

The core logic and state management hub.
- **Ingestion**: Secures and parses the ingress MQTT stream.
- **State Engine**: Manages the deterministic Finite State Machine for fault classification.
- **Risk Scoring**: Evaluates coincident anomalies (e.g., sudden current spike + thermal runaway).
- **Event Management**: Handles audit logging, alarm service generation, and payload routing.
- **Real-Time Distribution**: Dedicated WebSocket server multiplexing data to clients.
- **Security**: JWT-based authentication restricts endpoint access.

## Frontend Layer (React)

Provides operators with localized situational awareness.
- **Live Telemetry**: Real-time strip charts for V/I/T data visualization.
- **Alarm Management System**: Acknowledgment workflows for active system alerts.
- **Health Panels**: Aggregate system status metrics and event history logs.

## Core Innovation

The system's primary innovation is its **deterministic fault detection** algorithm, which combines a finite state machine (FSM) with Voltage/Current/Temperature (V/I/T) coincidence gating. By demanding multi-parameter validation before escalating a fault state (e.g., high current is evaluated alongside corresponding voltage sags or temperature rises), the logic successfully reduces false positives while maintaining a sub-5 ms decision logic latency.

## End-to-End Data Flow

The definitive sequence: `Sensors (V/I/T)` -> `Edge Node (ESP32)` -> `MQTT Broadcast` -> `Backend (Node.js)` -> `WebSocket Broadcast` -> `Dashboard (React)`

## My Role

As Team Lead and IoT Architect of a 6-member interdisciplinary team (ECE & IT):
- Directed the end-to-end system architecture from hardware acquisition requirements to the cloud backend.
- Architected the Node.js state machine and the structural data pipelines.
- Coordinated cross-domain integration, ensuring the embedded signal conditioning effectively fed the backend event-driven architecture.

## Demo

*(Placeholder for dashboard visualization / system test video)*
`[Link to Demo]`

## Limitations

- Assumes a relatively stable local network environment; dynamic connection dropouts longer than the local ESP32 buffer capacity will result in data discontinuity.
- Tested specifically in controlled physical models; not yet certified for seaworthiness or commercial marine production deployment.

## Future Work

- **Scaling & Fleet Management**: Implementing robust device provisioning and multi-tenant architectures to track fleets of multiple vessels or multi-device support.
- **Advanced State Metrics**: Augmenting the rigid deterministic logic with deeper time-series storage to evaluate long-term asset health.
