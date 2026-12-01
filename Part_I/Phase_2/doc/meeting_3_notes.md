# 3. Team meeting
01.12.2026

We didn't recieve a review of the SRS document, so we directly went to Team 2 in the Lecture.

They sent us answers to our open questions, but some answers didn't make sense to us, wo we interviewed them again to determine the correct requirements.

## Login
The answer document stated that only logged-in people should be able to use the chatbot. This seemed odd, because the inception document stated that the idea was mostly for international students, and they cannot log in like this.
Also, the login with only university emails stands in contrast to the idea of the project.

We negotiated that everybody should be able to use the bot without a login, and that to escalate questions or save the chat, they have to log in via an identity provider (Google account, one-time e-mail PIN, ...).

University staff still have to log in via the university identity provider; students can use it as well.

## 


## Unanswered Questions

- Four questions weren't answered in [[https://github.com/benhib/Software-Engineering-Team-3/blob/nikolai/ai-usage-team4-feedback/Part_I/Phase_2/AI_usage.md]] the document we sent to Team 2.

Answers from the in-person interview:

1. User data for staff:

2. Escalation language:

3. Escalation routing:

4. Session timeout:




## Summary of needed changes

We summarized the changes needed to produce a faster revision of the SRS document.

### Login + History/escalated chat
Everybody can use the bot without login. To escalate questions/to save the chat the user needs to login with an identity provider. University staff has to login with the university identity provider.
### Supported languages
The bot can support the 20 most spoken languages.
### Language selection 
Select the language when the chat opens the first time. Change the language in a settings menu.
### Information conflict
We recieved a priority and a answer template regarding conflicting information.

In Case Documents form the same priority still confict YNDR AI must not guess. Instead it shows 

### Hosting + Cost
The bot is hosted externally on cloud hardware. The expense of the hosting is covered by the DHBW.
### Model
The recommended model GPT-4o is largely outdated and not ideal for use in that many languages, as it is not very smart; our team recommends the most recent Haiku at the time of writing this, which is Haiku 5.5.
They agreed to this suggestion.

### Encryption & Safety
Use HTTPS with TLS 1.3. Data is stored securely and only has restricted access by the DBHW administrators.
There should be security updates regularly.

### Feedback
There should only be positive and negative as feedback options