# 3. Team meeting
01.12.2026

We had not received a review of our SRS document yet, so we went to Team 2 directly in the lecture.

Team 2 had sent us [answers to our open questions](open_questions_V1_ans.pdf), but some answers did not make sense to us, so we interviewed them again to determine the correct requirements. During the lecture, Team 2 also sent us feedback on the SRS document (see "Feedback on the SRS").

## Login
The answer document stated that only logged-in users should be able to use the chatbot. This seemed odd, because the inception document describes the chatbot mainly for international students, who cannot log in with a university account before they arrive. A login with university e-mail addresses only also contradicts the idea of the project.

We agreed that everybody can use the chatbot without a login. To escalate questions or to save the chat, users have to log in via an identity provider (e.g. Google account or one-time e-mail PIN).

University staff have to log in via the university identity provider. Students can use it as well.

## DHBW locations
The DHBW has many campuses with different information, which makes one shared chatbot difficult. We proposed a separate chatbot instance for every DHBW location.

Team 2 agreed, but decided that the chatbot only covers DHBW Ravensburg for now.

## Data retention
Storing data until the student graduates did not fit, because some users are not students and the chatbot cannot know who has graduated (GDPR).

We agreed on a fixed retention period of 6 months.

## Unanswered questions
Seven questions were not answered in the answer document. Answers from the in-person interview:

### 1. User data for staff
Staff should see the name and e-mail address of the user. The user has to agree to sending this data in a consent form.

### 2. Escalation language
Users and staff each keep their own language. The chatbot translates between them.

### 3. Escalation routing
Only specific staff members can answer escalated questions. They share one overview, so every one of them can answer every question.

### 4. Session timeout
Users are logged out after 30 minutes of inactivity.

### 5. Notifications
Staff are notified via e-mail about new escalated questions, users about new replies.

### 6. UI mockups
The mockups are fine.

### 7. Roles
Only specific university staff have access to the escalated questions and the knowledge base.

## Feedback on the SRS
- **Section 2.2:** The criterion is not met. Team 2 wants a chatbot for university life, administration and services, i.e. everything a student needs to know, including topics like health insurance, visa, housing and financing.
- **FR-ANS-004:** It was unclear how many previous questions are taken into account. We clarified that all previous questions and answers of the current conversation are taken into account.
- **Typos:** Section 4.5.2, first point ("user's") and FR-HIST-002 ("user").
- **Complexity:** Overall the document is fine, but Team 2 finds the product much more complex than intended. If they have to implement it later, they would need to scale it down significantly.

### Discussion on Section 2.2
Team 2 also wanted the chatbot to answer general questions about life in Germany.

We discussed that this does not make sense. The range of such questions is too wide for a managed knowledge base, the chatbot would need unrestricted internet access, and it is not the purpose of the chatbot.

We agreed on the following boundary: Student-related topics such as health insurance, visa, housing and financing are covered if an approved source exists. General questions about life in Germany are not covered. For off-topic questions, the chatbot tells the user that it is not designed to answer them.

## Summary of needed changes
We summarized the changes to speed up the revision of the SRS document.

### Login
Everybody can use the chatbot without a login. To escalate questions or to save the chat, the user has to log in with an identity provider (e.g. Google account or one-time e-mail PIN). University staff log in with the university identity provider. Users are logged out after 30 minutes of inactivity. (FR-AUTH-001 to FR-AUTH-003, FR-AUTH-007, EXT-SW-007, A-07, TBD-02)

### Roles
Only specific university staff have access to the escalated questions and the knowledge base. (FR-AUTH-004, NFR-SEC-002, TBD-05)

### History and data retention
Only logged-in users have a history. Chats of users without a login are discarded. Stored data is deleted after 6 months. (FR-HIST, NFR-SEC-003, Section 4.5)

### Escalation
Users can also escalate questions themselves, not only when the chatbot offers it. Before forwarding, the user agrees in a consent form that staff see their name and e-mail address. (FR-ESC-001 to FR-ESC-003, FR-STAFF-002)

### Escalated question handling
All authorized staff members share one overview, and every one of them can answer every question. Users and staff each keep their own language, the chatbot translates in both directions. (Section 4.8, FR-STAFF-003)

### Notifications
Staff get an e-mail about new escalated questions, users get an e-mail about new replies. (FR-ESC-007, Section 4.8)

### Scope of topics
Section 2.2 lists the topic areas: administration, student services and student life (e.g. health insurance, visa, housing, financing). Answers still come only from approved sources. (Section 2.2, A-06)

### Out-of-scope questions
General questions about life in Germany are not covered. The chatbot tells the user that it is not designed to answer them. (FR-ANS-010)

### Conversation context
The chatbot takes all previous questions and answers of the current conversation into account. (FR-ANS-004)

### DHBW locations
The chatbot only covers DHBW Ravensburg. Further locations would get their own chatbot instance later. (Sections 1.4 and 2.3, TBD-06)

### Supported languages
The chatbot supports the 20 most spoken languages. (NFR-QA-002, TBD-03)

### Language selection
The user selects the language when opening the chat for the first time and can change it later in a settings menu. (FR-LANG-001 to FR-LANG-003, TBD-08)

### Information conflict
Team 2 gave us a priority list and an answer template for conflicting information: superseding document, validity date, issuing authority, specificity, administrator verification. If documents still conflict after these rules, FYNDR AI must not guess. It shows the conflicting information, states that it cannot determine the valid one and refers the user to the responsible office. (FR-ANS-011)

### Hosting and costs
The chatbot is hosted on external cloud hardware. The DHBW covers the hosting costs, subject to university approval. (Section 2.4, CON-004, TBD-04)

### Model
Team 2 proposed GPT-4o. We recommended a newer model that handles many languages better at lower cost, the current Claude Haiku (Haiku 5.5 at the time of writing). Team 2 agreed. (A-01, EXT-SW-004, TBD-04)

### Encryption and security
Communication uses HTTPS with TLS 1.3. Sensitive stored data is encrypted, and access is restricted by authentication and role-based permissions. The system receives regular security updates. The final implementation is subject to approval by the university IT. (NFR-SEC-001, NFR-SEC-002)

### Feedback
Users can only rate an answer as good or bad. (FR-FB-001, TBD-09)

### Location of the chatbot
The chatbot is embedded on the DHBW homepage. (FR-CHAT-001, TBD-07)

### Typos
Fix "user's" in Section 4.5.2 and "user" in FR-HIST-002.

### Complexity
Team 2 finds the product too complex. We keep the requirements but mark a minimal version through the priorities. (TBD-01)



# Rest of the meeting
Julien and Niklas stayed with the other team to answer their questions.
Nikolai and Ben worked with team 2 to resolve the questions and rework the requirements.
Due to the time limit we decided to only write which requirements need to be adapted and let an AI adapt the requirements. After that we re-revwied the entire document and presented it to team 2.