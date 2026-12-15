# Truck Platooning – Analysis Model (ESE Task 1)

## 1. System Boundary

- **System:** platooning control software on each truck. All 4 trucks run the same software.
- **Principle:**
  - Causes and measurements are outside the system (environment actors, e.g. radar, GPS, traffic light, tunnel, cut-in vehicle: external factors that we do not design).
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
| REQ-15 | When a truck's driver initiates leaving the platoon at the destination, the truck shall notify the leader and trailing trucks, decelerate, and exit the platoon. | UC8 |
| REQ-16 | When a truck leaves the platoon, trailing trucks shall close the gap and the leader shall update the member list. | UC8 |
| REQ-17 | If the leaving truck is the lead truck, it shall transfer leadership to the next truck in the platoon before or upon exiting. | UC8 |

## 3. Use Case
### Actors

| Actor | Meaning |
| --- | --- |
| Driver | Initiates leaving the platoon |
| Lead Truck | Receives the leave notification, updates the member list, and transfers leadership if it is the truck leaving |
| Trailing Truck | Receives the leave notification, closes the gap (or assumes leadership if the lead truck leaves) |

### Use case table

| # | Use Case | Scenario Ref. | Actor | Included Behavior | Team UC |
|---|---|---|---|---|---|
| UC1 | Form platoon | 8-1 | Driver | Send join request → Leader approves → Assign order | UC-41 |
| UC2 | Drive in platoon | 1, 2, 3 | Other Truck | Exchange status (50 ms), Share platoon info, Keep distance with radar | UC-11, 13, 31 |
| UC3 | Split platoon | 4-1, 5 | Environment (traffic light, cut-in vehicle), Other Truck | Detect gap too large, Become new leader | UC-21, 22, 32, 42 |
| UC4 | Rejoin platoon | 6-1 – 6-4 | Other Truck | Compare GPS distance with radar, Catch up within speed limit, Hand over leadership | UC-33, 34, 43 |
| UC5 | Drive in safe mode | 4-2, 7-3 | Environment (tunnel) | Detect communication loss (200 ms), Widen gap to 36 m | UC-12, 23 |
| UC6 | Emergency brake | 7-1 | Environment (accident, obstacle) | Relay emergency brake, Receive Ack | UC-14 |
| UC7 | Handle truck failure | 7-2 | Other Truck | Leave platoon, Close gap, Become new leader (if leader fails) | UC-24 |
| UC8 | Leave platoon | 8-2 | Driver | Notify leave, Update member list | UC-44 |

## 4. UC8 Leave Platoon

**Owner:** Elizabeth

### 4.1 Overview

* **Triggers:** the truck's driver initiates leaving the platoon.
* **Actors:** Driver, Lead Truck, Trailing Truck.
* **Related requirements:** REQ-15, REQ-16, REQ-17.
* **Main flow:** the truck's driver initiates leaving the platoon → leaving truck notifies the lead truck and warns trailing trucks → if the leaving truck is the lead truck, leadership is transferred to the next truck in the platoon → leaving truck decelerates and exits the platoon → lead truck updates the member list while trailing trucks close the gap.
