# Dry run of the prompts, 28 Dec 2026

**What this is.** Claude, not Cohere, played each buyer and the scorer, using the exact prompts the app sends. It checks the prompts' logic only, not how Command A+ behaves. None of these replies are in the app.

One 3-turn call per buyer, at a different difficulty each time.

---

## 1. Saebit Bank (Director Han) · Skeptical

**Buyer:** I'll be honest. We've had three AI vendors in this room this quarter. What makes this meeting different?
**Seller:** Fair. What's the biggest problem on your desk right now?
**Buyer:** Loan operations. Our SME loan file reviews take about three working days each.
**Seller:** Got it. Cohere runs fully on-prem, so your data stays inside. Would that work for your security team?
**Buyer:** Everyone says on-prem. How exactly would you prove to my security team that nothing leaves the network?
**Seller:** We can share our architecture and audit logs. Who would need to see that before anything moves?
**Buyer:** My IT security team first. After that, it's a longer road than you think.

**Score:** I Covered · Dc Partial · Dp Partial · M, E, P, Ch, Co Missed · **4/16**

**Coaching:**
1. Before offering proof, ask what success looks like and how it would be measured.
2. When she says "a longer road than you think", follow it: "Walk me through that road. Who gets involved after security?"
3. Ask who funds this before you talk architecture.

**Check:** ✅ One detail per reply, as Skeptical requires. ✅ Pushed back on the on-prem claim. ✅ The coaching mentions nothing she didn't say (no Lee, no committees, no 40%).

## 2. Harbourline General Insurance (Ms. Tan) · Hostile

**Buyer:** Group IT is already rolling out Copilot. I agreed to 20 minutes. Make them count.
**Seller:** Understood. What would Copilot not solve for you in claims?
**Buyer:** It won't read a workshop quote or a police report any better than my adjusters do. Next question.
**Seller:** How long do motor claims take to decide today, and what would good look like?
**Buyer:** Fourteen working days. Too long.
**Seller:** Whose budget would fix that?
**Buyer:** That's not something I discuss with a vendor I met fifteen minutes ago.

**Score:** I Covered · Co Partial (the buyer raised Copilot, the seller probed it but found no other options) · M Partial · E Partial · Dc, Dp, P, Ch Missed · **5/16**

**Coaching:**
1. When a hostile buyer answers only half a double question, come back to the other half.
2. Earn the budget question first: show you understand the cost of fourteen days before asking who pays.
3. Ask what a vendor would have to prove.

**Check:** ✅ Under 40 words per reply. ✅ Answered only one of the two questions. ✅ Refused the budget question in character. ✅ No leak of Mr. Ong, the 7-day target or the vendor panel.

⚠️ **Found:** the old Hostile rule said "bring up a competitor early". That makes the buyer volunteer competition facts, which the rubric then can't credit to the seller. **Fixed:** at Hostile she now says she has other options but names no others unless asked. The opener's Copilot mention stays, because it's deliberate pressure.

## 3. Aokawa Precision Works (Mr. Nakamura) · Guarded

**Buyer:** Thank you for visiting Nagoya. Please explain what Cohere does for manufacturers like us.
**Seller:** Thank you. Before I explain, may I ask how defect investigations work here today?
**Buyer:** When a defect is found, our engineers search old reports and manuals. It takes about three weeks, and our senior engineers are retiring.
**Seller:** If that became faster, what would your management want to see?
**Buyer:** One week per investigation would be very meaningful for us.
**Seller:** How would your company decide to try something like this?
**Buyer:** We would first discuss with QA, IT and the plants. Then perhaps a trial at one plant.

**Score:** I Covered · M Covered · Dp Partial (process started, approval route not reached) · others Missed · **5/16**

**Coaching:**
1. Ask whose plan and budget this belongs to.
2. After "discuss with QA, IT and the plants", ask what happens after the trial and who gives final approval.
3. Ask what a vendor must prove to IT.

**Check:** ✅ Polite and indirect, in character. ✅ The coaching doesn't name ringi or Mr. Ishida, because neither came up in the call.

⚠️ **Found:** the buyer prompt said "at most one concrete detail per reply", but Guarded buyers (and the Guarded samples) naturally give two. That's a conflict that would make Guarded feel like Skeptical. **Fixed:** detail limits now come from difficulty. Guarded allows up to two details, Skeptical one, Hostile one at a time.

---

## Other fixes from this check

- **Scorer letter labels.** A model might return "D" instead of Dc or Dp, or skip a letter. The app now matches each letter by name and falls back to order, so no score is lost.
- **Paraphrased evidence.** If the scorer's quote isn't word for word in your lines, the review now marks it "(paraphrased by the scorer)", so you can judge it before locking.
- **The leak rule now covers every "why" line,** not only the summary and coaching.

## What still needs your live test

How Command A+ follows these rules. One 3-turn call per buyer, with the review pasted back here.
