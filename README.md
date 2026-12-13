# ADApp: Group Project

Analysis and Design of Applications Group Project: **TurbineH**

## Members of Muévete:

- Álvaro Navas Martínez
- Javier Pérez Rubio
- Juan Miguel Reyes Pérez
- Antonio Doblás Sánchez
- Daniel Ortega Casado

## Submission 3: Interface, Design Patterns and Documentation

Branch: `sprint3` (merged into `main`). Sources in `doc/src/`, deliverables (PDF) in `doc/`, images in `doc/img/`.

| Deliverable | PDF | Sources |
| --- | --- | --- |
| Scrum Report (2 sprints) | `doc/scrum_report_submission3.pdf` | `doc/src/scrum_report_submission3.md` |
| GUI: wireframes + navigation model with associated use cases | `doc/wireframes.pdf`, `doc/navigation_model.pdf` | `doc/src/wireframes.md`, `doc/src/wireframes/*.pu`, `doc/src/navigation_model.pu` |
| UI style guide | `doc/ui_style_guide.pdf` | `doc/src/ui_style_guide.md`, `doc/src/wireframes/_layout.iuml` |
| Design patterns (8 patterns, code snippets) | `doc/design_patterns.pdf` | `doc/src/design_patterns.md`, `doc/src/patterns/*.pu` |
| Whole class diagram with patterns | `doc/class_diagram_patterns.pdf` | `doc/src/class_diagram_patterns.pu` |
| Consistency review and traceability | `doc/consistency_review_submission3.pdf` | `doc/src/consistency_review_submission3.md` |
| User Manual | `doc/user_manual.pdf` | `doc/src/user_manual.md` |
| Extra: AI implementation | `doc/ai_implementation.pdf` | `prototype/index.html` (open it in a browser), `doc/src/ai_implementation.md` |
| Presentation | — | `doc/src/presentation_submission3.md` (Marp) |

Diagrams are written in PlantUML (wireframes use PlantUML Salt). To regenerate an image: `java -jar plantuml.jar -tpng doc/src/wireframes/wf_01_daily_inbox.pu -o ../../img/wireframes`.
