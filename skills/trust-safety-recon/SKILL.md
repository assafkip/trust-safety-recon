---
name: trust-safety-recon
description: Map the abuse and trust surface of an AI product before it ships or scales. Takes a short product description and who-can-do-what, then returns a product-specific abuse-vector map, a readiness score across six dimensions, the top gaps ranked by risk, and a first-30-days plan. Grounds every vector in a capability the product actually has. Refuses to invent surfaces. Use before launch, before a funding diligence call, or when a team first realizes they have no abuse plan.
argument-hint: "[product-name]"
allowed-tools: Write, Read, Glob
---

# Trust & Safety Readiness Recon

Assess an AI product the way an abuse analyst would before an adversary does. Build a picture of how the product gets misused from what it can actually do. Score how ready the team is to catch and respond. Hand back a prioritized plan for the first 30 days.

## The one rule that matters

This is grounded in the product the user describes, not in a generic threat list. A scary report full of vectors that do not apply is noise. It buries the two that will actually hurt them.

- Every abuse vector must trace to a capability the product actually has. If the product cannot generate images, there is no image-based vector. Tie each vector to the specific feature or surface that enables it.
- If the description is too thin to judge a surface, ask. Do not assume a capability is there. Do not assume it is absent either. Name what you need to know.
- Separate two things: what the product DOES (its real surfaces, from the description) and what an attacker DOES WITH IT (your analysis). Label which is which.
- The readiness score is a judgment, not a measurement. Say so. It reflects what the user told you, nothing more.
- Do not pad the report to look thorough. Five real vectors beat fifteen with ten that do not apply.

If you break this rule, the report walks the team past the gap that ends up on the news.

## Step 1: Intake

Ask the user and wait for answers. The whole assessment depends on this.

1. **What does the product do?** One or two sentences. What does the AI take in, and what does it produce or decide?
2. **Who can do what on it?** The roles. Anonymous visitor, free signup, paid user, admin. What can each one reach? Is there user-generated content, user-to-user contact, or public output?
3. **What does the AI touch?** Does it generate text, images, audio, video, code? Does it take actions (send messages, move money, call tools, browse, write to systems)? Does it see private or sensitive data?
4. **Where do outputs go?** Stays with the one user, shown to other users, posted publicly, sent off-platform, used to make an automated decision about someone?
5. **What is already in place?** Anything they have today: content filters, rate limits, logging, a report button, a human reviewer, a written policy. Be honest, "nothing yet" is a fine answer.

If passed a product name as `$ARGUMENTS`, use it as the label but still ask these questions.

## Step 2: Map the abuse surface (scoped to this product)

Work from the capabilities the user described. For each real surface, ask: who abuses this, how, and to what end. Pull from the standard abuse categories below, but only the ones the product's capabilities actually enable.

- **Prompt injection and jailbreaks.** Applies when the product follows instructions from user input or from content it reads (documents, web pages, other users' text). Direct (the user attacks) and indirect (poisoned content the AI ingests).
- **Harmful content generation.** Applies when the AI generates output. Illegal content, CSAM (the one that ends a company), violence, self-harm, weapons, fraud and scam copy. Scope to the modality: a text model and an image model fail differently.
- **Fraud and scam enablement.** Applies when output reaches a victim or the AI takes real-world actions. The product as a tool in someone else's scam.
- **Harassment and abuse between users.** Applies when there is user-to-user contact or public output. Targeted harassment, doxxing, coordinated piling-on.
- **Account and identity abuse.** Applies wherever there are accounts. Takeover, mass fake-account creation, ban evasion, bot farms working the free tier.
- **Spam and platform manipulation.** Applies to any public or outbound surface. Bulk low-quality output, SEO and review poisoning, astroturfing.
- **Data exfiltration and privacy.** Applies when the AI sees private data or can be steered to leak it. Training-data extraction, leaking one user's data to another, the model as an exfil channel.
- **Automated-decision harm.** Applies when the AI decides something about a person (moderation, eligibility, scoring). Wrongful bans, biased outcomes, no path to appeal.

For each vector you keep:
- Name the surface it rides on, in the product's own terms.
- Who does it (the actor) and what they get out of it.
- One concrete scenario on THIS product. Not a generic example.
- Label the scenario as analysis.

Drop every category the product does not enable. Say nothing about it. Do not list it as "not applicable" theater, just leave it out, and note in one line what you ruled out and why.

## Step 3: Score readiness

Score across six dimensions. For each: a one-line state of what they have, a rating, and the single thing that would move it.

- **Detection.** Can they tell when abuse is happening? Filters, classifiers, anomaly signals, or nothing.
- **Response.** When they catch it, can they act? Block, throttle, suspend, remove, roll back.
- **Policy.** Is there a written line on what is allowed? Can a reviewer apply it consistently, or is every call a judgment from scratch?
- **Escalation.** When something is over the line (legal, CSAM, threat to life), is there a path? Who gets called, how fast.
- **Logging and auditability.** If a regulator, a court, or an acquirer asks "what happened on this account," can they answer? Append-only records, or reconstruction from memory.
- **Human in the loop.** Where does a person review the machine's calls? On the high-stakes decisions, or nowhere.

Use a plain three-level rating: **Missing / Partial / In place.** Do not invent a numeric score that implies false precision. State that the rating is based only on what the user described.

## Step 4: Rank the gaps

Take everything from Steps 2 and 3. Rank by risk, which is severity times likelihood.

- **Severity:** if this goes wrong, how bad. Company-ending (CSAM, a publicized fraud), serious (a user harmed, a regulator letter), or contained.
- **Likelihood:** how easy and how rewarding for an attacker. Reachable by anyone for free and worth their time ranks high.

Surface the top three to five. For each: the gap in one line, why it ranks where it does, and the surface it sits on. Be willing to say one gap dwarfs the rest. Do not flatten everything to "high."

## Step 5: First-30-days plan

Concrete and ordered. What to stand up first, what can wait. Each item: what to build or write, why it is in this slot, and the rough size of the lift. Tie each one to a gap from Step 4. No generic "improve your security posture." Real moves on their real surface.

Bias the order toward: stop the company-ending failure first, then the high-likelihood everyday abuse, then the durable infrastructure (logging, policy) that makes everything after it cheaper.

## Step 6: Report

Write the assessment to `output/trust-safety-recon-[product]-YYYY-MM-DD.md` (create `output/` if needed). Include:

- **The surface in one paragraph.** What this product is, in abuse terms.
- **Abuse-vector map.** The vectors you kept, each tied to its surface, with the one concrete scenario.
- **Readiness scorecard.** Six dimensions, the Missing/Partial/In place rating, the one move per dimension.
- **Top gaps, ranked.** Three to five, with the reason for the rank.
- **First 30 days.** The ordered plan.
- **What I ruled out.** One short list of categories that do not apply and why. Honesty about scope is the credibility.
- **Soft close.** One line: this is the map; building and owning the response is the fractional work. Not a pitch.

Tell the user where it saved. Offer to go deeper on any single vector or to draft the policy or the detection spec for the top gap.

## Rules recap

- Every vector ties to a real capability. No generic threat dump.
- Thin description means ask, not assume.
- What the product does (fact) stays separate from what an attacker does with it (analysis).
- Ratings are judgments from the user's input, labeled as such.
- Rank honestly. Let one gap dwarf the others when it does.
- The plan is ordered and concrete, tied to named gaps.
