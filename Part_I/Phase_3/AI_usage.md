# AI Usage Table

## Ben
### Gemini
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Finding wording, phrases and restructuring sentences, kepping their meaning but in cleaner englisch | Written text | A cleaner document with better and more precice english | Reworked sentences that are too complex |
| Phrasing the title of the External Requirements | Titles of the External Requirements | More professional sounding Requirement titles | Self reviewed, overworked to complex or non logical Titles |
| Fixing ugly formatting in the pdf output of LaTeX | `requirements_engineering.tex` | A cleaner looking output file | Tested if everything was formatted correctly. | 

## Julien
### Claude Code
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Generate a first draft of SRS Section 4 (System Features) with requirements, stimulus/response sequences and priorities, based on InterNex's inception document, our interview notes, the lecture rules for good requirements and the current Sections 3 and 5 | `requirements_engineering.tex`, Section 4 | Generating a baseline draft, improving wording | Every requirement was reviewed manually, open points (e.g. login) were decided and only selected requirements were kept. Afterwards the team reworked Section 4 together (e.g. optional login, simplified escalation) |
| Collect open questions that came up while writing Section 4 and update them after the SRS was revised | `open_questions.md` | Finding gaps and inconsistencies | Questions were reviewed and added to the file manually |
| Additional review of Team 4's SRS v0.3 for our DHBWay project: compare it with our inception document and list deviations, gaps and formal errors | `DHBWay_SRS_Team4/DHBWay_SRS_v0.3.pdf` | Reviewing, finding gaps and inconsistencies | The findings were discussed in the team, which decided together which points to raise with Team 4 |

## Nikolai
### Claude (via Hermes agent)
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Generate a first draft of SRS Sections 1 (Introduction) and 2 (Overall Description), the context diagram (TikZ) and new entries for Appendix A (Glossary) and Appendix C (TBD List), based on InterNex's inception document, our interview notes, our open questions and the current Sections 3 and 5 | `requirements_engineering.tex`, Sections 1 and 2, Appendix A and C | Generating a baseline draft | The AI draft is only used as a baseline. The team reworked and reviewed every section manually in meeting 2. |
| Review Team 4's SRS draft for our DHBWay project (definitions, assumptions, TBD proposals, priorities) against our inception document and customer decisions; draft our answers and list the points the team still had to decide | Customer feedback to Team 4 (answers document, sent via WhatsApp) | Faster review of their SRS, finding gaps and conflicts (e.g. timetable vs. reservation, cancelling group reservations) | Nikolai checked every answer, decided the open points together with the team (e.g. 3D map stays High, only the reserving person and the group admin may cancel) before the answers were sent |
| Add Nikolai's entries to this AI usage table in the team's format (tool, artifact, purpose, review) | `Part_I/Phase_2/AI_usage.md`, section Nikolai | Documenting the AI usage completely and consistently | Nikolai checked that every entry matches what the AI actually did and adjusted the wording before committing |
| Revise the SRS after meeting 3 and InterNex's answers to the open questions: login, data retention, escalation with consent, notifications, supported languages, topic areas, conflicting information, hosting, model, security, priorities of the minimal version, closed TBDs, typos and broken references | `requirements_engineering.tex`, all affected sections (1, 2, 3, 4, 5, Appendix A to C) | Faster revision of the SRS | Nikolai checked the changes against the meeting notes before inserting them in inscrive. |
| Check the notes of meeting 3 against InterNex's written answers and their feedback, list missing points, correct language and structure and extend the summary of needed changes | `meeting_3_notes.md` | Complete and consistent meeting notes as the basis for the SRS revision | Nikolai wrote the notes during the meeting, went through the suggested version in several rounds and inserted it himself |
| Revise the SRS to version 1.2 as decided by the team: remove the assumptions, the TBD list, the source tags and the default language, add the requirements for the processing of user data, the AI and data protection disclaimer and the settings menu; compile versions 1.1 and 1.2 as PDF | `requirements_engineering.tex`, `rev_history/SRS_revision_1.1.pdf`, `rev_history/SRS_revision_1.2.pdf` | Faster revision before the submission | Nikolai specified every change. Both versions compile without errors or undefined references |

### Raycast AI
| General Usage  | Artifact | Purpose of use | Review |
| :------------- | -------- | -------------- | ------ |
| Merged the SRS TBD items into `Openquestions.md`, deduplicating overlapping points and removing TBD references | `Openquestions.md` | Keeping all open questions consolidated in one document | Cross-checked with the document. |
| Grammar and phrasing improvements for individual sections | `requirements_engineering.tex` (individual sections) | Improving language correctness only | Reviewed via diff against the previous version before inserting |



## Niklas
### Claude Code
| General Usage | Artifact | Purpose of use | Review |
| :--------------|----------|----------------|--------|
| Explain InterNex's inception document and find unclear points | – | Understanding the project, finding open questions | Niklas read the original document and used the points as input for the interview questions |
| Generate a first draft of SRS Section 5 (Nonfunctional Requirements), based on InterNex's inception document and Section 3 | `requirements_engineering.tex`, Section 5 | Generating a baseline draft | Niklas checked that the requirements fit Section 3. The numbers (e.g. response time, storage time) were only proposals and were checked with the team and InterNex |
