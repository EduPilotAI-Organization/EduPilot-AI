# Activity Diagrams

`EduPilot_AI_Activity_Diagrams.drawio` contains eleven pages covering identity and enrolment, materials and RAG tutoring, quiz publication and attempts, grading and review, gradebook, attendance, the learning loop, import, and operations including delegation, retention, audit and export. PNG exports are rendered from the same source.

## Notation

Standard UML activity notation: solid circle for the initial node, bullseye for the activity final node, diamonds for decisions and merges with guard labels such as `[Yes]` and `[No]`, rounded rectangles for actions, swimlanes for responsibility, and directed arrows showing control flow.

## Coverage

117 of 162 active requirements have detailed activity behaviour; the remaining 45 are governed by the SRS text and use cases and are traced in the traceability matrix. Attendance is instructor-manual at the end of the lecture by default; Wi-Fi validation is conditional and NFC is disabled in the MVP.

The 162 figure is the active functional-requirement subset traced to activity/use-case behaviour, not the full BRD/SRS register count (which also includes non-functional, interface and governance items).
