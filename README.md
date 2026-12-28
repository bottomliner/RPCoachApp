# MEDDPICC Roleplay Coach

A prototype I built with AI help. Not affiliated with Cohere.

An AI buyer, running on Cohere Command A+, plays a skeptical enterprise buyer. The seller has 3 to 8 turns of typed discovery (3 to 5 for a quick drill or demo). Then a second Cohere call scores the call against MEDDPICC, with evidence, 2 or 3 coaching points and a next drill.

One file, `index.html`. No server, no database. You type your own Cohere key into the page and it stays in your browser.

## Buyers (all fictional)

| Buyer | Company | Code block | Lines |
|---|---|---|---|
| Director Han Seo-yeon, Head of Digital Transformation | Saebit Bank, Seoul | `BUYERS.kr` | 266–286 |
| Ms. Rachel Tan, Head of Claims and Customer Operations | Harbourline General Insurance, Singapore | `BUYERS.sg` | 287–307 |
| Mr. Kenta Nakamura, General Manager, Quality Assurance | Aokawa Precision Works, Nagoya | `BUYERS.jp` | 308–328 |

Each block holds the buyer's role, situation, style, opening lines by difficulty, the 8 hidden facts (one per MEDDPICC letter) and sources. In the code the letters are labelled M, E, Dc (Decision criteria), Dp (Decision process), P, I, Ch (Champion) and Co (Competition). The ideal question per letter for each buyer (`IDEAL`, Coach view only) is at lines 336–365. Sample calls are at lines 371–579, five per buyer. The prompts are built from these blocks: `buyerSystem` (the buyer), `scorePrompt` (the scorer, which sees the hidden facts) and `coachPrompt` (the coach, which doesn't).

## How it works

1. **Buyer prompt.** Cohere plays the buyer from their block. A hidden fact comes out only when the seller asks a good, specific question.
2. **Scoring, in two steps.** First, a scorer call reads the transcript against the buyer's hidden facts and returns Covered, Partial or Missed per letter, quoting the seller line that earned it. Second, a coach call writes the summary, the reason for each score, the coaching points and the next drill from the transcript and scores only. The coach never sees the hidden facts, so it can't leak them.
3. **Human review.** The seller or coach can override any score before locking it.
4. **Next drill.** The scorer picks the weakest letters, and starting the drill tells the buyer to guard those harder.

A 4-turn run uses about 6 Cohere calls. Sample sessions use none. The free trial key allows 1,000 calls a month.

## Other features

- **Sample sessions.** Five saved calls per buyer, from weak (1–2/16) to complete (16/16). "Play sample session" and "Next sample" show them in random order, with no repeats until all five have played, then a new random round starts. They work offline.
- **History.** A collapsed panel above How it works, with your last 20 scored calls, kept in this browser. Open, download as text, or delete. Open is paused during a live call.
- **Buyer guardrails.** Buyers may not invent numbers or facts outside their brief, share no more than their difficulty allows, and the app trims replies to a sentence limit set by difficulty: Guarded 4, Skeptical 3, Hostile 2. Skeptical buyers push back on unanswered questions and unproven claims; Hostile buyers refuse at least one question and push back on "tell me everything". These two rules are also enforced turn by turn: the app adds a private note to your latest line when you ask for everything, and on one random turn at Hostile. Buyers' briefs use plain words ("who owns the budget"), never MEDDPICC labels, so they talk like customers.
- **Slow replies and errors.** If Cohere takes more than 30 seconds, a notice above the typing box offers Try again, which resends your last line. Any Cohere error shows in the same place, in Cohere's own words, and your line goes back in the box.
- **Coach view.** Footer button, code-gated. Shows each buyer's brief, hidden facts, the ideal question per letter, a model 16/16 call and sources. The code sits in the page source, so it stops casual peeking during practice but isn't real security. For a real rollout, buyer briefs would live server-side.

**Key handling.** The key is typed on screen and kept for that browser tab only, unless "Remember on this device" is ticked. It's only ever sent to api.cohere.com and is never in this file or the repo.

## Update on GitHub Pages

1. Open the `RPCoachApp` repo and click **Add file → Upload files**.
2. Drag in `index.html` and `README.md`. GitHub replaces the old ones.
3. Click **Commit changes**, wait about a minute, then refresh your app link.

## 2-minute demo path

Before the call: open the link, check the key test says Connected, pick a buyer, Skeptical, 3 turns. Keep a second tab on a sample session in case Wi-Fi or the API fails.

- **0:00–0:15 — Why.** "Discovery is where deals are won or lost, and sellers rarely get to practise it safely. This gives a seller a realistic buyer, on Cohere's own model, and scores them against MEDDPICC."
- **0:15–1:15 — Live call.** Ask 3 discovery questions. Point out when the buyer holds back until a question is specific.
- **1:15–1:45 — Scorecard.** Show the 8 tiles, then one row with its evidence quote. "Every score points to the seller line that earned it, so coaching is about evidence, not opinion."
- **1:45–2:00 — Scale.** Show the override, the next drill and the buyer list. "Each buyer is one block of text, so enablement can add a new industry or region in about an hour."

**If something fails:** press **Load sample session** in the error banner, or **Play sample session** on the setup card.

## Limits I'd name if asked

- A prototype on a free trial key, not production. Trial keys aren't for commercial use.
- Scores come from a language model, so they can be wrong. That's why the override exists.
- History stays in one browser and doesn't sync between devices.
- Buyer briefs are readable in the page source.
