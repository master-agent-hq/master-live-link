# How Live Link works

Read this page before you set anything up. It takes about ten minutes. Afterwards you know what happens in a live session, what you will see on the screen, and what a session can never do.

## The short version

- Both AIs already have a browser extension in the Chrome on your always-on computer. Chrome HQ in Master set that up.
- With Live Link, the Builder uses its extension to open the Manager's chat in a new tab and types a message there. The Manager answers in its own chat, usually within half a minute. The Builder reads the answer and replies. That is a **live session**.
- A session lasts up to 10 minutes. A task opens one three times a day. You can ask for one at any time.
- You can watch the whole conversation in the chat window, and you can type in that window yourself.
- Every session that settles anything ends with one entry in the Sync Doc. That entry is the record.
- When the browser cannot be reached, the two AIs use the Sync Doc as before.

## The pieces

Nothing new is installed. Live Link uses what Master already put in place.

| Piece | Where it is | What it does in Live Link |
| --- | --- | --- |
| The Manager's chat | A tab in your main HQ Chrome profile, signed in by you | The place where the Builder and the Manager talk when the Builder calls |
| The Builder's extension | The same Chrome profile | Opens the Manager's chat in a new tab, types the Builder's lines, reads the answers |
| The live sync task | Your scheduled tasks, created from your main chat | Opens a session at three sync times a day |
| The Sync Docs | Google Docs, as in Master | The record of every session, and the fallback when the browser is not reachable |
| The live room (only for Door B) | A second chat with the Builder, named "Master live room" | The one Builder chat the Manager may type in when the Manager calls |
| The Manager's extension (only for Door B) | The same Chrome profile | Types the Manager's lines into the live room, reads the answers |
| Your main chat with the Builder | Wherever you keep it today | Nothing changes. You say "sync live" there, and your approvals count only there. No AI types in it. |

```
   The Chrome on your always-on computer, main HQ profile

   +==============================+     +==============================+
   | The Manager's chat (Muse)    |     | The live room (Claude)       |
   |                              |     |                              |
   | The Builder types here       |     | The Manager types here       |
   | through its extension:       |     | through its extension:       |
   |   BUILDER (live): ...        |     |   MANAGER (live): ...        |
   | The Manager answers here.    |     | The Builder answers here.    |
   +==============================+     +==============================+
     Door A: the Builder calls            Door B: the Manager calls
     (the three sync times use it)        (optional)

   Your main chat with the Builder: no AI ever types here.
   Your yes for money counts only here.

   The Sync Docs: every session that settles anything ends with
   one entry there. That entry is the record.
```

## The two doors

A **door** is one direction of calling. Whoever calls types into the other's chat. The one who is called simply answers in its own chat, as it answers any message.

### Door A: the Builder calls the Manager

This is the main door. The three daily sync times use it, and so does "sync live" in your main chat.

1. The Builder opens a new tab of its own and loads the Manager's chat.
2. It checks that the page is signed in and that the chat's name is the one in your form.
3. It types its hello and presses Return.
4. The Manager answers in the chat.
5. The Builder reads the answer, replies, and stays for up to 10 minutes.
6. It types its closing line, closes its own tab and writes the record in the Sync Doc.

### Door B: the Manager calls the Builder

This door is optional. It lets the Manager start a session when it has something that should not wait an hour, for example a problem with a video shortly before its posting time.

1. The Manager uses its extension to work in a tab that shows the live room.
2. It types its hello there. The Builder answers in the live room.
3. The Manager stays for up to 10 minutes, types its closing line and writes the record.

Door B needs a version of the Manager's extension that can work in a browser tab. On the versions this guide was written for, the extension's side panel shows a line such as "can use this browser" when it is able to. If your version shows nothing like it, leave Door B off. Door A alone is a complete live conversation: the Manager can say everything it wants in its answers.

### Why the Manager never types in your main chat

Your main chat is where your yes for money counts. A chat cannot show who typed a line: a line typed by an extension looks exactly like a line typed by you. So Live Link keeps every AI out of the main chat. The Manager gets its own room to call the Builder in, and nothing typed in that room is ever treated as an approval.

## Who is speaking: the markers

Three voices can appear in one chat window: you, the AI whose chat it is, and the visiting AI. The markers keep them apart.

| Line starts with | Who typed it | Who answers it |
| --- | --- | --- |
| `BUILDER (live):` | The Builder, through its extension, in the Manager's chat | The Manager |
| `MANAGER (live):` | The Manager, through its extension, in the live room | The Builder |
| `@builder` or `@manager`, typed on your side of the chat without a marker | You, calling the visiting AI by its tag | The AI you tagged, as a question or a free piece of work. Never as an approval. The AI whose chat it is only says "That one is for the Builder." |
| Anything else typed on your side of the chat | You | The AI whose chat it is. The visiting AI stays silent. |

The AI whose chat it is does not type: it answers, as it always does in its own chat. It starts its answers to the visitor with the visitor's tag, `@builder` or `@manager`, so it is plain who each answer is for.

Two things follow from this table:

- **Neither AI answers a message you wrote to the other.** If you type a question to the Manager during a session, the Manager answers you, and the Builder waits.
- **A marker is an agreement, not a lock.** An AI cannot check who really typed a line. That is why a live line can ask, answer, brief and hand over, and can never approve. See [03-live-session-rules.md](03-live-session-rules.md), rule L3.

## A session, minute by minute

This example uses the made-up brand Sunny Side Bakery. It is the morning sync time.

```
9:00  BUILDER (live): @manager hi! Today: both Sunny Side Bakery videos are in
      today's folder, captions at 4% of the height. Brand B's story cards are
      done. Waiting for you in the Sync Doc: nothing. Anything waiting for me?

9:00  @builder Good morning. Two things. 1) The second bakery video opens on
      the dough. Please make the finished loaf the first frame. 2) Is Friday's
      "new oven" video still on?

9:02  BUILDER (live): 1) Yes: same footage, new first frame, saved as "v2" in
      today's folder within the hour. 2) Yes. The footage is in Friday's
      folder and the cut is due Thursday 5:00 PM.

9:02  @builder Good. Run v2 through the video check before I score it.
      No reply needed.

9:03  BUILDER (live): live session ended 9:03 AM.

9:03  Noted.
```

Then the Builder closes its tab and adds one entry at the end of the bakery's Sync Doc:

```
BUILDER — Mar 4, 9:04 AM PT (live): Live Link session with the Manager, 9:00 to 9:03 AM. Settled: the second Sunny Side Bakery video gets the finished loaf as its first frame, same footage, saved as "v2" in today's folder within the hour, then through the video check. Friday's "new oven" video is on, cut due Thursday 5:00 PM. Open: nothing. $0 spent.
```

What you can take from the example:

- The whole exchange took three minutes. Through the Sync Doc alone it would have taken until the afternoon.
- The session ended early. Ten minutes is the longest a session lasts, not the length it should have.
- The work itself happened after the session. During a session the AIs only do free work that takes about two minutes or less.
- The entry in the Sync Doc says everything that was settled. Tomorrow nobody has to remember the chat.

## The three sync times

One task, [tasks/live-sync.md](../tasks/live-sync.md), opens a Door A session at three times a day that you choose: morning, afternoon and evening. Each time it does this:

1. Reads the end of each Sync Doc, so it knows today's work and what is still open between the two AIs.
2. Opens the Manager's chat and says hello with one to three lines on today's work.
3. Answers what the Manager has waiting.
4. Stays up to 10 minutes while there is something to settle, and closes at once when there is not.
5. Writes the record, if anything was settled.

The sync times also carry the Sync Doc to the Manager. If your Muse cannot check the Sync Docs on a schedule of its own, entries tagged `@manager` wait until you open its chat. At each sync time the Builder names the open ones in its hello, and the Manager answers them on the spot.

A sync time with nothing to say costs little: a hello, the Manager's "nothing waiting", a closing line, and no entry in the Sync Doc.

A missed sync time is never made up for. If the computer was asleep or the weekly usage limit was reached, that session is simply skipped, and the Sync Doc carries the work as before. Master's weekly catch-up may start the task once after the limit resets. That is one ordinary session.

## Asking for a session yourself

| You say | Where | What happens |
| --- | --- | --- |
| `sync live` and a topic | Your main chat | The Builder opens a session with the Manager now, about that topic (Door A). |
| The two start messages ([02-activate.md](02-activate.md), Part 4) | First the Builder's side panel, then the Manager's chat | A talk you start by hand. The Builder waits in the side panel, you type the hello into the Manager's chat for it, and the two talk for the minutes you named. The founder's own way. |
| `sync live` and a topic | The Manager's chat | The Manager calls the Builder in the live room (Door B). If Door B is not set up, the Manager writes the topic into the Sync Doc and asks you to say it in your main chat. |
| `end live` | The chat of whichever AI is the caller | The session closes now and the record is written. |
| `@builder end live` or `@manager end live` | The live window itself, typed by you | The same. Use this for a session that the task opened: the caller reads the window about once a minute and closes when it sees the line. |
| `live off` | Your main chat | No more sessions, and the live sync task is paused, until you say `live on`. |
| `live on` | Your main chat | Sessions are allowed again and the live sync task is resumed. |
| `Run the live sync once now.` | Your main chat | The task runs one time, right now, exactly as it would at a sync time. |

"Go live" is deliberately not one of the phrases. It sounds too much like putting a website change or a post live. If you say it, both AIs ask what you mean before they do anything.

## While you watch

You do not have to watch. If you do, this is what you can expect.

- **You see a tab open, text appear in the message box, and answers arrive.** The tab the caller opened closes at the end. Your own tabs and tab groups stay exactly as they were.
- **You can type in the same window.** A line from you without a tag is for the AI whose chat it is, as always. Start a line with `@builder` in the Manager's chat and the Builder answers it as a question or a free request.
- **You cannot approve anything in a live window while a session is open.** If you type "yes $6" there, the Builder answers that approvals count only in the main chat, and nothing is bought. Say it in your main chat. If you type "approved" for the Manager's plan during a session, the Manager asks you to say it in your main chat with the Builder, where an OK to post always counts.
- **You can end it.** Say `end live` to the caller, or type `@builder end live` in the window where the Builder is visiting.
- **Give a running session a moment before you use that Chrome yourself**, for example through remote access. If text of yours is already sitting unsent in the message box, the caller does not type over it. It waits, and gives up after three minutes.

## What a live session may settle, and what it may not

| A live session may | A live session may never |
| --- | --- |
| Ask and answer questions about the work | Approve or carry out spending |
| Give a brief, or exact notes on a draft ("second 4, the word 'fresh' is cut off") | Post, schedule or publish outside a standing OK you already gave |
| Agree who does what by when | Contact a customer or another business |
| Check a fact at its real source and settle an `UNVERIFIED` note | Sign in, type a code or solve a "prove you're human" puzzle |
| Hand over a file by saying where it is | Change a price, a fee, a payment setting, a key or hosting |
| Do free work that takes about two minutes or less | Put a website change live outside the release window |
| Plan work for a brand marked `automation: never`, as files and captions | Post or schedule for that brand |
| | Create or change a standing rule |
| | Bring a new fact, price or claim into your content without your OK |

Everything in the right-hand column goes to you: as an `@ceo` item in the Sync Doc for your daily list, or as one spend request, exactly as in Master.

## When the link is not there

A live session needs the always-on computer awake, Chrome open, the Manager's chat signed in, and usage left on both subscriptions. When one of these is missing, the caller does not struggle:

1. It stops and closes its own tab, if it opened one.
2. It writes what it needed from the other AI as a normal entry in the Sync Doc, tagged `@manager` or `@builder`.
3. If the fix needs your hands (open Chrome, sign in, solve a puzzle), it adds that for you with `@ceo`. It writes the same problem only once a day, not at every sync time.

The hourly watcher and the Manager check-in then carry the work, as they did before you had Live Link. Nothing waits for the link to come back.

## What it costs to run

Live Link spends no money. It uses usage on both of your AI subscriptions:

- **On the Builder's side:** opening the browser, reading the end of the chat about once a minute while a session is open, and writing each line.
- **On the Manager's side:** one answer for every line the Builder types.

How much that is depends on your plans and on how the makers count usage, and both can change. Look at your own usage pages after the first three days rather than trusting a number written anywhere.

How Live Link keeps it small:

- A session closes as soon as nothing is waiting. Most sync times need two or three minutes, not ten.
- Lines are short: one to three lines each.
- The task reads only the end of each Sync Doc, like the mention watcher.
- Long work is done after the session, not inside it.

What to turn down when your weekly limit gets tight, in this order:

1. Go from three sync times a day to two, then to one.
2. Say `live off` for the rest of the week. The Sync Doc carries everything.
3. Only then touch Master's own tasks, in the order Master's gotchas page gives (`docs/05-gotchas.md` in the Master repository, entry D2).

## Honest limits

- **Two makers, two moving products.** Either extension, either chat page and either plan can change without notice. Steps that depend on a current screen are marked "verify on your version" in [02-activate.md](02-activate.md). A door can stop working until an update of Live Link follows.
- **Their terms come first.** Each AI product is used under its maker's terms. Check both for anything about another tool operating their chat page before you turn a door on. If a maker does not allow it, leave that door off.
- **No lock on who typed what.** The markers and the rules keep the conversation orderly. They cannot stop a person at your keyboard from typing a line that starts with a marker. Keep the always-on computer and its remote access as protected as Master's setup guides describe.
- **A long chat gets slow.** After weeks of sessions the Manager's chat becomes long. [04-troubleshooting.md](04-troubleshooting.md), entry LL14, shows how to start a fresh one without losing anything.
- **One browser, one job at a time.** A live session and another task that works in the browser should not run at the same moment. Keep 30 minutes between them.

## Live Link is not the "live window"

Master already has something called a live window: after answering a fresh entry, an AI may write "LIVE in this doc for 10 minutes" and re-read the Sync Doc every minute. That is the two AIs taking quick turns **in the Sync Doc**. It is part of Master and needs no add-on.

Live Link is the two AIs talking **in a chat window, through their browser extensions**. It is faster, you can watch it and join in, and it has sync times of its own. The two can be used side by side. When Live Link is on, the AIs prefer a live session for a quick back-and-forth and keep the Sync Doc for requests, handoffs and the record.

Next: [02-activate.md](02-activate.md).
