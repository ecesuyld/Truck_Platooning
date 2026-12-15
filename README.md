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



## 3. Use Case
### Actors

| Actor | Meaning |
|---|---|
| Driver | Decides to join or leave the platoon |
| Other Truck | Platoon member; exchanges messages via V2V |
| Environment | External factors: traffic light, tunnel, cut-in vehicle, accident/obstacle |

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

## 4. UC3 Split Platoon

**Owner:** Stella

### 4.1 Overview

- **Triggers:** traffic light (gap too large), cut-in vehicle
- **Actors:** Environment (traffic light, cut-in vehicle), Other Truck
- **Related requirements:** REQ-03, REQ-05, REQ-06, REQ-07

### 4.2 Block Definition Diagram

- **System:** Truck
- **Internal blocks:** GapMonitor, CutInDetector, SplitManager, RoleManager, CommunicationUnit
- **External blocks:** RadarSensor, GPSReceiver, OtherTruck, TrafficLight, CutInVehicle

<img width="753" height="442" alt="image" src="https://github.com/user-attachments/assets/00a694b1-c282-473d-9553-6603e56b7196" />


### 4.3 Activity Diagram

- **Flow:** drive in platoon → measure → check split condition → (cut-in vehicle: widen gap) → become new leader → send NewLeader → update member list → drive as two platoons → end
- **[else]** loops back to measurement.
  
<img width="486" height="780" alt="image" src="https://github.com/user-attachments/assets/cd10e509-97c7-421b-b54b-3d25c929e5aa" />



### 4.4 Sequence Diagram

- **Lifelines:** Truck 1–4 (Other Truck), Radar, GPS (of Truck 3)
- **Fragments:**
  - `loop`: status exchange every 50 ms
  - `alt`: split vs. else 
  - `opt`: [if], widen gap for cut-in vehicle
  - `par`: [parallel] two platoons exchange status
  - 
<img width="752" height="688" alt="image" src="https://github.com/user-attachments/assets/fdaa6581-1477-4e8e-997a-7a14bad7351a" />



### 4.5 Design Decisions

| Decision | Reason |
|---|---|
| Split is decided by sensor, notified by communication | No request or approval, so two trucks cannot both claim to be leader. The decision is also fast. |
| Tunnel is not a split trigger | Tunnel leads to safe mode (UC5). If the gap exceeds 72 m, the gap rule handles it. |
| Emergency brake is excluded | All trucks brake together and the platoon is kept (UC6). |
| Rejoin is excluded | Handled in UC4. |
| Cut-in check uses \|radar − GPS\| > 5 m | Sensor noise makes exact 0 unrealistic. A cut-in vehicle makes radar < GPS. |
| No `getTrafficLight()` | The system does not read traffic lights; it only sees the gap through radar. |
| Other Truck and cut-in vehicle are separate | Other Truck communicates as a platoon member; a cut-in vehicle does not and is detected only by sensors. |
