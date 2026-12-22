# Install and use Shared Brain

Start with Part 1. It works on its own on a computer. Part 2 adds the phone.

**You need**
- Part 1: an assistant that can read and edit files in a folder, such as Claude or ChatGPT's desktop app with folder access.
- Part 2: an Airtable account connected to Claude and to ChatGPT, and the Claude desktop app for the daily task. Availability depends on your plans.

## Part 1. The shared folder

1. Download this repository (**Code**, then **Download ZIP**) and unzip it. Copy the **vault** folder to where you keep your documents. You can rename it.
2. Give each assistant access to that copy.
3. Paste this into a new chat: `Read AGENTS.md, then resume the onboarding project. What is the next action?` It should answer that the measurement period is still open, 14 or 30 days.
4. Reply: `The team chose a 30-day period. Record it.` Open projects/onboarding/Handoff.md and check that the decision is there with a date.
5. Open a new chat, with the other assistant if you can, and ask what the team decided. It should answer 30 days.

**Make it yours**
1. Replace the content of Profile.md with your own stable preferences.
2. For each project, create `projects/[project]/Handoff.md`, using the onboarding example as a model.
3. Delete the onboarding and knowledge examples. If you use Obsidian, update the links in Start here.md.

## Part 2. The phone inbox

A phone chat usually cannot reach a folder on your computer. It leaves a short note in Airtable, and a task on the computer files it.

### 1. Create the inbox

Create an Airtable base named **Inbox** and import [setup/notes.csv](setup/notes.csv) with **+ Add or import**, then **CSV file**. Rename the table **Notes**. Airtable imports every column as long text, so double-click the names of **Source** and **Processed** to change their types:

| Field | Type | Filled in by |
| --- | --- | --- |
| Note | Long text | The assistant in the chat |
| Source | Single select: Claude, ChatGPT | The assistant in the chat |
| Topic | Long text or single line text | The assistant in the chat |
| Processed | Checkbox | The daily task |
| Filed in | Long text or single line text | The daily task |

Open the table in a browser. Its address looks like `airtable.com/appXXXXXXXXXXXXXX/tblXXXXXXXXXXXXXX`. The part that starts with `app` is your BASE_ID and the part that starts with `tbl` is your TABLE_ID.

### 2. Connect Airtable to both assistants

Give access to the Inbox base only when the connection lets you choose. In Claude, add the Airtable connector. In ChatGPT, install it from the plugin directory. Allow it to create records. If it keeps asking for confirmation, notes will wait for your approval.

### 3. Paste the instructions

Replace BASE_ID and TABLE_ID in each text first.

| Text | Where to paste it |
| --- | --- |
| [setup/claude-instructions.md](setup/claude-instructions.md) | Claude settings, personal instructions |
| [setup/chatgpt-instructions.md](setup/chatgpt-instructions.md) | ChatGPT personalization, custom instructions |

These English texts have not been tested on a phone. [setup/consignes-en-francais.md](setup/consignes-en-francais.md) holds the French texts I use, including the daily task, with field and file names changed to match this repository.

In ChatGPT, a project with its own instructions may not use the general ones. Paste the text there too if notes do not arrive.

### 4. Create the daily task

In the Claude desktop app:

1. Open the **Code** tab, then **Scheduled** and **New task**. Choose **Set up manually** or **Local** if a menu opens.
2. Name it `file-inbox` and paste [setup/filing-task.md](setup/filing-task.md), with your two identifiers.
3. In **Advanced settings**, turn on **Only on this computer** and choose your copy of the vault folder.
4. Choose **Daily**, a time when the computer is usually on, and the permission mode **Accept edits**.
5. Click **Create**, then **Run now**. Choose "always allow" when it asks for permission.

Labels can vary with the version. See the [official documentation](https://code.claude.com/docs/en/desktop-scheduled-tasks).

### 5. Check the whole circuit

1. After **Run now**, the two sample notes should be checked as Processed. The first appears in Profile.md, the second in the onboarding handoff. If you deleted that example, the second goes to To sort.md.
2. On your phone, open a new chat in each app and mention a real preference without asking to save it. A row should appear in the inbox.
3. Run the task again, then ask each assistant for what you told the other.

## Everyday use

- **Talk normally.** Lasting information is saved without a command. The assistant decides what counts, so it can miss something.
- **To resume a project,** name it. The assistant reads its handoff.
- **Once a week,** read Profile.md and To sort.md, correct what is wrong and move what is unsorted.

## If something goes wrong

| Problem | Try this |
| --- | --- |
| ChatGPT answers but saves nothing | Use a reasoning model. In my tests, two attempts failed before one worked with a reasoning model and the firmer instruction in this repository |
| Notes stay unprocessed | Check that the computer is awake and the Claude app is open. A missed run is caught up once when the app starts again |
| The task waits for permission | Open its last run, answer the prompt and choose "always allow" |
| A cloud task cannot find the folder | Use a local task. A cloud task has no direct access to your files |

Never store passwords or keys in the folder or the inbox. Both assistants can read everything you put there.

## What was tested

**In real use, December 2026, on my Mac and phone**
- Saving from Claude and ChatGPT on the phone, filing by the local task started by hand, and finding the information again with the other assistant. The texts I use are in French. This repository includes them without my identifiers and with its own field and file names, plus English versions.

**From this guide, on 22 December 2026, by Claude**
- The inbox import and the Processed checkbox, on screen in a new, empty Airtable base.
- Part 1, steps 3 and 4, and the filing task, followed on a copy of this folder. The decision and both sample notes were written to the right files, read back and marked as processed. The files were later sorted into vault and setup: the links, paths and file contents were checked again, not the whole circuit.

**Not tested**
- The English texts pasted into the phone apps, and the French ones with this repository's field and file names.
- The setup screens of the daily task with this exact text, and an unattended daily run.
- Part 1 with two different assistants on this sample folder.
- Windows, Android and other plans.
