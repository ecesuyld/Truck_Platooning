# Disturbance Handling — ESE Task 1

This part covers how the truck platoon reacts to external disturbances: **tunnel**, **cut-in** and **breakdown**.
It contains the requirements, the block definition of the external environment, an activity diagram for traffic light separation, and a sequence diagram of the interaction between the trucks and the external environment.

---

## 1. Requirements

| Requirement | Source |
|---|---|
| **Tunnel:** When a truck receives no message from the preceding truck for 200 ms while its radar still detects that truck, the truck shall switch to safe mode, increase its driving gap to 5 m + 1.4 s × speed (≈ 36 m at 80 km/h), reduce its speed, and keep the current leader. When communication is restored, the truck shall return to normal mode (≈ 16 m). | Scenario: tunnel |
| **Cut-in:** When the difference between the radar distance and the GPS distance to the preceding truck exceeds 5 m, the truck shall consider a non-platoon vehicle to be in front, widen its driving gap, become the leader of a new platoon, and notify the trucks behind it. | Scenario: cut-in |
| **Breakdown:** When a truck has low fuel or a breakdown, it shall notify the leader and warn the following truck before it decelerates and leaves the platoon; the following truck shall close the gap. If the leader itself fails, truck 2 shall take over as leader. | Scenario: breakdown |

---

## 2. Block Definition Diagram — External Environment



<img width="880" height="600" alt="block_diagram" src="https://github.com/user-attachments/assets/d770a92e-08b5-4236-91e9-b3dffe2c3308" />


**Structure**
- The diagram consists of **4 blocks**: one system block (`Truck`) in the center and three external blocks (`Traffic Light`, `Tunnel`, `Other Vehicle`) around it.
- Each external block has three compartments: **name** (`«block» «external»`), **values** (the information it has) and **operations** (what it can do).
- The lines between the blocks are **associations**. The label on each line describes how the external block affects the truck.

| Block | Values | Operations | Effect on the truck |
|---|---|---|---|
| **Truck** `«system»` | – | – | The system under design. Its internal blocks are defined in the other parts. |
| **Traffic Light** `«external»` | `state : {Red, Yellow, Green}`<br>`position : m` | `switchState()` | **stops** — stops some trucks so the gap grows → platoon split |
| **Tunnel** `«external»` | `entryPosition : m`<br>`length : m` | `blocksSignal()` | **blocks signal** — communication and GPS are lost → safe mode |
| **Other Vehicle** `«external»` | `position : m`<br>`speed : km/h`<br>`length : m` | `cutIn()`<br>`leave()` | **detected by radar** — seen by radar but cannot communicate → radar and GPS distance differ → split |

---

## 3. Activity Diagram — Traffic Light Separation

<img width="684" height="710" alt="activity_diagram" src="https://github.com/user-attachments/assets/e8d95d86-4bee-4f2c-8e54-36563e7be430" />


**Structure**
- The diagram is divided into **3 partitions (swimlanes)**: `Leader (Truck 1)`, `Truck 3` and `Truck 4`.
- **Rounded boxes** are actions, the **diamond** is a decision, the **black bars** are fork/join (actions that happen at the same time), and the **pentagon shapes** are send/receive signal actions.
- **Solid arrows** show the control flow inside one truck; **dashed arrows** show signals sent between trucks.

| Step | Partition | Action | Description |
|---|---|---|---|
| 1 | Truck 3 | Stop at red traffic light | Truck 1 and 2 pass the light, Truck 3 stops. |
| 2 | Truck 3 | Measure gap with radar | Truck 3 measures the gap to the preceding truck. |
| 3 | Truck 3 | Decision: gap > 2 × driving gap? | No → keep measuring. Yes (> 32 m in normal mode, > 72 m in safe mode) → go on. |
| 4 | Truck 3 | Become new leader | The truck directly behind the break becomes the new leader. |
| 5 | Truck 3 | Fork: send two notifications | Notify the leader (split notice) and send `NewLeader` to Truck 4 at the same time. |
| 6 | Leader | Receive split notice → remove Truck 3 and 4 | The leader updates its member list and continues as platoon 1–2. |
| 7 | Truck 4 | Receive `NewLeader` → update leader ID | Truck 4 now follows Truck 3. |
| 8 | Truck 3 | Join → lead platoon 3–4 | Two separate platoons (1–2 and 3–4) continue driving. |

> The split is decided by radar. Communication is still connected at this point (< 300 m), so the notifications can be sent.

---

## 4. Sequence Diagram — Trucks and External Environment

<img width="793" height="656" alt="sequence_diagram" src="https://github.com/user-attachments/assets/f2a8c398-e4e6-42ee-86b0-07ce5303f471" />


**Structure**
- The diagram has **7 lifelines**: 3 external elements (`Traffic Light`, `Tunnel`, `Other Vehicle`) and 4 trucks (`Truck 1 (Leader)`, `Truck 2`, `Truck 3`, `Truck 4`).
- Time flows from **top to bottom**.
- One **`alt` fragment** separates three situations: `[traffic light]`, `[tunnel]` and `[cut-in]`.
- Arrows from the environment are **events the trucks detect**; arrows between trucks are **communication messages**. Yellow boxes show decisions a truck makes on its own.

| Situation | From → To | Message / Event | Truck reaction |
|---|---|---|---|
| **Traffic light** | Traffic Light → Truck 3 | `red` | Truck 3 stops; gap > 32 m → becomes leader |
| | Truck 3 → Truck 4 | `NewLeader` | Truck 4 follows Truck 3 |
| | Truck 3 → Truck 1 | `split notice` | Leader removes Truck 3 and 4 from the member list |
| **Tunnel** | Tunnel → all trucks | `signal blocked` | No response for 200 ms → safe mode (gap ≈ 36 m), leader kept |
| | Tunnel → all trucks | `signal restored` | Communication back → normal mode (gap ≈ 16 m) |
| **Cut-in** | Other Vehicle → Truck 3 | `cuts in` (detected by radar) | Radar and GPS distance differ > 5 m → widen gap, become leader |
| | Truck 3 → Truck 4 | `NewLeader` | Truck 4 follows Truck 3 |

