# MEDDPICC Roleplay Coach

A prototype I built with AI help. Not affiliated with Cohere.

An AI buyer, running on Cohere Command A+, plays a skeptical enterprise buyer. The seller has 3 to 8 turns of typed discovery (3 to 5 for a quick drill or demo). Then two more Cohere calls score the call against MEDDPICC and write the feedback: evidence for each letter, 2 or 3 coaching points and a next drill.

One file, `index.html`. No server, no database. You type your own Cohere key into the page and it stays in your browser.

## Buyers (all fictional)

| Buyer | Company | Code block | Lines |
|---|---|---|---|
| Director Han Seo-yeon, Head of Digital Transformation | Saebit Bank, Seoul | `BUYERS.kr` | 272–292 |
| Ms. Rachel Tan, Head of Claims and Customer Operations | Harbourline General Insurance, Singapore | `BUYERS.sg` | 293–313 |
| Mr. Kenta Nakamura, General Manager, Quality Assurance | Aokawa Precision Works, Nagoya | `BUYERS.jp` | 314–334 |

Each block holds the buyer's role, situation, style, opening lines by difficulty, the 8 hidden facts (one per MEDDPICC letter) and sources. In the code the letters are labelled M, E, Dc (Decision criteria), Dp (Decision process), P, I, Ch (Champion) and Co (Competition). The ideal question per letter for each buyer (`IDEAL`, Coach view only) is at lines 342–371. Sample calls are at lines 377–398, five per buyer, one sample per line.

The prompts are built from these blocks: `buyerSystem` (the buyer), `scorePrompt` (the scorer, which sees the hidden facts) and `coachPrompt` (the coach, which doesn't).

**Adding a buyer** takes three entries: a `BUYERS` block, an `IDEAL` block and a `SAMPLES` list. A buyer without the last two still works in live calls; Coach view and samples simply skip it.

## How it works

1. **Buyer.** Cohere plays the buyer from their block. A hidden fact comes out only when the seller asks a good, specific question.
2. **Scorer.** When the call ends, a scorer call reads the transcript against the buyer's hidden facts and returns Covered, Partial or Missed per letter, with the seller line that earned it. Covered needs a real quote from the seller's lines; a score without one is capped at Partial. Covered also needs the core of the fact, not a side detail: for the economic buyer, who holds the budget, so a signing limit alone is Partial. If the scorer's answer is incomplete or unreadable, nothing is saved and you can try scoring again.
3. **Coach.** A separate coach call writes the summary, the reason for each score, the coaching points and the next drill, from the transcript and scores only. It never sees the hidden facts, and any quote that isn't really the seller's words is dropped before it reaches the coach, so it can't leak them. If this step fails, the scores are already saved and Retry coaching runs it again.
4. **Human review.** The seller or coach can override any score before locking it.
5. **Next drill.** The coach picks the weakest letters, and starting the drill tells the buyer to guard those harder.

A 4-turn run uses about 6 Cohere calls. Sample sessions use none. The free trial key allows 1,000 calls a month.

## Other features

- **Sample sessions.** Five saved calls per buyer, from weak (1–2/16) to complete (16/16). In every sample the seller asks one question per turn and the buyer stays within the live sentence limits. The three weaker ones are 4 turns at Skeptical. The two strongest are at Guarded and run 6 turns (12/16) and 8 turns (16/16), because one question per turn unlocks only one or two letters. "Play sample session" and "Next sample" show them in random order, with no repeats until all five have played. They need no Cohere calls, so they work without Wi-Fi once the page is open.
- **History.** A collapsed panel above How it works, with your last 20 scored calls, kept in this browser. Open, download as text, or delete. Open is paused during a live call and while scoring. Saved calls keep their original date.
- **Unfinished calls.** A call in progress is kept in the browser tab, so a refresh or a reopened iPhone tab offers to resume it.
- **Buyer guardrails.** Buyers may not invent numbers or facts outside their brief, and share no more than their difficulty allows. The app trims replies to a sentence limit set by difficulty: Guarded 4, Skeptical 3, Hostile 2. Skeptical buyers push back on unanswered questions and unproven claims; Hostile buyers refuse at least one question. Some rules are also enforced turn by turn. On every turn, the buyer must correct anything the seller states about their company that isn't in the brief. At Skeptical, if the seller's first line ignores the buyer's opening question, the buyer pushes back. At Skeptical and Hostile, asking the buyer to "tell me everything" (or to enumerate or list all) triggers a refusal, and at Hostile the app picks one random turn the buyer must refuse. The scorer is told about that forced refusal, so it isn't held against the seller. Buyers' briefs use plain words ("who owns the budget"), never MEDDPICC labels, so they talk like customers.
- **Slow replies and errors.** If a buyer reply takes more than 30 seconds, a notice above the typing box offers Try again. Buyer-reply errors show in the same place, in Cohere's own words, and your line goes back in the box. Scoring and coaching each give up after 60 seconds and offer a retry. Back to setup, in the call card, gets you out of any call; if the call hasn't been scored, it asks first.
- **Typing.** On a phone, Return adds a line and the Send button sends. On a keyboard, Enter sends and Shift+Enter adds a line. Enter is ignored while you're still composing Korean or Japanese text.
- **Coach view.** Footer button, code-gated. Shows each buyer's brief, hidden facts, the ideal question per letter, a model 16/16 call and sources. The code sits in the page source, so it stops casual peeking during practice but isn't real security. For a real rollout, buyer briefs would live server-side.
- **Test info.** While testing, Hostile exports end with the hidden refusal turn, to check the buyer obeyed it. Remove this block before sharing the app widely.

**Key handling.** The key is typed on screen and kept for that browser tab only, unless "Remember on this device" is ticked. It's only ever sent to api.cohere.com and is never in this file or the repo.

## Update on GitHub Pages

1. Open the `RPCoachApp` repo and click **Add file → Upload files**.
2. Drag in `index.html` and `README.md`. GitHub replaces the old ones.
3. Click **Commit changes**, wait about a minute, then refresh your app link (add `?v=` and a new number if the old version still shows).

## 2-minute demo path

Before the call: open the link, check the key test says Connected, pick a buyer, Skeptical, 3 turns. Keep a second tab on a sample session in case Wi-Fi or the API fails.

- **0:00–0:15 — Why.** "Discovery is where deals are won or lost, and sellers rarely get to practise it safely. This gives a seller a realistic buyer, on Cohere's own model, and scores them against MEDDPICC."
- **0:15–1:15 — Live call.** Ask 3 discovery questions. Point out when the buyer holds back until a question is specific. In 3 turns at Skeptical, a good score is around 5 to 7 out of 16.
- **1:15–1:45 — Scorecard.** Show the 8 tiles, then one row with its evidence quote. "Every Covered score points to the seller line that earned it, so coaching is about evidence, not opinion."
- **1:45–2:00 — Scale.** Show the override, the next drill and the buyer list. "Adding a new industry or region is a buyer brief, its ideal questions and a few sample calls."

**If something fails:** press **Load sample session** in the error notice, or **Play sample session** on the setup card.

## Limits I'd name if asked

- A prototype on a free trial key, not production. Trial keys aren't for commercial use.
- Scores come from a language model, so they can be wrong. That's why the override exists.
- History stays in one browser and doesn't sync between devices.
- Buyer briefs are readable in the page source.
