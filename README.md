# Live Link

Live Link is the free add-on to Master that lets the Builder (Claude) and the Manager (Muse) talk to each other live, through their browser extensions, in the Chrome on your always-on computer. You can watch every word, and you can join in.

Master is not affiliated with Anthropic or Meta. Claude and Muse belong to their own makers, and you use each of them under its own terms. Live Link is independent training material, like Master itself.

## What changes when you add it

In Master, the two AIs write to each other in the Sync Doc. The hourly watcher carries the Manager's requests to the Builder, so one question and its answer can take an hour, and a back-and-forth can take a day.

| | Master on its own | Master with Live Link |
| --- | --- | --- |
| How the two AIs reach each other | Entries in the Sync Doc | Entries in the Sync Doc, plus live sessions in the browser |
| How fast an exchange is | About one exchange an hour | Seconds per exchange, inside a session of up to 10 minutes |
| When they talk | When one of them writes an entry | At three sync times a day, and whenever you say "sync live" |
| Where you can watch | In the Sync Doc, afterwards | In the chat window, while it happens, and in the Sync Doc afterwards |
| The record | The Sync Doc | Still the Sync Doc. Every session that settles anything ends with one entry there. |

## What does not change

- **The 12 house rules.** A live session speeds up talk. It unlocks nothing: no spending, no posting outside a standing OK, no contact with customers, no sign-ins, no price changes.
- **Nothing said live is an approval.** Your yes for money counts only in your main chat with the Builder. No AI ever types in that chat.
- **The Sync Doc stays the record.** What is not written there is not agreed.
- **Master works without it.** When the browser cannot be reached, the two AIs fall back to the Sync Doc and nothing is lost.

## What is in this repository

| File | What it is |
| --- | --- |
| [docs/01-how-it-works.md](docs/01-how-it-works.md) | The idea, the two doors, a session minute by minute, what it costs to run, the honest limits |
| [docs/02-activate.md](docs/02-activate.md) | The setup, step by step, with a test conversation that proves the link works |
| [docs/03-live-session-rules.md](docs/03-live-session-rules.md) | The rules both AIs follow in a live session, with the reason for each |
| [docs/04-troubleshooting.md](docs/04-troubleshooting.md) | What can go wrong, why, and the fix |
| [tasks/live-sync.md](tasks/live-sync.md) | The task that opens a live session three times a day |
| [prompts/builder-live.md](prompts/builder-live.md) | The message that teaches the Builder the Live Link rules |
| [prompts/manager-live.md](prompts/manager-live.md) | The message that teaches the Manager the Live Link rules |
| [CHANGELOG.md](CHANGELOG.md), [VERSION](VERSION) | What changed in each version, and which version you have |
| [LICENSE.md](LICENSE.md) | The terms for using this repository |

## What you need

- **Master, installed and in daily use.** The Sync Docs exist, both first messages are pasted, and the mention watcher is on. Live Link falls back on all of that, so it comes second, never first.
- **A current copy of Master.** Its render script has to know the option `--from`, which reads an add-on folder. Part 3 of the activation guide shows at once whether yours does. If it does not, update Master first. Live Link uses two lines that are already at the end of your form (`my-business/master.config.yaml`): `manager_chat_url` and `manager_chat_name`, the address and the name of the Manager's chat. (A form made before those lines existed gets them in the activation guide, Part 2c.)
- **Chrome HQ, finished for your main profile.** Both AI extensions are installed, signed in by you and pinned. The guide is `docs/setup/chrome-hq.md` in the Master repository.
- **The always-on computer, awake, with Chrome open.** A live session happens in that Chrome. Minimized is fine. Closed is not.
- **Your own Claude and Muse subscriptions**, with their browser extensions and, for the Builder, scheduled tasks. Plans and features change: check what yours include.
- **For the second door only:** a version of the Manager's extension that can work in a browser tab. If yours cannot, the first door alone gives you a complete live conversation.
- **About 45 minutes** for the setup and the tests.

## What it costs to run

Running Live Link costs no money: it spends nothing and asks for nothing. If either AI ever asks to spend something during a live session, the answer is the same as everywhere in Master: nothing is spent without your yes, with the amount named first, in your main chat.

It does use more of your AI subscriptions' usage than a Sync Doc entry does. During a session the Builder reads the chat window about once a minute, and the Manager writes an answer for every line. Three sessions a day add up over a week. [docs/01-how-it-works.md](docs/01-how-it-works.md) shows how to keep that small and what to turn down first when your weekly limit gets tight.

## Set it up

1. Read [docs/01-how-it-works.md](docs/01-how-it-works.md). Ten minutes. You will know what you are about to switch on.
2. Follow [docs/02-activate.md](docs/02-activate.md) from top to bottom. Part 6 holds three tests. Do not skip the second one: it shows you that a live session cannot approve money.
3. Skim [docs/03-live-session-rules.md](docs/03-live-session-rules.md), so you know what you should and should not see when you watch.
4. Keep [docs/04-troubleshooting.md](docs/04-troubleshooting.md) for the day something looks wrong.

## The rules of a live session, on one screen

1. Every line an AI types in the other's chat starts with its name: `BUILDER (live):` or `MANAGER (live):`.
2. Each AI answers only what is addressed to it. Neither answers a message you wrote to the other.
3. Nothing said live is an approval. Approvals come from you, in your main chat.
4. No AI ever types in your main chat.
5. A session lasts up to 10 minutes. It is extended only while work is moving, and never beyond 30 minutes.
6. A session that settles anything ends with one entry in the Sync Doc, ending with what was spent.
7. New tab only, close only your own, never touch the CEO's tabs or tab groups.
8. At a sign-in page, a code box, a "prove you're human" puzzle, a permission request or a payment window: stop, close your own tab, fall back to the Sync Doc, tell the CEO.

The full text, with the reason for each rule, is [docs/03-live-session-rules.md](docs/03-live-session-rules.md).

## Words used here

| Word | Meaning |
| --- | --- |
| **Live Link** | This add-on: the two AIs talking live through their browser extensions. |
| **Live session** | One conversation between the two AIs in a chat window, up to 10 minutes long. |
| **Door** | One direction of calling. Door A: the Builder calls the Manager. Door B: the Manager calls the Builder. |
| **The caller, the host** | The caller opens the session and types into the other's chat. The host answers in its own chat. |
| **Marker** | The fixed start of every line an AI types in the other's chat: `BUILDER (live):` or `MANAGER (live):`. |
| **Hello** | The first line of a session: the marker, a greeting, one to three lines on today's work, and "Anything waiting for me?" |
| **Sync time** | One of the three times a day when the live sync task opens a session by itself. |
| **Live room** | A second chat with the Builder, named "Master live room". It is the only Builder chat the Manager may type in. |
| **Main chat** | Your own ongoing chat with the Builder, as in Master. Approvals count only there. Live Link never touches it. |
| **Record** | The one Sync Doc entry a session leaves behind. |

Everything else (the CEO, the Builder, the Manager, Sync Doc, task, standing OK, ready copy, your form) means what it means in Master.

## Updates

Improvements to Live Link are published in this repository. To see whether one is waiting, say in your main chat:

```
check Live Link
```

The Builder compares your copy with the repository and tells you in three lines what is new. It brings nothing in until you say `update Live Link`. What to do after an update (make the ready copies again, refresh the task) is at the end of [docs/02-activate.md](docs/02-activate.md).

How often updates come is not promised. Live Link is free, so there is nothing to renew.

## If you need help

1. Look for what you see in [docs/04-troubleshooting.md](docs/04-troubleshooting.md).
2. Ask the Builder in your main chat: "Why did the last live sync end the way it did?" It reads its own record and tells you.
3. Write to hello@oyom.ai. Say which version you have (the file `VERSION`), what you did and what you saw. Never send a password, a code, a key or a screenshot that shows one.

## Honest limits

- **Live Link depends on features of two products that Master does not make.** Either maker can change its extension, its chat page or its plans at any time. A step in the guide can then look different, and a door can stop working until an update of Live Link follows. Steps that depend on a current screen are marked "verify on your version".
- **Each AI product has its own terms.** Before you turn Live Link on, read the current terms and usage rules of both products for anything about letting another tool operate their chat page. If one of them does not allow it, leave that door off. Following each platform's rules is house rule 6, and it applies here too.
- **An AI cannot prove who typed a line in a chat window.** The markers are an agreement, not a lock. That is the reason for the rule that nothing said live is an approval, and for keeping every AI out of your main chat.
- **No promise about results.** Live Link makes the two AIs faster at talking to each other. It makes no promise about income, followers, views or growth.
- **A session can fail.** A signed-out chat, a closed browser or a used-up weekly limit ends it. The AIs then use the Sync Doc and say what you need to do.

## Licence

Your use of this repository is covered by [LICENSE.md](LICENSE.md). In short: free to use, change and share. Nobody may sell it.
