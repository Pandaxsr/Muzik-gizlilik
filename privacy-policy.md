# Privacy Policy

Muzik is a music bot for Micup. The same team may run other music bots with different names on the same software. This text applies to every bot that shows it with `/privacy`, and explains which information the bot uses, why, and when it is deleted.  
Effective: 25 December 2026 • Version 8

**In short**

- The bot writes nothing about you to a file or a database.
- The bot receives the content of your message only when you mention it, and does not keep it. It does not listen to anyone in voice channels and records nothing.
- Your information is not sold or used for advertising or profiling.
- Use `/my-data` to see and delete your information.

## 1. Information used
This is kept only in the bot's temporary memory. All of it is deleted when the bot shuts down. If a server has more than one of our bots, each keeps its information separately and does not pass it to the others.

- **Your user ID, name and avatar:** Micup sends these with your commands and your voice channel status.
- **Your voice channel status:** Which voice channel you are in. In servers where the bot is present, this arrives even if you never use a command. The bot uses it to know who may control the music, how many people a vote needs and when the channel is empty.
- **Your Micup language:** When you use a command or press a button, Micup also sends the language you chose in the app. The bot uses it to choose the language of the reply and does not keep it linked to you. The language of whoever starts the music is held in memory for the server, to choose the player's language, without noting whose it is.
- **Songs you requested:** Who requested each queued and previous song.
- **Your votes:** Votes you cast, for example to skip a song.
- **Your search text:** What you type into `/play` and `/search`. It is kept without noting who typed it.
- **Message notifications:** Micup notifies the bot about messages written, edited and deleted in the channels it can see. A new message notification contains the author's ID, name and avatar, and the channel; if you did not mention the bot, the message content arrives empty. The bot only checks whether it was mentioned and discards the notification right away. If it was mentioned, it posts a message introducing itself in the channel.

## 2. Stored in files
Only server settings are written to files, never information about people.

- The server ID and the language chosen with `/language`
- If 24/7 is on: the voice channel ID, the chosen radio and the text channel ID

Each bot keeps its own records. The 24/7 record is deleted when 24/7 is turned off. The chosen language is kept while the bot is in the server. Both are deleted when the bot is removed from the server. If a file gets damaged, the backup made of it is deleted the first time the bot starts after 30 days.

**Technical logs:** These contain error codes and where in the code the error occurred, the name of a command that ended in an error, audio quality measurements, daily totals, and the name and time of each command used. Who used a command or in which server, user names, user IDs, search text and the songs played are not logged.

When the bot is added to or removed from a server, **the server's name** is also logged. These logs are kept in closed channels of Muzik's support server on Micup, visible only to the team. Recent entries are also kept in the bot's temporary memory and shown to the team in an admin screen that opens only on the computer the bot runs on.

## 3. When is it deleted?
- **Name, avatar and voice channel status:** Within 10 minutes after you leave voice. If you requested a song, your name and avatar are deleted together with that song's record.
- **Song requests:** When the music ends or is stopped. At most 25 previous songs are kept.
- **Message notifications:** Right after checking for a mention
- **Votes:** When the vote ends or the song changes
- **Search text:** After 10 minutes
- **Server name and entries in the log channels:** After 30 days, in a cleanup that runs once a day. If the bot is off at that time, they are deleted when it next starts.
- **Entries in the admin screen:** When the bot shuts down. At most the last 300 entries of each kind are kept.
- **The record that limits rapid commands:** After 10 seconds at most
- **Emails you send us:** 3 years after your request is concluded

## 4. What is visible in the channel
The message for the current song shows who requested it. That message is deleted when the song changes, and the requester is removed from it when the music ends. If the bot shuts down unexpectedly, the last message may remain.

Replies such as "added to the queue" stay in the channel, and Micup shows who used the command. The introduction the bot posts when you mention it also stays; it does not contain your name. The server's moderators can delete these messages.

## 5. Services that receive information
- **Micup:** All commands, replies and audio pass through Micup, which applies its own privacy policy: [micup.gg/yasal/gizlilik](https://micup.gg/yasal/gizlilik)
- **YouTube (Google):** Receives the search text or video link, but not who you are or your IP address. [Google Privacy Policy](https://policies.google.com/privacy)
- **Spotify:** Only if Spotify support is on, receives the song or list ID in the Spotify link you typed, but not who you are.
- **Radio streams:** See only the bot's own connection.
- **Gmail (Google):** If you email us, your name, address and message are kept in Gmail. They are used only to answer your request and to be able to show that we did.

How song images and links are opened depends on Micup and the site you visit. Do not type personal information into the search box; the text goes to YouTube exactly as written.

## 6. Your choices and rights
`/my-data` shows what the bot you use it on holds about you in this server. If you press "Delete my data", your ID is removed from the songs and votes in that bot. If the server has more than one of our bots, use the command on each of them.  
Your rights under the Turkish Personal Data Protection Law and how to use them are in `/kvkk`.  
Micup's rules set the minimum age for using Micup; the bot does not ask for or know your age.

## 7. Changes and contact
Before the bot starts using any new information, this text is updated with a new date and version.  
Responsible: Kıvanç Yılmaz  
Contact: pandalathspell@gmail.com
