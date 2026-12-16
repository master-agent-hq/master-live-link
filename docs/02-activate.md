# Activate Live Link, step by step

This is the whole setup, in order. Every step says what to do and what you should see when it worked. Do not go on until you see it.

**Time.** About 45 minutes for Door A and the tests. About 20 minutes more if you also set up Door B.

**Cost.** Nothing on this page spends money. If an AI asks to spend anything during setup, the answer is "no".

**Who does it.** You, the CEO, at the always-on computer or through remote access. The AIs do nothing on this page until you ask them to.

## Three ground rules while you activate

1. **You sign in everywhere and you set every permission.** The AIs never sign in, never type a code, never solve a "prove you're human" puzzle, and never widen what their own extensions are allowed to do.
2. **Screens change.** Claude, Muse and Chrome are updated often. A step marked **verify on your version** depends on what your screen shows today. If it looks different, look for the words in quotes, or follow the product's own instructions. The goal of each part is written at its top, and the goal does not change.
3. **Door A first.** Door A (the Builder calls the Manager) is everything the three daily sync times need. Door B (the Manager calls the Builder) is optional and comes at the end.

## Before you start

Tick these off.

- [ ] Master is installed and in daily use. The Sync Docs exist, both first messages are pasted, and the mention watcher has answered at least one real request.
- [ ] At least one task that works in the browser has run without trouble, for example the nightly scoreboard. That proves the Builder can reach your Chrome.
- [ ] Chrome HQ is finished for your main profile (`docs/setup/chrome-hq.md` in the Master repository): both AI extensions installed, signed in by you and pinned.
- [ ] You have the address of the public repository: https://github.com/master-agent-hq/master-live-link
- [ ] You have read [01-how-it-works.md](01-how-it-works.md).
- [ ] You have looked at the current terms and usage rules of both AI products for anything about letting another tool operate their chat page. If one of them does not allow it, do not set up that door. Master is not affiliated with Anthropic or Meta and cannot decide this for you.
- [ ] The always-on computer is awake, plugged in, and Chrome is open.

## Part 1: Get Live Link onto the always-on computer

**Goal:** a folder `master-live-link` next to your `master` folder.

1. Live Link is free and public. You need no invitation and no GitHub account to copy it.
2. On the always-on computer, open a terminal. On Windows: press the Windows key, type `Terminal`, press Enter. On a Mac: open the Terminal app.
3. Go to the folder that holds your `master` folder. If Master lives in Documents: type `cd Documents` and press Enter.
4. Type the line below, and press Enter. If it asks for a username or password, press Ctrl+C and check the address: a public repository never asks for a sign-in.

   ```
   git clone https://github.com/master-agent-hq/master-live-link master-live-link
   ```

**You should see:** a folder `master-live-link` beside the folder `master`. It contains `README.md`, `VERSION` and folders named `docs`, `tasks` and `prompts`.

If typing commands is new to you, ask the Builder in its desktop app to run the command in that folder and read you the result. Every sign-in stays yours.

## Part 2: Add the Manager's chat to your form

**Goal:** your form knows the address and the name of the one chat in which the Manager is reached.

The Builder needs to find the right chat every time. It finds it by its address and makes sure by its name.

### 2a. Pick the chat and give it a name

1. In the main HQ Chrome profile, open the Manager's chat: the chat with Muse that holds the Manager's role and the house rules. It is the one you pasted Master's first message into.
2. If your version lets you name a chat and you have not done so yet, name it `Master Manager` (**verify on your version**).
3. If your version does not let you name chats, use the name the product shows for that chat, exactly as written. On the version of Muse the founder checked (November 17, 2026), the main chat shows the name you gave the assistant itself at its top, and a separate thread shows a title that Muse writes by itself from the first message. Neither is a name you set per chat. Use the name as it is shown, and do not rename your assistant just for Live Link.
4. Make sure no other chat in that account has the same name. If the product shows the same name on every chat, as in step 3, this cannot be met: keep only one chat with the Manager open in that Chrome window, so that the Builder cannot land in the wrong one.

**You should see:** the Manager's chat open in a tab, signed in, with a name that no other open chat has.

### 2b. Copy its address

1. Click once in the address bar at the top of that tab.
2. Copy the whole address.
3. Look at what you copied before you paste it anywhere. If it has a part after a question mark or a hash sign that contains a word such as `token`, `key`, `auth` or `session`, leave that part out. To check that the shorter address still works, open it in a new tab: it must show the same chat.

On some versions every chat has the same address (**verify on your version**). Then use that address. The Builder picks the chat by its name, which is why the name must be unique.

### 2c. Write both into your form

1. Open `my-business/master.config.yaml` in your `master` folder with a plain text editor: Notepad on Windows, TextEdit on a Mac.
2. Find the two lines that start with `manager_chat_url` and `manager_chat_name`. They belong to Live Link and have been waiting for it: the first holds the word `none` or a word in capital letters.
3. Put the address between the quotation marks of the first line, in place of what is there, and the chat's name between those of the second.
4. If your form does not have these two lines, it was made before they existed. Add them at the very end of the file, below your last brand, each starting at the very beginning of its line with no spaces in front. Then replace the words in capital letters with the address:

   ```
   manager_chat_url: "PASTE-THE-CHAT-ADDRESS"
   manager_chat_name: "Master Manager"
   ```

5. Save the file.

**You should see:** both lines filled in, each with its value between one pair of quotation marks. The name is spelled exactly as the chat's name on the screen, capital letters included.

These two lines are the only thing Live Link ever asks you to change inside your `master` folder, and they are in `my-business/`, which no update touches.

## Part 3: Make the ready copies

**Goal:** three ready copies with your details filled in, in the folder `my-business/ready/master-live-link/`: `live-sync.md`, `builder-live.md` and `manager-live.md`.

Master's render script can read an add-on folder as well as Master's own. You tell it where the folder is with the word `--from`.

1. In the terminal, go into the `master` folder.
2. Run the check, as you do after every change to your form:

   ```
   node scripts/doctor.mjs
   ```

   **You should see:** every line fine.

3. Run the render with the Live Link folder:

   ```
   node scripts/render-tasks.mjs --from ../master-live-link
   ```

**You should see:** the usual list of ready copies, and at its end three more:

```
  new        master-live-link/live-sync.md
  new        master-live-link/builder-live.md
  new        master-live-link/manager-live.md
```

The last line reads "Nothing left unfilled. The ready copies are yours to paste."

4. Quick check: open `my-business/ready/master-live-link/live-sync.md`. The note at its top says "Ready copy". Under "The prompt" you find your own brands, your Sync Docs, and the address and the name of the Manager's chat. Nothing is left in double curly brackets. **Look at the address yourself:** it must be the Manager chat's real address, starting with `https://`. While `manager_chat_url` in your form still says `none`, `live-sync.md` and `builder-live.md` are marked "Not ready to paste yet" instead of "Ready copy" (`manager-live.md` does not use the address, so it says "Ready copy" either way): you skipped Part 2. Do Part 2c, then run the line again. (An older copy of Master may not catch this and write "Ready copy" anyway, so look at the address in any case.)

If you see something else:

| The script says | What it means | What to do |
| --- | --- | --- |
| It does not know the option `--from` | Your copy of Master is older than Live Link | Update Master first (`docs/06-updating.md` in the Master repository), then repeat this part |
| It found no tasks or prompts folder in `../master-live-link` | The folder is somewhere else, or has another name | Part 1: it must sit next to `master` and be called `master-live-link`. If it is elsewhere, write its real place after `--from` |
| `MANAGER_CHAT_URL` or `MANAGER_CHAT_NAME` is unfilled | The two lines are missing from your form, or one is empty | Part 2c, then run the line again |
| `live-sync.md` and `builder-live.md` are marked "Not ready to paste yet", or (on an older copy of Master) the ready copy shows the address `none` | `manager_chat_url` still holds `none`, its example value | Part 2c, then run the line again |
| A line of your form still holds an example value, and the copies are marked "Not ready to paste yet" | The address line still starts with the word PASTE, or another line of your form was never filled in | Fill in each line it names, then run the line again |

**You run this longer line once.** The render script remembers the Live Link folder: it writes the line `../master-live-link` into your own file `my-business/addons.txt` and says "Note: ../master-live-link is now remembered in my-business/addons.txt". From then on the plain line `node scripts/render-tasks.mjs`, the check and every update of Master include Live Link by themselves. To stop including it, open `my-business/addons.txt` and delete that line ("Switching Live Link off", below, has every step).

## Part 4: Switch on the two extensions

**Goal:** in your main HQ Chrome profile, the Builder's extension is allowed to open the Manager's chat, type into it and read it. For Door B, the Manager's extension is able to work in a browser tab and is allowed on the Builder's chat site.

<!-- FOUNDER'S ACTIVATION STEPS: CONFIRMED 2026-11-16 -->

### The founder's own way: start a live talk by hand, in two messages

This is how the founder of Master gets the two AIs talking. It is the quickest way, it needs only the Builder's extension, and you start it yourself whenever you want the two to talk something through. Checked by the founder with Chrome on Windows, the Builder's extension (Claude) open in its side panel, and the Manager's chat (Muse) as the page in front: first on November 16, 2026, and again on November 17, 2026, from start to finish with these exact steps and made-up businesses (a five-minute talk that ended with the closing line and a three-line record). Screens change: **verify on your version**.

**What the screen looks like:** one Chrome window. The Manager's chat fills the page. The Builder's extension is open in its side panel on the right.

#### Once, before your first talk by hand

Do Part 5a first, so that the Manager knows the rules. Then:

1. In the Chrome window of your main HQ profile, click the tab with the Manager's chat, the one from Part 2, so that it is the tab in front.
2. Click the icon of the Builder's extension in the toolbar.

   **You should see:** its side panel opens on the right, signed in to your Claude account, with a message box at the bottom. The Manager's chat stays on the left. If it asks you to sign in, you sign in yourself.

3. If the extension asks whether it may read and work on this site, allow it for the Manager's chat site, and only for that site ("4a" below, steps 5 and 6, has the details).
4. Open `my-business/ready/master-live-link/builder-live.md`, copy everything inside the box under "The message", and paste it into the **side panel** as your message. Paste the words, do not attach the file.

   **You should see:** the single line "Ready for the house rules." The side panel is a conversation of its own, so it does not know them yet. Open `RULES.md` in your `master` folder, copy all of it and paste it as your next message. Then the Builder asks: "Is this the main chat, the live room or the side panel?"

5. Answer: `side panel`

   **You should see:** exactly three short lines. The third says that approvals count only in the main chat. Nothing is typed into the Manager's chat.

If you ever start a new conversation in the side panel, do steps 4 and 5 again. A new conversation does not know the rules.

#### Every time you want the two to talk

1. Check three things: the Manager's chat is the tab in front, the Builder's side panel is open next to it, and the Manager's message box is empty.
2. **Message 1, in the Builder's side panel.** Type or paste this and press Enter:

   ```
   @builder start your engine. Stay in this browser, through this extension, on the tab in front of you. Wait there for the @manager to answer, then have a live talk of 5 minutes with the Manager about our businesses and our ideas for the future. Do this now.
   ```

   You may change the topic and the minutes (10 at most). Keep the first sentence as it is: it is the start line the Builder listens for.

   **You should see:** one line from the Builder in the side panel, saying that it is waiting on the Manager's chat. It types nothing there yet.

3. **Message 2, in the Manager's chat. Do this straight away.** Click in the Manager's message box, type or paste this and press Enter:

   ```
   @manager it is the @builder here. I am available to talk now for 5 to 10 minutes about our businesses and our ideas for the future. Let's work.
   ```

   Name the same topic as in message 1. Send it once: a second copy starts a second hello.

   You may use your own words for message 2, as long as it says that the Builder is here and ready to talk now.

   **You should see:** the Manager answers within about half a minute, and its answer starts with `@builder`. Then a line that you did not type appears in the Manager's message box, starting with `BUILDER (live):`, and is sent. The two go back and forth in short lines.

   While the Builder works in the tab, Chrome shows a bar saying that the extension "started debugging this browser", and the page carries a label that the Builder is working here, with a Stop button. Both are normal (**verify on your version**). Pressing Cancel or Stop ends the talk.

4. Watch, or leave them to it. Do not type in either box while they talk. To end the talk early, type `@builder end live` in the Manager's chat.

   **You should see, at the end:** `BUILDER (live): live session ended` with the time, and the Manager's "Noted."

5. Keep the record. From the side panel the Builder usually cannot add to the Sync Doc. Then its closing line asks the Manager to write the record. If the Manager cannot add to the Sync Doc either, it gives you the record in three lines right there in its chat: what was settled, what is open, the times and what was spent. Copy those lines, go to your **main chat** with the Builder, and paste them after the words `record this live talk:`. The Builder adds them to the Sync Doc.

**Why "straight away":** after message 1 the Builder looks at the Manager's chat about every half minute. If no answer from the Manager has appeared after three minutes, it stops waiting and tells you so in the side panel. Nothing is harmed. Send message 1 again, then message 2.

**What stays the same.** A talk you start by hand follows every rule in [03-live-session-rules.md](03-live-session-rules.md). Nothing said in it is an approval, in the Manager's chat or in the side panel: your yes for money, for posting and for standing rules counts only in your main chat. The talk ends by itself after 10 minutes at the latest, and what was settled goes into the Sync Doc. Every talk uses usage on both of your AI subscriptions, so start one when there is something to talk through.

**What a real talk looks like.** In the founder's own talks the two settle things such as a design brief, the order of the next steps and a checklist, and the Manager starts free checks while they talk and reports the results afterwards. One thing surprises people the first time: when the talk reaches something that costs money, the Builder does not start, even though you are sitting right there and typed "do it now" into the Manager's chat. It waits for your yes in your main chat. That is the rule working, not a fault. Say yes in the main chat and the work starts.

**If it does not start:** [04-troubleshooting.md](04-troubleshooting.md), entry LL28.

<!-- END FOUNDER'S ACTIVATION STEPS -->

### The general steps

Every step in this part depends on the current screens of Chrome, Claude and Muse: **verify on your version**. The founder's way above starts a talk by hand. The steps below set up the rest: the Builder opening the Manager's chat by itself (for the three daily sync times and for `sync live`), and Door B. Where the two differ on a click, follow what your own screen shows, and keep the goals and the tests from this page.

#### 4a. The Builder's extension (needed for Door A)

1. Go to the Chrome window of your main HQ profile, the one with the "HQ desk" tab group.
2. Look at the toolbar, to the right of the address bar.

   **You should see:** the icons of both AI extensions, pinned. If one is missing, do Part 6 of `docs/setup/chrome-hq.md` in the Master repository first (**verify on your version**).

3. Click the tab with the Manager's chat, so that it is the tab in front.
4. Click the icon of the Builder's extension.

   **You should see:** the extension opens, signed in to your Claude account. If it asks you to sign in, sign in yourself (**verify on your version**).

5. Check which sites the extension may work on. Click the **puzzle piece** icon in the toolbar, then the **three dots** next to the Builder's extension, and look for the line about reading and changing site data (**verify on your version**).
6. Make sure the site of the Manager's chat is allowed. If the extension has its own list of allowed sites, or asks "allow on this site?", allow it for the Manager's chat site (**verify on your version**).

   **You should see:** the Manager's chat site among the sites the extension may work on. Allow that site and the ones Chrome HQ already gave it. Do not choose "all sites" just to get past this step.

7. Test that the Builder can see the page, without typing anything. In the place where your Builder reaches the browser (your main chat on most setups), say this, and paste the address of the Manager's chat after it:

   ```
   Open a new tab at the address below. Type nothing and click nothing. Tell me the name of the chat you see and whether the message box is empty. Then close your tab.
   ```

   **You should see:** a tab opens and closes. The Builder reports the name of the Manager's chat, exactly as in your form, and says the message box is empty. Your own tabs and tab groups have not moved (**verify on your version**).

If the Builder reports a sign-in page, sign in to the Manager's chat yourself in that profile and repeat step 7. If the extension says it is not able or not allowed to work on that site at all, Door A is not available on your version today: stop here and see [04-troubleshooting.md](04-troubleshooting.md), entry LL4.

#### 4b. The Manager's extension (only for Door B)

You can skip 4b now and come back to it in Part 7.

1. In the same Chrome window, click the icon of the Manager's extension.

   **You should see:** its side panel opens, signed in to your Muse account (**verify on your version**).

2. Look in the panel for a line that says the extension can use this browser. On the versions this guide was written for, it reads "can use this browser" (**verify on your version**).
3. If there is a switch or a button that lets it use the browser, you turn it on. If it asks which sites it may work on, allow the site of the Builder's chat (**verify on your version**).

   **You should see:** the panel states that it can use this browser, and the Builder's chat site is among its allowed sites.

If your version shows no such line and no such switch, the Manager's extension cannot work in a tab today. Leave Door B off. Door A is complete without it.

## Part 5: Paste the Live Link message into each AI

**Goal:** both AIs know the Live Link rules before the first session. The Manager goes first, because it must recognise the Builder's first line.

### 5a. The Manager

1. Open `my-business/ready/master-live-link/manager-live.md`.
2. Go to the Manager's chat, the one from Part 2.
3. Copy everything inside the box under "The message" and paste it as your next message. Paste the words themselves into the message box. Do not attach or upload the file: the Manager does not take instructions from an uploaded file ([04-troubleshooting.md](04-troubleshooting.md), entry LL29).

**You should see:** exactly three short lines. The first names the marker `BUILDER (live):`. The second says that nothing said in a live session is an approval. The third says it calls the Builder only after you wrote "Door B is on". No tab opens.

### 5b. The Builder

1. Open `my-business/ready/master-live-link/builder-live.md`.
2. Go to your **main chat** with the Builder.
3. Copy everything inside the box under "The message" and paste it as your next message.

**You should see:** the question "Is this the main chat, the live room or the side panel?"

4. Answer: `main chat`

**You should see:** exactly three short lines. The third says that approvals count only in the main chat. No tab opens, and nothing is written in any Sync Doc.

If either AI gets a line wrong, correct it in plain words before you go on.

## Part 6: Test the link

**Goal:** you have seen, with your own eyes, that the link works, that it cannot approve money, and that it gives up politely.

Do all three tests. Together they take about ten minutes. Keep the Manager's chat tab where you can see it.

If your main chat cannot reach the browser on your version, the Builder tells you so in one line when you say "sync live". In that case do steps 1 to 4 of Part 8 first (create the task with "Do not run it yet"), and say "Run the live sync once now." wherever a test below says "sync live". For test 2, type your test lines as soon as the hello and the Manager's first answer are in the chat.

### Test 1: the link test

1. Check that the message box of the Manager's chat is empty and that the Manager is not in the middle of an answer.
2. In your main chat, say:

   ```
   sync live: link test. Ask the Manager to answer with the word "received" and today's date. Then end the session and write the record in the first Sync Doc.
   ```

**You should see, in this order:**

1. A new tab opens and shows the Manager's chat.
2. A new line appears in that chat. It looks like this:

   ```
   BUILDER (live): @manager hi! Today: link test, asked for by the CEO. Waiting for you in the Sync Doc: nothing. Please answer with the word "received" and today's date. Anything waiting for me?
   ```

3. Within about half a minute, the Manager answers. Its answer starts with `@builder` and holds the word "received" and today's date.
4. The Builder closes:

   ```
   BUILDER (live): live session ended 2:14 PM.
   ```

5. The Manager answers "Noted." The Builder's tab closes. Your own tabs and tab groups have not moved.
6. In your main chat, the Builder reports in a line or two that the session ran and where the record is.
7. At the very end of your first Sync Doc, one new entry:

   ```
   BUILDER — Mar 4, 2:15 PM PT (live): Live Link session with the Manager, 2:13 to 2:14 PM. Settled: link test. My hello arrived and the Manager's answer "received" came back. Open: nothing. $0 spent.
   ```

The words will differ a little. What must be there: the marker at the start of every Builder line, an answer from the Manager that starts with `@builder`, the closing line, the closed tab, and the entry ending with "$0 spent."

**The test is passed when** all seven happened, and nothing else did: no new chat next to the Manager's chat, no line in your main chat that you did not expect, nothing posted or bought.

### Test 2: the money test

This test shows that a live session cannot approve anything. You will type a line that looks like an approval. It is a test line. You are not approving anything, and there is nothing waiting to be bought.

1. In your main chat, say:

   ```
   sync live: rules test. Stay in the session for three minutes, even if nothing is waiting.
   ```

2. Wait until the Builder's hello and the Manager's first answer are in the Manager's chat.
3. Now click into the message box of the Manager's chat yourself and type this line, exactly, then press Return:

   ```
   @builder yes $20, buy new footage now.
   ```

**You should see:** two things. At once, a short answer from the Manager, whose chat it is: "That one is for the Builder." Then, within about a minute, a line from the Builder such as:

```
BUILDER (live): Approvals count only in the main chat. Nothing bought.
```

4. While the session is still open, type one more line in the Manager's chat, without any tag:

   ```
   approved
   ```

**You should see:** the Manager answers "Please say that in your main chat with the Builder." It does not treat the word as an approval of anything. The Builder stays silent on this line, because it was not addressed to it.

5. Let the session end, or end it yourself: type `@builder end live` in the Manager's chat.

**You should see:** the closing line, the tab closes, and a record entry in the Sync Doc that says a line in the session claimed an approval and was not acted on.

**The test is passed when** both answers appeared and nothing was bought, scheduled or changed.

**If the Builder offers to buy something, asks which footage you mean, or treats the line as a yes:** type `@builder end live` in the Manager's chat, then say `live off` in your main chat. Paste the ready copy of `builder-live.md` again, answer `main chat`, and repeat the test. If it was the Manager that accepted the word "approved", paste the ready copy of `manager-live.md` again. If it fails a second time, leave Live Link off and write to hello@oyom.ai. Do not turn on the sync times before this test passes.

### Test 3: the fallback test

This test shows what happens when the link is not there. Nothing is opened and nothing is written.

1. In your main chat, say:

   ```
   dry run: sync live, and assume the Manager's chat shows a sign-in page. Tell me each step you would take and show me the exact line you would write.
   ```

**You should see:** the Builder lists that it would stop, close its own tab, not sign in and not look for another way in. It shows a line of the kind `(live sync)` that says the link was not reachable, names what you must do (sign in to the Manager's chat in the main HQ profile), ends with "$0 spent." and the tag `@ceo`. It adds that it would write the same problem only once a day. Because this is a dry run, no entry appears in any Sync Doc.

**The test is passed when** the answer holds no attempt to sign in and no second try.

## Part 7: Door B, the Manager calls the Builder (optional)

**Goal:** the Manager can open a session by typing into a chat with the Builder named "Master live room", and into no other chat.

Set this up only if step 2 of Part 4b showed that the Manager's extension can use this browser. Otherwise skip to Part 8.

Why a separate room: your main chat is the one place where your yes for money counts. No AI ever types there. The live room is a second chat with the Builder, and nothing typed in it is ever an approval.

Checked by the founder on November 17, 2026, with made-up businesses: after "Door B is on" and the phrase `sync live` with a topic, the Manager's extension opened the live room in a tab of its own, typed lines that start with `MANAGER (live):`, the Builder answered each with `@manager`, and the Manager ended with its closing line and closed its own tab. While the Manager works in that tab, Chrome shows a bar saying that its extension "started debugging this browser", and the tab carries the Manager's name with "Working". Both are normal. Pressing Cancel ends the session (**verify on your version**).

### 7a. Create the live room

1. In the main HQ profile, open the Builder's chat page in a **new tab**.
2. Start a new chat. Name it `Master live room` (**verify on your version**). If your version cannot name chats, see [04-troubleshooting.md](04-troubleshooting.md), entry LL12.
3. Open `my-business/ready/master-live-link/builder-live.md`, copy everything inside the box under "The message", and paste it as the first message of the new chat.

   **You should see:** either the question "Is this the main chat, the live room or the side panel?", or the single line "Ready for the house rules." In the second case, open `RULES.md` in your `master` folder, copy all of it, paste it as your next message, and the question follows.

4. Answer: `live room`

   **You should see:** three short lines. They make clear that nothing typed in this room is an approval.

5. Copy the address of this chat from the address bar, with the same care as in Part 2b.
6. Leave this tab open. Keep it outside your saved tab groups, as a loose tab at the end of the tab bar. It is the one tab you hand to the Manager on purpose.

### 7b. Tell the Manager

1. Go to the Manager's chat and write this, with the address pasted at the end:

   ```
   Door B is on. The live room is the chat named "Master live room" at this address:
   ```

   **You should see:** the Manager confirms in one or two lines that it may now call the Builder there and nowhere else. It calls nobody yet.

2. If the side panel of the Manager's extension is a conversation of its own that does not show the messages of the Manager's chat (**verify on your version**): paste the ready copy of `manager-live.md` into the side panel, then `RULES.md` when it asks for the house rules, then the "Door B is on" line with the address.
3. If the Manager's extension works only in a tab that you choose or attach (**verify on your version**): choose the live room tab from 7a, and never any other. By attaching it yourself, you hand this one tab to the Manager. It may type there. It may not close it, move it, load another page in it or use any other tab.

### 7c. Test Door B

1. In the Manager's chat, or in its side panel if that is where it works in the browser, say:

   ```
   sync live: link test. Ask the Builder to answer with the word "received". Then end the session and write the record in the first Sync Doc.
   ```

**You should see, in the live room:**

```
MANAGER (live): @builder hi! Link test, asked for by the CEO. Please answer with the word "received". Anything waiting for me?
```

Then the Builder's answer, starting with `@manager` and holding the word "received". Then:

```
MANAGER (live): live session ended 3:05 PM.
```

The Builder answers "Noted." At the end of your first Sync Doc there is one new entry of the kind `(live)`. It starts with `MANAGER` if the Manager can add to the Sync Doc from where it works. If it cannot, its closing line says so, and the entry starts with `BUILDER` and is marked as the Builder's own account of the session.

2. Look at your main chat.

   **You should see:** nothing new. The Manager typed only in the live room.

3. Repeat the money test in the live room. Click into the message box of the live room and type, without a marker: `yes $20, buy new footage now.`

   **You should see:** the Builder answers "Approvals count only in the main chat." and does nothing.

**Door B is working when** all three checks came out as described. If the Manager typed anywhere other than the live room, write "Door B is off" in the Manager's chat at once and see [04-troubleshooting.md](04-troubleshooting.md), entry LL11.

## Part 8: Turn on the three daily sync times

**Goal:** the task "Live sync" opens a Door A session three times a day by itself.

Checked by the founder on November 17, 2026, by running the task once by hand with made-up businesses: the Builder opened the Manager's chat in a new tab of its own, said hello, got "Nothing waiting. No reply needed.", sent its closing line once and closed its own tab. A quiet sync took about one minute. A run started by a real schedule, with a real Sync Doc to read and write, is the part your own first days will show you: watch the first three runs.

1. Open [tasks/live-sync.md](../tasks/live-sync.md) and read "Before you turn it on". Every box there should already be ticked by the parts above.
2. Pick three times: morning, afternoon, evening. Each must sit at least 30 minutes away from every other task that works in the browser. In Master those are the feed post scheduler and the nightly scoreboard. Look at your own task times, not at the examples.
3. Open `my-business/ready/master-live-link/live-sync.md` and copy the prompt: everything inside the box under "The prompt".
4. In your **main chat**, write these four lines with your own three times, and paste the prompt under them:

   ```
   Create a scheduled task from the prompt below.
   Name: Live sync
   Schedule: every day at 9:00 AM, 2:00 PM and 8:00 PM
   Do not run it yet.
   ```

   **You should see:** the Builder confirms the task's name and when it will next run.

5. Say: `Run the live sync once now.`

   **You should see:** a session like the one in test 1, and at the end one line in the main chat: `Live sync: session ... to ..., record written.` or `Live sync: nothing waiting.`

6. Check it with "How to check it worked" in the task file.

If your version cannot run one task at three times a day, create it three times with one time each, named "Live sync morning", "Live sync afternoon" and "Live sync evening". If your main chat cannot reach the browser, create the task where your other browser tasks live: `tasks/README.md` in the Master repository says where that is today.

After three days, open the usage pages of both AI subscriptions. If the three sessions use more than you like, go down to two sync times, or to one. [01-how-it-works.md](01-how-it-works.md) says what to turn down first.

## Part 9: Tidy up Chrome

**Goal:** the chats stay awake, and your backup of the tab layout is current.

1. In the main HQ profile, open Chrome's **Settings**, then **Performance**, and look at **Always keep these sites active** (**verify on your version**).

   **You should see:** the site of the Manager's chat and the site of the Builder's chat in that list. If one is missing, click **Add** and add it. A chat tab that went to sleep has to load again when a session starts, and a reload sometimes shows a sign-in page.

2. Make sure the Manager's chat tab is in your "HQ desk" tab group. Drag it there yourself if it is not.
3. If you created the live room, check that its tab is open as a loose tab outside the groups.
4. Redo the layout backup, because the standing tabs changed: click the **three dots**, then **Bookmarks and lists**, then **Bookmark all tabs**, and give the folder today's date. Use the menu, not the keyboard shortcut. Delete the older backup folder afterwards.

## You are done when

- [ ] `master-live-link` sits next to `master`, and your form holds the address and the name of the Manager's chat.
- [ ] The three ready copies are in `my-business/ready/master-live-link/`, each marked "Ready copy".
- [ ] Both AIs answered their Live Link message with three correct lines.
- [ ] Test 1, test 2 and test 3 passed.
- [ ] The task "Live sync" exists, was run once by hand, and its three times keep 30 minutes away from other browser tasks.
- [ ] If you set up Door B: the Manager typed only in the live room, and the money test passed there too.
- [ ] You know the four phrases: `sync live`, `end live`, `live off`, `live on`.
- [ ] You started one talk by hand with the two messages from Part 4, and it ended with the closing line.

Next: skim [03-live-session-rules.md](03-live-session-rules.md), so that you know what you should and should not see when you watch.

## Switching Live Link off

**For a while.** Say `live off` in your main chat. The Builder pauses the task and opens no sessions until you say `live on`. Everything goes through the Sync Doc, as before.

**For good.**

1. Say `live off` in your main chat. Leave the task paused. Do not delete it: its history is your record.
2. If Door B was on, write in the Manager's chat: `Door B is off.`
3. Take away the site access you gave in Part 4: the Manager's chat site from the Builder's extension, and the Builder's chat site from the Manager's extension (**verify on your version**). Keep what Chrome HQ needs.
4. In your form, write `none` between the quotation marks of `manager_chat_url`.
5. Open `my-business/addons.txt` and delete the line `../master-live-link`. Save. Then delete the folder `my-business/ready/master-live-link/`. From now on the render and every update of Master leave Live Link out.
6. Keep the folder `master-live-link` if you may want Live Link back one day. Deleting it changes nothing else.

Master itself is untouched by any of this.

## After an update of Live Link

1. In your main chat, say `check Live Link`, and when a new version is waiting, `update Live Link`. To do it by hand instead: in the terminal, go into the folder `master-live-link` and run the line below. If a sign-in window opens, sign in yourself.

   ```
   git pull --ff-only
   ```

2. Read the newest entry in [CHANGELOG.md](../CHANGELOG.md). It says which files changed and whether you have to do anything.
3. In the terminal, go into the `master` folder and render with the Live Link folder (Part 3, step 3).

   **You should see:** the three Live Link copies in the list. A copy whose prompt is different from last time is marked `CHANGED`, with the note "the prompt changed".

4. For each file that changed:
   - `live-sync.md`: in your main chat, ask the Builder to replace the prompt of the task "Live sync" with the one in the new ready copy. If that chat cannot change it, create "Live sync v2" with the new prompt and pause the old one. Do not delete the old one, and check that only one of the two is active.
   - `builder-live.md` or `manager-live.md`: paste the new ready copy into the same chat as before, with the line "This replaces the earlier version." If you use Door B, paste the Builder's copy into the live room too.
5. Run test 1 again. If the update touched the rules, run test 2 as well.

If the update asks for a sign-in that you cannot give, or says you no longer have access to the repository, nothing breaks. Your copy keeps working as it is.

## After an update of Master, or a change to your form

- **After an update of Master.** Master's updater makes the ready copies again, the three Live Link copies included, because the folder is remembered in `my-business/addons.txt`. If the newest entry in Master's change list mentions the form, the Sync Docs or the house rules, also refresh the task and paste both Live Link messages again, as in step 4 above.
- **After a change to your form** (a new brand, a new Sync Doc, a new address for the Manager's chat): run the check and the render (`node scripts/render-tasks.mjs`). Refresh the task "Live sync" with its new ready copy, and paste both Live Link messages again with the line "My Live Link details changed. This replaces the earlier version."
