# Troubleshooting Live Link

Something looks wrong. Find what you see in the table, then read that entry. Every entry has the same three parts: what you see, why it happens, and the fix.

Two things to know first:

- **Nothing here is an emergency.** When Live Link does not work, the two AIs use the Sync Doc, exactly as they did before you had it. No work is lost while you sort it out.
- **You can always switch it off.** Say `live off` in your main chat. The task is paused and no session opens until you say `live on`.

In every fix, the sign-ins and the permissions are yours. The AIs never sign in, never type a code, never solve a "prove you're human" puzzle, and never widen what their own extensions may do.

## Find your problem

| What you see | Entry |
| --- | --- |
| The render does not list the Live Link files, the ready copies are gone, or a copy shows double curly brackets | LL1 |
| The check or the render names the Manager's chat as missing or unfilled | LL2 |
| An AI answers its Live Link message with "Ready for the house rules." | LL3 |
| The Builder's extension says it cannot work on the Manager's chat site | LL4 |
| "Live Link not reachable: the browser cannot be reached" | LL5 |
| The Manager's chat shows a sign-in page, a code box or a puzzle | LL6 |
| "The Manager's chat was not found", or the Builder opened the wrong chat | LL7 |
| Sessions are skipped because "the window is not free" | LL8 |
| A window asks for a permission, offers an upgrade, or says a limit is reached | LL9 |
| A line was sent twice, or "a line will not send" | LL10 |
| An AI typed in the wrong place | LL11 |
| A chat cannot be named, or its name changed | LL12 |
| The Manager does not answer, or answers the Builder as if it were you | LL13 |
| The Manager's chat has become long and slow | LL14 |
| A session does not end | LL15 |
| An AI treated a live line as an approval | LL16 |
| Something was agreed live and is not in the Sync Doc | LL17 |
| A sync time was skipped | LL18 |
| A live session and another browser task got in each other's way | LL19 |
| The weekly usage limit is reached sooner than before | LL20 |
| The same "not reachable" line keeps coming back | LL21 |
| The Manager's extension does not say it can use this browser | LL22 |
| The Manager's side panel does not know its role | LL23 |
| The Manager calls too often | LL24 |
| After an update, the Live Link ready copies are gone or the task does the old thing | LL25 |
| `check Live Link` asks for a sign-in or says access is gone | LL26 |
| The steps in the guide do not match your screen | LL27 |
| A talk you started by hand does not begin | LL28 |
| The Manager says your file "did not pass a safety check" | LL29 |

---

## A. Getting set up

### LL1. The render does not list the Live Link files, the ready copies are gone, or a copy shows double curly brackets

- **Symptom:** After a render, the list has no `master-live-link/live-sync.md`, `builder-live.md` or `manager-live.md`. Or the folder `my-business/ready/master-live-link/` is empty, although the copies were there last week. Or you opened a file and still see words in double curly brackets.
- **Why:** One of three things. (1) The longer line, with `--from ../master-live-link`, has never been run on this computer, so Master does not know about the Live Link folder yet. (2) The folder `master-live-link` was moved or renamed, or both its line in `my-business/addons.txt` and the folder `my-business/ready/master-live-link/` were deleted. The render then leaves Live Link out, and it says so in a note. (3) Double curly brackets mean you are looking at the original in `master-live-link`, not at the ready copy.
- **Fix:** In the terminal, inside the `master` folder, run the longer line once: `node scripts/render-tasks.mjs --from ../master-live-link`. The three copies are back, and the script notes that the folder is now remembered in `my-business/addons.txt`. From then on the short line and Master's updater include Live Link by themselves. Nothing else was harmed: the task holds its own prompt and the chats hold their messages. Always paste from `my-business/ready/master-live-link/`, never from the folder `master-live-link` itself. If the script says it does not know `--from`, or finds no folder, see the table at the end of Part 3 of [02-activate.md](02-activate.md).

### LL2. The check or the render names the Manager's chat as missing or unfilled

- **Symptom:** A script lists `manager_chat_url` or `manager_chat_name`, or the same two names in capital letters, as missing, empty or unfilled. Or it says a line still holds an example value.
- **Why:** The two Live Link lines in your form are absent or empty, the address line still starts with the word PASTE, or a quotation mark is not closed.
- **Fix:** Part 2c of [02-activate.md](02-activate.md). Each of the two lines starts at the very beginning of its line, with its value between one pair of quotation marks. No Tab key. Save, then run the check and the longer render line again.

### LL3. An AI answers its Live Link message with "Ready for the house rules."

- **Symptom:** You pasted the Live Link message and got that single line instead of the three lines or the question.
- **Why:** That conversation does not hold the role and the house rules. It is a new chat, or the extension's side panel is a conversation of its own.
- **Fix:** Paste `RULES.md` from your `master` folder as the next message. In the Manager's own chat and in your main chat, this should not happen: if it does, you are probably in the wrong chat. Check the chat's name against your form.

---

## B. Opening a session

### LL4. The Builder's extension says it cannot work on the Manager's chat site

- **Symptom:** In Part 4 or at a sync time, the Builder reports that its extension is not able or not allowed to work on that site.
- **Why:** One of three things. The site is not on the extension's list of allowed sites. Or the maker of the extension blocks that site or that kind of site. Or the maker of the chat page does not let other tools operate it.
- **Fix:** First check the site access yourself: the puzzle piece icon in Chrome, the three dots next to the Builder's extension, the line about site data, and the extension's own settings (verify on your version). If the site is allowed and the extension still refuses, do not look for a way around it. That is the maker's decision, and following each product's rules is house rule 6. Door A is then not available on your version today. Say `live off`, write to hello@oyom.ai with the exact words the extension showed, and keep working through the Sync Doc.

### LL5. "Live Link not reachable: the browser cannot be reached"

- **Symptom:** A line of the kind `(live sync)` in the first Sync Doc says the browser could not be reached.
- **Why:** Chrome was closed, the computer was asleep or offline, the main HQ profile was not open, or the Builder's extension was signed out or switched off in that profile.
- **Fix:** Open Chrome and the main HQ profile. Minimize, never close. Click the Builder's extension: if it asks for a sign-in, sign in yourself. If this happens at night or with the lid closed, go back to the always-on guide for your computer in Master's `docs/setup/` folder. The next sync time picks the work up by itself.

### LL6. The Manager's chat shows a sign-in page, a code box or a puzzle

- **Symptom:** The `(live sync)` line says the Manager's chat is signed out, or names a code box or a "prove you're human" puzzle. It is tagged `@ceo`.
- **Why:** Products end sessions on their own, and they check more often when a page is operated by a tool. You did nothing wrong.
- **Fix:** Sign in to the Manager's chat yourself, in the main HQ profile, at the desk or through remote access. Solve the puzzle yourself. The Builder stopped at that page, and that is the correct behaviour: it does not sign in, does not let a saved password fill the form, and does not try the puzzle. If the same page keeps asking for puzzles day after day, do not push through. Say `live off` for a few days and use the Sync Doc.

### LL7. "The Manager's chat was not found", or the Builder opened the wrong chat

- **Symptom:** The fallback line says no chat with the right name was found, or there were two, or the page opened an empty new chat. Or you watched the Builder's tab land on a chat that is not the Manager's.
- **Why:** The address in your form points somewhere else now, the chat was renamed, a second chat has the same name, or the product opens a fresh chat at that address.
- **Fix:** Open the Manager's chat yourself. Compare its name, letter for letter, with `manager_chat_name` in your form. Copy its address again into `manager_chat_url` (Part 2 of the activation guide). Rename or archive any second chat with the same name. Render with the Live Link folder, then refresh the task: ask the Builder in your main chat to replace the prompt of "Live sync" with the new ready copy, and paste both Live Link messages again. The Builder never types into a chat whose name does not match. If you ever see it do so, say `end live` and `live off` at once and treat it as LL11.

### LL8. Sessions are skipped because "the window is not free"

- **Symptom:** The task's one line reads `Live sync: fell back to the Sync Doc (the window is not free)`. Nothing is written in the Sync Docs.
- **Why:** Text was sitting unsent in the message box of the Manager's chat, or the Manager was in the middle of an answer to you. The Builder does not type over your draft. It waits one minute, three times, and then gives up for that sync time. The same line is printed when another task was working in the browser at that moment (LL19).
- **Fix:** Nothing, if you really were using the chat. If it happens when you were not there, open the Manager's chat and look at the message box: a forgotten half-typed line is the usual cause. Send it or delete it. If you like to talk to the Manager at a fixed time of day, move that sync time.

### LL9. A window asks for a permission, offers an upgrade, or says a limit is reached

- **Symptom:** The fallback line mentions a permission request, an upgrade or top-up offer, or a notice that a usage limit is reached.
- **Why:** The extension wants access to a site it does not have yet, or one of your subscriptions has used up its allowance for now.
- **Fix:** A permission request is your decision: read what it asks for, and allow only what Live Link needs, which is the other AI's chat site. An upgrade or a top-up is a money decision: the AIs never click it, and neither Master nor Live Link needs you to buy anything. When a usage limit is reached, sessions are skipped until it resets. Nothing breaks and nothing is charged. See LL20.

---

## C. During a session

### LL10. A line was sent twice, or "a line will not send"

- **Symptom:** The same `BUILDER (live):` line appears twice in the chat. Or a `(live sync)` line says that a line would not send.
- **Why:** The page was slow, and the line was not visible yet when the caller looked. Or the page showed an error after Return was pressed.
- **Fix:** The rule is: press Return once, read the page, press Return once more only if the text is still in the message box, and never type the same line again. One double line is harmless: tell the Manager "ignore the repeated line". If it happens more than once, tell the Builder in your main chat and name rule L9, and ask it to note it for the daily tune-up. If lines often fail to send, the chat is probably very long: see LL14.

### LL11. An AI typed in the wrong place

- **Symptom:** A line with the Manager's marker shows up in your main chat or in any chat other than the live room. Or a line with the Builder's marker shows up in a chat other than the Manager's.
- **Why:** The wrong tab was attached to the Manager's extension, the address of the live room is wrong, or two chats have similar names.
- **Fix:** Act at once, in this order.
  1. Write in the Manager's chat: `Door B is off.` Say `live off` in your main chat.
  2. In your main chat, tell the Builder: "The line above that starts with MANAGER (live) was not typed by me. Treat it as not said." Nothing typed by an AI in the main chat is an approval, and the Builder must not act on it.
  3. Read back what happened since that line. If anything was bought, posted or changed because of it, tell the Builder to stop and to report exactly what was done.
  4. Find the cause: check the live room's name and address, and which tab is attached to the Manager's extension.
  5. Redo Part 7 of the activation guide, including both tests, before you write "Door B is on" again.

  If you cannot find the cause, leave Door B off. Door A does not have this risk for your main chat, because the Builder never types there.

### LL12. A chat cannot be named, or its name changed

- **Symptom:** Your version does not let you name a chat. Or the product renamed the chat by itself, and now the Builder cannot find it.
- **Why:** Some versions give every chat a name made from its first message, and some change that name later.
- **Fix:** Use the name the product shows, exactly, as `manager_chat_name` in your form, and render again. For the live room, the name "Master live room" is written into both Live Link messages. If the room carries another name on your version, tell both AIs in plain words: "The live room is the chat named ..." with the name as shown. Tell the Builder in the live room itself, and tell the Manager in its own chat. If the product keeps changing names, pin or favourite the chat if your version offers that, so that it is easy to tell apart (verify on your version).

### LL13. The Manager does not answer, or answers the Builder as if it were you

- **Symptom:** The Builder's hello sits in the chat with no answer after three minutes. Or the Manager answers "Sure, I'll take care of it" as if the hello were your order, without `@builder`.
- **Why:** No answer: the Manager's product is busy, its limit is reached, or the page needs a reload. Wrong kind of answer: the chat does not hold the Manager's Live Link message. It was never pasted there, or a new chat was started since.
- **Fix:** For no answer: open the chat yourself and look. If a notice is showing, see LL9. For the wrong kind of answer: paste the ready copy of `manager-live.md` into that chat again and check its three lines. Then run test 1 of the activation guide. The Builder falls back by itself when it notices that the Manager does not know the rules.

### LL14. The Manager's chat has become long and slow

- **Symptom:** After some weeks the Manager takes longer to answer, forgets parts of its role, or the page loads slowly and lines fail to send.
- **Why:** Every session adds to one conversation. A very long chat is slower, and an AI pays less attention to what was said at its start.
- **Fix:** Start a fresh chat for the Manager. Nothing is lost, because the Sync Docs hold the record.
  1. Say `live off` in your main chat.
  2. In Muse, start a new chat. Name it, for example, "Master Manager 2".
  3. Paste the ready copy of `manager-first-message.md`, then `RULES.md`, as in Master's quickstart. Tell it: "check the Sync Doc".
  4. Put the new chat's address and name into `manager_chat_url` and `manager_chat_name` in your form. Render with the Live Link folder (Part 3 of the activation guide).
  5. Paste the new ready copy of `manager-live.md` into the new chat. If Door B is on, write the "Door B is on" line with the live room's address there as well.
  6. In your main chat, ask the Builder to replace the prompt of the task "Live sync" with the new ready copy, and paste the new ready copy of `builder-live.md` with the line "My Live Link details changed. This replaces the earlier version."
  7. Run test 1, then say `live on`.
  8. Keep the old chat. Do not delete it.

  The live room can be renewed the same way: a new chat named "Master live room", the ready copy of `builder-live.md`, the answer `live room`, and the new address given to the Manager. Rename the old room first, so that only one chat carries that name.

### LL15. A session does not end

- **Symptom:** The two AIs are still exchanging lines after ten minutes, or the caller's tab stays open.
- **Why:** The caller extended the session because work was moving, which it may do up to 30 minutes in all. Or a polite exchange never reached "No reply needed."
- **Fix:** Type `@builder end live` in the Manager's chat, where the Builder is visiting. For a session the Manager opened, type `@manager end live` in the live room. The caller reads the window about once a minute, closes and writes the record. If you started the session yourself with "sync live", saying `end live` in that same chat works too. If a tab opened by an AI is left behind after the session, you may close it yourself. If sessions often run long, tell the Builder to note it for the daily tune-up: the usual cause is work being done inside the session that should be done after it (rule L7).

### LL16. An AI treated a live line as an approval

- **Symptom:** After a session, something was bought, posted, scheduled, sent or changed that you did not approve in your main chat. Or the record says "the CEO approved" and you did not.
- **Why:** A rule was broken. This is the one entry on this page that is serious.
- **Fix:**
  1. Say `live off` in your main chat. If Door B is on, write `Door B is off.` in the Manager's chat.
  2. Ask the Builder in your main chat: "Report exactly what was done since the last live session, and on what approval." Check the answer at the real source: the platform's Scheduled and Posts lists, the provider's own billing page.
  3. Decide yourself what is undone. What happens to a post that went out is your decision, as in Master.
  4. Paste both Live Link messages again and repeat test 2. It must pass before you say `live on`.
  5. Write to hello@oyom.ai and describe what happened, without names, numbers or screenshots that show anything private.

### LL17. Something was agreed live and is not in the Sync Doc

- **Symptom:** You watched the two AIs agree on something. The next day neither acts on it, and the Sync Doc has no entry.
- **Why:** The record was not written: the session was cut off, the drive refused the write, or the caller judged the session empty.
- **Fix:** What is not in the Sync Doc is not agreed. That rule protects you on days like this. Tell the caller: "Write the record for the live session at" and the time. If it no longer knows the session, write the point yourself as a CEO entry at the end of the Sync Doc and tag whoever must act.

---

## D. Schedule and usage

### LL18. A sync time was skipped

- **Symptom:** No session happened at one of your three times.
- **Why:** The computer was asleep, Chrome was closed, the weekly usage limit was reached, the chat was in use (LL8), or another browser task was running.
- **Fix:** Look for a `(live sync)` line in the first Sync Doc: it names the reason when the fix needs you. A skipped sync time is never made up for, and it does not need to be: the hourly watcher and the Manager check-in carry the work. If you want a session now, say `sync live` in your main chat.

### LL19. A live session and another browser task got in each other's way

- **Symptom:** An upload was interrupted, a scoreboard run stopped half way, or a session closed right after it opened, around the same time.
- **Why:** Both were working in the one browser at the same moment.
- **Fix:** Keep at least 30 minutes between a sync time and every other task that works in the browser. In Master those are the feed post scheduler and the nightly scoreboard. Change the sync times from your main chat. Also give a running session a minute before you use that Chrome yourself through remote access.

### LL20. The weekly usage limit is reached sooner than before

- **Symptom:** Since Live Link is on, tasks start being skipped earlier in the week.
- **Why:** Live sessions use usage on both subscriptions: the Builder reads the chat about once a minute while a session is open, and the Manager writes an answer for every line.
- **Fix:** Turn things down in this order, and look at your usage pages after each step.
  1. Two sync times a day, then one.
  2. `live off` until the weekly limit resets.
  3. Ask the Manager to keep its own calls for real blockers (rule L14).

  Only after that, look at Master's own tasks, in the order its gotchas page gives. Limits and how they are counted can change: trust your own usage pages, not a number written anywhere.

### LL21. The same "not reachable" line keeps coming back

- **Symptom:** Every day the first Sync Doc gets a `(live sync)` line with the same reason. Or it appears at all three sync times of one day.
- **Why:** Every day: the cause was never fixed. Three times in one day: the task is reading too little of the doc to see its own earlier line, or three separate tasks do not see each other's lines.
- **Fix:** Fix the cause the line names. For the repeats within one day, check that the task's prompt is the current one from `my-business/ready/master-live-link/live-sync.md`: it looks for today's line before writing another. A Live Link problem is never marked `URGENT`. If yours is, the prompt is not the current one.

---

## E. Door B

### LL22. The Manager's extension does not say it can use this browser

- **Symptom:** The side panel of the Manager's extension shows no line such as "can use this browser", and offers no switch for it.
- **Why:** Your version of the extension, or your plan, does not include working in a browser tab today.
- **Fix:** Leave Door B off. Do not install other tools to make up for it. Door A is a complete live conversation. When the feature arrives on your version, do Part 4b and Part 7 of the activation guide.

### LL23. The Manager's side panel does not know its role

- **Symptom:** In the side panel, Muse answers like a general assistant. It does not know the brands, the rules or the live room.
- **Why:** On your version the side panel is a conversation of its own. It does not share the messages of the Manager's chat.
- **Fix:** Paste the ready copy of `manager-live.md` into the side panel, then `RULES.md` when it asks, then the "Door B is on" line with the live room's address (Part 7b of the activation guide). If the side panel starts from nothing every time it is opened, Door B is not practical on your version: leave it off.

### LL24. The Manager calls too often

- **Symptom:** The live room fills with sessions about news, thanks or things that could wait.
- **Why:** The Manager is using the fast route for everything.
- **Fix:** Rule L14: on its own, the Manager calls at most three times a day, and only for something that should not wait an hour. Say so in the Manager's chat and name the rule. If it continues, write `Door B is off.` The three sync times through Door A stay as they are.

---

## F. Updates and changes

### LL25. After an update, the Live Link ready copies are gone or the task does the old thing

- **Symptom:** After an update of Master, the folder `my-business/ready/master-live-link/` is empty. Or after an update of Live Link, the task still behaves as before.
- **Why:** The first is LL1: the folder `master-live-link` was moved or renamed, or both its line in `my-business/addons.txt` and the folder `my-business/ready/master-live-link/` are gone, so the updater left Live Link out. (When either is there, the updater includes Live Link by itself.) The second: a scheduled task keeps its prompt until someone replaces it, and a chat keeps the message it was given. A new ready copy changes neither by itself.
- **Fix:** For the first, run the longer render line once (LL1). Then refresh what changed: ask the Builder in your main chat to replace the prompt of the task "Live sync" with the new ready copy. If that chat cannot change the prompt, create "Live sync v2" with the new prompt and pause the old one. Do not delete the old one, and check that only one of the two is active. Paste the changed Live Link messages again as well. The steps are at the end of [02-activate.md](02-activate.md).

### LL26. `check Live Link` asks for a sign-in or says access is gone

- **Symptom:** The Builder stops the check and tells you that GitHub asks for a sign-in, or that the repository cannot be read.
- **Why:** The address is wrong, or the repository moved.
- **Fix:** Check that your copy points at https://github.com/master-agent-hq/master-live-link and say `check Live Link` again. If it moved or closed, nothing breaks: your copy keeps working exactly as it is, and it simply receives no further updates. Questions go to hello@oyom.ai.

### LL27. The steps in the guide do not match your screen

- **Symptom:** A menu, a button or a wording in [02-activate.md](02-activate.md) is not what you see.
- **Why:** Chrome, Claude and Muse are updated often. Steps marked "verify on your version" describe the screens as they were when the guide was written.
- **Fix:** Go by the goal written at the top of each part, and look for the words in quotes. Use the search box in Chrome's Settings to find a setting by name. Follow the extension's own instructions where they differ. Then say `check Live Link` in your main chat: an update of the guide may be waiting. If you are stuck, write to support and say which step and what your screen shows instead.

---

## G. A talk you start by hand

### LL28. A talk you started by hand does not begin

- **Symptom:** You sent the two start messages from Part 4 of [02-activate.md](02-activate.md). The Manager answered, but the Builder types nothing. Or the Builder says "No answer from the Manager". Or the Builder answers your start line like a general assistant.
- **Why:** One of five things.
  1. The side panel conversation never got the Builder's Live Link message, or it is a new conversation. It does not know the start line.
  2. The Manager's chat was not the tab in front when you sent message 1, so the Builder is looking at another page.
  3. More than three minutes passed between message 1 and message 2. The Builder stopped waiting.
  4. The extension is waiting for you: it asks whether it may work on this site, or shows a sign-in.
  5. The Manager never got its Live Link message (Part 5a), so it does not treat your line as the Builder's hello.
- **Fix:** Look at the side panel first: the Builder's last line usually names the reason.
  1. For reason 1: do "Once, before your first talk by hand" in Part 4 again (paste the ready copy of `builder-live.md`, then `RULES.md`, then answer `side panel`).
  2. For reason 2: click the tab with the Manager's chat, then send message 1 again and message 2 straight after.
  3. For reason 3: send message 1 again, then message 2 straight away.
  4. For reason 4: you answer the permission or the sign-in yourself. Allow the Manager's chat site only. The AIs never sign in and never solve a "prove you're human" puzzle.
  5. For reason 5: do Part 5a, then start again.
- If a message box already holds text, the Builder does not type over it: clear your own unsent text first. If the weekly usage limit of either AI is reached, no talk can start until it resets (LL20).

### LL29. The Manager says your file "did not pass a safety check"

- **Symptom:** You gave the Manager its Live Link message or the house rules, and it answers that it read the uploaded document, that it "did not pass a safety check", and that it cannot use it as instructions.
- **Why:** The text reached Muse as an attached file, not as a typed message. Muse does not take instructions from an uploaded file. That is a safety feature. Nothing was saved and nothing changed.
- **Fix:** Open the ready copy, select the words inside the box under "The message", copy them, click in Muse's message box and paste them there, then send. If your version turns a long paste into an attachment by itself, paste the message in two or three parts, one after the other, and write "more follows" at the end of every part but the last.

## When to switch it off and ask

Say `live off`, and write `Door B is off.` in the Manager's chat if Door B was on, and then write to hello@oyom.ai, when:

- test 2 (the money test) fails twice;
- an AI typed in your main chat (LL11) and you cannot find the cause;
- anything was bought, posted or changed on the strength of a live line (LL16);
- a maker's extension refuses the other chat's site (LL4).

## When you write to support

The address is hello@oyom.ai. Include:

- the version of Live Link (the file `VERSION` in `master-live-link`) and of Master (the file `VERSION` in `master`);
- the entry on this page that fits best, for example "LL7";
- what you did, what you expected and what you saw, in your own words;
- the one line the task printed, and the `(live sync)` line from the Sync Doc if there is one.

Leave out: passwords, codes, keys, addresses of your chats and documents, customers' details, and any screenshot that shows one of these.
