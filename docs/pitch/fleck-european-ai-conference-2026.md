# Fleck: product pitch, European AI Conference 2026

*The European AI Conference 2026 · The Convention Centre Dublin · 2 December 2026*

**Files in this folder**

- `fleck-european-ai-conference-2026.pdf`: the deck, 12 slides, 16:9, for presenting or sending.
- `fleck-european-ai-conference-2026.pptx`: the same slides as full-slide images, with the speaker notes below in each slide's notes. To change a slide's wording, edit the deck itself and export again.
- This file: the slide text and speaker notes, so the pitch can be reviewed in a pull request.

**Format.** About 5 minutes, one idea per slide. The conference runs roundtables and 1:1 matchmaking, not a pitch stage, so the deck works for a short talk or across a table on a laptop. The audience is AI builders, product leaders, enterprise AI budget holders and VCs.

**To fill in before presenting:** the presenter name (slide 1 notes), the funding ask (slide 12), contact details (slide 12).

**Ground rules.** Every claim comes from this repo: the MVP spec (`docs/superpowers/specs/2026-10-30-fleck-mvp-design.md`), the hand-over notes (`docs/superpowers/handover.md`) and the build log (`docs/superpowers/build-log.md`). The screenshots use the demo library's fictional firm and prospects. No real client is named. Market size, traction, team and the ask are not in the repo, so the deck leaves placeholders for them rather than inventing figures.

---

## 1. The answer, before the silence.

A bot-free AI copilot for presales calls. It hears the client's question and shows the answer from your own material, with its source, in seconds.

> **Notes.** Hi, I'm [name] from Fleck. In one line: Fleck is a copilot for the salesperson in a client call. It doesn't join the call as a bot. It listens, notices when the client asks a question, and puts the answer from your firm's own material on your screen, with the document it came from, in about two seconds. Let me show you why that matters.

## 2. The problem

**In a presales call, the question that decides the deal lands before anyone can find the answer.**

| Commercial | Proof | Delivery and risk | Technical |
|---|---|---|---|
| Rates, team size, how fast you can start, fixed price or T&M. | Have you done this before? For whom, with what result? | Who owns the code, data security, SLAs, what if someone leaves. | How would you automate our flow? Which models? Where does our data go? |

The answers exist, scattered across past proposals, SOWs, case studies and rate cards. They are just not in the salesperson's head when the question lands.

> **Notes.** Picture a services firm in a first call with a prospect. The client asks four kinds of question: commercial, proof, delivery and risk, and technical. Every answer exists somewhere: a rate card, a case study, an old SOW. But not in your head at that second. You stall, you say "let me get back to you", or worse, you guess.

## 3. A slow answer costs credibility. A wrong number costs the deal.

And the client may have their own AI checking what you say.

> **Notes.** This is the shift. Buyers now have AI too. If you quote a rate that isn't on your own rate card, or claim a project you didn't do, it gets caught. So the bar isn't just "fast". It is "fast and right, from our own material".

## 4. What Fleck is: it sits in the call with you. Not as a bot.

1. **It listens.** Captures your mic and the call audio on your laptop. Nobody sees a "Fleck Notetaker" join the meeting.
2. **It notices the question.** Transcribes live on the laptop and recognises when the client, not you, asks something that matters.
3. **It answers, with a source.** Two or three lines from your firm's own library, with the document named, in a panel only you can see.

> **Notes.** Here's what Fleck does. One: it listens on your own laptop, capturing your mic and the call audio. No bot joins Zoom or Meet, so there is no "who is this bot?" moment. Two: it transcribes locally and recognises when the client asks a real question, not small talk and not "can you see my screen?". Three: it shows a short answer from your firm's library, with the source, in a floating panel that stays out of screen shares.

## 5. The client asks. About two seconds later, you have the answer.

![Fleck's answer panel](../superpowers/screenshots/helper-panel-answer.png)

The answer panel floats over the call. It never takes focus, never makes a sound, and stays out of screen shares. Every answer carries its label and its source: here, **Our material · Rate card FY2026**.

*Demo data: a fictional firm and prospect, replayed through the real pipeline.*

> **Notes.** This is the real panel, from a replayed demo call. The client says: "What does a senior engineer cost per month? Offshore." Fleck answers from the rate card: 5,200 a month. The green label says "Our material" and names the document. The salesperson reads it without switching windows and answers in their own words. The panel doesn't show up if you share your screen; we tested that.

## 6. Honest by design: Fleck never shows a made-up fact as yours.

| Label | What it means |
|---|---|
| **Our material** | From your library, cited. Rates, dates, team sizes and past results come only from your documents. A number the cited document doesn't contain is caught before it is shown. |
| **General knowledge** | Clearly marked as not ours. When the library has nothing, a general answer is labelled "not from our material", and it never contains prices or claims about your past work. |
| **Not in our material** | Says when it doesn't know. Asked for a ballpark price the library doesn't support, Fleck declines instead of inventing one. |

> **Notes.** The hardest design rule we set: a made-up fact shown as ours is a failure, even if everything else works. So every answer has one of three labels. Our material: cited from your library, and the numbers are checked against the cited document. General knowledge: clearly marked as not ours, with no prices or past-work claims. And Not in our material: in the demo the client asks for a ballpark project price, and Fleck says it doesn't have one rather than guess.

## 7. Prepared before. Remembered after.

- **The brief.** The questions this client is likely to ask, the best answer for each, and where your material is thin.
- **The notes.** Recording, transcript, your notes word for word, and every moment Fleck helped.
- **The chat.** Ask across every meeting. Answers cite the meeting, the timestamp and the document.

Screenshots: `docs/superpowers/screenshots/brief.png` and `meeting-after.png` (demo data).

> **Notes.** Live help is the moment that matters, but it's one of three. Before the call, Fleck builds a brief: the questions this client is likely to ask and the best answer for each, plus an honest list of where your material is thin. After the call you get the recording, the transcript, your notes kept in your words, and a list of every time Fleck helped and whether you used it. And the whole team can chat over every meeting, with citations back to the exact moment.

## 8. Private by architecture: live help runs on the laptop. Audio never leaves it.

On the laptop: **mic and call audio** (two streams: you and the client) → **live transcription** (Whisper on the laptop's GPU) → **question detection** (a small local classifier, no LLM) → **search your library** (hybrid keyword and vector search) → **answer and checks** (a local Qwen3 model; citations and numbers checked).

- **Leaves the laptop live:** only the client's question text, with names redacted, for a general-knowledge answer. One switch (`FLECK_LIVE_FALLBACK=off`) turns it off; tested: no connection leaves the machine.
- **After the call:** the summary and team chat use Claude, with the transcript, notes and library text. Never during the call.

*Measured on an Apple M5 laptop, 24 GB. Live models: Whisper large-v3-turbo, Qwen3 4B, Qwen3 embeddings.*

> **Notes.** For a European audience this is the slide that matters most. Everything that happens during the call runs on the salesperson's own laptop: capture, transcription, question detection, search and the answer itself. Audio never goes to a cloud. The one live exception is optional: if your library has nothing, the question text alone, with names redacted, can go to Claude for a general answer. Turn that off and the live path is fully local; we have a test that fails if anything leaves the machine. After the call, the summary and the team chat do use Claude, and we say so plainly.

## 9. Measured, not promised: we wrote the targets down first. Then we measured.

| Number | What it is |
|---|---|
| **2.3 s** | First words on screen, p95, from the library. Target 3 s. |
| **24/24** | Client questions caught over three full replays, each with the expected answer and 0 false triggers. |
| **0** | False triggers in a 60-minute soak: 80 of 80 questions caught. |
| **0** | Connections off the laptop on the live path, with the cloud fallback off. |

Measured on scripted presales conversations replayed through the real pipeline. Real calls with real clients are the next step.

*Source: Fleck MVP hand-over notes and build log (Task 22 and the 60-minute soak). Apple M5, 24 GB.*

> **Notes.** We set hard gates before building: first words within 3 seconds at the 95th percentile, at least 90 percent of questions caught, at most one false trigger per ten minutes. Measured: 2.3 seconds p95 to first words from the library. 24 of 24 questions over three replays, with no false triggers. A 60-minute soak with no false triggers, 80 of 80. And with the fallback switched off, nothing left the laptop. To be clear: these are scripted conversations replayed through the real pipeline. A pilot on real client calls is next.

## 10. Why it wins: a different shape from today's tools.

| | Meeting bots | After-call notetakers | Chat over your docs | **Fleck** |
|---|---|---|---|---|
| No bot joins the call | No | Often | Not in the call | **Yes** |
| Helps while the client is asking | No | No | Only if you type | **Yes, in seconds** |
| Answers from your own material, cited | No | No | Yes | **Yes** |
| Says "not in our material" | No | No | Varies | **Yes** |
| Live path runs on the laptop | No | Rarely | No | **Yes** |
| Brief before, memory after | After only | After only | No | **Both** |

*What is typical of each category; individual products vary.*

> **Notes.** Where does Fleck sit? Meeting bots join your call and give you notes afterwards. Bot-free notetakers fix the bot problem, but they still help after the call. Chat over your documents can answer from your material, but only if you stop and type while the client is talking. Fleck is the one shape that combines all of it: no bot, help while the question is still in the air, answers from your own material with a source, honest when it doesn't know, and the live path on your own machine.

## 11. Where we are: built, measured, and ready for real calls.

| Today · MVP on macOS | Next · pilot | Then · scale |
|---|---|---|
| Menu-bar helper, bot-free capture | Live pilot on real presales calls | Windows capture |
| Google sign-in and calendar | Measure echo and latency on real Meet and Zoom calls | Outlook calendar; Teams and Webex |
| Library: PDF, Word, PowerPoint, Excel | Consent and retention rules for call video | Many teams per install, SSO |
| Brief, live answers, notes, chat | | CRM push and European languages |
| Call video and audio playback | | |

*Today's limits: macOS only, English only, one team per install.*

> **Notes.** Where we are: the MVP is built and runs end to end on macOS: capture without a bot, Google sign-in and calendar, a library that reads your PDFs, Word, PowerPoint and Excel, the brief, live answers, notes, chat, and playback of the call. Next is a pilot on real presales calls, where we measure echo and latency on real Meet and Zoom calls, and settle consent and retention rules for call video. Then Windows, Outlook and Teams, multiple teams and SSO, CRM push, and European languages beyond English.

## 12. What we're looking for in Dublin. Stay present. Fleck has the answer.

- **Design partners:** presales and bid teams at consulting and services firms who will pilot Fleck on real client calls.
- **Investors:** [Raising €__ to fund the pilot and Windows support.]
- **Enterprise AI leaders:** conversations on on-device AI, and on what may leave the laptop during a client call.

Thank you · [Name] · [email] · [website]

> **Notes.** That's Fleck. In Dublin we are looking for three things: presales teams willing to pilot on real client calls, [the investment ask], and conversations with enterprise AI leaders about on-device AI and what should leave a laptop during a client call. Thank you. Come and find me at the roundtables or the 1:1 matchmaking at lunch.

---

## Likely questions, and honest answers

- **"Is this on real calls yet?"** Not measured yet. All numbers come from scripted conversations replayed through the real pipeline. The real Meet and Zoom checks are the first pilot step (`docs/superpowers/manual-checks.md`).
- **"What goes to the cloud?"** Live: only the question text, with names redacted, and only when the library has no answer; it can be switched off. After the call: transcript, notes and library text go to Claude for the summary and chat, with names included.
- **"Do the participants know?"** Fleck records openly on the salesperson's machine. Consent and retention rules for call video are still open and part of the pilot.
- **"What about GDPR?"** The design keeps audio and the live path on the laptop, but Fleck has not been through a compliance review. Don't claim compliance.
- **"Known weak spots?"** The number check matches figures by value, not meaning. Redaction misses some name forms (lower case, misspellings, non-attendees). Latency rises when another app shares the local model. See `docs/superpowers/handover.md` §4.
