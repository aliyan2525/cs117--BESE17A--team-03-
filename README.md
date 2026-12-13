# SpotCheck NUST

Crowdsourced Wi-Fi reliability and fault reporting for the teaching and study rooms at NUST H-12.

CS-117 AoICT, Fall 2026, Section BESE17A, Team 03. Track: Communications.

## The problem

Students find out that a room's Wi-Fi is unreliable only when it fails them, during a quiz, an upload or a lecture. No single record shows which rooms are dependable, and IT has no structured way to tell a one-off outage from a recurring fault.

## What the system does

- **Students** check a room's reliability over the last 30 days, run a speed test and submit the result, and report a fault with its room number.
- **IT staff** see the most-reported locations in one list, and the median speed for each location over time.

Speed tests are treated as a proxy for reliability. Report 2 explains the limits of this.

## Data rules

- Each speed test and fault report is stored with an anonymous submitter ID. No name, CMS ID, GPS location or browsing data is stored.
- Medians use the last 30 days of tests for a room.
- Fault reports for the same room within 24 hours are merged into one report.
- Raw speed tests are deleted after 90 days. Only room medians are kept.

## Team

| Name | Role |
|---|---|
| Affan Akbar | Team lead |
| Muhammad Hassan | Requirements lead |
| Syed Muhammad Aliyan Ali | Design lead |
| Ahmed Zia | Data lead |
| Muhammad Yahya Shahzad | Prototype lead |
| Raheel Khan | Co-lead |

## Repository contents

| Path | What it is |
|---|---|
| `CS117_Project_BESE17A_03_R1.pdf` | Report 1: problem statement, users, user stories, flowcharts and comparison with an existing app |
| `CS117_Project_BESE17A_03_R2.pdf` | Report 2: data design, ER diagram, Google Sheet, chart and comparison with a paper register |
| `CS117_Project_BESE17A_03_R3.pdf` | Report 3: client-server design, clickable prototype, tool choice, privacy note and team contributions |
| `CS117_Project_BESE17A_03_Slides.pdf` | Presentation slides |
| `CS117_Project_BESE17A_03_Sheet.xlsx` | Sample data workbook with the Room, SpeedTest and FaultReport tables, and a Chart tab |
| `diagrams/er.png` and `diagrams/er.dot` | ER diagram and its Graphviz source |
| `diagrams/client-server.png` and `diagrams/client-server.dot` | Client-server diagram and its Graphviz source |
| `flowcharts/` | Flowchart 1 (check a location) and Flowchart 2 (report a bad spot), as PNG and Graphviz source |
| `prototype/PROTOTYPE.md` | Notes on the clickable prototype: the linked feature and the screen list |
| `meeting-log.md` | One line per team meeting: date, attendees and decisions |
| `LICENSE` | Licence for this repository |

## Viewing the prototype

The clickable prototype is at https://canva.link/7q4e331oltj7l8r. The linked feature is four screens: Student Home, Room details, Speed test and Test result. A PDF export is in the repository.

## Notes

- The data in the workbook is fictional sample data, created for the design. No real measurements have been collected.
- The project is a design project, so the repository has no application code.
- The track and the team size are being confirmed with the instructor.
