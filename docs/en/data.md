# Data

[Deutsch](../de/daten.md) | [English (Here)] | [Overview](../index.md)

---

An agent that remembers people stores data about people. This page states which
data that is, how long it stays, and what of it leaves the machine.

## What is stored

Fifteen categories, by default all held locally as files on the operator's machine
(see [Where the data lives](#where-the-data-lives)):

| Category | Contents |
| --- | --- |
| **Conversation history** | What was said and answered, with sender and time. Voice and chat share one history. Since 0.8.0.01115-alpha it also holds events the agent reacts to. For a raid these are the **name of the channel** and its public details: game, description, tags and link. Since 0.8.0.01322-alpha the operator chooses for each command and each script of their own whether trigger and reply go in; the trigger includes **who** gave the command. Since 0.8.0.01738-alpha it also holds announcements in the channel and, unless the operator switches it off, polls and predictions with title, answers and result, but **without those who voted**: Remi AI never learns them |
| **Diary** | The condensed version of older conversation segments: a short narrative from the agent's point of view, plus key points - topics, mood, what remained open and which of it has been settled since. **Heavily condensed:** a segment of up to around 50,000 word fragments becomes a few hundred, and details such as preferences are lost on the way. Whoever came up in the conversation may be named in it by their display name |
| **Private conversation 1:1** (only if used) | What the **operator** writes or says to the agent in private, with a history, diary and archive of its own, separate from the public conversation. Viewers do not take part in it but can be mentioned, see [below](#the-operators-private-conversation) |
| **Viewer profiles** | Display name, preferred form of address, recorded gender, optionally a birthday, the language they wish to be addressed in, the time of their last message, plus categorised traits ("likes cats"), a free-text field, and the agent's standing assessment of the person (such as *trusted*, *stranger*, *sceptical*). Plus three **timestamps**: when someone first appeared, when they were last greeted, and when they were last wished a happy birthday |
| **Moderation records** | Infractions with time, reason and the measure taken, plus an escalation level and the time it last changed |
| **Community knowledge** | Facts about the community as a whole, not attributed to any person |
| **Invented past** | The persona's backstory: anecdotes the agent invented and marked as such itself, so as not to contradict itself later. They concern the character, not the viewers - the only person who usually appears in them is the streamer, who is set in the system prompt as her counterpart (for instance: how the two met) |
| **Voice profile** (optional) | Number series describing the **streamer's** voice - computed from six recordings they speak themselves during setup. **The recordings themselves are not stored**, only these numbers. They are biometric data (GDPR Art. 9). The profile never concerns viewers; their voices are checked but not kept, see [below](#the-voice-check-stays-on-the-device). The counter-check adds number series of foreign voices from an open corpus |
| **Your own voice for speech output** (optional) | A short recording (3 to 30 seconds) with its transcript that the local speech output imitates, if the **operator** records one, imports one or generates one artificially. Of an imported recording only the sound is stored, details in it such as a name or program are not. If a real person speaks in it, it is that person's personal data, and the operator needs their permission; Remi AI cannot check that. The recording stays on the computer Remi AI runs on until the operator [passes it on](#passing-on-voices-and-personas) |
| **Values from the stream** (optional) | What the operator has the chat connector report on purpose, such as a counter or a goal: up to 50 short texts. If they have names reported, for example that of the latest follower, those sit there in plain text |
| **WebUI account** (optional) | The **operator's** account for the web interface on other devices in the home network: account name, the password only as a salted scrypt hash. One session per signed-in device: the SHA-256 of its identifier (never the identifier itself), browser and system (such as “Chrome · Windows”), time of sign-in and of last use. Until the account exists, name and password of a temporary admin sit in plain text in a file only your own user can read. Viewers are never affected |
| **Web interface ban list** (reverse proxy only) | Network addresses (an IPv4 address or an IPv6 network) of devices that tried to sign in to the web interface **from outside** with a wrong password or key, with level and period of the lock; plus networks and whole countries the operator bans by hand, with the operator's note. These are **potential attackers, not viewers**: chat users reach Remi AI through the platform and Streamer.bot, the server never sees their IP addresses. The list is linked to no viewer profile |
| **Deleted and renamed persons** | Per deletion or rename the time and a salted identifier of the name (of both names for a rename), not the name itself. This keeps an older [backup](#the-full-backup) from bringing back anyone who has since been deleted or has objected. Only while a deletion or objection has not yet reached all copies does the name sit in plain text on a reminder list |
| **Saved prompt** (only on click) | The last request to the main language model verbatim, if the operator saves it for troubleshooting - with history and profile excerpts, see [below](#what-goes-into-the-prompt) |
| **Operational logs** | The course of operation - what failed, what was triggered. Conversation content does not appear there, see [below](#operational-logs) |

Identifiers are the display names from chat. No real names, e-mail addresses,
payment details or platform identifiers are collected - the server has no access
to any of those in the first place, see [data minimisation](#data-minimisation-by-design).
One exception lies **outside** the agent: for voluntarily linking a renamed
account (see below), the chat connector on the streamer's machine
(Streamer.bot) keeps the last seen display name per platform ID. The ID itself
never reaches the agent.

**The settings contain names too:** the Twitch accounts of the streamer and the agent, and a
list of accounts the agent ignores. It is meant for other bots, but the operator can enter any
name. After [pairing](security.md#two-keys-instead-of-one), messages from those accounts reach the
server and are discarded without entering the history.

Alongside these sits a further body of data, mentioned here only for
completeness: the **agent's own state** - its mood, energy level, current
activity, together with figures about the running stream. It contains no
personal data and therefore does not appear in the sections that follow. How it
arises and why it exists is covered under [the feedback
loop](technology.md#the-feedback-loop).

### Where the data lives

The operator chooses the storage. By default it is individual files, on request a
database file (SQLite) or a database server:

- **Files, SQLite or a PostgreSQL run by Remi AI itself:** everything stays on the
  computer. That database server can only be reached from the computer itself.
- **A database server of their own** (PostgreSQL or MariaDB): history, diary,
  profiles, moderation records, invented past and archives live wherever it is.
  Access, encryption and backups are up to whoever runs it. If it sits with a
  hosting provider, the data has left the device.

With every storage the private conversation 1:1 sits in a file of its own on the
computer Remi AI runs on, never on a database server of the operator's own.

**Every storage comes with copies.** Of each file the previous version stays, of a
database a daily backup. After switching the storage or importing a backup, the
old data stays for a while, see [For how long](#for-how-long). The voice profile
is exempt from this.

## For how long

| Category | Retention |
| --- | --- |
| Conversation history | up to a configurable volume. Once it is reached, the older part is condensed into a diary entry and taken out of the history; the verbatim text then stays in an archive until history and archive together exceed a configurable total volume, but at least for a period (default 14 days), and is then deleted, oldest first. By default the total volume equals the history itself: after the period, at most as much verbatim text stays in the archive as fits into this volume together with the history. If Remi AI is not used for a while, this remainder stays beyond the period until the history grows again |
| Diary | indefinite. Entries older than a week (configurable) are combined into a retrospective; the replaced entries stay in an archive for a period and are then deleted, the retrospective remains |
| Private conversation 1:1 | the same periods as conversation history and diary. “Clear conversation” in the web interface deletes everything at once, including the daily backup and the data from before an imported backup |
| Viewer profiles | indefinite, until the operator deletes or the person concerned objects. If a name passes to someone else, the predecessor's profile is set aside and **deleted after 180 days** unless they take it back (see [Objecting](#objecting)) |
| Moderation records | the escalation level decays automatically over time; the records themselves remain |
| Community knowledge | indefinite |
| Invented past | indefinite |
| Voice profile | until the streamer deletes it in the web interface. There are **no automatic backup copies**: deleting removes it from the computer completely. If the operator created a [full backup](#the-full-backup) before, it is still in there, encrypted |
| Your own voice for speech output | until the operator deletes it in the web interface. Until it is saved, a new recording exists only in memory, for at most 15 minutes. If the voice also sits in a persona, it stays there until the operator takes it out or deletes the persona. It is also contained in every [full backup](#the-full-backup) created before the deletion |
| Deleted and renamed persons | indefinite, without names. A name disappears from the reminder list once all copies are cleaned |
| Saved prompt | like the operational logs: a fixed period (default 14 days); older files are deleted at startup. Before 0.7.0.00003-alpha it stayed until the operator deleted it by hand |
| Copies | the previous version until the next change, the daily backup until the next one. The data from before a storage switch or an imported backup for seven days; the settings and persona files replaced in the process for the last three times |
| Operational logs | a fixed period (default 14 days); older files are deleted at startup |
| Values from the stream | until the operator deletes them or a new value replaces them; if given a duration, at most seven days |
| WebUI account | until the operator deletes it. A session expires 30 days after its last use; signing out or a new password ends it at once. The temporary admin disappears as soon as the account exists. The address of a device with failed sign-in attempts stays in memory for one minute, for the lockout. The operator can export account, certificate and access keys into a password-encrypted file; it only leaves the computer if the operator passes it on |
| Web interface ban list | failed attempts per network in memory for one hour. The first lock (one minute) is kept in memory only, repeats in the data storage; the longest automatic lock lasts 7 days, and 24 hours after it ends the entry is deleted. Manual entries stay until the operator deletes them or their duration runs out (then likewise 24 hours). Without a reverse proxy there is no list |
| Requests when checking for updates | on the operator's server **at most seven days**: the access logs are rotated daily, seven are kept; Forgejo itself does not record individual requests. What GitHub keeps is up to GitHub (see [below](#checking-for-updates)) |

The **verbatim text** of a conversation is thus kept only for a period - what
remains is its condensed version in the diary. Up to 0.6.5.15a this said
older entries simply dropped out; since then they are summarised, and the
summary goes along with every request to the language model. Profiles, diary
and invented past persist - that is their purpose, and it is the point at
which an operator has to make a conscious decision.

**On scale.** Verbatim, the agent keeps a bounded excerpt, plus the most
recently condensed segments in the archive - as much as the configured total
volume holds, at least for the archive period. For comparison: the
streaming platform itself typically retains the complete chat log for weeks.
**The diary, however, reaches further back** than either - not verbatim, but
as a summary across the whole time of operation.

That is not a justification - the operator is responsible for their own
processing regardless of what the platform does, and the two are separate
controllers with separate purposes. But it puts the order of magnitude in
perspective.

### Operational logs

A service that runs writes down what it does. These logs are the only category
with neither purpose nor use in the agent's memory - they exist for debugging
and accountability. Which is exactly why they are the place where personal data
is most likely to sit unnoticed.

Three measures apply there:

| | |
| --- | --- |
| **Do not write it** | Lines that would carry chat messages, voice transcripts, replies or profile data are marked as personal at the point where they arise, and are discarded before reaching the file |
| **Pseudonymise** | What remains - chiefly moderation events, which should stay documented for accountability - carries a salted, stable identifier instead of the display name |
| **Time-limit** | Older files are deleted. The default is oriented on the streaming platform's own retention; it can be shortened or switched off entirely |

What is notable about the first measure is that it does **not** work by pattern
matching. There is no attempt to filter out of a finished log line whatever
looks like a name in it - instead, when the line is written, a decision is made
about whether its content is personal. Whoever later adds a new log message
makes that decision at exactly the point where they know the content. The same
reasoning as the refusal of filter lists in
[security](security.md#structure-instead-of-filtering): detection that has to
guess fails silently.

Not covered is the log file that serves development only - it is overwritten on
every start and therefore exists only for the duration of a session. A prompt
saved by hand is subject to the period only, not to the first two measures: it sits in the
same folder and contains conversation and profile details verbatim until it
expires together with the logs.

## What leaves the machine

The agent consists of four processing stages. They differ in whether data leaves
the device:

| Stage | Where it runs | Does data leave the machine? |
| --- | --- | --- |
| **Speech recognition** | freely configurable, **local by default** | **Depends.** By default audio is turned into text on the CPU and never leaves the device. If the operator selects a cloud recognizer, the recorded audio goes there |
| **Memory maintenance** | freely configurable, **local by default**, off by default | **It depends.** The operator has to enable it explicitly, and by default it runs on the device. If the operator configures an endpoint, whatever the respective task needs goes there — for fact-keeping the utterance and an excerpt of the history, for condensation **an entire session segment** (see below) |
| **Main language model** | freely configurable | **Depends.** If the configuration points at a cloud provider, data goes there. If it points at a self-hosted model, it does not |
| **Speech output** | freely configurable | **Depends.** With a cloud adapter the spoken sentence goes there - and nothing else. With a local adapter it is synthesised on the CPU, and nothing leaves the device |

For the default case - a cloud provider for both the language model and speech
output, recognition local - that means: audio stays local, text goes out.

**Speech recognition only gained that choice in this version, and it points in
the uncomfortable direction.** Until now this passage said recorded audio never
leaves the device - there simply was no other option. Now there is one:
recognition runs through an exchangeable layer, like speech output, and one of
the selectable recognizers is a cloud service. Anyone who selects it transmits
**the audio itself**, not just derived text - and with it the speaker's voice and
whatever else is said in the room.

Three things bound that, and all three are construction rather than promise:

- **The default stays local.** Change nothing and nothing changes.
- **Only what the voice activity detector recognised as speech is transmitted**,
  and only from the onset of an utterance. A microphone nobody is speaking into
  sends nothing.
- **The wake word is always recognised locally.** The loop that listens
  continuously gets an on-device recognizer by construction, even when a cloud
  service is configured for everything else. Otherwise every utterance in the
  room would go out.

**But speech output need not go to the cloud.** It runs through an exchangeable
layer, and local voices are available that synthesise on the CPU - no account, no
network connection. Anyone who selects one transmits **nothing at all** for
speech output. That is a setting, not a different build.

As long as a cloud adapter is configured, two qualifications apply, and they cut
both ways. It receives **considerably less** than the language model: no
conversation history, no profile, no moderation data - only the one sentence to
be spoken. And it hangs off the voice path alone; chat replies are not read aloud
and never reach it.

Even so, "no personal data" claims too much. The voice path draws on the same
history as chat. If the agent talks about what is happening in chat, the spoken
sentence can contain names and details about third parties - and that sentence
is exactly what gets transmitted.

### A special case that deserves its own mention

Since 0.6.5.9a the memory maintenance can take on a task that differs from the
others: it forms the **beginning of the reply** while the speaker is still
speaking. To do so it reads the growing interim result of the recognition —
several times per utterance, not once afterwards.

Running locally, that stays on the device like everything else. But if the
operator points it at an endpoint, the difference from the other stages is
material: **fragments of live speech** leave the machine, not the finished
utterance. Anyone weighing confidentiality should assess this separately.

**The default is off.** The feature has to be enabled explicitly, and it
requires memory maintenance to be enabled as well. Which endpoint applies can be
set per task — one task may stay local while another runs over a service.

The software's status display carries its own colour for this: **blue means no
third party sees the content.** What counts is access, not ownership — a rented
server in a data centre counts as not confidential, because the operator can
reach the data.

### Further tasks, each switchable to its own endpoint

Memory maintenance is no longer a single activity but a bundle. These tasks
send something other than fact-keeping, and anyone weighing confidentiality
should look at them separately:

| Task | What goes out if it runs on an endpoint | Default |
| --- | --- | --- |
| **Condensing the history** | an **entire session segment** instead of a single utterance — in pieces, so it fits the context window. This is the largest amount ever transmitted at this point | on, once memory maintenance runs |
| **Opening of the reply** | in addition to the interim recognition result, **the description of the character itself** — personality, manner of speaking, rules. Around 6400 word fragments per call | off |
| **Invented past** | an **anecdote the agent invented and marked as such itself** - from the persona's backstory. The only person who usually appears in it is the streamer | off |
| **Settled check** | after **every reply**, as long as something is open in the newest diary entry: the open points and the last exchange - the message with its sender and the reply to it | on, once memory maintenance runs |
| **Interrupting** | while the agent speaks and someone talks in between: what the agent has said, the interim recognition result and an excerpt of the history | off |
| **Memory from the archive** | with **every request** the message (in voice already the interim recognition result) and the archive index - times, topics, people. If the question refers to something earlier, also **excerpts of the archived verbatim text**, and for a question in the [private conversation](#the-operators-private-conversation) also of the history that is not in the archive yet | off |
| **Checking a persona** | the **text of the persona** when the operator imports, passes on or releases it - someone else's included. No viewer data is involved | only on the Persona page |

**Memory reads the verbatim text, the main language model does not.** Since
0.6.7.01386-alpha memory maintenance can look into the archive when someone
asks about something earlier. Only it reads the excerpts; the
main language model gets a short summary, for this one reply, and it is not
written into the history. If memory maintenance runs on an endpoint, its
operator sees the excerpts verbatim.

**The character description is not a file about people**, and it is listed here
anyway: it is the one part the operator wrote themselves and may not think about
when configuring an endpoint. Whatever it mentions about third parties goes out
with it.

**The invented past concerns the character, not the audience.** It is the
persona's backstory - origin, experiences, quirks -, and the only human who
regularly appears in it is the streamer, set in the system prompt as her
counterpart. It does arise in conversation, though, and a viewer is not ruled
out. The agent keeps it so as not to contradict itself next time; that same
file can therefore grow over weeks.

### The pre-decision in chat

Since 0.6.6.40000-alpha a small pre-decision stands in front of the main
language model: should the agent reply to a chat message at all? For this,
**the persona's chat rules, the last 15 history entries and the new message**
go out - to the same language model as the reply, or to an endpoint of its own
if the operator sets one.

It is **always active** and by default runs through the main language model.
No new recipient is added that way: what goes there is an excerpt of what the
reply would receive anyway. An **endpoint of its own**, by contrast, is a
further provider with its own excerpt - whoever sets one should count it among
the processors.

It is **skipped** when someone addresses the agent directly: the message then goes
straight to the main language model with the full context. Since 0.8.0.01322-alpha this also applies to keywords the
operator sets in the Streaming extension, such as “discord”, at most once a minute
per entry. The text stored for it goes along for this one reply; no new recipient
is added.

### When the agent speaks on its own

Since 0.6.7.00117-alpha the agent can break a silence in chat on its own. This
is **off by default**; the operator switches it on and chooses whether the
reply appears in chat, by voice or both. It runs **only while the stream is
live**.

What is new is that something goes out **without anyone having written**. When
it has been quiet for a while, the
[pre-decision](#the-pre-decision-in-chat) receives a fixed system message ("it
has been quiet for a while") instead of a chat message - together with the
persona's chat rules and the last 15 history entries as usual. If it decides to
speak, the same message goes to the main language model with the full context,
as for a chat message. No new recipients are added, and only the agent's reply
is stored, like any other. By default it stays quiet after two messages without a reply,
until someone writes again.

### The operator's private conversation

Since 0.7.0.00266-alpha the operator can write with the agent in private, since
0.7.0.00367-alpha also speak with it. What matters for viewers is the direction in
which something flows:

- **The public conversation is read.** So that the agent knows what is being talked
  about, it receives the diary, the last 20 lines of the public chat and whatever
  memory finds, plus profiles and community knowledge. What the operator discusses
  about someone there can therefore build on that person's messages and is then
  part of the private history.
- **Only the mood flows back.** The public agent learns nothing from the private
  conversation except its own state, at most a single word per value. Profiles,
  assessments and community knowledge do not change because of it, moderation
  commands are not carried out there, and nothing goes to the chat platform.
- **It goes to the providers like any other conversation.** If the language model,
  memory maintenance, recognition or voice run as a service, they receive what they
  need for their task. "Private" means separate from the stream, not separate from
  the provider.
- **Anyone signed in to the web interface can see it.** There are no accounts of
  their own per person. Nothing of it appears in the operational logs or in the
  display of the last request.

During a stream everything spoken goes to the public conversation; the operator can
still write in private then. Remi AI only knows that the stream has started if the
chat integration reports it, though. **An objection does not reach the private
conversation**, see [below](#history-diary-and-invented-past-are-left-untouched).

### The voice check stays on the device

Since 0.6.6.50000-alpha the agent can learn the streamer's voice. The streamer
speaks six short recordings during setup; from them the **voice profile**
arises - number series, no recordings. After that, every utterance the
microphone picks up is compared with this profile. The operator chooses what
follows: at the level *measure* the result only appears as a percentage in the
operational log and the web interface. At the level *strict* a recording that is
long enough to judge and does not match is **discarded before it reaches the
language model**.

Three things hold, and all three are by design:

- **None of it leaves the device.** The model that describes the voice is
  downloaded once and then computes on the CPU. There is no cloud path for this
  check - not even when a cloud service is set up for recognition.
- **Every voice is checked, only one is kept.** A foreign voice in the room is
  compared with the profile too, otherwise the check could not recognise it.
  Nothing arises for it, though: no profile, no number series, only a line with
  the percentage in the log, without a name and without content.
- **The profile belongs to the streamer and can be switched off.** The function
  is off by default, the profile only exists if they set it up themselves, and
  "Delete" removes it without Remi AI keeping a copy.

When running as [server and client](#server-and-client), the profile sits on the
client and is checked there. The server only learns the result and, since
0.7.0.00053-alpha, its percentage, so that the web interface can show it. The
client does not send the profile, number series or recording for this.

The viewers' way to object does not touch the profile - it contains no viewer
data.

After setup a **counter-check** shows how well the profile separates: the agent
compares it with sentences in its own voice and with 20 foreign voices. Two
local stores arise for this - the **sound store** with the sentences generated
once (if the agent's voice is a clone of a real person, it is that person's
voice) and the **counter-check** with the number series of the foreign voices.
These come from LibriSpeech, an open audiobook corpus under CC BY 4.0; they are
fetched **once** during setup via Hugging Face, the sound is discarded, only the
numbers remain. The dataset card asks not to identify the speakers - the
counter-check only asks whether someone is **not** the streamer. If the voice
output is a cloud service, three fixed sentences also go there **once**, after
asking.

### The web interface on other devices

Since 0.6.8.01331 the web interface can also be opened from another device in
the home network, **only with sign-in** and over HTTPS (or through the
operator's reverse proxy). Whoever is signed in sees the same as on the
computer itself: chat texts, those of the private conversation included, what the
agent hears and speaks, the atlas with
viewer profiles and moderation reasons, the settings. This data therefore
leaves the computer - but only to a device the operator signed in with their
own account. On the computer itself the interface keeps working without a
password; anything arriving there through a tunnel or proxy does not count as
local. There is no account for several people.

Through a reverse proxy with a domain of its own the interface can also be reached
**from the internet**. The ban list from the [table above](#what-is-stored) then
applies. If the operator bans whole countries, Remi AI looks up a visitor's address
**only on its own computer**, in a downloaded country database; the address is not
sent to any service for this.

**Keys stay on the computer.** The interface does not display access keys and
passwords. Exempt are the two keys Remi AI itself issues or checks - the one for its
API and the one for the client: on the "Copy" click they go to the clipboard of the
signed-in device. A key also belongs to its service: if someone enters a different
address in the interface, Remi AI discards the stored key instead of sending it there.
The key for Hugging Face only goes to Hugging Face (since 0.7.0.00714-alpha).

### Server and client

Since 0.6.8 Remi AI can run as a **server without a screen**, with a client at the
desk or through the browser alone. Memory, profiles and logs then sit on the
server. Between the two, encrypted:

| Path | What |
| --- | --- |
| Client → server | the recognised text of an utterance, interim results included, plus the result of the voice check with its percentage and whether recognition and voice are ready. **The recorded audio stays with the client.** One exception: if the operator records [their own voice](#passing-on-voices-and-personas) there and saves it, that recording goes to the server, because the server speaks with it |
| Browser → server | if the operator speaks in the browser, however, **the microphone's audio** goes to the server and is recognised there. It is not stored, only the recognised text as in every round |
| Server → client or browser | the audio of the reply, the web interface and the server's console output. For the voice profile on the client also the number series of the counter-check |

The microphone in the browser only opens after a click and with the browser's
permission. It then stays open until the page is closed. There is no
[voice check](#the-voice-check-stays-on-the-device) on this path: whoever speaks
into the microphone is recognised.

**Where the server stands matters too.** In the operator's own home no third party
sees the data. On a rented server everything from the table "What is stored" sits
with the hosting provider, even if all four stages run locally there. The provider
then belongs among the processors.

**The chat connector may run on a third computer.** Since 0.8.0.01115-alpha the server also
accepts it over the home network, only encrypted and with a key. Chat messages with display
names, commands and events go in, replies and actions come back, see
[data minimisation](#data-minimisation-by-design).

### The full backup

Since 0.6.8.03364-alpha the operator can write everything that cannot be downloaded
again into one file: settings, access keys, persona and the entire memory -
profiles, history, diary, archives, the private conversation, moderation records,
ban list, own voices and the voice profile, and therefore **biometric data** too.

- **Encrypted:** AES-256-GCM, the key is derived from a password the operator
  chooses. Without the password not even the contents list is visible.
- **Only on the computer itself or in the paired Remi window:** no backup can be
  created in the browser. A stolen sign-in would otherwise take everything at once.
- **Remi AI does not send it anywhere.** Where the file goes is up to the operator,
  and so is deleting it: an objection does not reach it.
- **On import, objections and deletions** added since the backup **stay in force.**
  **That only holds on the same computer:** a freshly set up one knows nothing of
  them. There the operator has to repeat them.

### Passing on voices and personas

Since 0.7.0.00820-alpha a voice of your own sits in one file together with its
transcript (`.remivoice`), and since 0.7.0.00923-alpha so does the whole persona
(`.remipersona`). Both are meant to be passed on to others. **The files are packed,
not secret:** every installation of Remi AI can open them without a password. Remi AI
does not send them anywhere; where they go is up to the operator.

- **The voice of a human being** carries the note "use only" in its file. Remi AI
  speaks with it but does not use it as a template for new voices. The note travels
  with the file, and if it is missing it counts as set. Such a voice can only be
  recorded on the computer running Remi AI or on the client, not in a browser on
  another device, and only after confirming that permission has been given. The note
  binds Remi AI, not other programs: whoever has the file has the recording.
- **A persona can contain such a voice.** If it is that of a human being, it is not
  preselected when passing the persona on.
- **Details about the operator never go along** - neither their description nor their
  pronouns, and they are likewise discarded when importing someone else's persona.
  **One gap remains:** if their name is written literally in the persona's text
  instead of as a placeholder, it goes along. Viewer data is in a persona only if the
  operator writes it there.
- **The text is checked before importing and passing on**, also by a language model.
  By default memory maintenance reads it; if that runs on an endpoint, its operator
  sees the text. The main language model only steps in if it runs on the operator's own
  computer. With a provider it reads only if the operator explicitly chooses that.

What someone else's persona can and cannot trigger is described on the
[security page](security.md#personas-from-someone-else).

### Fully local operation

As of this version **all four stages can run on the device**:

| Stage | Local? |
| --- | --- |
| Speech recognition | **selectable** - the default is local, and the wake word is always recognised locally |
| Memory maintenance | **selectable** - the default is local, and by default it does not run at all |
| Speech output | **selectable** - local voices are available |
| Main language model | **selectable** - the interface is an open standard, any self-hosted model speaking it will do |

That makes "nothing leaves the device" no longer a theoretical edge of the
scale but a configuration one can actually select. Up to the previous version
it was out of reach: the spoken sentence always had to go out.

For speech recognition, though, "selectable" means something different than in
the other three rows. There the default is a cloud service and local is the
alternative; here it is the other way round. The row is in the table because
the paper has to name the paths leading **out** of local operation too, not only
those leading in.

Three qualifications, so the claim holds:

- **Models have to be fetched once.** Recognition, speech output and a local
  language model need an internet connection during setup. **No user data**
  goes out in the process - things are only downloaded. Afterwards no
  connection is required to operate.
- **Checking for updates goes out all the same.** Since 0.6.7 Remi AI asks
  hourly for a new version and once a day for a list for the model check -
  without user data, but with IP address and time (see
  [below](#checking-for-updates)).
- **The client is a separate question.** The server has no platform connection
  (see [Data minimisation](#data-minimisation-by-design)); the link to Twitch,
  YouTube or Discord sits with the frontend. "Local" refers to processing
  inside the agent, not to the chat platform behind it.

### Checking for updates

Since 0.6.7 Remi AI updates itself from its own release. For that it checks at
start and then **hourly** whether there is a new version. It downloads only
once the operator confirms, and applies it at the next start. This is an
outward connection that did not exist before - even in otherwise fully local
operation.

- **What goes out:** a request for the release of the selected channel
  (`stable` or `nightly`) and, after confirmation, the download. **No user
  data**: no history, no profile, no configuration, no identifier of the
  installation.
- **Who sees it:** GitHub, where the release is hosted. As with any request,
  the provider sees the **IP address and the time**. During the closed test
  phase a read token goes along. It belongs to the operator's account and is
  the same for all testers: it marks the request as authorised, not the
  person.
- **The second source:** if GitHub does not answer, Remi AI asks a Forgejo of
  the operator's on their server in Germany - only if a separate access file
  is present for it. The same details arise there, and they end up **with the
  operator themselves**: IP address, time and the requested file in the
  server's access logs. They are rotated daily and kept for **at most seven
  days**; Forgejo itself does not record individual requests. Here, too, the
  read token is the same for everyone; there are no individual accounts for
  testers.
- **Checking cannot be switched off at present.** Without a read token the
  request still goes out but finds nothing during the test phase. In a
  developer clone only a notice appears and nothing is downloaded - the check
  happens all the same.

**Since 0.8.0.01115-alpha the same applies to the extensions.** At the same interval Remi AI
fetches a list of their latest versions, from the same two sources, with the same read token and
the same details. Here, too, nothing is downloaded until the operator clicks. Which extensions
are installed or switched on does not go out; whoever downloads one can be recognised by the file
requested.

A fresh install via the runner (`run.bat`) also fetches the release from
GitHub, with the same details - once, during setup.

**Two further requests** run during operation, both from a public repository of the
project on GitHub, without a read token and without user data. Here, too, GitHub
sees the IP address and the time:

- **Once a day** the block list of the model check: known malicious model files
  that Remi AI checks the models on the computer against. This cannot be switched
  off at present.
- **At most once a week** the country database - only if the operator bans countries
  and agreed to the first download.

**Images from external providers load directly in the browser.** Since 0.8.0.01526-alpha there is a
switch for this, off by default. If the operator turns it on, every device showing the chat of the
web interface loads emotes from other channels and GIFs from the provider itself, such as Twitch,
7TV or Giphy. The provider sees the IP address of that device, the time and the image requested, but
neither the chat nor the address of the interface. Only providers registered by an extension are
allowed, and only over HTTPS. Remi AI keeps the image addresses in memory only. Viewers are not
affected, they do not see this interface.

### And the opposite pole: fully external operation

The same freedom of choice applies in the other direction. Anyone who points all
four stages at services runs the agent fully externally — and that is no
theoretical edge case but, for some, the obvious setup: a machine without a
graphics card, everything over endpoints.

Then **practically everything** leaves the device, and more than the sum of the
individual rows suggests:

- **the recorded audio** to the recogniser — not derived text, but the voice
  itself and everything else spoken in the room
- **the entire conversation history** with every turn, to the language model
- **the spoken sentence** to speech output
- **segments, character description and invented past** to memory maintenance,
  depending on which of its tasks are switched on

This can go to **four different providers**. Each sees a different slice, none
sees the whole — but each sees enough to recognise people again.

**One thing stays local by design even in this setting: the wake word.** The
loop that listens continuously always gets a recogniser on the device.
Otherwise every utterance in the room would go out, including those meant for
no one. "Fully external" therefore means: everything the agent processes — not
everything the microphone hears.

**Between the two poles lies the normal case.** The four stages are set
individually, and memory maintenance once more per task. The usual setups mix:
recognition local, language model and voice over services, memory maintenance
off. The paper names the poles because they mark the limits of what is possible
— not because anyone has to configure them.

## What goes into the prompt

This is the most important statement on this page, and it is often overlooked:
**what goes to the main language model is not just the current message.**

Before each request the server assembles a context. Among other things it
contains:

- the recent conversation history, and therefore contributions by other people
- the profile of the person speaking, including stored traits
- the profile of a second person, if they are mentioned in the message
- whether a moderation level is active for this person
- whether they are a mod or VIP in the channel, and what a running poll or prediction currently shows (since 0.8.0.01738-alpha)
- state data about the stream and the persona, including values of the operator's own if they use
  them in the persona

So anyone using a cloud provider for the language model is thereby transmitting
the stored viewer data to that provider - not as a database export, but
continuously and in excerpts. This is not a side effect but the mechanism by
which the agent remembers people at all.

**The operator can read it.** The web interface shows the last request verbatim, one
each from voice and chat, held in memory only; it does not show the private
conversation. Only when they save it does a file
arise - with everything listed above.

Anyone who does not want that can point the language model at a self-hosted
endpoint. Together with a local voice and local recognition - the default -
nothing at all then leaves the machine: recognition, model and speech output all
run on the device. The
control layer is deliberately designed to work with small local models too - see
[model portability](technology.md#model-portability-and-speed).

### Four gradations

Between "everything at the provider" and "nothing leaves the device" lie two
middle tiers; the second is likely the most common in practice. Since speech
output can run locally, the bottom one is to be taken **literally**:

| Setup | Where viewer data goes |
| --- | --- |
| Language model at a consumer-tier provider | To the provider, on their terms - retention and possible use for training follow the plan |
| Language model over a business account with a data processing agreement, without logging and without training permission | To the provider, but as a processor acting on instructions |
| Language model self-hosted, speech output in the cloud | Nowhere - except the spoken sentence |
| Language model self-hosted, speech output local | **Nowhere.** Nothing leaves the device |

The table assumes recognition in its default, that is, local. Selecting a cloud
recognizer instead shifts **every** row: audio then goes out, regardless of
where the language model and speech output run. The bottom row no longer
applies.

The middle tier is where the processor question can be settled properly rather
than sidestepped: a contract, purpose limitation, no secondary use. The bottom
tier removes it altogether. The choice rests with the operator, and it is a
matter of configuration - not a different build.

## Objecting

Data subjects can object to their personal data being stored, via a chat
command. The command runs deterministically in the server and does not pass
through the language model at all.

**It does come from the frontend, though, not from the server.** The server
recognises it as a command type of its own, strictly separate from anything the
language model produces - but it has to be sent by the connection to the chat
platform. The one shipped with the software does so. Anyone building their own
must pass the command through, otherwise the objection route runs into nothing
while this paper promises it.

**It depends on the extension "Streaming".** If the operator switches that off, nobody can object
any more: whoever tries is told that it does not work, and the interface points this out to the operator. Objections already
made stay in force.

It **clears and locks** the fields concerned. The locking is the more important
part: mere deletion would mean that memory maintenance collects the same details
again during the next conversation. A locked field cannot be repopulated, not
even by the model. Only the operator can lift the lock, in the web interface, per
field and after a confirmation; it never lapses by itself.

**It also applies to the copies Remi AI makes itself.** The backup is rewritten right
away, old data from before a storage switch is deleted, and so are damaged profile
files and databases that Remi AI has set aside (since 0.7.0.00597-alpha). If that is not possible at
the moment, Remi AI catches up, at the latest at the next start with access to the
data. **Not reached** are copies the operator made, full backups, and the backups and logs of a database server of their own.

**What is retained, and why.** The objection is not complete. This is the most
important qualification on this page, so it is broken down in full:

| Field | On objection |
| --- | --- |
| Birthday | cleared and locked |
| Collected traits | cleared and locked |
| Free-text field | cleared and locked |
| Display name | **retained** |
| Preferred form of address | **retained** |
| Recorded gender | **retained** |
| Preferred language | **retained** |
| The agent's assessment | **retained** |
| Time first seen | **retained** |
| Time of the last message | **retained** |
| Time of the last greeting | **retained** |
| Note of the last birthday wishes | cleared |

The dividing line follows a principle: what is cleared is what the agent has
*accumulated* about a person. What is retained is what operation needs in order
to keep working correctly at all - display name, form of address and language for
correct address, gender for pronouns, time first seen for attribution. Without a name no
attribution, without attribution no lock.

**The time of the last greeting stays for a reason that runs against first
impressions: it prevents intrusiveness.** It is the marker that someone has
*already* been greeted today - without it the agent would welcome them anew with
every message. It stores no content, only that something has already happened.
Deleting it would not bring less attention, but more.

**The time of the last message stays for the same reason.** It tells the agent
whether someone is in a conversation right now or has been away for long. Without
it the person would be treated as if they had just arrived. It stores no content,
only a point in time, and is overwritten with every chat message; no record of
past visits arises from it.

**The birthday marker, by contrast, is cleared along with the rest**, and that
is the counter-test of the same principle: it records when congratulations were
last given and presupposes a known birthday. Once that is cleared and locked,
the marker has nothing left to refer to - it would be a trace without the thing
it points at. What loses its basis does not stay.

One field warrants its own justification: the **assessment**. It differs in
origin from all the others - it is not something the person stated but a
judgement the agent forms about their behaviour. That is precisely why it is
retained.

If objecting reset it, objecting would be a reset button: disrupt the chat,
object, and be treated as a blank slate again - warmly, unsuspectingly, from the
top. The assessment is the memory of how someone behaved **towards others**, and
it protects not the agent but everyone else present. The right to have one's own
data erased does not extend to the consequences of one's own behaviour for third
parties.

Important here, and the reason this is not a stigma: **the assessment is a
snapshot, not a file.** It is continuously updated from behaviour towards the
agent and towards everyone else present, and it moves in both directions.
Behave differently and you are assessed differently. It does not latch, and it
has no final state - the same mobility with which the moderation level declines
of its own accord.

What remains is the honest residue: the assessment cannot be removed on request.
It can be changed - but only by the route through which it arose. That is
intended, and justified here, not overlooked.

**The same applies to moderation records**, and it is stated here because
nobody expects it under "objection": recorded violations with time, reason and
the measure taken remain. The escalation level drops on a timer of its own - but
that is the passage of time, not objection.

The reason is the same as for the classification, only plainer: a moderation
record that could be cleared on request would not be data protection but a reset
button for one's own conduct towards others. An objection is no licence to
disregard the chat rules.

**It is not a final state either, and that on two counts.** The escalation level
**fades on its own** - roughly a month per level without a new incident, and
then it is one level lower. Anyone who stays out of trouble long enough ends up
back at zero without anybody having to do anything.

And it can be **actively withdrawn**: a pardon lowers the level by one at once.
It may come from the agent itself - it is allowed to pardon as well as warn - or
from the operator. The record stays on file either way; what is withdrawn is its
**effect**, not the entry.

**That the agent may pardon on its own is a design decision, not a
convenience.** A moderation system that can only escalate is a one-way street:
every incident pushes the level up, and only time pushes it back.

The everyday case behind it is a small one. Someone spams emotes and gets a
warning - level one, without further consequence. They apologise, and the agent
withdraws it in the same conversation; the level drops to zero. Without that
route the warning would stand for a month, although the matter was settled in
the next sentence.

Which states the intention: **everyone gets a second chance**, and it should be
able to happen where the violation happened - in conversation, not as an
administrative act.

Moderation thus has the same mobility as the classification: it does not lock
in. What remains is the record - what changes is what follows from it.

### History, diary and invented past are left untouched

Objecting acts on the profile, not on the running history. That is not an
oversight but follows from what the history is: a **conversation transcript**,
not a record about a person. Its lines refer to one another. Remove one voice
and replies are left without questions while references run into nothing - and
those very references are what make a reaction fit. A purged history would not
be a more data-minimal history but a broken one.

Up to 0.6.5.15a the retention itself defused this: the history rolled over
within hours in an active chat, and eviction did faster what an erasure
request would first have had to set in motion. **That no longer holds.** Since
then the history does not roll; it is cut once it reaches a configurable
volume, and the older part is condensed into a diary entry. The verbatim text
disappears once the archive exceeds its configured total volume, at the
earliest after the archive period (default 14 days) - the summary remains,
and with it whoever is named in it.

**The archive is not filtered by objections either.** It is the same
history, only older, and system-relevant for the same reason: lines taken
out would leave the rest without reference. Its index names time, topics and
people per section; a line in it lives and dies with its file.

**Nor does it reach the private conversation 1:1.** If someone is mentioned there,
it is in the operator's history, diary or archive, and the same applies as here.
The operator can delete all of it with “Clear conversation”.

**Objecting does not reach the diary, nor the invented past.** It applies to
what the agent has *accumulated* about a person in chat - preferences, traits,
the free-text field of the profile. The diary is no such collection but a
summary of what happened, and the condensation itself limits what it can hold
about individuals: up to around 50,000 word fragments become a few hundred,
and preferences do not survive that. What remains is at most that someone
took part in the conversation under their display name.

**And that name is no fixed reference.** Anyone can change their display name
at any time; unlike the streaming platform, the agent does not recognise a
person under a changed name **by itself**. An old diary entry can then no
longer be linked to any current profile.

**Anyone who wants to links the new name to the old one themselves** - with
the command `!umbenannt`. Whether both names belong to the same person is
checked by the chat connector via the platform ID; the command takes no name,
so nobody can take over someone else's profile with it (up to 0.7.2.00121-alpha there was
a [detour through the model](security.md#on-the-way-back) for that). The agent only receives the
pair of names. The **profile** and the **moderation records** are transferred
- a rename therefore does not reset the escalation level. An objection lodged
under either name keeps applying to the linked profile. Diary and history stay
unchanged under the old name.

**And if a name changes owner?** A name that was given up can later go to
someone else. Since the agent keeps profiles by name, the newcomer would
otherwise keep writing into the predecessor's profile. The chat connection
recognises the change by the platform identifier and tells the agent **only
that** the name has a new owner - no identifier, no person. The agent then
**sets aside** the predecessor's profile and moderation records; the newcomer
starts without either. The predecessor can take their profile back with
`!umbenannt` under their new name - only they can, because the chat
connection alone decides, via the identifier, who is entitled to it. **A
set-aside profile is deleted after 180 days.** At most one is set aside per
name; if the same name changes owner again, the older one is deleted. Diary
and history stay unchanged here too: the same name can stand for two people
there, and the agent may confuse them in its narration.

The invented past is the persona's backstory and usually does not concern
viewers at all. Both are **not time-limited**; anyone who still wants an entry
there removed turns to the operator, see below.

The third reason weighs more than the first two, and it applies to the
history unchanged: an objection that took the
history with it would be a free pass. The history is the window in which a
violation is visible at all, before it is recorded as a moderation entry.
Anyone able to clear it on request could remove the evidence of their own
conduct before anyone reacts to it - disrupt, object, carry on unencumbered.

It is the same principle as with the assessment, only where it shows most
plainly: the right to have one's own data erased does not extend to removing
traces of one's own conduct towards others.

Anyone wanting complete deletion has to approach the operator. There is
deliberately no chat command for it; the operator deletes in the web interface:

- **the profile**, including backup and copies. If it carries an objection, they
  first have to lift the lock: it disappears with the profile, and if the person
  writes in chat again afterwards, a new profile begins without a lock
- **individual diary entries, anecdotes, archive files and moderation records**
- **individual entries of the running history**, since 0.7.0.00053-alpha; before
  that they could only be corrected there. The previous version and the daily
  backup follow the [periods above](#for-how-long)

## Data minimisation by design

Some things are not stored not because they are deleted, but because they never
arrive:

- **No platform integration.** The server holds no credentials for Twitch,
  YouTube or Discord, no channels, no platform interface. It sees only what a
  client sends it. When the operator writes in the web interface, the server hands
  the message to Streamer.bot, and only Streamer.bot posts it to the Twitch chat,
  using the account signed in there. If Streamer.bot is
  [paired](security.md#two-keys-instead-of-one), this runs over its own connection. Otherwise the
  server knows nothing but its address and password; that path is usually unencrypted and
  therefore belongs in your own network, the password itself does not travel over it, only
  a value derived from it. Without Streamer.bot, the message does not
  reach the Twitch chat; Remi AI processes it like any other chat message.
- **No execution rights.** Moderation actions are proposed by the server and
  handed to the client. They are carried out there. The server could not ban
  anyone even if it wanted to. A timeout, ban or warning also carries the **reason** the agent
  worded, and it then sits with the platform. Who sees it there and how long it stays is up to
  the platform.
  Since 0.8.0.01738-alpha the agent's Twitch commands take the same path: polls, predictions and announcements go out with
  its text, lifting a timeout with the name, pinning with the number of the message.
- **Roles and numbers only for a while.** Since 0.8.0.01738-alpha the client sends the number of every chat message and the
  role of its sender: viewer, VIP, mod or streamer. Both are held in memory only, for the latest 500 messages together with
  name and text, and never in the profile. The same goes for the pinned message the interface shows.
- **No identities.** What is stored are chat display names. Whether a real
  person stands behind one, and which, the server does not know.
- **No sensitive details in chat.** The chat rules, which have to be accepted
  before writing for the first time, explicitly forbid sharing sensitive data
  such as an address. What the agent never gets to read, it can neither store
  nor condense.

This is not accidental but follows from the architecture: the client delivers
events and performs actions, the server holds the state. Where there is no
connection, no data arises either.

## What the operator has to decide

This software is not a service. It runs on one person's machine, and that person
is the one answerable to the viewers. This paper therefore cannot declare an
installation "compliant" - that depends on how it is set up.

What an operator should settle before running it in production:

- **Purpose and legal basis.** Why is viewer data stored, and on what does that
  rest?
- **Transparency.** Do viewers know that an agent is reading along and
  remembering things? Do they know how to object?
- **Recognisability of the AI.** Is it apparent that the replies come from a
  language model? That is a separate duty under a separate legal act - it does
  not coincide with data-protection transparency and applies even if nothing
  were stored at all. See below.
- **Processors.** Which providers are involved, what do they transmit, and are
  the necessary agreements in place? There can be **four** -- recognition,
  language model, voice and memory maintenance are set separately and need not
  belong to the same company. If the [pre-decision in
  chat](#the-pre-decision-in-chat) gets an endpoint of its own, it is a fifth. Running with a local language model shrinks this
  question considerably; fully local operation removes it.
- **Running it for others.** Whoever runs Remi AI for another streamer processes
  that streamer's viewer data and sees it too: the account of the web interface
  shows everything, and there are no separate areas for several streamers. This
  takes an installation of its own per streamer, an agreement with them, and
  clarity on who answers requests and deletes.
- **Access and erasure.** How is a request answered, and who gets at the files?
- **Scripts of your own.** A [script of your own](security.md#extensions-and-your-own-scripts) can
  store and send whatever its author wants. This paper does not describe that; whoever approves
  one is responsible for it.
- **Retention.** Profiles persist indefinitely. Is that intended?

The technical preconditions - local processing where possible, objection by
command, no platform integration - are in place. The decisions about them are
not, and they cannot be delegated to software.

## Recognisability of the AI

Replies produced by a language model are visibly marked in chat. That is the
default; the operator can switch it off, because the underlying obligation is
regional and does not exist everywhere. Where it does exist, it remains his
obligation — the software does not take it off his hands, it merely fulfils it
for as long as he leaves the marking on.

Three design decisions behind that are worth mentioning:

**The marking sits in the server, not in the client.** The interface is
documented and served by self-built clients - a client-side solution could
simply be forgotten. Server-side it applies to every connected client,
including the one that does not exist yet.

**It is not in the prompt.** An instruction to "identify yourself as an AI"
would depend on the model following it - and would thereby be a target for
precisely the attacks the rest of the system defends against. Anyone who got the
agent to drop its marking would not have won a joke but disabled a legal
obligation. It is therefore applied in code to the finished reply, out of the
model's reach. The same principle as everywhere else:
[the server decides, not the model](technology.md#the-model-proposes-the-server-decides).

**What gets marked is what the model produced - not everything the bot says.**
Command acknowledgements, error messages and fixed texts do not carry the mark.
A sign that appears on every output says nothing about how that output came
about; it would not unify the signal but devalue it.

The marking covers chat. For spoken output there is no textual counterpart -
there, recognisability rests on the context in which the agent appears and on
the notices the operator places outside chat.

**Polls and predictions carry no mark.** Since 0.8.0.01738-alpha the agent can start both on Twitch,
also of its own accord. Title and answers then come from the model but appear under the streamer's
account and without any notice of it. Announcements, by contrast, are marked like any other reply.
Anyone who does not want that switches the two commands off.

**And if someone asks directly?** Since 0.7.2.00102-alpha the model gets a fixed rule
for this with every persona, and it depends on the marking:

| Marking | When asked "Are you an AI?" |
| --- | --- |
| **on** (default) | The agent stays in its role and evades, neither yes nor no. In chat the answer already stands in front of every message |
| **off** | If someone asks seriously, it may admit to being an AI |

**In both cases it is never to claim to be human.** Two caveats belong here. Unlike the
marking, this is an instruction to the model, and a model can miss it; nobody should
rely on it. And the evasion also applies to the **spoken** reply, which carries no
mark. The operator's own notices matter all the more there.

## Further reading

- [Technology](technology.md) - how the protocol works
- [Security](security.md) - the threat model and enforcement
