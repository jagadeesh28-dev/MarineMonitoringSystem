# Architecture Overview

This document expands on the tripartite architecture governing the Marine Monitoring System. 

## Design Philosophy
1. **Asynchronous Decoupling**: Systems communicate exclusively via a message broker. Neither edge nor frontend are aware of the opposing system's topography. 
2. **Deterministic Confidence**: The system does not rely on opaque predictive models for critical alerting. All fault state transitions are governed by rigid, interpretable deterministic logic.

## Component Separation
- **Acquisition Domain (Edge)**: Hard-real-time polling and hardware interrupts. The ESP32 handles the messy reality of physical sensors and provides clean digital envelopes.
- **Broker Domain**: A dedicated MQTT broker acts as an elastic buffer, ensuring backend parsing delays do not back up the ESP32 network stack.
- **Decision Domain (Backend)**: Aggregates historical context and applies the state engine logic to the instantaneous telemetry.
- **Presentation Domain (Frontend)**: Strictly a view layer. Performs no primary processing, simply rendering the WebSocket stream.
