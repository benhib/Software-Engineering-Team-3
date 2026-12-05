# AI Usage Table

## Julien
### Claude Code
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Review of the system sequence diagram for UC-11 Create Study Group against UC-11 and the SYS-GRP requirements in SRS v1.0 and the lecture slides on sequence diagrams; then editing the diagram: loop guard changed to `loop(1,*) [input invalid]`, join key only shown in the "by key" fragment (`showJoinKey(joinKey)`), note restructured into a list of the invalid-input conditions with their requirements and the requirements grouped by area | `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` and `.png` | Reviewing, finding errors and inconsistencies, improving the diagram | Julien checked the findings against the SRS and the lecture slides, decided which points to fix and checked the edited diagram before committing |
