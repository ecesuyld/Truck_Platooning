# ESE Task 1 — Leader Change

### System Requirements — Part 4: Leader Change

| Requirement ID | Title | Specification | Rationale & Traceability |
| --- | --- | --- | --- |
| **REQ-41** | Autonomous Split & Leadership Promotion | When a follower truck's forward sensor detects that the inter-vehicle gap exceeds the mode-specific split distance (**>32** in Normal Mode or **>72** in Safe Mode) or loses sensor line-of-sight to the preceding truck, the `Leader Manager` shall immediately promote the truck to `Leader` without waiting for inter-vehicle negotiation, notify its trailing follower trucks of the new leader ID, and trigger the former leader to remove the split trucks from its member list. | Prevents split-brain leadership and communication-delay hazards during traffic-light separations or cut-ins (`UC-42`).|
| **REQ-42** | Pre-Join Verification & Rejoining Handover | While operating in Normal Mode (V2V communication active within **300**), a rear `Leader` attempting to rejoin a preceding platoon (`UC-43`) shall transmit a `JoinRequest` only when all three join conditions are simultaneously satisfied: (1) radar distance to the preceding truck is **<24**, (2) the preceding truck is visible to the forward sensor, and (3) the absolute difference between the radar distance and the GPS-derived distance is **≤5 m**. Upon receiving `JoinApproval` from the front leader, the rear leader shall relinquish leadership, transition to `Follower` role, and notify its trailing trucks of the updated front leader ID. | Ensures physical and logical gap consistency (no intervening non-communicating vehicle) and prevents oscillation via hysteresis between **32 m** split and **24 m** join thresholds (`UC-43`).|
| **REQ-43** | Planned & Emergency Leadership Transfer | Upon receiving a departure (`UC-44`) or breakdown/low-fuel notification from the active `Leader`, or upon detecting leader failure, the `Leader Manager` of the immediately trailing truck (Truck 2) shall assume the `Leader` role using its locally cached platoon state (route, destination, and member list) and broadcast the updated leadership and member list to all remaining platoon members within one communication cycle (**50 ms**). | Guarantees uninterrupted platoon guidance and emergency coordination when the lead vehicle exits or fails (`UC-41`, `UC-44`). |
| **REQ-44** | Leave Platoon | When a truck intends to exit the platoon at its destination or due to a low-fuel/breakdown condition, it shall notify the active leader and trailing trucks, decelerate and safely pull out of the platoon formation, and cause trailing trucks to close the gap while the leader updates the member list (or transfers leadership to the next truck if the leaving truck was the leader). | Ensures orderly platoon exit, gap closure, and member-list consistency during planned departures or truck/leader failures (`UC-44`, `UC-24`).|

-------------

### Block Diagram
<img width="1581" height="756" alt="ese_task1_block_diagram" src="https://github.com/user-attachments/assets/225479e2-6c6d-420e-9560-d7d98a4ab34c" />

-------------

### Activity Diagram
<img width="1761" height="1649" alt="Activity Diagram - Leader Change" src="https://github.com/user-attachments/assets/0ada439a-22c6-4aaa-847a-6b2e6a5e3540" />
