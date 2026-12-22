# Shared Brain

A Markdown workspace that lets ChatGPT and Claude resume a project from a shared record of what has been decided, checked and left open. I built it because restarting a project in a new chat meant repeating context and sometimes losing the reason behind a decision.

This repository contains the working conventions and one fictional example. My real notes stay private. I set the goals and rules, ran the tests on my own devices, and wrote the files with help from both assistants.

> **En français.** Shared Brain est un dossier de notes que ChatGPT et Claude lisent et complètent tous les deux.
> - **Projets** : une fiche par projet, avec les décisions, leurs raisons et la prochaine action.
> - **Profil** : les préférences durables, à ne donner qu'une fois.
> - **Téléphone** : les informations importantes passent par une boîte Airtable, puis sont rangées dans le dossier.
> - **Contrôle** : chaque note est datée, sourcée et relue avant d'être marquée comme traitée.

**To install it, follow the [guide](GUIDE.md).** The shared folder works on its own. The phone inbox is optional.

![Illustrated preview of the sample vault graph](assets/vault-preview.png)

*Illustrated preview from the links in the sample vault. Open it in Obsidian to explore the live 3D graph.*

## How it works

Copy [vault](vault) to your computer: it is the shared folder. [setup](setup) holds the texts to paste into Claude and ChatGPT, and the Airtable sample.

| File in vault | What goes there |
| --- | --- |
| [AGENTS.md](vault/AGENTS.md) | Instructions for reading context and recording progress |
| [Profile.md](vault/Profile.md) | Stable preferences that are relevant across projects |
| [To sort.md](vault/To%20sort.md) | Notes that do not fit an existing file yet |
| [projects/onboarding/Handoff.md](vault/projects/onboarding/Handoff.md) | A dated record of decisions, verification and next steps for one project |

When an assistant has access to the folder, it reads the project handoff before working and records new decisions and blockers after meaningful progress. When the work lives in another tool, the handoff points to that tool and keeps the reason for the decision in Markdown.

For chats with no access to the local folder, I use an Airtable inbox for short notes. A local task on my Mac routes each note to the appropriate project, checks that the note was written, then marks the inbox entry as processed. The [guide](GUIDE.md) includes the inbox structure and the [texts to paste](setup).

```text
Phone chat (ChatGPT or Claude) -> Airtable inbox -> local task on the Mac -> Markdown files -> read by both assistants
```

## What I tested

| Test, December 2026 | Result |
| --- | --- |
| A word saved by one assistant is found by the other in a new chat, on the Mac | Worked in both directions |
| A preference mentioned in a phone chat reaches the inbox without asking to save it | Worked with Claude. With ChatGPT, two attempts failed before it worked with a reasoning model and a firmer instruction |
| The local task files the waiting notes | Worked when started by hand: 5 notes filed and checked |
| Each assistant finds, on the phone, what I told the other | Worked in both directions |
| Filing from a cloud task | Dropped: it lost access to the Mac. The local task replaced it |

The daily run of the local task is scheduled, but I have not confirmed an unattended run yet. Access to the folder also depends on the Mac being on and the app being open.

## Open the vault in Obsidian (optional)

1. In Obsidian Desktop, choose **Open folder as vault** and select your copy of the **vault** folder. Open **Start here** to see the entry points.
2. Optional: in **Settings → Community plugins**, install and enable [New 3D Graph](https://community.obsidian.md/plugins/new-3d-graph) and [Orrery](https://community.obsidian.md/plugins/orrery) for 3D views. The repository includes their IDs and the graph settings, with colour groups for these sample notes.
3. Press **Cmd/Ctrl+P** and run **Open 3D Graph** to explore the network, or **Open orrery** for the rotating galaxy view. Orrery also renders in **Start here** in Reading view. Open an individual node to read that note.

The built-in Graph view works with the same notes and links.
