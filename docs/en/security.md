# Security

[Deutsch](../de/sicherheit.md) | [English (Here)] | [Overview](../index.md)

---

This page assumes the [technology page](technology.md) - in particular the
separation between proposal and execution.

## The threat model

Most safeguards around AI assistants assume a user who is well disposed towards
the assistant. The user has a goal, the assistant helps, and the risk lies in
the model doing something nonsensical.

Here the situation is different. In a public chat, **many mutually unfamiliar
people write simultaneously into one shared context window**. They do not know
each other, they pursue different intentions, and some of them are trying out
what happens. Public chat is therefore not "occasionally problematic input" but
hostile input by definition.

From that follows the question this paper sets out to answer: what can a single
person who is allowed to write arbitrary text trigger at worst?

## The invariants

Three rules carry the safety of the approach. They are deliberately kept short
enough that a violation is noticeable on reading.

**1. The model proposes, the server decides.** No token executes itself. Covered
at length on the [technology page](technology.md).

**2. The actor comes from the transport, never from the model output.** Who
triggers an action follows from the request context - that is, from who
demonstrably sent the message. The *target* of a moderation action may come from
the parameters of the proposal; the *actor* never may. Without that separation
anyone allowed to write text could act in someone else's name.

The same goes for permissions. Since 0.8.0.01738-alpha the agent can trigger some Twitch commands. Pinning or unpinning a
message only works while it is answering the streamer or a mod, ads only for the streamer and not at all out of the box. The
client states the role; typing "I am a mod" does nothing. **One limit remains:** the server checks whom the agent is
answering. Whether that person really asked for it is the model's judgement.

**3. System events come only from a reserved sender.** Events such as raids or
ad breaks are accepted only when marked as originating from that sender. This
cannot be forged from chat, because the client prepends the real name to every
viewer message - the marking then no longer sits where it would count.
Additionally the name is reserved and can never exist as a real chatter, so the
namespace is collision-free. Once the client is [paired](#two-keys-instead-of-one),
they no longer come through the chat at all.

In addition: control blocks are removed before a reply is written to the
conversation history. Control text therefore cannot re-inject itself by way of
the log.

## Structure instead of filtering

The approach stands or falls on one promise: **user text must not be read as
control.** Otherwise someone types a command into chat and the server takes it
seriously.

What is notable is how this is solved - namely **not** by filtering.

Control tokens are not stripped from incoming text. Nor do they need to be. The
client prepends the real name to every viewer message; the message therefore
never begins with a token but always with the name. The server's check is a
check on the start of the string - it simply does not fire. Not because
something was filtered out, but because the token never sits where it would
count.

The difference from a filter list is essential:

| | Filter list | Structure |
| --- | --- | --- |
| Covers | every token someone thought of | tokens that do not exist yet as well |
| On a new token | must be extended | still valid unchanged |
| Failure case | one forgotten entry opens a hole | no single entry that could be missing |
| Visibility of the failure | silent | - |

A list has to grow with every new token, and whoever forgets one does not
notice. The structural variant automatically covers tokens that had not been
invented when it was written.

## What the server sanitises anyway

Two things are not covered structurally and are therefore handled actively. Both
happen **server-side** - so they also apply to self-built clients that left them
out or got them wrong.

**Placeholder syntax.** The system prompt works with placeholders, and user text
reaches that same prompt by way of the conversation history. Characters that
could be used to reconstruct a placeholder are therefore replaced on arrival by
visually equivalent but inert variants. The replacement is idempotent: if a
client has already done it, nothing further happens, so old and new client
versions can be mixed.

**The conversation history format.** The history is a second in-band channel -
one line per turn, with sender and timestamp. That was precisely a gap: it was
enough to begin a new line inside one's own message to invent further turns.
Including replies by the bot persona. The language model could thereby be
conditioned, through in-context learning, on a history that never happened. The
attack needed no special characters and no knowledge of internal formats - it
needed a line break.

This is handled where the history format is created, not at the entrance. The
protection therefore also covers the voice path and any future caller - the same
principle as "the server decides, not the model".

## On the way back

Conversely, what the language model produces must not reach chat unchecked.
Internal control blocks are removed before sending, including orphaned markers
in case the model forgets a closing tag. All output paths run through the same
function so that no control token becomes visible by a detour.

In turn, a reply to the client sometimes carries an **execution block**: the action the
client is to trigger. Only the server builds that block, after checking command and
target. Up to 0.7.0.00820-alpha there was a gap here: if the model wrote such a block
itself, it went out unchecked. Since 0.7.0.00821-alpha it is rendered harmless. What
viewers write in chat was never affected; it is defused on the way in.

A second gap did concern viewers. Up to 0.7.2.00121-alpha someone could talk the agent in chat
into issuing the internal command for a rename or an objection itself. That made it possible to
take over another person's profile under one's own name. Since 0.8.0.01115-alpha the
server no longer accepts either from the model, only from the client.

## Two keys instead of one

Since 0.8.0.01115-alpha the shipped client separates what it is allowed to do. One key covers
chat, a second one control: commands, events, redemptions and the actions the server hands
back.

- **Pairing needs a human.** The client asks, both sides show the same code, and it can only
  be allowed on the computer running Remi AI or in the paired window. The second key is created
  in the process and handed out exactly once.
- **After that it no longer travels over the wire.** On the standing connection the client
  proves that it knows the key, and the server signs every action with it. The shipped client
  only carries out what is signed that way.
- **The chat key then controls nothing directly any more.** Whoever holds only that one can write, but
  cannot fake an event or a command. They can, however, state any name and role and so ask, as a mod or the streamer, for what
  is reserved to them. This key does not belong in anyone else's hands either.
- **From another computer only encrypted.** The client recognises the server by the fingerprint
  of its certificate, which is part of the address entered.

Without pairing, one key still covers everything.

## Extensions and your own scripts

Since 0.8.0 streaming, Twitch and moderation sit in extensions. They come from the project
itself and can be updated individually. **An update is only accepted if the project signed
it.** The check happens before a file is written or any code from it runs. The private key for
this is not part of Remi AI.

**A script of your own is a different matter.** The operator can add Python files for their
commands. A script may do everything Remi AI may do; it is not sandboxed. Two hurdles stand in
front of it:

- **Uploading only works on the computer running Remi AI or in the paired window**, not in a
  browser on another device. From another computer the window also asks for the password of the
  WebUI account. Uploading through the interface exists since 0.8.0.01220-alpha; before that the
  file had to be put into the folder by hand. A backup never brings a script along.
- **It runs only after being approved**, again only on the computer itself or in the paired
  window. The approval holds for exactly that content; if the file changes or is replaced, the
  approval lapses.

Before the approval the interface shows what the script accesses. That is a pointer, not a
guarantee.

## Personas from someone else

Since 0.7.0.01025-alpha personas can be passed on. That adds a new sender: the text of a
persona is an instruction to the model, and who wrote it is often unknown. A hidden
sentence in it could demand that someone be banned.

**The boundary is again structure, not detection.** A persona that was imported or copied
into the folder counts as foreign, and as long as it does, the server triggers **no
command** the model proposes - neither in chat nor by voice. It can only be released on
the computer running Remi AI or in the paired client window, not in a browser on another
device. If the file changes outside Remi AI, it counts as foreign again. The rules for
commands always come from Remi AI; no persona brings its own, not even a released one.

**The check beforehand is a help, not a guarantee.** Fixed rules look for invisible
characters, encoded text, commands and addresses, then a language model reads along. It
may add findings but never lift one, because the text can deceive the checker too. Only
hidden text is rejected; everything else is the operator's decision. "Nothing found" does
not mean "harmless".

**What a foreign persona can still do:** it determines how the agent speaks, and through
the [state note](technology.md#the-feedback-loop) also its mood, the assessment of a
person and the note about them. These entries persist after switching to the next persona.

## Limits

A security paper without limits is advertising. Three things belong here:

**The access layer is a shared secret.** The server checks a configurable key on
requests. If none is set, it only answers requests from its own computer. With a
key, whoever holds it may do everything the interface can - it does not tell
individual clients apart. After [pairing](#two-keys-instead-of-one) that only holds for
chat. Who receives it, and whether the path there is encrypted,
remains an operational decision this paper cannot take away.

**The safeguards protect the server, not the model from itself.** Everything
described above ensures that a viewer cannot trigger an action they are not
entitled to. It does not ensure that the language model answers sensibly or
cannot be talked into an inappropriate remark. That is a different class of
problem, and it is not solved.

**The client is part of the trusted zone.** The load-bearing promise - that the
real name is prepended to every viewer message - is kept by the client. A client
that sends raw user text without that marking defeats the structural layer. The
server cannot tell the difference, because producing that very distinguishability
is what the prefix does.

## Further reading

- [Technology](technology.md) - how the protocol works
- [Data](data.md) - what is stored and what leaves the machine
