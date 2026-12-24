# Shared Brain

**One brain for two AIs.** Shared Brain gives Claude and ChatGPT the same long-term memory, on the computer and on the phone. What one writes down, the other can find: decisions, reasoning, progress and next steps. As the notes build up, both know you better.

- **They pick up each other's work.** Start a project with Claude and continue with ChatGPT. The decisions, the reasons behind them and the next action are already there.
- **They work as a team, and you stay in charge.** Claude suggests, you approve, ChatGPT carries it out. In my own use, my Claude allowance ran out faster, so this split saves it for thinking.
- **They get to know you.** Mention a preference once, even on the phone, and both can use it.
- **You repeat yourself less.** There is less context to give again in each new chat, which should also save tokens. I have not measured how many.
- **You organize the memory.** Sort it by project or by theme, in plain files you can read, correct and move.
- **You can check every note.** Each one is dated, sourced and read back after it is written.

I built it because restarting a project in a new chat meant repeating context and sometimes losing the reason behind a decision. This repository contains the working conventions and one fictional example. My real notes stay private. I set the goals and rules, ran the tests on my own devices, and wrote the files with help from both assistants.

> **En français : un seul cerveau pour deux IA.** Shared Brain donne à Claude et à ChatGPT la même mémoire, sur ordinateur et sur téléphone. Ce que l'une note, l'autre le retrouve : vos décisions, vos réflexions, l'avancée de vos projets. Au fil des notes, les deux vous connaissent de mieux en mieux.
> - **Elles reprennent le travail l'une de l'autre.** Commencez un projet avec Claude, continuez avec ChatGPT : les décisions, leurs raisons et la prochaine action sont déjà là.
> - **Elles travaillent en équipe, et vous gardez la main.** Claude propose, vous validez, ChatGPT exécute. À l'usage, mon quota Claude s'épuisait plus vite : avec cette répartition, je garde Claude pour la réflexion.
> - **Elles apprennent à vous connaître.** Une préférence donnée une seule fois, même sur téléphone, peut servir aux deux.
> - **Vous vous répétez moins.** Il y a moins de contexte à redonner à chaque nouveau chat, ce qui devrait aussi économiser des tokens. Je n'ai pas encore mesuré combien.
> - **Vous organisez la mémoire.** Par projet ou par thème, dans de simples fichiers que vous pouvez lire, corriger et déplacer.
> - **Vous l'adaptez librement.** Cinq étapes pour l'installer, puis vous ajoutez les options, les projets et les thèmes que vous voulez.
> - **Vous pouvez tout vérifier.** Chaque note est datée, sourcée et relue après son écriture.

**To install it, follow the five steps of the [guide](GUIDE.md).** The shared folder works on its own. Projects, the phone inbox and the 3D view are options you add when you want them, and you can extend it with your own folders, themes and rules.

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
| The local task files the waiting notes | Worked when started by hand: 5 notes filed and checked. One scheduled run, on 23 December, also worked with no action from me: 3 notes marked as filed in Airtable |
| Each assistant finds, on the phone, what I told the other | Worked in both directions |
| Filing from a cloud task | Dropped: it lost access to the Mac. The local task replaced it |

The local task runs every day. So far I have confirmed one unattended run, from the inbox only: I did not reopen the file on the Mac to check those 3 notes. Access to the folder also depends on the Mac being on and the app being open.

## Open the vault in Obsidian (optional)

1. In Obsidian Desktop, choose **Open folder as vault** and select your copy of the **vault** folder. Open **Start here** to see the entry points.
2. Optional: in **Settings → Community plugins**, install and enable [New 3D Graph](https://community.obsidian.md/plugins/new-3d-graph) and [Orrery](https://community.obsidian.md/plugins/orrery) for 3D views. The repository includes their IDs and the graph settings, with color groups for these sample notes.
3. Press **Cmd/Ctrl+P** and run **Open 3D Graph** to explore the network, or **Open orrery** for the rotating galaxy view. Orrery also renders in **Start here** in Reading view. Open an individual node to read that note.

The built-in Graph view works with the same notes and links.
