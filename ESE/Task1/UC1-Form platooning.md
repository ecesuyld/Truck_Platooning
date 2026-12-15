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
- **Main flow:** the lead truck's driver initiates platoon formation → lead truck creates the platoon and opens it to join requests → joining truck sends `JoinRequest` → lead truck accepts → lead truck assigns the joining truck's order, updates the member list and count, and sends `JoinAck` and updated `PlatoonInfo` → when the count reaches four, the lead truck closes the platoon to new members.
- **Alternative flows:** the lead truck declines a request while the platoon is open → it sends `JoinAck` with a declined result; the truck is not added. A request received when the platoon is closed/full → the lead truck sends `JoinAck` with a full/closed result.

### 4.2 Block Definition Diagram

- **System:** Truck
- **Internal blocks:** PlatoonManager, CommunicationUnit, PlatoonDataStorage
- **External actors:** Driver, JoiningTruck

```mermaid
classDiagram
    class Truck {
        <<system block>>
    }
    class PlatoonManager {
        <<block>>
        formPlatoon()
        openForJoining()
        decideJoinRequest()
        checkCapacity()
        assignOrder()
        updateMemberList()
        closeForJoining()
    }
    class CommunicationUnit {
        <<block>>
        sendPlatoonInfo()
        receiveJoinRequest()
        sendJoinAck()
    }
    class PlatoonDataStorage {
        <<block>>
        platoonID
        leaderID
        memberList
        memberCount
        maxMembers = 4
        joinStatus : {Open, Closed}
        order
    }
    class Driver {
        <<external actor>>
    }
    class JoiningTruck {
        <<external actor>>
    }

    Truck *-- PlatoonManager
    Truck *-- CommunicationUnit
    Truck *-- PlatoonDataStorage
    PlatoonManager --> PlatoonDataStorage : creates / updates
    PlatoonManager --> CommunicationUnit : requests messages
    Driver --> PlatoonManager : formation initiation
    CommunicationUnit --> JoiningTruck : PlatoonInfo / JoinAck
    JoiningTruck --> CommunicationUnit : JoinRequest
```

### 4.3 Activity Diagram

- **Flow:** initiate formation → form platoon with the lead as member one → open joining → announce availability → receive JoinRequest → check capacity/status → decline if full/closed or decide whether to accept → on acceptance assign order and update member list/count → if count reaches four, close joining; otherwise remain open.
- A request declined by the lead while open leaves the member count unchanged and the platoon open. A full/closed request is declined with a full/closed result.
- **Closed** means no new members can join; the existing platoon continues operating.

```mermaid
flowchart TD
    Start((Start))
    FormReq["Lead truck's driver initiates platoon formation"]
    Form["Lead truck forms platoon"]
    Initialize["Initialize memberCount = 1 (lead); maxMembers = 4"]
    Open["Set platoon status to open for joining"]
    Announce["Broadcast PlatoonInfo with open status"]
    Wait["Wait for JoinRequest"]
    Request["Receive JoinRequest"]
    Capacity{"memberCount = 4 or joinStatus = Closed?"}
    Full["Send JoinAck: declined, reason = PlatoonFull"]
    Decide{"Lead accepts request?"}
    Decline["Send JoinAck: declined, reason = LeaderDeclined"]
    Assign["Assign order to joining truck"]
    Update["Add truck to member list; increment memberCount"]
    AcceptClosed["Send JoinAck: accepted with assigned order"]
    AcceptOpen["Send JoinAck: accepted with assigned order"]
    AtCapacity{"memberCount = 4?"}
    Close["Set joinStatus = Closed"]
    InfoClosed["Broadcast PlatoonInfo: Closed, 4 members"]
    InfoOpen["Broadcast updated PlatoonInfo: Open"]
    Start --> FormReq --> Form --> Initialize --> Open --> Announce --> Wait
    Wait --> Request --> Capacity
    Capacity -- Yes --> Full --> Wait
    Capacity -- No --> Decide
    Decide -- No --> Decline --> Wait
    Decide -- Yes --> Assign --> Update --> AtCapacity
    AtCapacity -- Yes --> Close --> AcceptClosed --> InfoClosed --> Wait
    AtCapacity -- No --> AcceptOpen --> InfoOpen --> Wait
```

### 4.4 Sequence Diagram

- **Lifelines:** Lead Truck Driver, Lead Truck, Joining Truck Driver, Joining Truck.
- **Fragments:** `loop` for join requests while the platoon is open; `alt` for acceptance or decline.

```mermaid
sequenceDiagram
    actor LeadDriver as Lead Truck Driver
    actor JoiningDriver as Joining Truck Driver
    participant T1 as Lead Truck
    participant T2 as Joining Truck

    LeadDriver->>T1: InitiateFormation
    T1->>T1: Create platoon; initialize member list with lead (memberCount=1, maxMembers=4)
    T1->>T1: Set joinStatus = Open
    T1-->>T2: PlatoonInfo(platoonID, leaderID, memberList, Open)

    loop For each JoinRequest, including after closure
        JoiningDriver->>T2: RequestToJoin(platoonID)
        T2->>T1: JoinRequest(truckID, seq)
        alt joinStatus = Closed or memberCount = 4
            T1-->>T2: JoinAck(declined, reason=PlatoonFull, seq)
        else joinStatus = Open and memberCount < 4
            alt Lead accepts request
                T1->>T1: Assign order; add member; increment memberCount
                alt memberCount = 4
                    T1->>T1: Set joinStatus = Closed
                    T1-->>T2: JoinAck(accepted, order, seq)
                    T1-->>T2: PlatoonInfo(memberCount=4, joinStatus=Closed)
                else memberCount < 4
                    T1-->>T2: JoinAck(accepted, order, seq)
                    T1-->>T2: PlatoonInfo(memberCount=n, joinStatus=Open)
                end
            else Lead declines request
                T1-->>T2: JoinAck(declined, reason=LeaderDeclined, seq)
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
