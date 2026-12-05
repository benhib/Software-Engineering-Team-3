# AI Usage Table

## Nikolai
### Claude (via Hermes agent)
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| First draft of the system-level sequence diagrams for UC-05 Navigate To Room and UC-11 Create Study Group, based on Team 4's SRS v1.0 | `sequence_diagrams/SD_UC-05_Navigate_To_Room.drawio`, `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` | Generating a baseline draft | Reviewed together with Julien and checked against the use cases and requirements of the SRS v1.0 |
| Class diagram rework: layout and types | `class_diagram/DHBWay_class_diagram.drawio`, `.png` | Improving the analysis model | Checked by Ben and Nikolai against SRS v1.0 and the lecture notation |

## Julien
### Claude Code
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Analysis of what the refined use case model has to change: comparison of the inception use case diagram with the use case descriptions and Appendix B of Team 4's SRS v1.0 and with the lecture slides on use case diagrams (Section 5) | `use_case_diagram/Refined_Use_Case_Diagram.drawio` | Reviewing, finding gaps and inconsistencies | Julien checked the findings against the SRS and the slides and decided which changes to make, e.g. the abstract actor Person for User and Lecturer |
| Review of Ben's draft of the refined use case diagram against SRS v1.0, then correcting and re-laying it out: arrow directions of the extends of UC-16 and UC-05, removed include and extend relations not in the SRS, missing actor associations, Scheduler and dhbw.app, guards, note for the group admin, SRS names with UC IDs, orthogonal connectors as in the Part I diagram | `use_case_diagram/Refined_Use_Case_Diagram.drawio` and `.png` | Reviewing, finding errors, improving the diagram and its layout | Julien decided which findings to fix and the layout style, the relationships of the final diagram were compared with the use case descriptions of SRS v1.0, and Julien approved the result before pushing it for review by the team |
| Review of the system sequence diagram for UC-11 Create Study Group against UC-11 and the SYS-GRP requirements in SRS v1.0 and the lecture slides on sequence diagrams; then editing the diagram: loop guard changed to `loop(1,*) [input invalid]`, join key only shown in the "by key" fragment (`showJoinKey(joinKey)`), note restructured into a list of the invalid-input conditions with their requirements and the requirements grouped by area | `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` and `.png` | Reviewing, finding errors and inconsistencies, improving the diagram | Julien checked the findings against the SRS and the lecture slides, decided which points to fix and checked the edited diagram before committing |
