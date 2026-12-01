# DPS Task 2- Distance Functioning & Longitudinal Control

---

## 1. Determining and Maintaining Distance to the Preceding Truck

### Radar-Based Distance Guarantee
* **Sensor-first rule:** The distance between the rear of the truck ahead and the front of our own truck is **always measured and kept by the onboard radar sensor**, not by wireless communication. Even if wireless messages are delayed or lost, the radar directly sees the physical gap ahead.
* **Speed-dependent target gap:** Each following truck calculates its required driving gap from its current speed using a fixed standstill safety margin (5 m) plus a reaction time buffer:
  * **Formula:** `driving gap = 5 m + (time gap × speed)`
  * **Normal Mode (Communication OK):** `time gap = 0.5 s` → approx. **16 m** at 80 km/h.
  * **Safe Mode (Communication Lost):** `time gap = 1.4 s` → approx. **36 m** at 80 km/h (with reduced speed).

| Operating Mode | Communication State | Time Gap | Driving Gap (at 80 km/h) | Split Threshold (`2 × gap`) | Join Threshold (`1.5 × gap`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Normal Mode** | OK (`< 200 ms` silence) | 0.5 s | **~16 m** | `> 32 m` | `≤ 24 m` (Radar + GPS) |
| **Safe Mode** | Lost (`≥ 200 ms` silence) | 1.4 s | **~36 m** | `> 72 m` | **Not possible** |

### Longitudinal Control Behaviour (Brake / Accelerate / Hold)
In every control cycle, the truck compares its **measured radar distance** against the **target driving gap**:
1. **Too close (`radar distance < target gap`):** The truck **brakes** to slow down and restore the safe gap. (If an emergency brake alert arrives from the leader via communication, the truck immediately applies full braking and forwards the alert to the truck behind.)
2. **Too far (`radar distance > target gap`):** The truck **accelerates** (strictly within the road speed limit, `UC-34`) to catch up and close the gap—unless the split threshold is exceeded.
3. **At target gap:** The truck **maintains its speed** to match the truck ahead.

---

## 2. Assumptions (Vehicle Dynamics, Sensors, and Communication)

To specify this control behaviour cleanly, we make the following system assumptions:
* **Vehicle Dynamics:** Heavy trucks cannot brake or accelerate instantly. Keeping a short **16 m** gap (`0.5 s` time gap) is safe only when trucks receive early warning of speed changes or emergency braking via communication. Without communication, a **1.4 s** time gap (**36 m**, standard truck Adaptive Cruise Control) plus reduced speed gives enough physical stopping distance to react using radar alone.
* **Sensor Information:**
  * **Radar** accurately measures the line-of-sight distance to the nearest vehicle directly ahead, independent of external network conditions (including inside tunnels).
  * **GPS** provides absolute position in open areas (unavailable in tunnels). When no foreign vehicle is in between, GPS-calculated distance and radar distance match within a **5 m tolerance**.
* **Communication:**
  * Trucks exchange status messages (position, speed, state) every **50 ms** within a **300 m range**.
  * Communication loss is detected **by time, not distance**: **100 ms** without a response marks the link as *Suspect*, and **200 ms** without a response declares *Communication Lost*.

---

## 3. Reaction to Communication Failures and Inconsistent Information

### Communication Failure (e.g., Tunnel or Radio Interference)
* **Detection:** No V2V message is received for **200 ms** (`UC-12`), while the truck ahead is still clearly visible on radar.
* **Reaction:** The truck switches from **Normal Mode** to **Safe Mode** (`UC-23`):
  * It relies purely on its radar sensor, reduces speed, and **brakes gently to widen the driving gap from 16 m to 36 m**.
  * Platoon leadership is **unchanged**, and platoon joining is disabled (since joining requires wireless requests, leader approval, and GPS checks).
  * Once communication and GPS return (e.g., exiting the tunnel), the truck returns to **Normal Mode** and closes the gap back to **16 m**.

### Inconsistent Information (Radar vs. GPS Mismatch — Cut-in Vehicle)
* **Detection:** Communication is active, so the truck knows its platoon partner's GPS position, but `|radar distance - GPS distance| > 5 m` (`UC-33`). This inconsistency means a non-communicating car or obstacle has cut in between the trucks (`UC-22`).
* **Reaction:** Physical safety (radar) takes priority over GPS. The truck widens its gap to the cut-in vehicle, **splits** into a second platoon by becoming a new leader (`UC-42`), and waits until the foreign vehicle leaves (`difference ≤ 5 m`) before attempting to rejoin (`UC-43`).

### Unintentional Separation (e.g., Traffic Light)
* **Detection:** Radar distance grows beyond the split threshold (`> 32 m` in Normal Mode, or `> 72 m` / lost radar sight in Safe Mode, `UC-32`).
* **Reaction:** Each truck decides **locally by its own radar** to become the new leader immediately—avoiding wireless negotiation delays or lost election messages—and then notifies the remaining trucks (`UC-42`).

---

## 4. Robustness, Stability, and How to Substantiate Them

### Why the System is Robust and Stable
1. **String Stability (Gaps Do Not Grow Toward the End of the Platoon):**
   * In a 4-truck line (`1 → 2 → 3 → 4`), small braking by Truck 1 must not cause harder and harder braking down the line ("accordion effect"), which would make gaps swing wildly or cause crashes/splits at Truck 4.
   * Because the driving gap depends on speed (`5 m + time gap × speed`), slowing down automatically reduces the required gap, cushioning small speed changes instead of over-braking.
   * In **Normal Mode**, 50 ms status sharing and relayed brake alerts let followers react almost together at 16 m. When communication fails, switching to **Safe Mode** widens the time gap to **1.4 s (36 m)** to compensate for slower radar-only reaction, keeping the platoon stable even without wireless links.
2. **Preventing Split / Join Oscillation :**
   * If splitting and rejoining used the exact same threshold (e.g., 32 m), minor radar fluctuations around 32 m would cause a truck to repeatedly split and rejoin every few milliseconds.
   * Using **different thresholds—Split at `> 32 m` (`2 × gap`) and Join at `≤ 24 m` (`1.5 × gap`)—creates an 8 m buffer zone**. Once split at 32 m, the rear leader must catch up all the way to 24 m before asking to rejoin.
   * In addition, because the split threshold always scales as `2 × current driving gap`, intentionally widening the gap to **36 m** in Safe Mode automatically raises the split threshold to **72 m**, ensuring a tunnel never causes an accidental split.

### How to Substantiate These Properties (Verification Plan)
* **String Stability Test:** Simulate Leader Truck 1 decelerating (both in Normal Mode and inside a tunnel in Safe Mode) and plot/log the gaps of Trucks 2, 3, and 4 over time to show that gap deviations shrink or stay bounded toward Truck 4 rather than growing.
* **Anti-Oscillation Test:** Simulate a traffic-light separation (`> 32 m`) followed by catch-up (`≤ 24 m`) with small sensor noise added, verifying that leadership changes happen cleanly once per event with zero rapid back-and-forth switching.
* **Fault-Injection Test:** Drop V2V packets for `≥ 200 ms` (tunnel test) and inject a smaller radar distance than GPS distance (`diff > 5 m`, cut-in test) to confirm safe gap widening without collisions.

---

## 5. Model-Based Specification

### 5.1 Driving Mode State Machine
Shows how a following truck switches between **Normal Mode**, **Safe Mode**, and **Split Mode**:

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Normal

    state "Normal Mode (16 m gap)" as Normal
    Normal : Radar + V2V + GPS active
    Normal : Time gap = 0.5 s

    state "Safe Mode (36 m gap)" as Safe
    Safe : Radar only, speed reduced
    Safe : Time gap = 1.4 s

    state "Split Mode (New Leader)" as Split
    Split : Leads rear group independently
    Split : Catches up within speed limit

    Normal --> Safe : Comm lost (>= 200 ms)
    Safe --> Normal : Comm + GPS restored

    Normal --> Split : Gap > 32 m or Cut-in
    Safe --> Split : Gap > 72 m or Target lost
    Split --> Normal : Gap <= 24 m + Leader OK
```

* **Normal ↔ Safe:** Brief wireless delays (`< 200 ms`, including *Suspect* at `100 ms`) stay in **Normal Mode**. If silence reaches **200 ms** (e.g., tunnel), the truck enters **Safe Mode** (widens gap to `36 m`, slows down, keeps same leader) and returns to **Normal Mode** once V2V + GPS recover.
* **Normal / Safe → Split:** If the gap exceeds the split limit (`> 32 m` in Normal, `> 72 m` in Safe) or a car cuts in (`|radar - GPS| > 5 m`), the truck becomes the **New Leader** of the rear group.
* **Split → Normal:** Rejoining happens only in **Normal Mode** when the gap closes to `≤ 24 m`, no foreign vehicle is in between (`diff ≤ 5 m`), and the front leader approves.

### 5.2 Activity Diagram of the Control Loop

```mermaid
flowchart TD
    Start(["Control Loop Cycle (Every 50 ms)"]) --> Measure["1. Measure Distance: Read radar gap, ego speed, and GPS"]

    Measure --> Emerg{"Emergency brake msg received?"}
    Emerg -- "Yes" --> FullBrake["Brake immediately, send Ack, forward alert to rear truck"]
    FullBrake --> EndLoop(["Next Cycle"])

    Emerg -- "No" --> CheckComm{"2. Check Communication: No response >= 200 ms?"}

    CheckComm -- "No (Normal Mode)" --> CutIn{"GPS vs Radar diff > 5 m?"}
    CutIn -- "Yes (Cut-in vehicle)" --> CutInSplit["Widen gap and become new leader (Split)"]
    CutInSplit --> EndLoop

    CutIn -- "No" --> TargetNormal["3a. Compute Target Gap (Normal): 5 m + 0.5 s * speed (~16 m), Split = 32 m"]
    CheckComm -- "Yes (Safe Mode)" --> TargetSafe["3b. Compute Target Gap (Safe): 5 m + 1.4 s * speed (~36 m), Split = 72 m, reduce speed"]

    TargetNormal --> CheckSplit{"Radar gap > Split threshold?"}
    TargetSafe --> CheckSplit

    CheckSplit -- "Yes" --> DoSplit["Become new platoon leader (Split)"]
    DoSplit --> EndLoop

    CheckSplit -- "No" --> Actuate{"4. Compare radar gap with target gap"}
    Actuate -- "Too close (gap < target)" --> Brake["Brake to widen gap"]
    Actuate -- "Too far (gap > target)" --> Accel["Accelerate within speed limit to close gap"]
    Actuate -- "At target gap" --> Hold["Maintain current speed"]

    Brake --> EndLoop
    Accel --> EndLoop
    Hold --> EndLoop
```

