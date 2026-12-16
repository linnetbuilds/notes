# R22: My agent asks my phone before it acts

**Video:** 2026-12-14 · English voice

Giving an AI agent access to your computer is useful. Giving it the delete button deserves a
conversation. My setup makes Claude Code ask my phone before it changes anything: reading
passes, commands and edits wait for a tap on Approve or Deny in Telegram.

## The three steps

1. **Make a free Telegram bot.** In Telegram, message @BotFather, send `/newbot` and copy the
   token it gives you. Keep the token private: it goes in a config file with only your user
   allowed to read it, never in your project, a log or a screenshot.
2. **Ask Claude Code for a hook.** A hook is a small program Claude Code runs before each
   action. The prompt is below.
3. **Turn the hook on** in your Claude Code settings, under `PreToolUse`, with a timeout a
   little longer than the wait in the hook (the hook waits 300 s, the setting allows 330 s).

## What it does

- **Read-only tools pass without asking:** Read, Grep, Glob, LS, TodoWrite, NotebookRead.
- **Everything else asks the phone:** the message shows the time, the tool, the project folder
  and the exact command, or the file and the first 300 characters of what it wants to write.
  Two buttons: Approve and Deny.
- **No answer in 5 minutes means no.** The request is denied and the agent is told why.
- **If the bot is down or Telegram can't be reached, the hook decides nothing** and Claude Code
  asks in the terminal, as it does without the hook. A broken phone link never means "yes".
- **Every decision is written to a log file** in the project: time, tool, request, decision.

## Cost (prices as of Dec 2026)

**$0** for the Telegram bot. Claude Code comes with Claude Pro, $20/month, with usage limits.
I built my tools on Max, $200/month; now Pro is enough to maintain them.

## Try it

Paste this into Claude Code. It is written from my working hook; the hook itself ran in my
demo project for the video.

```text
Write a Claude Code PreToolUse hook in Python, using only the standard library, that asks my phone through a Telegram bot before Claude acts.
- Read the bot token and my chat id from ~/.config/approve-bot/config.json. Never print or log the token.
- Let these tools through without asking: Read, Grep, Glob, LS, TodoWrite, NotebookRead.
- For any other tool, send me a Telegram message with the time, the tool name, the project folder and the exact request (for Bash the command; for Edit and Write the file path and the first 300 characters), with inline buttons Approve and Deny.
- Wait up to 300 seconds for my tap. Approve allows the action; Deny or no answer denies it with a short reason.
- If Telegram can't be reached or the config is missing, make no decision, so Claude Code asks in the terminal as usual.
- Append every decision to outputs/approvals/log.md in the project: time, tool, request, decision.
Then show me the settings.json entry for it, with a timeout of 330 seconds.
```

## Gotchas

- **The hook's timeout in settings must be longer than its wait.** If Claude Code stops the
  hook first, you never see a clean "denied".
- **Only one program can read a bot's updates at a time.** If the same bot does other jobs,
  let one program poll Telegram and have the hook ask it, or use a second bot.
- **The message and the log hold what the agent asked to do.** The command and the first 300
  characters of an edit go to Telegram and into the log file: keep secrets out of them. And
  300 characters are a preview, not the whole change.
- **This is a safety net, not a sandbox.** Read what you approve; a tap on Approve runs the
  command exactly as shown.

---

**En español:** Mi agente de IA me pide permiso en el teléfono antes de actuar: un hook de
Claude Code (un pequeño control antes de cada acción) y un bot gratis de Telegram. Leer pasa
sin preguntar; comandos y cambios mandan un mensaje con Aprobar y Denegar. Sin respuesta en 5
minutos, es no. Si Telegram no responde, Claude Code pregunta en la terminal como siempre.
Cada decisión queda en un registro. El prompt de arriba está en inglés. Costo: bot $0; Claude
Code viene con Claude Pro, $20 al mes con límites de uso (precios a dic 2026).
