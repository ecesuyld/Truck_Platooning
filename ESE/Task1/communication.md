# ESE Task 1 — Communication

Analysis-model contribution for the platoon's wireless communication (issue #11).
Scope: communication requirements, communication blocks, emergency-brake relay sequence, and the system use-case diagram.

---

## 1. Communication Requirements

| ID | Title | Requirement Description | Related Use Cases |
| :--- | :--- | :--- | :--- |
| **REQ-COM-01** | **Status Exchange** | The system **shall** exchange each truck's position, speed, and operating state with its directly preceding and following trucks every `50 ms`. | `UC-11` |
| **REQ-COM-02** | **Platoon Information Sharing** | The system **shall** make the leader's current route, destination, member list, and position available to every platoon member and retain a local copy on each truck. | `UC-13` |
| **REQ-COM-03** | **Emergency-Brake Relay** | When an emergency brake is triggered, the system **shall** apply braking locally and relay the event in order from the leader to each following truck, with an acknowledgement for every hop and retransmission when an acknowledgement is not received. | `UC-14` |

---

## 2. Block Definitions

### Block Definition Diagram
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

### 2.1 `CommunicationUnit`
* **Purpose:** Handles wireless (V2V) transmission and reception, link monitoring, and the message protocol of one truck.
* **Inputs:** Incoming V2V messages (status, platoon information, emergency brake, acknowledgements).
* **Outputs:** Outgoing V2V messages; link status (`Connected` / `Suspect` / `Lost`) and received emergency-brake alerts to the truck's control functions.
* **Key Parameters:** Status period = `50 ms`; Suspect after `100 ms` without response; Lost after `200 ms` without response; communication range = `300 m`.

### 2.2 `PlatoonDataStorage`
* **Purpose:** Keeps the truck's local copy of the platoon information shared by the leader, so that any truck that becomes leader immediately knows the route.
* **Inputs:** Platoon information received through the `CommunicationUnit`.
* **Outputs:** Route, destination, member list, and leader position for the truck's other functions.
* **Key Parameters:** Contents are replaced whenever the leader distributes an update.

---

## 3. Sequence Diagram: Emergency-Brake Relay

```mermaid
sequenceDiagram
    participant T1 as Truck 1 (Leader)
    participant T2 as Truck 2
    participant T3 as Truck 3
    participant T4 as Truck 4
    T1->>T2: EmergencyBrake(seq)
    T2->>T2: Apply brake
    T2-->>T1: Ack(seq)
    T2->>T3: EmergencyBrake(seq)
    T3->>T3: Apply brake
    T3-->>T2: Ack(seq)
    T3->>T4: EmergencyBrake(seq)
    T4->>T4: Apply brake
    T4-->>T3: Ack(seq)
    Note over T1,T4: If a hop's Ack is missing, its sender retransmits the same sequence number.
```

The relay is ordered **Truck 1 → Truck 2 → Truck 3 → Truck 4**. Each receiver brakes first, acknowledges the hop, and then forwards the alert. The sequence number lets a receiver recognise a retransmission and avoid braking or forwarding the same event twice.

---

## 4. Use-Case Diagram

```mermaid
flowchart LR
    Driver["Driver"]
    Leader["Leader Truck"]
    Follower["Following Truck"]
    Environment["Environment<br/>(traffic light, tunnel, other vehicles)"]

    subgraph System["Truck Platooning System"]
        UC11(["UC-11 Exchange status (50 ms)"])
        UC12(["UC-12 Detect communication loss (200 ms)"])
        UC13(["UC-13 Share platoon info (route, members)"])
        UC14(["UC-14 Relay emergency brake"])
        UC21(["UC-21 Handle traffic light separation"])
        UC22(["UC-22 Handle cut-in vehicle"])
        UC23(["UC-23 Drive through tunnel (safe mode)"])
        UC24(["UC-24 Handle truck failure"])
        UC31(["UC-31 Keep distance with radar"])
        UC32(["UC-32 Detect gap too large"])
        UC33(["UC-33 Compare GPS distance with radar"])
        UC34(["UC-34 Catch up within speed limit"])
        UC41(["UC-41 Form platoon"])
        UC42(["UC-42 Become new leader"])
        UC43(["UC-43 Rejoin and hand over leadership"])
        UC44(["UC-44 Leave platoon"])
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

Actors: **Driver**, **Leader Truck**, **Following Truck**, and **Environment** (traffic light, tunnel, other vehicles). The diagram includes the scenario's full use-case list: communication (UC-11 – UC-14), disturbance (UC-21 – UC-24), distance (UC-31 – UC-34), and leader change (UC-41 – UC-44).
