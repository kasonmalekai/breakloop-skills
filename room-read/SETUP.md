# What your room asked: setup

Your last webinar's chat goes in. Back comes every question and doubt your room raised, ranked by how many people raised it, with the real lines and the minute each came up. Then ad and video ideas that answer the top ones, in your room's words, and the one part of your class to fix first.

You need a webinar or live class that has already run. If you haven't run one yet, save the chat after your first.

## 1. Turn on file creation
In Claude, open **Settings → Capabilities** and make sure **Create and edit files** is on. Skills need it.

## 2. Upload the skill
Go to **claude.ai/plugins**, click **Add**, then **Upload plugin**, pick `room-read.zip` and click **Upload**. Don't unzip it first.

## 3. Get your chat export
Look on the past session's page for anything called chat log, chat history, chat transcript or chat export. Some exports give the times in UTC: if yours doesn't say the zone, the skill asks.

**What the right file looks like:** one row (or one line) for each chat message, with the time it was sent and the message text. A name or email column is fine: they're taken out before anything is read. A registrant list or an attendance report is a different file (see below).

If the file has no time on each message, it can't be put on your class's clock. The skill will tell you.

## 4. Use it
Open a new chat, attach the file, and say **"read my room"**. It asks once, in one message, for:
- what you sell and who buys it, in a line each;
- your class's name, and what people can do by the end;
- the steps you teach, in order;
- when you ask for the call (the minute, if you know it);
- when the class ran (the date too: many chat exports carry clock times only), how long, live or recorded, and who watches: your followers or strangers from ads;
- the minute you started the class proper, by the clock, and your time zone;
- your name and your team's names as they show in the chat. Then it reads every name in the chat and shows you, once, who it set aside, anyone who answered other people's questions or posted links that it still counted, and any two names that may be one person, and asks you to settle them. Nobody is counted as an attendee until you have. People are told apart by the name they typed under, so two people sharing one name can look like one: it asks you, and if you can't say, the read notes that count may be one person low;
- whether the room could see each other's chat messages, or only you;
- your voice: 3 to 5 of your posts, or a transcript of you talking (the class transcript below does this too). Without either, the ad openings and hooks come back plain and marked as not in your voice yet.

**Better with, if you have them** (none is needed):
- **The class recording's transcript, with times** (the biggest upgrade): shows which doubts you already answer, when and in what words, so the ad and video ideas come back finished in your words. It also shows the doubts your class never answers. Most recording tools export one as a .txt with times, an .srt or a .vtt. Send the transcript, not the video: Claude can't open a recording.
- **The attendance export:** shows how many were still in the room at your ask and where they left. Join and leave times are best. Minutes watched works too: then who came live is counted from the export's live or replay column, and if the export doesn't show that, the read says so and gives no came-live rate. A time zone in a column header ("Join Time (CST)") is read. You, your team and anyone set aside as spam are left out of its counts.
- **The question log,** if your platform keeps questions apart from the chat: more of what they asked.
- **More than one session's chat:** shows which concerns repeat week to week.

If you already have a `my-business.md` from another Breakloop skill, drop it in and it skips what it already knows.

## What you get back
- Every question and concern your room raised, merged and ranked by how many different people raised it, with the minute it first came up and the real lines.
- The minute people first asked how to work with you, and how many asked before your pitch.
- Where the questions bunched, and what you were teaching then.
- Where people left, and how many were in the room at your ask, if you give the attendance export.
- With the transcript: where your class answers each concern, and which ones it never answers.
- For each top concern: an ad idea and a video idea in your room's words, and where your next class answers it, with the one section to rebuild first.
- Your business file, for next time.

People in your room become numbers. Every line it shows you is read for names, places, employers, doctors and health details, which are taken out, and checked word for word against your file; a line about someone's health, money trouble or family is never shown, and the read says only once, with no detail, that the room raised a health worry. Nothing written for posting quotes anyone from your room, and the ads make statements: they don't put questions to the viewer. Read the quotes once yourself before you show the read to anyone. It reads your file without assuming its shape, tells you in one line which column it read as what, and asks before going on. It never guesses your time zone or your start: if your own "let's get started" in the chat disagrees with the time you gave, it shows you both and asks.
