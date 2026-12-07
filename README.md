# Community Health Follow-Up Tracker (CHFT)

**PROG101: Principles of Programming Logic and Design | Final Group Project**
Limkokwing University of Creative Technology, Sierra Leone | Semester 01, September 2026 to January 2027

**Group:** [Group Name] | **Class:** [Class] | **Examiner:** Elijah Fullah

## Team Members

| Name | Student ID | Role |
|---|---|---|
| [Name] | [ID] | [e.g. Team leader] |
| [Name] | [ID] | [e.g. Pseudocode] |
| [Name] | [ID] | [e.g. Flowcharts] |
| [Name] | [ID] | [e.g. Documentation] |

## The Problem

In many rural and peri-urban communities in Sierra Leone, pregnant women and young children miss scheduled clinic visits such as antenatal checks, immunisations and growth monitoring. Community Health Workers (CHWs) record visits in paper registers, which are easily lost, hard to search, and make it difficult to see who is overdue. Missed care goes unnoticed until a patient becomes seriously ill.

## The Solution

CHFT is a software **design** for a simple, offline-first tool that lets CHWs:

- Register patients (pregnant women and children)
- Record visits and services given
- Automatically calculate the next due date
- See which patients are overdue
- Generate monthly summary reports per village

> This project is a design only (algorithms, pseudocode, flowcharts and documentation). No working application or source code is required by the brief.

## Modules

| Module | Purpose |
|---|---|
| Authentication | Check user identity and role (CHW or Admin) |
| Patient Registration | Add new patients and generate IDs |
| Visit Recording | Log services and update next due date |
| Schedule Engine | Calculate next due date from service interval |
| Overdue Detection | Find patients who missed visits |
| Reporting | Monthly summary per village |
| Search | Find a patient by name or ID |
| Data Storage | Save and load records |

## Repository Structure

```
PROG101_FinalProject_Class_GroupName/
├── README.md
├── report/            Final report (PDF)
├── flowcharts/        Flowgorithm files (.fprg) and images
├── pseudocode/        pseudocode.md
├── presentation/      Project presentation
├── meeting-minutes/   Weekly meeting records
└── docs/              Requirements, modules, IPO design
```

## Computational Thinking

- **Decomposition:** the system is split into the modules above.
- **Pattern recognition:** every service follows "last visit date + interval = next due date".
- **Abstraction:** only the data the logic needs is kept (patient ID, service, last visit, interval).
- **Algorithms:** step-by-step logic using sequence, decisions and loops.

## Sample Input and Output

| Input | Processing | Output |
|---|---|---|
| Name: Aminata Kamara, Village: Waterloo, Pregnant woman | Validate, generate ID | "Patient registered with ID P0012" |
| P0012, Antenatal, 2026-11-10 | Add 30 days | "Next visit: 2026-12-10" |
| Overdue list on 2026-12-15 | Compare due dates to today | Aminata Kamara, 5 days late |

## Open Source

CHFT is intended to be released under the **MIT License** so that clinics, NGOs, the Ministry of Health and local developers can use, study and improve it freely.

**Why open source:** no licence fees, transparency for health data handling, and no dependence on one vendor.

## Digital Public Goods Alignment

Open licence, clear ownership, platform independence, public documentation, privacy by design (role-based access, minimal data), do no harm, and use of standard data formats.

## Sustainable Development Goals

- **SDG 3** Good Health and Well-being (primary)
- **SDG 9** Industry, Innovation and Infrastructure
- **SDG 10** Reduced Inequalities
- **SDG 17** Partnerships for the Goals

## Expected Impact

Fewer missed visits, earlier identification of patients at risk, less paperwork for CHWs, and clearer data for district health planning.

## Long-Term Sustainability

Public documentation and contribution guide, a maintainer team from the university, training CHWs as local champions, and handover to a district health office or NGO.

## How to Contribute

1. Fork this repository.
2. Create a branch: `git checkout -b feature/your-idea`
3. Commit your changes with a clear message.
4. Push and open a Pull Request.

Ideas welcome: Krio, Mende and Temne translations, SMS reminders, stock tracking, usability improvements, bug reports through Issues.

## License

MIT License. See `LICENSE`.

## Academic Integrity

This repository is the original work of the group named above, created for PROG101.
