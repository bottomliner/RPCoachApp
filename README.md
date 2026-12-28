# MEDDPICC Roleplay Coach

A prototype I built with AI help. An AI buyer, running on Cohere Command A+, plays a skeptical head of digital at a fictional Korean bank. The seller has 3 to 5 turns of discovery. Then a second Cohere call scores the call against MEDDPICC, with evidence, 2 or 3 coaching points and a next drill.

One file, `index.html`. No server, no database. You type your own Cohere key into the page and it stays in your browser.

## How it works

1. **Buyer prompt.** Cohere plays Director Han from a written brief: her role, the bank's situation, and eight hidden facts, one per MEDDPICC letter. She reveals a fact only when the seller asks a good, specific question.
2. **Scoring prompt.** When the call ends, a separate Cohere call reads the transcript against a rubric. It returns Covered, Partial or Missed for each letter, quoting the seller line that earned it.
3. **Human review.** The seller or coach can override any score before locking it. The AI suggests, a person decides.
4. **Next drill.** The scorer picks the weakest letters. Starting the drill tells the buyer to guard those harder.

Each buyer reply is one call to the Cohere Chat API (v2), and scoring is one more, so a 4-turn run uses about 5 calls. The free trial key allows 1,000 calls a month.

**Key handling.** The key is typed on screen. By default it's kept for that browser tab only. "Remember on this device" keeps it in that browser's local storage. It's only ever sent to api.cohere.com and is never in this file or the repo.

## Put it on GitHub Pages

1. On github.com, click **New repository**. Name it `meddpicc-coach`, set it to **Public**, tick **Add a README**, then create it.
2. Click **Add file → Upload files**. Drag in `index.html` and this `README.md` (replace the auto-made one). Click **Commit changes**.
3. Go to **Settings → Pages**. Under Source, pick **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. Wait 1 to 2 minutes, then refresh the Pages screen. Your link appears at the top, e.g. `https://yourusername.github.io/meddpicc-coach/`.
5. Open the link on your laptop and your phone. Paste your Cohere trial key, press **Test**, and run one call.

To update later, upload a new `index.html` over the old one in the same repo. Pages refreshes in about a minute.

## 2-minute demo path

Before the call: open the link, make sure the key test says Connected, set Skeptical and 3 turns. Keep a second tab open on the sample session in case Wi-Fi or the API fails.

- **0:00–0:15 — Why.** "Discovery is where deals are won or lost, and sellers rarely get to practise it safely. This gives a seller a realistic buyer, on Cohere's own model, and scores them against MEDDPICC."
- **0:15–1:15 — Live call.** Start the call. Ask 3 discovery questions. Point out when Director Han holds back until the question is specific.
- **1:15–1:45 — Scorecard.** Show the 8 tiles, then one row with its evidence quote. "Every score points to the seller line that earned it, so the coaching conversation is about evidence, not opinion."
- **1:45–2:00 — Next drill and scale.** Show the override and the next drill. "For a team, each seller runs a drill a week, and the enablement lead looks at which letters the whole team misses."

**If something fails:** press **Load sample session** in the error banner, or **Play sample session** on the setup card. It's a saved call plus its scorecard, works offline, and is labelled Sample.

## Limits I'd name if asked

- It's a prototype on a free trial key, not production. Trial keys aren't for commercial use.
- One buyer persona so far. Others are greyed out.
- Scores come from a language model, so they can be wrong. That's why the override exists.
- Nothing is saved centrally. Run history stays in one browser.

Hanbit Bank and Director Han are fictional. Cohere product facts come from public sources as of Dec 2026.
