# Voice Assistant

**A voice button on the rail lets you ask questions out loud and hear the answer spoken back, with a subtitle on screen.** Tap it and talk (it stops listening when you do), or hold it while you talk. You choose which assistant answers.

Every question is sent with the truck's live state (driver, driving or parked and where, battery and range, now playing), so you can ask things like "how much range do I have?" in context. **The assistant can't change anything on the truck**: if it tries, the cockpit shows "Not done from the truck".

## Pick your assistant

Settings › **Media & WOPR** › **Assistant**.

| Assistant | What it is | Needs |
|---|---|---|
| **WOPR** (the default in the code) | The project author's self-hosted home AI. It adds a calendar, gate codes and receipts (below). | A WOPR server you can log in to |
| **Claude** | Anthropic's models. `claude-opus-5-5` is the most capable; `claude-haiku-5-5` is faster and far cheaper. | An Anthropic API key |
| **OpenAI-compatible** | ChatGPT, Gemini, Groq, OpenRouter, or a model on your own computer through **Ollama** or **LM Studio**. You type the model name. | That service's key and address |
| **Home Assistant Assist** | HA's own conversation agent (optionally a specific one, such as a ChatGPT agent in HA) | The HA connection. Away from home, HA must be reachable from the internet. |

Cloud assistants need the internet. An assistant on your home network (`localhost`, a private LAN address, a `*.local` name) isn't blocked when the truck is offline.

**Siri and Alexa can't be picked here**: neither offers a way for another app to ask them. Siri works through CarPlay as usual.

## Speech in and out

| | Options |
|---|---|
| **Hearing you** (speech to text) | Through WOPR, or any OpenAI-compatible speech service (OpenAI, Groq…) |
| **Speaking back** | Through WOPR, an OpenAI-compatible speech service, or the **tablet's own voice** (free, offline) |

The microphone only works on a page the browser considers **secure**. See [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]] if the button says the microphone is blocked. On the bar-screen/Pi kiosk setup, a USB microphone is needed.

## WOPR extras

When WOPR is set up (Settings › Media & WOPR › WOPR, with its address and your login, which stays on the truck), these work **whichever assistant answers the voice button**:

- **Next appointment:** the next calendar event, one tap to open it in Waze
- **Gate codes on arrival:** when the truck stops somewhere WOPR knows, the entry code is shown. Codes are held **in memory only**: never written to disk, sent to Home Assistant or logged, and cleared when you leave, dismiss them, or after 30 minutes.
- **Flight suggestions:** a flight number in the next appointment is offered for [[Airport Pickup|Airport-Pickup]]

> **Automatic charging-receipt import** from your mailbox waits on a mail-search route that WOPR doesn't have yet. Until then, receipts are added by hand or pasted in. See [[Charging, Energy and Costs|Charging-Energy-and-Costs]].

### Testing without a WOPR server

`node scripts/mock-wopr.mjs` runs a stand-in WOPR on your computer (port 18190 by default) with the same routes, so the voice button, calendar and gate code features can be tried at a desk without calling anything real. Its test login is in the [script's header](https://github.com/jraben/truck-assistant/blob/main/scripts/mock-wopr.mjs).

> **Status:** the WOPR voice loop has been tested against the mock, not yet from a truck.

Full detail: "Track B" and "Assistant" in [docs/contract.md](https://github.com/jraben/truck-assistant/blob/main/docs/contract.md).
