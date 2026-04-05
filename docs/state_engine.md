# Finite State Machine (FSM)

The fault detection logic is built around a deterministic Finite State Machine to govern the evaluated health of the marine electrical asset. 

## State Definitions

1. `NORMAL`
   - **Condition**: All sensor parameters (V, I, T) operate within established baseline thresholds.
   - **Behavior**: System publishes standard 5 Hz telemetry. No backend alerts are generated.

2. `STRESS`
   - **Condition**: A single parameter breaches an early-warning threshold (e.g., a transient current spike from a motor start).
   - **Behavior**: The backend Risk Scoring engine flags the event. Telemetry payload is tagged with a warning, but no persistent critical alarms are explicitly issued.

3. `DEGRADED`
   - **Condition**: Sustained `STRESS` condition for *t* seconds, OR a moderate two-parameter coincidence (e.g., elevated current accompanied by a measurable voltage drop).
   - **Behavior**: Backend issues an interactive warning to the dashboard, requiring operator acknowledgment to clear.

4. `FAULT`
   - **Condition**: Severe singular parameter breach (e.g., instantaneous dead short), OR a critical coincidence gate triggers (High Current AND High Temperature simultaneously).
   - **Behavior**: The state machine locks into the `FAULT` state. Immediate, highest-priority alarms are broadcast over WebSockets. System logs a critical audit trail.

## Logic Transitions
Transitions rely heavily on the **V/I/T coincidence gating**.
- `NORMAL -> STRESS`: Sub-system detects single parameter threshold breach.
- `STRESS -> NORMAL`: Parameter returns to baseline before the internal integrator timer expires.
- `STRESS -> DEGRADED`: Dwell-time exceeded or a second parameter establishes a logical correlation.
- `DEGRADED -> FAULT`: Correlation worsens (e.g., thermal limit breached).
