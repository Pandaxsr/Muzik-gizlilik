# Privacy Notice (KVKK)

This notice informs Micup users in servers where the Muzik bot, or another music bot run by the same team on the same software, is present, as required by Article 10 of the Turkish Personal Data Protection Law No. 6698 (KVKK). "The bot" means each bot that shows this notice with `/kvkk`; the data controller is the same for all of them. If the two versions differ, the Turkish text applies.  
Updated: 25 December 2026 • Version 8

## 1. Data controller
Kıvanç Yılmaz  
Contact for requests: pandalathspell@gmail.com

Micup is a separate data controller for the data it processes on its own platform.

## 2. Data processed, purposes and legal grounds
**User ID, name, avatar, server permissions, Micup language and search text of the person using a command**  
Purpose: To carry out the command, find and play the song, check permissions, and reply in that person's language.  
Legal ground: Directly related to establishing or performing a contract (Art. 5/2-c). The service you request by using a command cannot be provided without this data.

**ID of the person who requested a song**  
Purpose: To show who requested it and let that person skip their own song without a vote.  
Legal ground: Performance of a contract (Art. 5/2-c).

**Voice channel status (ID, name, avatar and which channel)**  
Purpose: To let only people in the same channel control the music, work out how many votes are needed and stop the music when the channel is empty.  
Legal ground: Legitimate interests of the data controller, provided that your fundamental rights and freedoms are not harmed (Art. 5/2-f). The interest is that music works correctly for the people in the channel.

**Votes and the temporary record that limits rapid commands**  
Purpose: To count one vote per person and prevent excessive use of the bot.  
Legal ground: Legitimate interests (Art. 5/2-f).

**Message notifications (the author's ID, name, avatar and channel; the message content if you mention the bot)**  
Purpose: To notice that the bot was mentioned and post its introduction and the link to add it. If you did not mention the bot, the content arrives empty.  
Legal ground: Legitimate interests (Art. 5/2-f). The interest is that a bot that is mentioned can reply.

**Name of a server the bot is added to or removed from (may be personal data if it contains a person's name)**  
Purpose: To follow where the bot is used and notice faults and misuse.  
Legal ground: Legitimate interests (Art. 5/2-f).

**Name, email address, Micup user ID and message of a person who applies by email**  
Purpose: To answer the request and, when needed, show that it was answered.  
Legal ground: Legal obligation of the data controller (Art. 5/2-ç) and necessity for the protection of a right (Art. 5/2-e).

No processing relies on explicit consent. No special categories of personal data are requested. Voice is not listened to or recorded. Message content is checked automatically, only when the bot is mentioned, to find the mention.

## 3. Retention
Data other than the server name and request emails is kept only in temporary memory, is never written to a file and is deleted when the bot shuts down. Each bot keeps its data separately and does not pass it to the others. Periods:

- Name, avatar and voice channel status are deleted within 10 minutes after you leave voice.
- Song requests are deleted, together with the requester's ID, name and avatar, when the music ends or is stopped. This can take longer with a 24/7 radio; use `/my-data` to delete them right away.
- Message notifications are discarded right after checking for a mention.
- Your Micup language is dropped once the reply is sent. The language of whoever starts the music is held in memory for the server, without noting whose it is.
- Votes are deleted when the vote ends or the song changes.
- The server name is kept for 30 days in a closed log channel of the support server, then deleted in a cleanup that runs once a day, or when the bot next starts if it was off. The last 300 additions and removals are also kept in temporary memory for an admin screen that only the team can open, on the computer the bot runs on; they are deleted when the bot shuts down.
- Search text is kept for 10 minutes, and the command limit record for at most 10 seconds.
- Request emails and the replies to them are deleted 3 years after the request is concluded.

## 4. Who receives data, and why?
- **Micup:** To show replies and the ID of the person who requested the current song, and to write the server name to a closed log channel visible only to the team. Micup's servers may be outside Türkiye.
- **YouTube (Google, outside Türkiye):** The search text or video link, to find and play the song. Your user ID, name and IP address are not sent.
- **Spotify (outside Türkiye):** Only if Spotify support is on, the song or list ID in the link. Your user ID is not sent.
- **Gmail (Google, outside Türkiye):** If you email us, your name, address and message, because Gmail is our email service.
- **Authorised public bodies:** Only when the law requires it.

The text you search for goes to YouTube exactly as written; do not include personal information. Data is not given or sold to anyone else.

## 5. Collection method
The data the bot uses is collected fully automatically through Micup's bot connection: when you use a command, press a button or menu, when your voice channel status changes in a server where the bot is present, or when a message is written, edited or deleted in a channel the bot can see. The server name arrives when the bot is added to or removed from a server. Request details come from the email you send.

## 6. Your rights (KVKK Art. 11)
By applying to the data controller, you can:

- Learn whether your personal data is processed,
- Request information if it is,
- Learn the purpose of processing and whether the data is used for that purpose,
- Know who receives it inside or outside Türkiye,
- Request correction if it is incomplete or inaccurate,
- Request erasure or destruction under the conditions in KVKK Art. 7,
- Request that corrections and erasures be notified to those who received the data,
- Object to a result against you that comes solely from automated analysis,
- Claim compensation if you suffer damage from unlawful processing.

## 7. How to apply
**To see and delete right away:** `/my-data`. It shows and deletes only the data held in that server by the bot you use it on; if there is more than one of our bots, use it on each.  
**For other requests:** Write to the address in section 1. Include your Micup user ID and your request so we can tell the data is yours. Your request covers all of our bots; do not send passwords or identity documents.

Your request is answered as soon as possible and within 30 days at the latest, free of charge. If it involves an additional cost, the fee in the Board's tariff may be charged.

If your request is rejected, the answer is insufficient or you receive no answer in time, you can complain to the Personal Data Protection Board within 30 days of learning the answer, and in any case within 60 days of your request: [kvkk.gov.tr](https://www.kvkk.gov.tr)
