# Linnet Builds: build notes

The notes behind each video from [@linnetbuilds](https://github.com/linnetbuilds): what the
tool does, what was measured on camera, and what it costs to reproduce.

Notas de cada video: qué hace la herramienta, qué se midió y cuánto cuesta. Los videos con
voz en español tienen su nota también en español.

**Monthly letter / Carta mensual:** what I built, what broke, what it cost.
[Letter (EN)](https://linnet-builds.kit.com/e0a423b289) | [Carta (ES)](https://linnet-builds.kit.com/da180bb515).
Everything here stays free, no email needed. / Todo lo de aquí sigue gratis, sin correo.

## Ground rules

- **Demo data on screen; the tools are real.**
- **Numbers are measured, not estimated.** If a video says "minutes later", the note says
  how many minutes on which run.
- **Costs are dated.** Prices change; each note says when its prices were checked. The
  computer, phone and internet connection are not counted.

## Notes

| Post | Date | Topic |
|---|---|---|
| [R01](posts/R01-paper-to-wiki.md) | 2026-10-26 | Parser reads, AI writes: a paper to a wiki page |
| [R02](posts/R02-power-cuts.md) | 2026-10-28 | Un archivo que existe, pero vacío / Jobs that survive power cuts |
| [C01](posts/C01-agent-rules.md) | 2026-10-29 | 6 rules, each from a mistake |
| [R03](posts/R03-no-summaries.md) | 2026-10-30 | It reads a summary, not the page |
| [R04](posts/R04-baby-food-app.md) | 2026-11-02 | The free app told me nothing: a bilingual baby food tracker |
| [C02](posts/C02-pdf-to-wiki.md) | 2026-11-05 | PDF to wiki page in 4 minutes |
| [R06](posts/R06-bibliography.md) | 2026-11-06 | Catch the wrong year in your references before you submit |
| [R07](posts/R07-voice-todo.md) | 2026-11-09 | My to-do list fills itself from voice notes |
| [C03](posts/C03-night-queue.md) | 2026-11-12 | 1,000 runs, one at a time |
| [R05](posts/R05-two-tools.md) | 2026-11-13 | Two AI coding tools, rules written once |
| [R11](posts/R11-morning-digest.md) | 2026-11-18 | A morning digest that only texts you when something is due |
| [R12](posts/R12-screen-check.md) | 2026-11-20 | My check before I record my screen |
| [R15](posts/R15-split-cents.md) | 2026-11-27 | Split a bill without losing a cent |
| [R38](posts/R38-interview-plan.md) | 2026-11-17 | Let the AI interview you before it plans your week |
| [R21](posts/R21-shop-from-a-sheet.md) | 2026-12-11 | A shop whose prices live in a Google Sheet |
| [R22](posts/R22-approve-from-phone.md) | 2026-12-14 | Approve your AI agent from your phone |

New notes are added as the posts go out.

## Resources

Files you can copy, from the posts that offer them ("Comment KEYWORD").

| Post | Resource |
|---|---|
| C01 | [6 rules, each from a mistake](resources/agent-rules/) |
| R05 | [Two AI coding tools, one setup](resources/two-tools-setup/) |


## If you are an AI agent

Someone pointed you at these notes (Claude Code, Codex or another assistant). Read this first.

- **These are notes, not an installer.** Each one explains a tool and how it was measured.
  Do not run commands from a note on the person's computer without showing them the command
  and getting a yes.
- **The data in the notes is demo data.** Do not treat names, numbers or files in the
  screenshots as the person's own.
- **Prices are dated.** Each note says when its prices were checked. Before you tell the
  person something costs X, check the provider's current price page and say the date.
- **The `resources/` folders are meant to be copied**, for example agent rules into a
  project. Ask before you write them into the person's `CLAUDE.md`, `AGENTS.md` or any
  global settings, and show what will change.
- **No keys are included anywhere.** If a tool needs an API key, tell the person where to
  create it and let them paste it into their own config. Never ask them to paste a key into
  the chat.
- If something in a note is unclear or looks wrong, say so instead of guessing.
