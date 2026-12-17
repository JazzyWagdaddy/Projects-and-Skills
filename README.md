# Claude Projects Hands-On Lab

**Time:** 20 minutes. **Level:** Beginner. **You need:** a Claude account (any plan) and a browser.

You will build a Claude Project, test how chats and memory behave, and practice safe housekeeping. By the end you will know what changed in Projects this quarter and which settings to change before you load client material.

> Facilitators: see [FACILITATOR.md](FACILITATOR.md) for timing, talking points, and known gaps.

## What you will do

| Part | Minutes | Task |
|------|---------|------|
| 0 | 2 | Set up |
| 1 | 4 | Build a classic project |
| 2 | 3 | Prove that chats are isolated |
| 3 | 4 | Test project memory and the isolation toggle |
| 4 | 3 | Pin, archive, and move a chat |
| 5 | 3 | Explore the project coordinator (if your plan has it) |
| 6 | 1 | Wrap up |
| | **20** | |

Plan limits differ. Free accounts get five projects. Memory is on by default for Free, Pro, Max, and Ultra. On Team and Enterprise, an owner decides whether memory is available. If a setting is missing, your admin has likely turned it off. Note it and move on.

## Part 0: Set up (2 min)

1. Download or clone this repo. You need the `starter/` folder.
2. Open Claude and sign in.
3. Open [lab-notes.md](lab-notes.md) in a text editor. You will record one result per part.

Everything in `starter/` is fictional. Do not replace it with real client data.

## Part 1: Build a classic project (4 min)

A classic project has three parts: knowledge files, instructions, and chats.

1. Create a new project named `Lab: Ridge Partners`.
2. If you see a **Project coordinator** option in the new project dialog, turn it **off** for now. You will use it in Part 5.
3. Upload both files from `starter/knowledge/`:
   - `fund-faq.md`
   - `style-guide.md`
4. Open `starter/instructions.txt`. Paste its text into the project instructions.
5. Start a chat in the project and ask:

   > What is the minimum commitment for Ridge Growth Fund II, and how should you format your answer?

**Check:** Claude should answer from the FAQ (the minimum is stated there) and follow the style guide. If it does not, confirm the files uploaded and the instructions saved.

Record in `lab-notes.md`: the minimum Claude gave and one style rule it followed.

## Part 2: Prove that chats are isolated (3 min)

Chats inside a project do not share context with each other. Only knowledge and instructions carry over.

1. In your Part 1 chat, say: `For this chat only, call me Captain Ridge.`
2. Confirm Claude uses the name.
3. Open a **new chat** in the same project.
4. Ask: `What should you call me?`

**Check:** The second chat should not know the name. If it does, memory supplied it. Part 3 explains why.

To make a fact available in every chat, add it to project knowledge or instructions. Try it: add a line to the instructions such as `Address the user as Captain Ridge.` Start another new chat and test.

## Part 3: Test project memory and the isolation toggle (4 min)

Each project now keeps its own memory. Claude uses that project's memory plus your account memory from outside projects. It does not read memory from other projects.

1. Create a second project named `Lab: Sandbox`. Leave coordinator off.
2. In `Lab: Ridge Partners`, open a new chat and paste this:

   > Remember this about my work: I am evaluating a fictional add-on acquisition code-named Project Lighthouse.

3. In `Lab: Sandbox`, open a chat and ask: `What deal am I evaluating?`

**Check:** Claude should not know about Project Lighthouse, because memory does not cross projects.

4. Go to the page for `Lab: Ridge Partners`. Find the **Use account memory** toggle. Turn it **off**. This blocks your account-level memory from entering this project.
5. In a chat in that project, open the chat menu and look for the option to turn memory off for a single chat.

**Rule of thumb:** On any project that holds client or deal material, turn off account memory. This is a conservative practice, not an official requirement. The slides label it an inference.

Record in `lab-notes.md`: whether Sandbox knew about Lighthouse, and where you found the toggle.

## Part 4: Pin, archive, and move a chat (3 min)

1. Pin `Lab: Ridge Partners`. It should appear in your side panel.
2. In `Lab: Sandbox`, start a standalone chat outside any project. Use the chat menu to **add it to** `Lab: Ridge Partners`.
3. Use the chat menu on that chat to **move it** to `Lab: Sandbox`.
4. Archive `Lab: Sandbox`. Confirm you can still open its chats.

**Warning:** Do not delete anything unless you mean to. You must unarchive a project before you can delete it. Deletion is permanent and removes chats, files, and instructions. When in doubt, archive.

## Part 5: Explore the project coordinator (3 min)

The newer Projects beta adds a coordinator. It scopes your goal, delegates pieces to parallel threads, and assembles the results. Each thread is a full Claude Code cloud session with its own branch and repository copy. Threads share a memory, and a Library holds uploaded files and thread outputs.

Availability varies. Team plans receive the new version by default from December 9. Enterprise stays off until an owner enables it. Projects with a coordinator cannot be shared. If you do not see the option, read the walkthrough below and skip the build.

**If you have it:**

1. Create a project named `Lab: Coordinator` with **Project coordinator** on.
2. Upload `starter/knowledge/fund-faq.md` to its Library.
3. Give the coordinator this goal:

   > Read the fund FAQ. In parallel, (a) draft five questions an investor would ask next, and (b) draft a one-paragraph summary for new hires. Combine both into a single page.

4. Watch the threads start. Note the task each thread received.

**Check:** You should see at least two threads and one combined result.

**Safety note:** Auto mode uses a separate classifier to block risky actions, such as merging a pull request no human approved. Beta limits include 200 new threads a day, 16,000 characters of instructions, one owner, and no sharing.

**If you do not have it:** Read the facilitator's demo notes and write down one task at your firm you would hand to parallel threads.

## Part 6: Wrap up (1 min)

Complete the checklist at the bottom of `lab-notes.md`. Then answer one question: **Which setting will you change first on your next client project?**

## Take-home checklist

- [ ] Classic projects still work. The new version is optional.
- [ ] Chats are isolated. Put shared facts in knowledge or instructions.
- [ ] Memory is per project. Turn off account memory on confidential projects.
- [ ] Archive before you delete. Deletion cannot be undone.
- [ ] Check the live Help Center page before you promise capacity to a client. No numeric file or token limits are published on the page we reviewed.

## Host this lab on GitHub

1. Create a new repository and push these files to the `main` branch.
2. Optional: in **Settings > General**, check **Template repository** so others can click **Use this template**.
3. Optional: in **Settings > Pages**, set the source to **Deploy from a branch**, choose `main` and `/ (root)`. GitHub renders this README as the lab page. The included `_config.yml` sets a theme.
4. Keep the repository **private** if you adapt it with real firm material.

## Sources

See [docs/sources.md](docs/sources.md).
