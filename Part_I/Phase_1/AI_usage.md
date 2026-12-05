# AI Usage Table

## Ben
### Gemini
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Searching tools for online collaborative requirements making | Use of `inscrive.io` | Easier collaboration work and cleaner output files | - |
| Create **LaTeX** template for requirements making | `main.tex` | Template to base requirements on | When doing requirements Engineering the entire template will get a workover |
| Fix LaTeX formatting | syntax in `Inception.tex` | Cleaner output file | Peer reviewed |
| Finding wording, phrases and restructuring sentences, kepping their meaning but in cleaner englisch | Written text | A cleaner document with better and more precice english | Reworked sentences that are too complex |
| Phrasing the title of the External Requirements | Titles of the External Requirements | More professional sounding Requirement titles | Self reviewed, overworked to complex or non logical Titles |
| Fixing ugly formatting in the pdf output of LaTeX | `requirements_engineering.tex` | A cleaner looking output file | Tested if everything was formatted correctly. | 

## Julien
### Claude Code
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Translate own ideas (campus room plan with navigation, parking spot reporting) into English and format them like `ideas_ben.md` | `ideas_julien.md` | Brainstorming | Ideas are Julien's own, Claude only translated and formatted them. Julien checked the file against the original ideas before committing |
| Check use case diagram for errors | `Use-Case-Diagram.png` | Correctness and UML conformity of the diagram | Peer reviewed |
| Generate a first draft of SRS Section 4 (System Features) with requirements, stimulus/response sequences and priorities, based on InterNex's inception document, our interview notes, the lecture rules for good requirements and the current Sections 3 and 5 | `requirements_engineering.tex`, Section 4 | Generating a baseline draft, improving wording | Every requirement was reviewed manually, open points (e.g. login) were decided and only selected requirements were kept. Afterwards the team reworked Section 4 together (e.g. optional login, simplified escalation) |
| Collect open questions that came up while writing Section 4 and update them after the SRS was revised | `open_questions.md` | Finding gaps and inconsistencies | Questions were reviewed and added to the file manually |
| Additional review of Team 4's SRS v0.3 for our DHBWay project: compare it with our inception document and list deviations, gaps and formal errors | `DHBWay_SRS_Team4/DHBWay_SRS_v0.3.pdf` | Reviewing, finding gaps and inconsistencies | The findings were discussed in the team, which decided together which points to raise with Team 4 |
| Analysis of the inception use case diagram against the use case descriptions and Appendix B of Team 4's SRS v1.0 and the lecture slides on use case diagrams (Section 5) | `use_case_diagram/Refined_Use_Case_Diagram.drawio` | Analysis, finding gaps and inconsistencies | Julien checked the findings against the SRS and slides, decided which changes to make (e.g. abstract actor Person for User and Lecturer) and made them himself |
| Review of Ben's draft of the refined use case diagram against SRS v1.0 (e.g. extend directions of UC-16 and UC-05, relations not in the SRS, missing actor associations, UC names and IDs), then final formatting of the layout (orthogonal connectors as in the Part I diagram) | `use_case_diagram/Refined_Use_Case_Diagram.drawio` and `.png` | Review, finding errors, final layout | Julien decided which findings to fix, corrected the content himself, chose the layout style and checked the final diagram against SRS v1.0 before pushing it for team review |
| Review of the system sequence diagram for UC-11 Create Study Group against UC-11, the SYS-GRP requirements in SRS v1.0 and the lecture slides on sequence diagrams | `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` and `.png` | Review, finding errors and inconsistencies | Julien checked the findings, decided which to fix and edited the diagram himself (e.g. loop guard, join key display, note structure) before committing |


## Nikolai
### Claude Code
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Create a context file for the AI assistant (task summary, deadlines, folder structure, AI usage rules) | `CLAUDE.md` | Improving documentation | Nikolai checked it against the task PDF and the repo, and corrected the LaTeX workflow (LaTeX is only edited in inscrive, never locally) |
| Create an ignore file for macOS system files and LaTeX build artifacts | .gitignore | Repository setup | Verified with `git check-ignore` that the junk files are ignored and the task PDF is still tracked |
| Generate a first draft of SRS Sections 1 (Introduction) and 2 (Overall Description), the context diagram (TikZ) and new entries for Appendix A (Glossary) and Appendix C (TBD List), based on InterNex's inception document, our interview notes, our open questions and the current Sections 3 and 5 | `requirements_engineering.tex`, Sections 1 and 2, Appendix A and C | Generating a baseline draft | The AI draft is only used as a baseline. The team reworked and reviewed every section manually in meeting 2. |
| Review Team 4's SRS draft for our DHBWay project (definitions, assumptions, TBD proposals, priorities) against our inception document and customer decisions; draft our answers and list the points the team still had to decide | Customer feedback to Team 4 (answers document, sent via WhatsApp) | Faster review of their SRS, finding gaps and conflicts (e.g. timetable vs. reservation, cancelling group reservations) | Nikolai checked every answer, decided the open points together with the team (e.g. 3D map stays High, only the reserving person and the group admin may cancel) before the answers were sent |
| Add Nikolai's entries to this AI usage table in the team's format (tool, artifact, purpose, review) | `Part_I/Phase_2/AI_usage.md`, section Nikolai | Documenting the AI usage completely and consistently | Nikolai checked that every entry matches what the AI actually did and adjusted the wording before committing |
| Revise the SRS after meeting 3 and InterNex's answers to the open questions: login, data retention, escalation with consent, notifications, supported languages, topic areas, conflicting information, hosting, model, security, priorities of the minimal version, closed TBDs, typos and broken references | `requirements_engineering.tex`, all affected sections (1, 2, 3, 4, 5, Appendix A to C) | Faster revision of the SRS | Nikolai checked the changes against the meeting notes before inserting them in inscrive. |
| Check the notes of meeting 3 against InterNex's written answers and their feedback, list missing points, correct language and structure and extend the summary of needed changes | `meeting_3_notes.md` | Complete and consistent meeting notes as the basis for the SRS revision | Nikolai wrote the notes during the meeting, went through the suggested version in several rounds and inserted it himself |
| Revise the SRS to version 1.2 as decided by the team: remove the assumptions, the TBD list, the source tags and the default language, add the requirements for the processing of user data, the AI and data protection disclaimer and the settings menu; compile versions 1.1 and 1.2 as PDF | `requirements_engineering.tex`, `rev_history/SRS_revision_1.1.pdf`, `rev_history/SRS_revision_1.2.pdf` | Faster revision before the submission | Nikolai specified every change. Both versions compile without errors or undefined references |
| First draft of the system-level sequence diagrams for UC-05 Navigate To Room and UC-11 Create Study Group, based on Team 4's SRS v1.0 | `sequence_diagrams/SD_UC-05_Navigate_To_Room.drawio`, `sequence_diagrams/SD_UC-11_Create_Study_Group.drawio` | Generating a baseline draft | Reviewed together with Julien and checked against the use cases and requirements of the SRS v1.0 |
| Class diagram rework: layout and types | `class_diagram/DHBWay_class_diagram.drawio`, `.png` | Improving the analysis model | Checked by Ben and Nikolai against SRS v1.0 and the lecture notation |

### Raycast AI
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Merged the SRS TBD items into `Openquestions.md`, deduplicating overlapping points and removing TBD references | `Openquestions.md` | Keeping all open questions consolidated in one document | Cross-checked with the document. |
| Grammar and phrasing improvements for individual sections | `requirements_engineering.tex` (individual sections) | Improving language correctness only | Reviewed via diff against the previous version before inserting |

## Niklas
### Claude Code
| General Usage | Artifact | Purpose of use | Review |
| :--------------|----------|----------------|--------|
| Explain the project task in German | – | Understanding the task | Niklas compared the explanation with the original PDF |
| Suggest project ideas around the theme and the timetable, then simplify them and translate them into simple English | `ideas_Niklas.md` | Brainstorming | Claude suggested many ideas, Niklas chose the final three and rejected several others. Niklas checked the file before committing |
| Help with wording of section 5 of the SRS | `requirements_engineering.tex` | Improving documentation | Niklas changed and extended the draft, numbers will be checked with Team 2 |
| Explain InterNex's inception document and find unclear points | – | Understanding the project, finding open questions | Niklas read the original document and used the points as input for the interview questions |
| Generate a first draft of SRS Section 5 (Nonfunctional Requirements), based on InterNex's inception document and Section 3 | `requirements_engineering.tex`, Section 5 | Generating a baseline draft | Niklas checked that the requirements fit Section 3. The numbers (e.g. response time, storage time) were only proposals and were checked with the team and InterNex |