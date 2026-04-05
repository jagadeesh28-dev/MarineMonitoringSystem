# Backend Services

The Node.js backend operates as the central authority for parsing telemetry, logging, and asserting truth for the dashboard.

## Core Modules

1. **MQTT Ingestion Service**
   - Disentangles the incoming raw data stream. Exerts validation checks to ensure telemetry integrity.

2. **State Engine (FSM-based)**
   - The heart of the platform logic. Evaluates incoming V/I/T data against coincidence gating rules to update the systemic health state deterministically.

3. **Risk Scoring Engine**
   - Computes dynamic severity coefficients depending on compound factors and historical state dwell times.

4. **Alarm Service**
   - Hooks into the FSM transitions. Responsible for generating distinct, severity-graded alerts and tracking life cycles (New, Acknowledged, Cleared).

5. **Audit Logging**
   - Secures operational transparency by immutably writing all event triggers, state shifts, and operator interventions to the database.

6. **Authentication & Security**
   - Utilizes standard JWT-based authentication flows, restricting access to secure historical REST endpoints and authorizing WebSocket connections.
