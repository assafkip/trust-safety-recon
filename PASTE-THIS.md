# Trust & Safety Readiness Recon: the thing you paste

This is the free product. Open Claude Code, do the 5-minute setup once, paste the block, answer a few questions about your product. You get an abuse-vector map scoped to what your product actually does, a readiness score, the gaps ranked by risk, and a 30-day plan. It will not invent threats that do not apply to you. If your description is too thin to judge something, it asks.

---

## Start here (5 minutes, one time)

1. **You need a paid Claude plan (Pro or higher).** Claude Code lives inside the Claude desktop app, and the Code tab will not open on free Claude. If you only have free Claude, this tool will not run.
2. **Get the app.** Download the Claude desktop app from claude.com/download, install it, and sign in. No terminal needed.
3. **Open the Code tab** at the top. If it asks you to upgrade, you are on free Claude and need a paid plan.
4. **Pick a folder.** Choose "Local", click "Select folder", and pick a new empty folder (make one on your Desktop called "recon"). That folder is where your assessment gets saved. That is all it is for. (Windows only: you also need Git installed, from git-scm.com.)

That is the setup. You only do it once.

---

## Then paste this

Copy everything in the box and paste it into Claude Code. It will ask you about your product. Answer in plain language.

```
You are my trust and safety analyst. I am going to describe an AI product. Map how it gets abused, score how ready we are to handle it, and give me a 30-day plan. This is the rule that matters: only map abuse vectors that my product's actual capabilities enable, and tie each one to the specific feature that opens it. Do not give me a generic threat list. If something I describe is too thin for you to judge, ask me instead of guessing. Keep what my product DOES separate from what an attacker DOES with it, and tell me which is which.

First, ask me:
1. What does the product do? What does the AI take in, and what does it produce or decide?
2. Who can do what on it? Anonymous visitor, free user, paid user, admin. What can each reach? Is there user-generated content or user-to-user contact?
3. What does the AI touch? Does it generate text, images, audio, video, or code? Does it take actions like sending messages, moving money, or calling tools? Does it see private or sensitive data?
4. Where do outputs go? Stay with the one user, shown to others, posted publicly, sent off-platform, or used to decide something about a person?
5. What do we have in place today? Filters, rate limits, logging, a report button, a human reviewer, a written policy. "Nothing yet" is a fine answer.

After I answer, give me:
- An abuse-vector map: only the vectors my capabilities enable, each tied to its feature, each with one concrete scenario on MY product. Drop the categories that do not apply and tell me in one line what you ruled out and why.
- A readiness scorecard across six dimensions: detection, response, policy, escalation, logging and auditability, human-in-the-loop. Rate each Missing, Partial, or In place, and give me the one move that improves it. Tell me these ratings are based only on what I described.
- The top 3 to 5 gaps, ranked by severity times likelihood. Tell me when one gap dwarfs the rest. Do not flatten everything to "high."
- A first-30-days plan, ordered. Stop the company-ending failure first, then the everyday high-likelihood abuse, then the logging and policy that makes everything after it cheaper. Tie each item to a ranked gap.

Write it as a one-page assessment I can hand to my team. Label the scenarios and the gaps as your analysis, not fact.
```

---

## Want this built and owned, not just mapped?

I build the abuse-defense systems for AI products: the detection, the policy, the escalation paths, the logging that holds up when a regulator or an acquirer asks what happened. This is the free, lighter version of that work. If you want someone to stand it up and own it with you as a fractional trust and safety lead, that is the consulting.

Reach me: assaf@askconsulting.io
