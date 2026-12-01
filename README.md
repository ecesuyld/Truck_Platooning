# Communication — Team member 1 (Review Draft)

This contribution covers the platoon's communication requirements and protocols for **ESE Tasks 1–2** and **DPS Task 1**. It follows the repository's README-based task sections and pairs each diagram with a short explanation and supporting tables.

> **Review status:** Draft for team review; nothing has been uploaded. The repository contains no native SysML project or diagram source files, so the diagrams below are Mermaid drafts rather than exports from the team's SysML tool. They should be transferred to that tool if native SysML files or exported images are required. The shared merged parametric diagram also remains pending the other members' constraints.

> **Diagram source:** Each diagram is provided as copyable Mermaid source in a fenced `mermaid` code block. No images have been generated or inserted; the generated images can be added after review.

---

## 1. ESE Task 1 — Communication Requirements

| Requirement | Source |
|---|---|
| **Status exchange:** The system shall exchange each truck's position, speed, and operating state with its directly preceding and following trucks every 50 ms. | Scenario: status exchange |
| **Platoon information:** The system shall make the leader's current route, destination, member list, and position available to every platoon member and retain a local copy on each truck. | Scenario: leader shares platoon information |
| **Emergency braking:** When a truck detects an emergency brake, the system shall apply braking locally and relay the event in order from the leader to each following truck, with an acknowledgement for every hop and retransmission when an acknowledgement is not received. | Scenario: emergency-brake relay |

---

## 2. ESE Task 1 — Block Definition Diagram

```mermaid
classDiagram
    class Truck {
        <<system block>>
    }
    class CommunicationUnit {
        <<block>>
        statusPeriod : 50 ms
        maxLinkRange : 300 m
        suspectTimeout : 100 ms
        lostTimeout : 200 ms
        sendStatus()
        relayEmergencyBrake()
        acknowledge()
    }
    class PlatoonDataStorage {
        <<block>>
        route : Route
        destination : Position
        memberList : TruckID[*]
        leaderPosition : Position
        updatePlatoonInfo()
    }
    Truck *-- CommunicationUnit : owns
    Truck *-- PlatoonDataStorage : owns
    CommunicationUnit --> PlatoonDataStorage : reads / updates
```

`CommunicationUnit` handles wireless transmission, reception, link monitoring, and message protocol behavior. `PlatoonDataStorage` retains the locally available copy of shared platoon information; its contents are refreshed when the leader distributes an update.

---

## 3. ESE Task 1 — Emergency-Brake Relay Sequence

```mermaid
sequenceDiagram
    participant T1 as Truck 1 (Leader)
    participant T2 as Truck 2
    participant T3 as Truck 3
    participant T4 as Truck 4
    T1->>T2: EmergencyBrake(seq)
    T2->>T2: Apply brake
    T2->>T3: EmergencyBrake(seq)
    T3->>T3: Apply brake
    T3->>T4: EmergencyBrake(seq)
    T4->>T4: Apply brake
    T4-->>T3: Ack(seq)
    T3-->>T2: Ack(seq)
    T2-->>T1: Ack(seq)
    Note over T1,T4: Each Ack confirms receipt at that hop. If a hop's Ack is missing, its sender retransmits the same sequence number.
```

The relay is ordered **Truck 1 → Truck 2 → Truck 3 → Truck 4**. Each receiver brakes before forwarding. Sequence numbers let receivers recognize a retransmission and avoid applying or forwarding the same event twice.

---

## 4. ESE Task 1 — Use-Case Diagram

```mermaid
flowchart LR
    Driver[Driver]
    Leader[Leader Truck]
    Follower[Following Truck]
    Environment[Environment<br/>(traffic light, tunnel, other vehicles)]

    subgraph System["Truck Platooning System — Use Cases"]
        UC11([UC-11 Exchange status<br/>50 ms])
        UC12([UC-12 Detect communication loss<br/>200 ms])
        UC13([UC-13 Share platoon info<br/>route, members])
        UC14([UC-14 Relay emergency brake])
        UC21([UC-21 Traffic light separation])
        UC22([UC-22 Detect cut-in])
        UC23([UC-23 Tunnel safe mode])
        UC24([UC-24 Truck failure])
        UC31([UC-31 Measure radar distance])
        UC32([UC-32 Detect gap too large])
        UC33([UC-33 Compare GPS and radar distance])
        UC34([UC-34 Catch up])
        UC41([UC-41 Form platoon])
        UC42([UC-42 Become new leader])
        UC43([UC-43 Rejoin / hand over leadership])
        UC44([UC-44 Leave platoon])
    end

    Leader --- UC11
    Follower --- UC11
    Follower --- UC12
    Leader --- UC13
    Follower --- UC13
    Leader --- UC14
    Follower --- UC14
    Driver --- UC21
    Environment --- UC21
    Environment --- UC22
    Follower --- UC22
    Environment --- UC23
    Follower --- UC23
    Driver --- UC24
    Leader --- UC24
    Follower --- UC24
    Follower --- UC31
    Follower --- UC32
    Follower --- UC33
    Follower --- UC34
    Driver --- UC41
    Leader --- UC41
    Follower --- UC41
    Follower --- UC42
    Driver --- UC43
    Leader --- UC43
    Follower --- UC43
    Driver --- UC44
```

The four external actors are **Driver**, **Leader Truck**, **Following Truck**, and **Environment**. The diagram includes all communication use cases (UC-11–UC-14) and the remaining scenario use cases (UC-21–UC-24, UC-31–UC-34, UC-41–UC-44).

---

## 5. ESE Task 2 — Communication Unit Internal Block Diagram

```mermaid
flowchart LR
    subgraph CU["CommunicationUnit «block»"]
        TX["Transmitter «block»"]
        RX["Receiver «block»"]
        LM["Link Monitor «block»"]
        TX -->|"outgoing messages"| RADIO(("Wireless link"))
        RADIO -->|"incoming messages"| RX
        RX -->|"response timing / link status"| LM
        LM -->|"connected / suspect / lost"| TX
        LM -->|"connected / suspect / lost"| RX
    end
```

`Transmitter`, `Receiver`, and `LinkMonitor` are the three internal blocks. The link monitor observes response timing and exposes link state to the sending and receiving functions. The protocol uses the scenario's 300 m maximum communication range.

---

## 6. ESE Task 2 — Communication-Link State Machine

```mermaid
stateDiagram-v2
    [*] --> Connected
    Connected --> Suspect: no response for 100 ms total
    Suspect --> Connected: response received
    Suspect --> Lost: no response for 200 ms total
    Lost --> Connected: communication restored
```

`Suspect` begins after 100 ms without a response; `Lost` begins at 200 ms, when the truck enters safe mode. The same link-state model is used in the DPS protocol below.

---

## 7. ESE Task 2 — Communication Constraints

| Constraint | Value / rule |
|---|---|
| Status period | `T_status = 50 ms` |
| Suspect threshold | `T_suspect = 100 ms` without a response |
| Lost threshold | `T_lost = 200 ms` without a response |
| Maximum communication range | `R_link ≤ 300 m` |

```mermaid
flowchart LR
    subgraph Parameters["Communication parameters"]
        Tstatus["T_status = 50 ms"]
        Tsuspect["T_suspect = 100 ms"]
        Tlost["T_lost = 200 ms"]
        Range["R_link ≤ 300 m"]
    end
    Tstatus --> StatusRule["Send status every T_status"]
    Tsuspect --> SuspectRule["No response ≥ T_suspect → Suspect"]
    Tlost --> LostRule["No response ≥ T_lost → Lost / safe mode"]
    Range --> LinkRule["Link accepted only within R_link"]
```

This is the **Communication contribution** to the team parametric model, not the merged team diagram: no other members' constraints or merged parametric artifact are present in the repository. The thresholds are consistent with the emergency-brake sequence: the sequence describes message ordering, braking, and per-hop acknowledgements; this constraint model describes the timing and range within which links are monitored. A lost link may prevent a relay hop from completing, so the sender retries when possible and the receiving truck's Lost-state behavior remains safe.

---

## 8. DPS Task 1 — Message Inventory

| Message | Sender → receiver | Condition / timing | Content |
|---|---|---|---|
| `Status` | Each truck → directly preceding and following trucks | Every 50 ms | Sender ID, sequence number, position, speed, operating state |
| `PlatoonInfo` | Leader → all platoon members | On platoon formation or when shared information changes; no periodic interval is specified | Route, destination, member list, leader position, sequence number |
| `NewLeader` | New leader → following members | After a leadership change or platoon split | New leader ID, updated member list, sequence number |
| `JoinRequest` / `JoinAck` | Joining truck → leader / leader → joining truck | When a truck requests to join and the leader responds | Truck ID, request/acceptance status, platoon ID, sequence number |
| `EmergencyBrake` / `Ack` | One truck → next following truck / receiver → sender | Immediate hop-by-hop relay; retry if that hop's Ack is missing | Event ID/sequence number; Ack identifies the acknowledged sequence |
| `Leave` / `Fault` | Affected truck → leader and following truck | Before deceleration and departure, or when a fault is detected | Truck ID, leave/fault reason, sequence number |
| `Disconnected` | Truck detecting loss → leader or other reachable adjacent member | When a monitored link reaches Lost at 200 ms; do not send over the failed link | Affected peer/link, Lost state, sequence number |

The scenario specifies status timing and link thresholds but does not specify refresh periods or retry intervals for the other messages; those are intentionally left event-driven or unspecified here.

---

## 9. DPS Task 1 — Protocol Rules and Data Ownership

1. Send `Status` every **50 ms** to directly adjacent platoon trucks.
2. Mark a link **Suspect** after **100 ms** without a response and **Lost** after **200 ms**; enter safe mode on Lost. Communication is limited to **300 m**.
3. Include a monotonically increasing sequence number in each sender's messages. Track the last accepted sequence per sender/message stream; reject duplicate or older messages. A duplicate `EmergencyBrake` may be acknowledged again but must not be applied or relayed again.
4. Relay `EmergencyBrake` to the next following truck only after braking locally. Acknowledge every received hop and resend the same sequence number if its acknowledgement is missing.
5. Keep locally measured **radar distance**, **own commands**, and **own operating mode** on the truck that produced them. Exchange status fields (position, speed, state) and leader-owned platoon information (route, destination, member list, leader position) as needed by the protocol.
6. Store a local copy of the shared route, destination, and member list on every truck; update that copy when valid `PlatoonInfo` or `NewLeader` information arrives.

The Connected → Suspect → Lost → Connected state machine above is reused for this protocol; link state is monitored per communication link rather than assumed to be a single platoon-wide condition.
