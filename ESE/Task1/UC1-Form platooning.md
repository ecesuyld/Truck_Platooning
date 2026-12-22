# Truck Platooning – Analysis Model (ESE Task 1)

## 1. System Boundary

- **System:** platooning control software on each truck. All 4 trucks run the same software.
- **Principle:**
  - Causes and measurements are outside the system (environment actors, e.g. other trucks: external actors that we do not design).
  - Decisions and reactions are inside (the part we develop as software).

## 2. Requirements

| ID | Requirement | Use Case |
|---|---|---|
| REQ-01 | Each truck shall send a StatusMessage (ID, seq, timestamp, position, speed, state, leader ID) to its neighbouring trucks every 50 ms. | UC2 |
| REQ-02 | A truck shall mark the link as Suspect after 100 ms and as Lost after 200 ms without a received message. | UC5 |
| REQ-03 | In normal mode, a following truck shall keep a radar-measured gap of 5 m + 0.5 s × speed (≈16 m at 80 km/h). | UC2 |
| REQ-04 | When the link is Lost while the preceding truck is still detected by radar, the truck shall enter safe mode: widen the gap to 5 m + 1.4 s × speed (≈36 m), reduce speed, and keep the current leader. | UC5 |
| REQ-05 | If the radar gap to the preceding truck exceeds 2 × the target gap of the current mode (32 m normal, 72 m safe), the truck shall become a new leader. | UC3 |
| REQ-06 | A new leader shall immediately send NewLeader to the trucks behind it, and the former leader shall remove the separated trucks from its member list. | UC3 |
| REQ-07 | If the radar distance and the GPS distance to the preceding truck differ by more than 5 m, the truck shall treat the vehicle ahead as a cut-in vehicle, widen the gap, and split from the platoon. | UC3 |
| REQ-08 | A rear leader shall send JoinRequest only if the gap is ≤ 1.5 × the target gap (24 m), the preceding truck is detected by radar, and radar and GPS distances differ by ≤ 5 m. On JoinAck, it shall become a follower. | UC4 |
| REQ-09 | On receiving EmergencyBrake, a truck shall brake first, then forward the message to the truck behind and reply with Ack. It shall resend the message if no Ack is received. | UC6 |
| REQ-10 | Each truck shall store a copy of the route, destination and member list received from the leader, so that any truck can take over as leader. | UC2, UC7 |
| REQ-11 | The lead truck shall form a platoon when its driver initiates platoon formation. | UC1 |
| REQ-12 | The lead truck shall make the formed platoon open for other trucks to join. | UC1 |
| REQ-13 | The lead truck shall accept or decline each join request received while the platoon is open. | UC1 |
| REQ-14 | When the platoon has four members, including the lead truck, the lead truck shall close it to further join requests. | UC1 |

## 3. Use Case
### Actors

| Actor | Meaning |
|---|---|
| Driver | Initiates platoon formation on the lead truck or asks their truck to join an open platoon |
| Lead Truck | Forms and leads the platoon; receives and decides join requests |
| Joining Truck | Other truck that requests to join an open platoon |

### Use case table

| # | Use Case | Scenario Ref. | Actor | Included Behavior | Team UC |
|---|---|---|---|---|---|
| UC1 | Form platoon | 8-1 | Driver, Joining Truck | Form platoon → open it for joining → receive JoinRequest → accept or decline → assign order if accepted | UC-41 |

## 4. UC1 Form Platoon

**Owner:** Team member 1

### 4.1 Overview

- **Triggers:** the lead truck's driver initiates platoon formation; another truck's driver requests to join an open platoon.
- **Actors:** Driver, Lead Truck, Joining Truck.
- **Related requirements:** REQ-11, REQ-12, REQ-13, REQ-14.
- **Main flow:** the lead truck's driver initiates platoon formation → lead truck creates the platoon and opens it to join requests → joining truck sends `JoinRequest` → lead truck accepts → lead truck assigns the joining truck's order, updates the member list and count, and sends `JoinResponse` (`APPROVED`) and updated `PlatoonInfo` → when the count reaches four, the lead truck closes the platoon to new members.

### 4.2 Block Definition Diagram

- **System:** Truck
- **Internal blocks:** PlatoonManager, CommunicationUnit, PlatoonDataStorage
- **External actors:** Driver, JoiningTruck

```mermaid
classDiagram
    class Truck {
        <<system>>
    }
    class PlatoonManager {
        <<manager>>
        formAndOpen()
        handleJoinRequest()
        checkCapacity()
        closeToJoin()
    }
    class CommunicationUnit {
        <<communication>>
        sendInfo()
        receiveRequest()
        sendAck()
    }
    class PlatoonDataStorage {
        <<storage>>
        platoonID
        leaderID
        memberList
        memberCount
        maxMembers
        joinStatus
        order
    }
    class Driver {
        <<actor>>
    }
    class JoiningTruck {
        <<actor>>
    }

    Truck *-- PlatoonManager
    Truck *-- CommunicationUnit
    Truck *-- PlatoonDataStorage
    PlatoonManager --> PlatoonDataStorage : creates / updates
    PlatoonManager --> CommunicationUnit : requests messages
    Driver --> PlatoonManager : formation initiation
    CommunicationUnit --> JoiningTruck : PlatoonInfo / JoinResponse
    JoiningTruck --> CommunicationUnit : JoinRequest
```

`PlatoonDataStorage` keeps a maximum of four members; `memberCount` includes the lead truck, and `joinStatus` is `Open` or `Closed`.

### 4.3 Activity Diagram

- **Partitions:** Lead Truck, Joining Truck, Driver.
- **Driver:** the lead truck's driver initiates the platoon (REQ-11); the joining truck's driver decides to join.
- **Lead Truck:** initialize platoon (count = 1) → broadcast platoon → receive `JoinRequest` → check capacity → lead decides → accept, assign the order, increment the count and send `JoinResponse` (`APPROVED`) with `PlatoonInfo`, or send `JoinResponse` (`REJECTED`) with the reason (platoon full or leader decision) → broadcast again while count < 4. When count = 4: end broadcast, then at the same time (fork) continue with UC2 (Drive in platoon) and keep listening, so that later requests are declined as full.
- **Joining Truck:** receives the broadcast and the driver's request, sends the join request, then either stores a local copy of the platoon information (joined) or receives the decline with its reason (declined).
- **Notation:** solid arrows = control flow; dashed arrows = signals / messages; black circle = initial node; double circle = final node; black bar = fork; circle with ✕ = flow final (only that flow ends, listening continues).
- **Message names** follow the [DPS Task 1 protocol](../../DPS/Task1/communication_protocol_spec.md).

```mermaid
flowchart TD
    subgraph LEAD["Lead Truck"]
        direction TB
        L0((" "))
        Init["Initialize platoon format"]
        Count["Initialize count = 1"]
        Broadcast["Broadcast platoon"]
        RxJoin["Receive JoinRequest"]
        Cap{"Count < 4?"}
        LeadOK{"Lead accepts?"}
        Decline["Decline request and<br/>send JoinResponse<br/>with reason"]
        Accept["Accept request and<br/>assign order"]
        Inc["Increment count<br/>(count = count + 1)"]
        SendInfo["Send JoinResponse with order<br/>and PlatoonInfo (route,<br/>destination, member list, ID)"]
        Merge{" "}
        More{"Is count < 4?"}
        EndB["End broadcast"]
        UC2["Transition to UC2:<br/>Drive in platoon"]
        Fork[" "]
        LEnd(("✕"))
    end

    subgraph JOIN["Joining Truck"]
        direction TB
        J0((" "))
        SendJoin["Receive broadcast and<br/>send JoinRequest"]
        RxInfo["Receive order<br/>and PlatoonInfo"]
        Store["Store local copy of route,<br/>destination and member list"]
        Joined((("Joined")))
        RxDecline["Receive rejection<br/>with reason"]
        Declined((("Declined")))
    end

    subgraph DRV["Driver"]
        direction TB
        DL((" "))
        Initiate["Lead driver:<br/>initiate platoon formation"]
        D0((" "))
        Decide["Joining driver:<br/>decide to join platoon"]
    end

    %% Control flow
    L0 --> Init --> Count --> Broadcast --> Merge --> RxJoin --> Cap
    Cap -- "No" --> Decline --> Merge
    Cap -- "Yes" --> LeadOK
    LeadOK -- "No" --> Decline
    LeadOK -- "Yes" --> Accept --> Inc --> SendInfo --> More
    More -- "Yes" --> Broadcast
    More -- "No" --> EndB --> Fork
    Fork --> UC2 --> LEnd
    Fork -- "keep listening" --> Merge
    J0 --> SendJoin
    RxInfo --> Store --> Joined
    RxDecline --> Declined
    DL --> Initiate
    D0 --> Decide

    %% Signals / messages
    Initiate -. "Formation request" .-> Init
    Decide -. "Driver request to join" .-> SendJoin
    SendJoin -. "JoinRequest" .-> RxJoin
    SendInfo -. "JoinResponse: APPROVED" .-> RxInfo
    Decline -. "JoinResponse: REJECTED" ...-> RxDecline

    classDef initial fill:#1f3f5b,stroke:#1f3f5b
    classDef bar fill:#000,stroke:#000,color:#000
    class L0,J0,DL,D0 initial
    class Fork bar
```

### 4.4 Sequence Diagram

- **Lifelines:** Lead Truck Driver, Lead Truck, Joining Truck Driver, Joining Truck.
- **Fragments:** `loop` for requests even after closure; `alt` for capacity and the lead's decision.

```mermaid
sequenceDiagram
    participant LD as Lead driver
    participant T1 as Lead truck
    participant JD as Join driver
    participant T2 as Joining truck

    LD->>T1: Initiate formation
    T1->>T1: Create platoon
    T1->>T1: Set count 1 of max 4
    T1->>T1: Set status Open
    T1-->>T2: PlatoonInfo: Open

    loop Each request even after closure
        JD->>T2: Request to join
        T2->>T1: JoinRequest: truck ID / seq
        alt Closed or count = 4
            T1-->>T2: JoinResponse: REJECTED / platoon full
        else Open and count < 4
            alt Lead accepts request
                T1->>T1: Assign order
                T1->>T1: Add member
                T1->>T1: Increment count
                alt Count = 4
                    T1->>T1: Set status Closed
                    T1-->>T2: JoinResponse: APPROVED / order
                    T1-->>T2: PlatoonInfo: Closed
                else Count < 4
                    T1-->>T2: JoinResponse: APPROVED / order
                    T1-->>T2: PlatoonInfo: Open
                end
            else Lead declines request
                T1-->>T2: JoinResponse: REJECTED / leader decision
            end
        end
    end
```

### 4.5 Design Decisions

| Decision | Reason |
|---|---|
| The lead truck creates the platoon and is its initial leader. | This follows REQ-11. |
| The platoon is marked open and its availability is announced using `PlatoonInfo`. | Other trucks need to know which leader and platoon to address with a `JoinRequest`. |
| The lead truck's response carries an accepted or declined result; an accepted response includes the assigned order. | This makes the decision and the next step explicit in the join exchange. |
| The maximum platoon size is four trucks total, including the lead truck. | This is the confirmed system capacity, so at most three other trucks can join. |
| When member count reaches four, the lead truck sets join status to Closed and rejects later join requests as full. | Closed means no new members are admitted; the existing four-truck platoon continues operating. |
| An accepted truck is appended after the current last member. | Scenario 8-1 requires an assigned order but does not state the ordering policy; appending at the end is a simple draft assumption. |
| A request declined by the lead while the platoon is open does not change the member list or count, and the platoon remains open. | The scenario does not specify decline behavior; this draft assumes other trucks may still request to join. |
| Detailed admission criteria are not modeled. | The UC1 scenario and requirements do not specify criteria beyond leader approval and capacity. |
