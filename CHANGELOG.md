# Changelog: Live Link

What changed in each version of Live Link, newest first. The version you have is the one line in the file [VERSION](VERSION).

## How to read an entry

Every entry has the same parts:

- **New** and **Changed**: what is different, in plain words.
- **Files with a changed prompt**: the task or the messages whose wording changed. A scheduled task keeps its old prompt until it is replaced, and a chat keeps the message it was given. So these are the files you have to act on.
- **What you need to do**: the steps, or "Nothing".

The steps after any update are always the same and are written out at the end of [docs/02-activate.md](docs/02-activate.md), under "After an update of Live Link".

## How versions are numbered

A version has three numbers, for example 1.2.3.

- **The first number** changes when part of the setup has to be done again.
- **The second number** changes when something new arrives or a prompt changes: refresh the task or paste a message again.
- **The third number** changes for corrections to the guides. Nothing to do.

---

## 1.1.0 (December 15, 2026)

- **New:** Live Link is free. The repository is public and needs no sign-in to copy or update.
- **Changed:** the licence. Free to use, change and share. Nobody may sell it.
- **Files with a changed prompt:** prompts/builder-live.md (one word: "public").
- **What you need to do:** Nothing.

## 1.0.0 - 2026-11-16

First release.

**New**

- Door A, the Builder calls the Manager: the Builder opens the Manager's chat in a new tab through its browser extension, types lines that start with `BUILDER (live):`, reads the answers, and stays up to 10 minutes.
- Door B, the Manager calls the Builder (optional): the Manager types lines that start with `MANAGER (live):` into a second chat with the Builder, the live room. No AI ever types in the CEO's main chat.
- The task "Live sync" ([tasks/live-sync.md](tasks/live-sync.md)): one session at each of three sync times a day, with a fallback to the Sync Doc when the browser, the chat or the usage is not there.
- The Live Link messages for both AIs ([prompts/builder-live.md](prompts/builder-live.md), [prompts/manager-live.md](prompts/manager-live.md)), with the phrases `sync live`, `end live`, `live off`, `live on`, `check Live Link` and `update Live Link`.
- The fifteen live rules, L1 to L15 ([docs/03-live-session-rules.md](docs/03-live-session-rules.md)). The centre of them: nothing said live is an approval, and every session that settles anything ends with one entry in the Sync Doc.
- The activation guide with three tests: the link test, the money test and the fallback test ([docs/02-activate.md](docs/02-activate.md)).
- The founder's own way to start a live talk by hand, in two messages: one to the Builder in the side panel of its extension, one typed into the Manager's chat ([docs/02-activate.md](docs/02-activate.md), Part 4). Checked by the founder on November 16, 2026. Both Live Link messages know it: the Builder has a third answer to its first question, `side panel`, and the phrase "start your engine". Tested from start to finish on November 17, 2026. The automatic talk (run once by hand) and Door B were checked the same day. The CEO may use their own words for the hello. Neither AI treats a line typed during the talk as a yes for money, and the Manager never tells the Builder that it is "cleared".
- The troubleshooting page, entries LL1 to LL29 ([docs/04-troubleshooting.md](docs/04-troubleshooting.md)).

**Files with a changed prompt**

- All three are new: `tasks/live-sync.md`, `prompts/builder-live.md`, `prompts/manager-live.md`.

**What you need to do**

- Follow the activation guide from top to bottom.

**Works with**

- A copy of Master whose render script knows the option `--from`.
- Two lines in your form, `manager_chat_url` and `manager_chat_name`. The activation guide shows how to add them if your form does not have them yet.

**Not in this version yet**

- Click-by-click steps for switching on the two extensions that are confirmed for every version of Chrome, Claude and Muse. The founder's own way to start a talk is in (Part 4, checked November 16, 2026). The general steps for the daily sync times and for Door B still say "verify on your version" at each click that depends on the screen.
