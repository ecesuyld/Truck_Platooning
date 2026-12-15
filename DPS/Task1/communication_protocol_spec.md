# DPS Task 1 — Distributed Communication Protocol Specification (DDS)

---

## 1. Selected Communication Protocol Stack

We select **DDS (Data Distribution Service)** as the **single unified distributed communication protocol** across the entire Truck Platooning system.

---


## 2. Common Message Header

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

| Use Case | DDS Topic / Message Sent | Sender → Receiver & Trigger | Payload Fields *(+ Common Header)* | Expected in Return *(Response / ACK)* | If Nothing Is Received in Return *(Timeout / Fault Rule)* |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **UC1**<br>Form platoon | **`JoinRequest`** | Joining Truck → Front Leader<br>*(Driver initiates join within `300 m`)* | `gps_pos`, `speed`, `truck_length`, `capabilities` | **`JoinResponse`** *(correlated via `corr_seq`)*:<br>• If approved: `APPROVED`, `assigned_order`, `platoon_id`, `epoch`, `PlatoonInfo`<br>• If denied: `REJECTED`, `reason` | Retry every `100 ms` (max 3 tries). If no reply, **abort join** and remain a standalone truck (safe `36 m+` gap). |
| **UC2 & UC5**<br>Drive in platoon & Safe mode | **`TruckStatus`** | Every Truck → Preceding & Following Neighbors<br>*(Periodic every `50 ms`)* | `gps_pos`, `speed`, `accel`, `operating_mode` (`NORMAL`/`SAFE`), `role`, `order_index` | **Nothing (`No ACK`)**.<br>*(Fire-and-forget; neighbors independently publish their own `50 ms` `TruckStatus`.)* | • No incoming `TruckStatus` for **`100 ms`** → link marked **`Suspect`**.<br>• No `TruckStatus` for **`200 ms`** → triggers **`Lost` → Safe Mode** (`36 m` radar gap, reduced speed). |
| **UC2**<br>Share platoon info | **`PlatoonInfo`** | Leader → `ALL` Platoon Followers<br>*(Sent on formation, route change, or membership update)* | `leader_id`, `leader_pos`, `route`, `destination`, `member_list[]` | **`ControlAck(corr_seq)`** from each active follower in `member_list` *(confirming `PlatoonDataStorage` updated)* | Retransmit up to 3 times (`50 ms` interval). If a follower stays unreachable `≥ 200 ms`, handle as communication loss / member separation. |
| **UC3**<br>Split platoon | 1. **`NewLeaderAnnounce`**<br>2. **`SplitNotice`** | 1. Split Truck → Trailing Trucks<br>2. Split Truck → Former Front Leader<br>*(Radar gap `> 32 m` Normal / `> 72 m` Safe, or cut-in `\|radar − GPS\| > 5 m`)* | 1. `new_leader_id`, `new_platoon_id`, `new_epoch`, `rear_member_list[]`<br>2. `split_from_truck_id`, `removed_members[]`, `reason` (`GAP` / `CUT_IN`) | 1. **`ControlAck(corr_seq)`** from trailing trucks *(they update `leader_id`)*<br>2. **`ControlAck(corr_seq)`** from former leader *(removes split trucks from list)* | **Non-blocking:** Split truck **becomes Leader immediately** without waiting for permission (`REQ-41`). Retries notifications (`50 ms` × 3); if out of range, old leader also drops silent members via timeout. |
| **UC4**<br>Rejoin platoon | 1. **`RejoinRequest`**<br>2. **`LeadershipHandover`** | 1. Rear Leader → Front Leader *(when radar `≤ 24 m`, target visible, `\|radar − GPS\| ≤ 5 m`)*<br>2. Rear Leader → Its Trailing Followers *(after approval)* | 1. `rear_leader_id`, `rear_member_list[]`, `gps_pos`, `radar_gap`<br>2. `merged_platoon_id`, `front_leader_id`, `new_epoch`, `merged_member_list[]` | 1. Expects **`RejoinResponse(APPROVED, merged_member_list, new_epoch)`** from Front Leader<br>2. Expects **`ControlAck(corr_seq)`** from trailing trucks + final **`HandoverAck`** to Front Leader | If `RejoinResponse` times out (`150 ms`) or returns `REJECTED`, **cancel rejoin** and continue leading the rear platoon independently. |
| **UC6**<br>Emergency brake | **`EmergencyBrake`** | Truck $i$ → Truck $i+1$ *(ordered hop-by-hop: `T1 → T2 → T3 → T4`)* | `origin_truck_id`, `hop_sender_id`, `target_id = Truck(i+1)`, `event_seq`, `decel_rate` | **`EmergencyBrakeAck(event_seq)`** from Truck $i+1$ **after** Truck $i+1$ triggers its local brake actuator | Fast retransmit every **`15 ms`** with the **same `event_seq`** until `EmergencyBrakeAck(event_seq)` arrives (or link declared dead while radar fallback protects following trucks). Receiver deduplicates via `event_seq`. |
| **UC7**<br>Handle truck failure | **`FailureAlert`** *(or `200 ms` Leader Timeout)* | Failing Truck → Leader & Neighbors *(low fuel / fault)*; or Truck 2 detects Leader silence `≥ 200 ms` + deceleration/pull-out | `failed_truck_id`, `fault_type` (`BREAKDOWN` / `LOW_FUEL`), `current_order` | **`ControlAck(corr_seq)`** from neighbors +<br>• If follower failed: Leader sends updated **`PlatoonInfo`**<br>• If Leader failed: Truck 2 broadcasts **`NewLeaderAnnounce`** within **`50 ms`** (`REQ-43`) | Failing truck pulls out safely regardless of `ACK`; trailing truck closes gap safely via radar. If Leader crashed silently (no `FailureAlert`), Truck 2 promotes itself using cached `PlatoonDataStorage` and broadcasts `NewLeaderAnnounce`. |
| **UC8**<br>Leave platoon | **`LeaveRequest`** | Leaving Truck → Leader & Direct Neighbors<br>*(Driver initiates planned exit)* | `leaving_truck_id`, `role`, `exit_reason` (`DESTINATION` / `DRIVER_EXIT`) | **`LeaveAck(corr_seq)`** from Leader *(+ **`LeadershipHandover`** to Truck 2 first if the leaving truck is the Leader)*, followed by updated **`PlatoonInfo`** to remaining trucks | Retry every `50 ms` (max 3 tries). If no `LeaveAck`, truck widens gap to Safe Mode distance (`36 m`), signals indicator, and exits safely under driver/radar control. |

---
## 4. Interaction Sequence Diagram — Request–Response Handshake (`UC1` Join / `UC4` Rejoin)

```mermaid
sequenceDiagram
    participant Rear as Joining Truck / Rear Leader
    participant Front as Front Platoon Leader
    participant Followers as Platoon Followers

    Note over Rear: Pre-check (UC4): Radar <= 24 m & |Radar - GPS| <= 5 m
    Rear->>Front: JoinRequest / RejoinRequest(corr_seq=1, gps, speed, members)
    Front->>Front: Verify capacity, speed & safety conditions
    Front-->>Rear: JoinResponse / RejoinResponse(corr_seq=1, APPROVED, order, epoch+1, PlatoonInfo)
    Rear->>Rear: Transition role to Follower & store PlatoonInfo
    Front->>Followers: PlatoonInfo(epoch+1, merged_member_list, route)
    Followers-->>Front: ControlAck(corr_seq)
```

