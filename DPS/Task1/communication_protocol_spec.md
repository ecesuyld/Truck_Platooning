# DPS Task 1 — Distributed Communication Protocol Specification (DDS)

---

## 1. Selected Communication Protocol Stack

We select **DDS (Data Distribution Service)** as the **single unified distributed communication protocol** across the entire Truck Platooning system.

---


## 2. Common Message Header & DDS QoS Profiles

### 2.1 Common Application Header
Every DDS sample published by any truck starts with the same header to ensure ordering, duplicate suppression (idempotency), directed addressing, and split-brain protection:

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `msg_type` | `Enum` | Identifies the message type (`STATUS`, `PLATOON_INFO`, `EMERG_BRAKE`, `ACK`, `JOIN_REQ`, etc.). |
| `platoon_id` | `UUID / UInt16` | Logical platoon identifier (`0` if standalone / discovering a platoon to join). |
| `epoch` | `UInt32` | Monotonically increasing **leadership term**. Incremented on every split, rejoin, or leader takeover so followers ignore stale packets from an old leader. |
| `sender_id` | `TruckID` | Unique ID of the transmitting truck. |
| `target_id` | `TruckID / ALL` | Specific recipient `TruckID` (used via DDS Content-Filtered Topics for hop-by-hop or `1-to-1` replies) or `ALL` (platoon broadcast). |
| `seq_num` | `UInt32` | Per-sender sequence number (or `corr_seq` matching a request/alert to its response/`ACK`). |
| `timestamp_ms` | `UInt64` | Generation timestamp used to discard out-of-order stale telemetry. |


---

## 3. Message Catalog: What Is Sent & What Is Expected in Return

The table below defines **every message sent in the system**, **its payload**, **what the sender expects to receive back**, and **what happens on timeout** across all 8 Use Cases (`UC1`–`UC8`):

| Use Case | DDS Topic / Message Sent | Sender → Receiver & Trigger | Payload Fields *(+ Common Header)* | QoS Profile | Expected in Return *(Response / ACK)* | If Nothing Is Received in Return *(Timeout / Fault Rule)* |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **UC1**<br>Form platoon | **`JoinRequest`** | Joining Truck → Front Leader<br>*(Driver initiates join within `300 m`)* | `gps_pos`, `speed`, `truck_length`, `capabilities` | `QoS_CONTROL_STATE` | **`JoinResponse`** *(correlated via `corr_seq`)*:<br>• If approved: `APPROVED`, `assigned_order`, `platoon_id`, `epoch`, `PlatoonInfo`<br>• If denied: `REJECTED`, `reason` | Retry every `100 ms` (max 3 tries). If no reply, **abort join** and remain a standalone truck (safe `36 m+` gap). |
| **UC2 & UC5**<br>Drive in platoon & Safe mode | **`TruckStatus`** | Every Truck → Preceding & Following Neighbors<br>*(Periodic every `50 ms`)* | `gps_pos`, `speed`, `accel`, `operating_mode` (`NORMAL`/`SAFE`), `role`, `order_index` | `QoS_PERIODIC_FAST` | **Nothing (`No ACK`)**.<br>*(Fire-and-forget; neighbors independently publish their own `50 ms` `TruckStatus`.)* | • No incoming `TruckStatus` for **`100 ms`** → link marked **`Suspect`**.<br>• No `TruckStatus` for **`200 ms`** → DDS `on_liveliness_lost` triggers **`Lost` → Safe Mode** (`36 m` radar gap, reduced speed). |
| **UC2**<br>Share platoon info | **`PlatoonInfo`** | Leader → `ALL` Platoon Followers<br>*(Sent on formation, route change, or membership update)* | `leader_id`, `leader_pos`, `route`, `destination`, `member_list[]` | `QoS_CONTROL_STATE`<br>*(`TRANSIENT_LOCAL`)* | **`ControlAck(corr_seq)`** from each active follower in `member_list` *(confirming `PlatoonDataStorage` updated)* | Retransmit up to 3 times (`50 ms` interval). If a follower stays unreachable `≥ 200 ms`, handle as communication loss / member separation. |
| **UC3**<br>Split platoon | 1. **`NewLeaderAnnounce`**<br>2. **`SplitNotice`** | 1. Split Truck → Trailing Trucks<br>2. Split Truck → Former Front Leader<br>*(Radar gap `> 32 m` Normal / `> 72 m` Safe, or cut-in `\|radar − GPS\| > 5 m`)* | 1. `new_leader_id`, `new_platoon_id`, `new_epoch`, `rear_member_list[]`<br>2. `split_from_truck_id`, `removed_members[]`, `reason` (`GAP` / `CUT_IN`) | `QoS_CONTROL_STATE` | 1. **`ControlAck(corr_seq)`** from trailing trucks *(they update `leader_id`)*<br>2. **`ControlAck(corr_seq)`** from former leader *(removes split trucks from list)* | **Non-blocking:** Split truck **becomes Leader immediately** without waiting for permission (`REQ-41`). Retries notifications (`50 ms` × 3); if out of range, old leader also drops silent members via timeout. |
| **UC4**<br>Rejoin platoon | 1. **`RejoinRequest`**<br>2. **`LeadershipHandover`** | 1. Rear Leader → Front Leader *(when radar `≤ 24 m`, target visible, `\|radar − GPS\| ≤ 5 m`)*<br>2. Rear Leader → Its Trailing Followers *(after approval)* | 1. `rear_leader_id`, `rear_member_list[]`, `gps_pos`, `radar_gap`<br>2. `merged_platoon_id`, `front_leader_id`, `new_epoch`, `merged_member_list[]` | `QoS_CONTROL_STATE` | 1. Expects **`RejoinResponse(APPROVED, merged_member_list, new_epoch)`** from Front Leader<br>2. Expects **`ControlAck(corr_seq)`** from trailing trucks + final **`HandoverAck`** to Front Leader | If `RejoinResponse` times out (`150 ms`) or returns `REJECTED`, **cancel rejoin** and continue leading the rear platoon independently. |
| **UC6**<br>Emergency brake | **`EmergencyBrake`** | Truck $i$ → Truck $i+1$ *(ordered hop-by-hop: `T1 → T2 → T3 → T4`)* | `origin_truck_id`, `hop_sender_id`, `target_id = Truck(i+1)`, `event_seq`, `decel_rate` | `QoS_SAFETY_CRITICAL` | **`EmergencyBrakeAck(event_seq)`** from Truck $i+1$ **after** Truck $i+1$ triggers its local brake actuator | Fast retransmit every **`15 ms`** with the **same `event_seq`** until `EmergencyBrakeAck(event_seq)` arrives (or link declared dead while radar fallback protects following trucks). Receiver deduplicates via `event_seq`. |
| **UC7**<br>Handle truck failure | **`FailureAlert`** *(or `200 ms` Leader Liveliness Loss)* | Failing Truck → Leader & Neighbors *(low fuel / fault)*; or Truck 2 detects Leader silence `≥ 200 ms` + deceleration/pull-out | `failed_truck_id`, `fault_type` (`BREAKDOWN` / `LOW_FUEL`), `current_order` | `QoS_SAFETY_CRITICAL` | **`ControlAck(corr_seq)`** from neighbors +<br>• If follower failed: Leader sends updated **`PlatoonInfo`**<br>• If Leader failed: Truck 2 broadcasts **`NewLeaderAnnounce`** within **`50 ms`** (`REQ-43`) | Failing truck pulls out safely regardless of `ACK`; trailing truck closes gap safely via radar. If Leader crashed silently (no `FailureAlert`), Truck 2 promotes itself using cached `PlatoonDataStorage` and broadcasts `NewLeaderAnnounce`. |
| **UC8**<br>Leave platoon | **`LeaveRequest`** | Leaving Truck → Leader & Direct Neighbors<br>*(Driver initiates planned exit)* | `leaving_truck_id`, `role`, `exit_reason` (`DESTINATION` / `DRIVER_EXIT`) | `QoS_CONTROL_STATE` | **`LeaveAck(corr_seq)`** from Leader *(+ **`LeadershipHandover`** to Truck 2 first if the leaving truck is the Leader)*, followed by updated **`PlatoonInfo`** to remaining trucks | Retry every `50 ms` (max 3 tries). If no `LeaveAck`, truck widens gap to Safe Mode distance (`36 m`), signals indicator, and exits safely under driver/radar control. |

> **Why explicit Application `Ack`s alongside DDS `RELIABLE` QoS?**
> DDS RTPS `ACKNACK` confirms that a packet reached the receiver's *network middleware buffer*, whereas an application-level `EmergencyBrakeAck(event_seq)` or `ControlAck(corr_seq)` confirms **end-to-end processing** (e.g., `Brake/Drive Actuator` actually engaged braking in `UC6`, or `PlatoonDataStorage` actually committed the new member list in `UC2`/`UC3`).

---

## 4. Interaction Sequence Diagrams (Message & Return Patterns)

### 4.1 Pattern A — Periodic Fire-and-Forget & `200 ms` Timeout (`UC2` & `UC5`)
```mermaid
sequenceDiagram
    participant T1 as Preceding Truck
    participant T2 as Following Truck (DDS Liveliness Monitor)

    loop Every 50 ms (Normal Mode)
        T1->>T2: TruckStatus(seq=10, gps, speed) [BEST_EFFORT, No ACK]
        T2->>T1: TruckStatus(seq=10, gps, speed) [BEST_EFFORT, No ACK]
    end

    Note over T1,T2: Trucks enter Tunnel — IEEE 802.11p V2V & GPS blocked
    T1--xT2: TruckStatus(seq=11) [Dropped]
    Note right of T2: 100 ms silence -> Link = Suspect (stay Normal, 16 m)
    T1--xT2: TruckStatus(seq=12..14) [Dropped]
    Note right of T2: 200 ms silence -> DDS Liveliness Lost!<br/>Link = Lost -> Switch to Safe Mode (36 m radar gap)

    Note over T1,T2: Exit Tunnel — Signal restored
    T1->>T2: TruckStatus(seq=50, gps, speed)
    Note right of T2: Link = Connected -> Return to Normal Mode (16 m)
```

### 4.2 Pattern B — Request–Response Handshake (`UC1` Join / `UC4` Rejoin)
```mermaid
sequenceDiagram
    participant Rear as Joining Truck / Rear Leader
    participant Front as Front Platoon Leader
    participant Followers as Existing / Rear Followers

    Note over Rear: Pre-check (UC4): Radar <= 24 m & |Radar - GPS| <= 5 m
    Rear->>Front: JoinRequest / RejoinRequest(corr_seq=1, gps, speed, members) [RELIABLE]
    Front->>Front: Verify capacity, speed & safety conditions
    Front-->>Rear: JoinResponse / RejoinResponse(corr_seq=1, APPROVED, order, epoch+1, PlatoonInfo) [RELIABLE]
    Rear->>Rear: Transition role to Follower & store PlatoonInfo
    opt Rear truck had trailing followers (UC4 Rejoin)
        Rear->>Followers: LeadershipHandover(front_leader_id, epoch+1, merged_member_list)
        Followers-->>Rear: ControlAck(corr_seq)
    end
    Front->>Followers: PlatoonInfo(epoch+1, merged_member_list, route) [TRANSIENT_LOCAL]
    Followers-->>Front: ControlAck(corr_seq)
```

### 4.3 Pattern C — Hop-by-Hop Emergency Relay with End-to-End `ACK` (`UC6`)
```mermaid
sequenceDiagram
    participant T1 as Truck 1 (Leader)
    participant T2 as Truck 2
    participant T3 as Truck 3

    Note over T1: Obstacle detected -> Apply local full brake
    T1->>T2: EmergencyBrake(event_seq=7, target=T2) [QoS_SAFETY_CRITICAL]
    T2->>T2: Apply brake immediately
    T2-->>T1: EmergencyBrakeAck(event_seq=7)
    T2->>T3: EmergencyBrake(event_seq=7, target=T3) [QoS_SAFETY_CRITICAL]
    Note over T2,T3: Suppose first packet to T3 is lost!
    T2--xT3: (Ack not received within 15 ms)
    T2->>T3: EmergencyBrake(event_seq=7, target=T3) [Fast Retransmit]
    T3->>T3: Apply brake (deduplicates event_seq=7 on future retries)
    T3-->>T2: EmergencyBrakeAck(event_seq=7)
```

### 4.4 Pattern D — Autonomous Split & Leader Failure Takeover (`UC3`, `UC7`, `UC8`)
```mermaid
sequenceDiagram
    participant T1 as Truck 1 (Old Leader)
    participant T2 as Truck 2
    participant T3 as Truck 3 (Split / Takeover Point)
    participant T4 as Truck 4

    alt UC3: Traffic Light or Cut-In Split at T3
        Note over T3: Radar gap > 32 m (or |Radar - GPS| > 5 m)<br/>T3 immediately promotes itself to Leader (epoch+1)
        par Notify Trailing Followers
            T3->>T4: NewLeaderAnnounce(leader=T3, epoch+1)
            T4-->>T3: ControlAck
        and Notify Former Leader
            T3->>T1: SplitNotice(removed=[T3, T4])
            T1-->>T3: ControlAck
        end
    else UC7: Leader (T1) Sudden Breakdown
        T1->>T2: FailureAlert(failed=T1, BREAKDOWN) [or 200 ms timeout + pull-out]
        T2-->>T1: ControlAck
        Note over T2: T2 reads cached PlatoonDataStorage<br/>& promotes itself to Leader within 50 ms
        T2->>T3: NewLeaderAnnounce(leader=T2, epoch+1, updated_members)
        T2->>T4: NewLeaderAnnounce(leader=T2, epoch+1, updated_members)
        T3-->>T2: ControlAck
        T4-->>T2: ControlAck
    end
```

---

## 5. Communication Link State Machine (Per Neighbor)

Each truck maintains a DDS liveliness state for its directly preceding and following platoon neighbors:

```mermaid
stateDiagram-v2
    direction LR

    [*] --> Connected : First TruckStatus received

    state "Connected (< 100 ms)" as Connected
    Connected : Normal Mode (~16 m gap)
    Connected : All DDS topics active

    state "Suspect (100 - 199 ms)" as Suspect
    Suspect : Missed 2 TruckStatus cycles
    Suspect : Keep Normal Mode, monitor closely

    state "Lost (>= 200 ms)" as Lost
    Lost : DDS on_liveliness_lost triggered
    Lost : Enter Safe Mode (~36 m radar gap)
    Lost : Disable Join / Rejoin requests

    Connected --> Suspect : 100 ms without TruckStatus
    Suspect --> Connected : TruckStatus received (< 200 ms)
    Suspect --> Lost : 200 ms without TruckStatus
    Lost --> Connected : TruckStatus + GPS restored
```
