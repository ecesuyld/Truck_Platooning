# Truck Platooning — DPS & ESE Joint Project

This repository contains the system analysis, architecture, and design deliverables for the **Truck Platooning** joint project across two courses:
* **ESE** — *Embedded Systems Engineering*
* **DPS** — *Distributed and Parallel Systems*

---

## Repository Structure

```text
Truck_Platooning/
├── README.md                                  # Project overview & navigation
├── docs/                                      # Shared agile & sprint documentation
│   └── sprint-review/
│       └── 2026-12-01.md
├── DPS/                                       # Distributed & Parallel Systems deliverables
│   ├── Task1/
│   └── Task2/
│       └── distance_functioning_spec.md
└── ESE/                                       # Embedded Systems Engineering deliverables
    ├── Task1/
    │   ├── communication.md
    │   ├── distance_keeping.md
    │   ├── disturbance.md
    │   └── leader_change.md
    └── Task2/
```

---

## Course Deliverables & Contributors

### 1. Embedded Systems Engineering (`ESE/`)

#### ESE Task 1 — System Analysis Model
| Subsystem / Topic | Deliverable | Contributor |
| :--- | :--- | :--- |
| **Communication** | [`ESE/Task1/communication.md`](ESE/Task1/communication.md) | Lumun Caleb |
| **Disturbance Handling** | [`ESE/Task1/disturbance.md`](ESE/Task1/disturbance.md) | Sung Eun Kim (Stella) |
| **Distance Keeping** | [`ESE/Task1/distance_keeping.md`](ESE/Task1/distance_keeping.md) | Ecesu Yıldıran |
| **Leader Change** | [`ESE/Task1/leader_change.md`](ESE/Task1/leader_change.md) | Elizabeth Chikhladze |

#### ESE Task 2 — System Design Model
* Folder: [`ESE/Task2/`](ESE/Task2/) *(in progress)*

---

### 2. Distributed & Parallel Systems (`DPS/`)

#### DPS Task 1
* Folder: [`DPS/Task1/`](DPS/Task1/) *(upcoming)*

#### DPS Task 2
| Subsystem / Topic | Deliverable | Contributor |
| :--- | :--- | :--- |
| **Distance Functioning & Longitudinal Control** | [`DPS/Task2/distance_functioning_spec.md`](DPS/Task2/distance_functioning_spec.md) | Ecesu Yıldıran |

---

### 3. Project Management & Sprint Reviews (`docs/`)
* **Project Board:** [DPS & ESE - Truck Platooning](https://github.com/users/ecesuyld/projects/2/views/1)
* **Sprint Review (1 Dec 2026):** [`docs/sprint-review/2026-12-01.md`](docs/sprint-review/2026-12-01.md)

---

## Contribution Guidelines
To prevent merge conflicts:
1. Place every new task deliverable inside its dedicated course and task folder (`ESE/Task1/`, `ESE/Task2/`, `DPS/Task1/`, or `DPS/Task2/`) as a standalone `.md` file.
2. Do **not** overwrite the root `README.md` with individual task specifications—only add navigation links here when new files are created.
