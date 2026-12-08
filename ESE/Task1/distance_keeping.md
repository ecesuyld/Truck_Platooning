# ESE Task 1 — Distance Keeping

---

## 1. Distance Keeping Requirements

| ID | Title | Requirement Description | Related Use Cases |
| :--- | :--- | :--- | :--- |
| **REQ-DIST-01** | **Normal Mode Radar Distance Keeping** | While V2V communication is active (`silence < 200 ms`), the following truck **shall** measure the physical gap to the preceding vehicle using its onboard radar sensor every `50 ms` and maintain a target driving gap of `5 m + (0.5 s × speed)` (**~16 m** at 80 km/h) by braking when too close or accelerating within the speed limit when too far. | `UC-31`, `UC-34` |
| **REQ-DIST-02** | **Safe Mode Fallback Distance Keeping** | When V2V communication is lost for `200 ms` or longer while the preceding truck remains visible on radar, the following truck **shall** switch to **Safe Mode**, reduce its speed, and widen its radar-maintained target gap to `5 m + (1.4 s × speed)` (**~36 m** at 80 km/h) while keeping the same platoon leader. | `UC-12`, `UC-23`, `UC-31` |
| **REQ-DIST-03** | **Split and Cut-in Safety Thresholds** | The following truck **shall** trigger a platoon split (becoming a new leader) if the radar-measured gap exceeds `2 × target driving gap` (`> 32 m` in Normal Mode or `> 72 m` in Safe Mode) or if the difference between radar distance and V2V GPS distance exceeds `5 m` due to a cut-in vehicle. | `UC-22`, `UC-32`, `UC-33` |

---

## 2. System Block Definitions

### Block Overview Diagram
```mermaid
flowchart LR
    Radar["Radar Sensor"] -- "radar_distance, target_visible" --> Ctrl["Distance Controller"]
    Comm["V2V & GPS (External)"] -. "comm_status, gps_distance, emerg_brake" .-> Ctrl
    Speed["Vehicle Speedometer (External)"] -. "ego_speed" .-> Ctrl
    Ctrl -- "control_cmd (Brake / Accelerate / Hold)" --> Act["Brake/Drive Actuator"]
```

### 2.1 `Radar Sensor`
* **Purpose:** Continuously scans the lane ahead to measure the physical line-of-sight distance to the preceding vehicle, completely independent of wireless communication (works in tunnels and during network outages).
* **Inputs:** Reflected radar waves from the vehicle ahead.
* **Outputs (to `Distance Controller`):**
  * `radar_distance` (m): Measured bumper-to-bumper clearance.
  * `target_visible` (boolean): Whether a preceding vehicle is detected in sight.
* **Key Parameters:** Sampling period = `50 ms`; GPS-radar match tolerance = `5 m`.

### 2.2 `Distance Controller`
* **Purpose:** Core embedded control block that checks communication health, selects the active driving mode (`Normal` vs. `Safe`), computes the required target gap (**16 m** or **36 m** at 80 km/h), checks split/cut-in safety rules, and decides whether to brake, accelerate, or hold speed.
* **Inputs:**
  * `radar_distance`, `target_visible` (from `Radar Sensor`).
  * `ego_speed` (current truck speed).
  * `comm_status` (`< 200 ms` OK vs. `≥ 200 ms` Lost), `gps_distance`, and `emergency_brake` alert (from Communication/GPS unit).
* **Outputs:**
  * `control_cmd` (`BRAKE`, `ACCELERATE`, `HOLD_SPEED`, `EMERGENCY_BRAKE`) sent to `Brake/Drive Actuator`.
  * `driving_mode` (`Normal`, `Safe`, `Split`) reported to the Platoon/Leader Manager.
* **Key Parameters:** Standstill margin = `5 m`; Normal time gap = `0.5 s` (`~16 m`); Safe time gap = `1.4 s` (`~36 m`); Split threshold = `2 × target gap` (`32 m` / `72 m`); Join threshold = `1.5 × target gap` (`24 m`).

### 2.3 `Brake/Drive Actuator`
* **Purpose:** Converts logical longitudinal commands from the `Distance Controller` into physical braking force or engine drive torque to adjust the truck's speed and maintain the target gap.
* **Inputs:** `control_cmd` (`BRAKE`, `ACCELERATE`, `HOLD_SPEED`, `EMERGENCY_BRAKE`) from `Distance Controller` and road `speed_limit`.
* **Outputs:** Physical braking deceleration (widens gap) or drivetrain acceleration capped at `speed_limit` (closes gap).

---

## 3. Activity Diagram: Distance Keeping and Safe Mode

Follows the required control flow: **`Measure Distance → Check Communication → 16 m (Normal) or 36 m (Safe) → Brake or Accelerate`**.

```mermaid
flowchart TD
    Start(["Start Control Cycle (Every 50 ms)"]) --> Measure["1. Measure Distance (Radar Sensor): Read radar_distance and ego_speed"]

    Measure --> CheckComm{"2. Check Communication (Distance Controller): V2V silence >= 200 ms?"}

    CheckComm -- "No - Comm OK (Normal Mode)" --> Gap16["3a. Set Normal Target Gap: 5 m + 0.5 s * speed (~16 m at 80 km/h)"]
    CheckComm -- "Yes - Comm Lost (Safe Mode)" --> Gap36["3b. Set Safe Target Gap: 5 m + 1.4 s * speed (~36 m at 80 km/h) & reduce speed"]

    Gap16 --> SplitCheck{"Gap > Split limit (32 m / 72 m)?"}
    Gap36 --> SplitCheck

    SplitCheck -- "Yes" --> Split["Trigger Split: Become new platoon leader"]
    Split --> EndCycle(["End Cycle"])

    SplitCheck -- "No" --> Compare{"4. Compare radar_distance with Target Gap"}

    Compare -- "Too close (gap < target)" --> Brake["Brake/Drive Actuator: Brake to widen gap"]
    Compare -- "Too far (gap > target)" --> Accel["Brake/Drive Actuator: Accelerate (within speed limit) to close gap"]
    Compare -- "At target gap" --> Hold["Brake/Drive Actuator: Hold steady speed"]

    Brake --> EndCycle
    Accel --> EndCycle
    Hold --> EndCycle
```
