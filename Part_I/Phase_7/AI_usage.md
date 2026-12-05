# AI Usage Table

## Nikolai
### Claude (via Hermes agent)
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| First draft of the system-level sequence diagrams for UC-05 Navigate To Room and UC-11 Create Study Group, based on Team 4's SRS v1.0 | `sequence_diagrams/SD_UC-05_Navigate_To_Room.drawio`, `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` | Generating a baseline draft | Reviewed together with Julien and checked against the use cases and requirements of the SRS v1.0 |
| Class diagram rework: layout and types | `class_diagram/DHBWay_class_diagram.drawio`, `.png` | Improving the analysis model | Checked by Ben and Nikolai against SRS v1.0 and the lecture notation |


## Julien
### Claude Code
| General Usage | Artifact | Purpose of use | Review |
| :------------ | -------- | -------------- | ------ |
| Analysis of the inception use case diagram against the use case descriptions and Appendix B of Team 4's SRS v1.0 and the lecture slides on use case diagrams (Section 5) | `use_case_diagram/Refined_Use_Case_Diagram.drawio` | Analysis, finding gaps and inconsistencies | Julien checked the findings against the SRS and slides, decided which changes to make (e.g. abstract actor Person for User and Lecturer) and made them himself |
| Review of Ben's draft of the refined use case diagram against SRS v1.0 (e.g. extend directions of UC-16 and UC-05, relations not in the SRS, missing actor associations, UC names and IDs), then final formatting of the layout (orthogonal connectors as in the Part I diagram) | `use_case_diagram/Refined_Use_Case_Diagram.drawio` and `.png` | Review, finding errors, final layout | Julien decided which findings to fix, corrected the content himself, chose the layout style and checked the final diagram against SRS v1.0 before pushing it for team review |
| Review of the system sequence diagram for UC-11 Create Study Group against UC-11, the SYS-GRP requirements in SRS v1.0 and the lecture slides on sequence diagrams | `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` and `.png` | Review, finding errors and inconsistencies | Julien checked the findings, decided which to fix and edited the diagram himself (e.g. loop guard, join key display, note structure) before committing |
