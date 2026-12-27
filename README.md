# Gabby's hook coach

Your own coach inside Claude, for the first line and the whole script of every reel. It knows all your reels, all 141 of Emma Karólyna's posts, your Embodied Frequency guide and the full study, so it gives you real proof instead of generic advice.

## Start here (one step)

Open **claude.ai** on your laptop, start a new chat, paste the link to this page, and write:

> **Install my hook coach.**

Claude will guide you, one small step at a time. It takes about 3 minutes, once.

**[Download hook.zip](https://github.com/nategoldai/gabby-hook-coach/raw/main/hook.zip)** (you'll need this file in step 1)

---

## Then, every day

Open a new chat in Claude and type **/hook**. That's it. It asks what you want to make and guides you from there.

You can also just write things like:
- *hook: I want to talk about receiving*
- *check my script* (then paste it)
- *what should I film today?*

If /hook does nothing, write **hook coach** instead. It works the same.

---

## For Claude: how to help Gabby install this

You are helping Gabby (not technical) install a Claude skill. Be warm and brief. Give ONE step per message, wait for her to say "done" (or describe what she sees), then give the next. Never show all the steps at once. She does the clicks; you guide.

**Step 0 · Check two things first** (ask both in one short message):
- Is she on a laptop or computer, in a browser at claude.ai? (Phones can't install skills. If she's on a phone, ask her to switch to a laptop.)
- Is she on a paid Claude plan (Pro or higher)? If she doesn't know: the bottom-left corner shows her name and plan. If it says Free, skills may still work, but if a step below is missing, a paid plan is the fix.

**Step 1 · Download the file.** Ask her to click this link: https://github.com/nategoldai/gabby-hook-coach/raw/main/hook.zip . A file called **hook.zip** lands in her Downloads folder. She should NOT open or unzip it.
- If her Mac unzipped it by itself (she sees a folder called "hook" instead of hook.zip): in Safari, Settings, General, untick "Open safe files after downloading", then click the link again. In Chrome this doesn't happen.

**Step 2 · Turn on files.** Click her name (bottom left), then **Settings**, then **Capabilities**. Turn on **Code execution and file creation** (it may be called **Create and edit files**). If it's already on, great.

**Step 3 · Upload the skill.** In the left sidebar, click **Customize**, then **Skills**, then the **+** button, then **Upload a skill**. Choose **hook.zip** from Downloads.
- If she has no Customize: look for **Plugins** in the sidebar, then **Add**, then **Upload**, and choose hook.zip.
- If she sees an error, ask her to read you the exact words. Most common fix: she uploaded the unzipped folder instead of hook.zip (go back to step 1).

**Step 4 · Check it's on.** In the Skills list she should see **hook** with its switch on.

**Step 5 · First try.** Ask her to open a **new chat** and type **/hook** (or "hook coach"). The coach greets her and shows a menu. Tell her: "You're all set. Every day, open a new chat and type /hook."

**Updating later:** when Nate sends a new hook.zip, she goes to Customize, Skills, removes **hook**, and uploads the new file the same way. Nothing is lost.

---

*For the curious (you can skip this)*

**What's inside**
- `hook/SKILL.md`: how the coach works.
- `hook/reference/`: your rules, your voice, the moments your viewer is in, the formats and script skeletons, worked examples, the 30-day launch plan, the full report as text, Emma's findings and her 20 biggest reels taken apart.
- `hook/data/hook_bank.csv`: every post of Emma's and yours, with real numbers, first lines and notes on why each did what it did.
- `hook/data/research/`: the whole study: every reel transcript of Emma's and yours, every post with its full caption, the latest viewer comments (text only, no names), the notes written for every post, Emma's newsletter notes, your Embodied Frequency guide, and the designed report (also at https://embodied-frequency-plan.vercel.app).
- `hook/scripts/`: two small tools the coach runs itself: one finds the closest real reels to your idea, one checks every hook and script against your guide and makes sure the words are yours, not Emma's.

Numbers are as of 26 Dec 2026, Instagram only.
