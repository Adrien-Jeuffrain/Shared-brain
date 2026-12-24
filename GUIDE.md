# Install and use Shared Brain

Five steps to give Claude and ChatGPT the same memory on your computer. Then add the options you want, in any order. You need both assistants, with an app that can read and edit files in a folder, such as the Claude and ChatGPT desktop apps. This depends on your plans.

## Install

1. On the repository page, click **Code**, then **Download ZIP**. Unzip it and move the **vault** folder to your documents. You can rename it.
2. Give Claude and ChatGPT access to that folder.
3. Paste this line into the personal instructions of both: `Shared workspace: when the shared folder is accessible, read its AGENTS.md first and follow it.`
4. Tell Claude, in a chat with access to the folder: `I never take calls on Fridays. Remember it.`
5. Ask ChatGPT, in a chat with access to the folder: `Which day should I keep free of calls?`

**It works** if ChatGPT answers “Friday”. The preference is now a dated line in **Profile.md**, which you can open and correct.

## Everyday use

- **Talk normally.** Lasting information is saved without a command. The assistant decides what counts, so it can miss something.
- **To resume a project,** name it. The assistant reads its handoff.
- **Once a week,** read Profile.md and To sort.md, correct what is wrong and move what is unsorted.

## Add what you need

| Option | What it adds |
| --- | --- |
| [A. Your projects](#option-a-your-projects) | Each project resumes where it stopped, with either assistant |
| [B. The phone](#option-b-the-phone) | What you say on your phone reaches the shared folder |
| [C. The 3D view](README.md#open-the-vault-in-obsidian-optional) | Your notes as a network, in Obsidian |

### Option A. Your projects

1. Replace the example preferences in **Profile.md** with your own.
2. Ask either assistant: `Create a project named [name], with its Handoff.md, using the onboarding example as a model.`
3. To resume it later, in any chat with access to the folder, name the project.

Delete the onboarding and knowledge examples when you no longer need them. If you use Obsidian, update the links in Start here.md.

<details>
<summary>Try it first with the example project</summary>

1. Paste this into a new chat: `Resume the onboarding project. What is the next action?` It should answer that the measurement period is still open, 14 or 30 days.
2. Reply: `The team chose a 30-day period. Record it.` Open projects/onboarding/Handoff.md and check that the decision is there with a date.
3. Open a new chat with the other assistant and ask what the team decided. It should answer 30 days.

</details>

### Option B. The phone

A phone chat usually cannot reach a folder on your computer. It leaves a short note in Airtable, and a task on the computer files it. You need an Airtable account and the Claude desktop app.

1. In Airtable, create an empty base and import [setup/notes.csv](setup/notes.csv) with **+ Add or import**, then **CSV file**.
2. Double-click the column name **Processed** and change its type to **Checkbox**.
3. Connect Airtable to Claude and to ChatGPT, for this base only when you can choose, and allow them to create records.
4. Replace the line from the installation with the longer text for [Claude](setup/claude-instructions.md) and for [ChatGPT](setup/chatgpt-instructions.md), with your two identifiers.
5. In the Claude desktop app, create a local daily task with the text of [setup/filing-task.md](setup/filing-task.md) and the same two identifiers.
6. Click **Run now** and choose “always allow”. The two sample notes are filed and checked as Processed.
7. On your phone, mention a real preference in a new chat. A row appears in Airtable, and the next run files it.

**Your two identifiers.** Open the table in a browser. In `airtable.com/appXXXXXXXXXXXXXX/tblXXXXXXXXXXXXXX`, the part that starts with `app` replaces BASE_ID and the part that starts with `tbl` replaces TABLE_ID.

<details>
<summary>Settings of the daily task</summary>

1. Open the **Code** tab, then **Scheduled** and **New task**. Choose **Set up manually** or **Local** if a menu opens.
2. Name it `file-inbox` and paste the text.
3. In **Advanced settings**, turn on **Only on this computer** and choose your copy of the vault folder.
4. Choose **Daily**, a time when the computer is usually on, and the permission mode **Accept edits**.
5. Click **Create**.

Labels can vary with the version. See the [official documentation](https://code.claude.com/docs/en/desktop-scheduled-tasks).

</details>

<details>
<summary>Tips for the phone</summary>

- **Texts in French.** [setup/consignes-en-francais.md](setup/consignes-en-francais.md) holds the French texts I use, including the daily task, with field and file names changed to match this repository. The English texts have not been tested on a phone.
- **ChatGPT projects.** A project with its own instructions may not use the general ones. Paste the text there too if notes do not arrive.
- **Confirmations.** If Airtable keeps asking for confirmation, notes will wait for your approval.
- **Where the sample notes go.** The first goes to Profile.md, the second to the onboarding handoff. If you deleted that example, the second goes to To sort.md.

</details>

## Make it yours

These options are a starting point. They are plain files, so organize them your way: one folder per project, client or theme, a reading list, meeting notes, your own rules in AGENTS.md, other scheduled tasks. You can ask either assistant to set it up with you. Only the limits of your Claude, ChatGPT and Airtable plans apply.

If you rename Profile.md, To sort.md, projects or knowledge, change the name in AGENTS.md and in the texts you pasted too.

## If something goes wrong

| Problem | Try this |
| --- | --- |
| ChatGPT answers but saves nothing | Use a reasoning model. In my tests, two attempts failed before one worked with a reasoning model and the firmer instruction in this repository |
| Notes stay unprocessed | Check that the computer is awake and the Claude app is open. A missed run is caught up once when the app starts again |
| The task waits for permission | Open its last run, answer the prompt and choose "always allow" |
| A cloud task cannot find the folder | Use a local task. A cloud task has no direct access to your files |

Never store passwords or keys in the folder or the inbox. Both assistants can read everything you put there.

## What was tested

<details>
<summary>Tested and not tested</summary>

**In real use, December 2026, on my Mac and phone**
- Saving from Claude and ChatGPT on the phone, filing by the local task started by hand, and finding the information again with the other assistant. The texts I use are in French. This repository includes them without my identifiers and with its own field and file names, plus English versions.
- One scheduled run of the local task, on 23 December 2026, with no action from me. It marked 3 notes as filed in Airtable. The file on the Mac was not reopened to check them.

**From this guide, on 22 December 2026, by Claude**
- The inbox import and the Processed checkbox, on screen in a new, empty Airtable base.
- The example project and the filing task, followed on a copy of this folder. The decision and both sample notes were written to the right files, read back and marked as processed. The files were later sorted into vault and setup: the links, paths and file contents were checked again, not the whole circuit.

**Not tested**
- The installation with Claude and ChatGPT side by side on this sample folder. Claude did both sides on a copy: it wrote the preference, then found it by reading only the files.
- The inbox with Source left as long text. The earlier test used a select.
- The English texts pasted into the phone apps, and the French ones with this repository's field and file names.
- The setup screens of the daily task with this exact text, and an unattended daily run with it. The run above used my own French text.
- Windows, Android and other plans.

</details>
