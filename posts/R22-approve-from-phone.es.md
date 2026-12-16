# R22: Mi agente le pregunta a mi teléfono antes de actuar

**Video:** 2026-12-14 · voz en inglés

Darle a un agente de IA acceso a tu computadora es útil. Darle el botón de borrar merece una
conversación. Mi configuración hace que Claude Code le pregunte a mi teléfono antes de cambiar
algo: leer pasa sin preguntar; los comandos y los cambios esperan un toque en Aprobar o
Denegar en Telegram.

## Los tres pasos

1. **Crea un bot gratis de Telegram.** En Telegram, escríbele a @BotFather, manda `/newbot` y
   copia el token que te da. Guárdalo en privado: va en un archivo de configuración que solo tu
   usuario puede leer, nunca en tu proyecto, en un registro ni en una captura.
2. **Pídele a Claude Code un hook.** Un hook es un programa pequeño que Claude Code ejecuta
   antes de cada acción. El prompt está abajo.
3. **Activa el hook** en la configuración de Claude Code, en `PreToolUse`, con un tiempo límite
   un poco mayor que la espera del hook (el hook espera 300 s, la configuración permite 330 s).

## Qué hace

- **Las herramientas de solo lectura pasan sin preguntar:** Read, Grep, Glob, LS, TodoWrite,
  NotebookRead.
- **Todo lo demás le pregunta al teléfono:** el mensaje muestra la hora, la herramienta, la
  carpeta del proyecto y el comando exacto, o el archivo y los primeros 300 caracteres de lo
  que quiere escribir. Dos botones: Aprobar y Denegar.
- **Sin respuesta en 5 minutos, es no.** La acción se deniega y el agente recibe el motivo.
- **Si el bot está caído o Telegram no responde, el hook no decide nada** y Claude Code
  pregunta en la terminal, como sin el hook. Un enlace roto con el teléfono nunca es un "sí".
- **Cada decisión queda en un archivo de registro** del proyecto: hora, herramienta, pedido y
  decisión.

## Costo (precios a dic 2026)

**$0** por el bot de Telegram. Claude Code viene con Claude Pro, $20 al mes, con límites de
uso. Hice mis herramientas con Max, $200 al mes; ahora Pro alcanza para mantenerlas.

## Pruébalo

Pega esto en Claude Code. Está escrito a partir de mi hook en uso; el hook corrió en mi
proyecto de demo para el video.

El prompt va en inglés, que es como lo probé.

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

## Detalles a tener en cuenta

- **El tiempo límite del hook en la configuración debe ser mayor que su espera.** Si Claude
  Code corta el hook antes, nunca ves un "denegado" limpio.
- **Solo un programa puede leer las actualizaciones de un bot a la vez.** Si el mismo bot hace
  otros trabajos, deja que un programa consulte Telegram y que el hook le pregunte a ese
  programa, o usa un segundo bot.
- **El mensaje y el registro guardan lo que el agente pidió hacer.** El comando y los primeros
  300 caracteres de un cambio van a Telegram y al archivo de registro: no dejes secretos ahí. Y
  300 caracteres son una vista previa, no el cambio completo.
- **Es una red de seguridad, no un entorno aislado.** Lee lo que apruebas: un toque en Aprobar
  ejecuta el comando exactamente como se ve.

---

**In English:** My AI agent asks my phone before it acts: a Claude Code hook and a free
Telegram bot. Reading passes; commands and edits wait for Approve or Deny. No answer in 5
minutes means no. If Telegram is down, Claude Code asks in the terminal as usual. Every
decision goes to a log. Cost: bot $0; Claude Code comes with Claude Pro, $20/month with usage
limits (prices as of Dec 2026).
