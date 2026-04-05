# Frontend Dashboard

The React-based frontend is designed to provide actionable intelligence and reactive visualization for monitoring operators.

## Primary Capabilities

- **Live Telemetry Visualization**
  - Connects to the WebSocket server to render real-time, responsive strip-charts plotting the 5 Hz incoming V/I/T data. 

- **Alarm Management System**
  - A prominent interaction paradigm allowing operators to see priority-graded alerts, necessitating authenticated actions to acknowledge or clear critical fault notices.

- **Status Annunciator & Health Panels**
  - Real-time indicator boards cleanly reflecting the backend FSM state (`NORMAL`, `STRESS`, `DEGRADED`, `FAULT`). 

- **Event Logs**
  - A scrolling, paginated ticker displaying the aggregate audit trail from the backend, including sensor disconnects, threshold warnings, and operator actions.

## Dashboard Visualization

![Real-time Dashboard](../images/dashboard.png)
*(Above: The live telemetry dashboard displaying 'NORMAL' state, Current vs Time, Baselines, and Deviation vs Thresholds)*
