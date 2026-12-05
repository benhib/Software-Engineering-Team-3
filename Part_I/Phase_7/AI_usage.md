# AI Usage Table

Status: sequence diagrams for UC-05 and UC-11 reviewed by Nikolai and Julien and checked against Team 4's SRS v1.0.

## Nikolai
### Claude (via Hermes agent)
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| First draft of the system-level sequence diagrams for UC-05 Navigate To Room and UC-11 Create Study Group, based on Team 4's SRS v1.0 | `sequence_diagrams/SD_UC-05_Navigate_To_Room.drawio`, `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` | Generating a baseline draft | Reviewed together with Julien and checked against the use cases and requirements of the SRS v1.0 |
## Julien
### Claude Code
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Review of the system sequence diagram for UC-11 Create Study Group against UC-11 and the SYS-GRP requirements in SRS v1.0 and the lecture slides on sequence diagrams; then editing the diagram: loop guard changed to `loop(1,*) [input invalid]`, join key only shown in the "by key" fragment (`showJoinKey(joinKey)`), note restructured into a list of the invalid-input conditions with their requirements and the requirements grouped by area | `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` and `.png` | Reviewing, finding errors and inconsistencies, improving the diagram | Julien checked the findings against the SRS and the lecture slides, decided which points to fix and checked the edited diagram before committing |
