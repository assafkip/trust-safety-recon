# Trust & Safety Readiness Recon

*(repo: `trust-safety-recon`)*

You shipped an AI product. You do not know how it gets abused yet. Someone else will find out first, and they will not file a bug report. This maps your abuse surface before they do, scores how ready you are, and hands you a plan for the first 30 days. Runs in Claude Code, scoped to your product, and refuses to invent threats that do not apply to you.

I spent 12 years in threat intelligence and abuse investigations at LinkedIn, Google, Meta, and ElevenLabs. The job was always the same. Look at a system the way the people abusing it do, before they get loud enough to make the news.

An AI product is a new surface with old abuse patterns pointed at it. Prompt injection. Generated content nobody wants their logo next to. The model used as the engine in someone else's scam. Accounts farmed off the free tier.

Most teams find these one incident at a time. That is the expensive way.

## The rule that matters

This is grounded in your product, not in a generic threat list. You describe what it does and who can do what on it. It maps only the vectors your actual capabilities enable, and it ties each one to the feature that opens it. If your product cannot generate images, you will not get an image-abuse section padding the page. A report full of threats that do not apply to you buries the two that will.

If the description is too thin to judge a surface, it asks. It does not guess your product into a risk it does not have, or out of one it does.

## What it produces

- **Abuse-vector map.** The specific ways your product gets misused, each tied to the feature that enables it, with one concrete scenario on your product. Not a copy of the OWASP list.
- **Readiness scorecard.** Six dimensions: detection, response, policy, escalation, logging, human-in-the-loop. Each rated Missing, Partial, or In place, with the one move that improves it.
- **Top gaps, ranked.** Three to five, sorted by severity times likelihood. The one that can end the company sits at the top, alone, when it should.
- **First 30 days.** An ordered plan. What to stand up first, what waits, and why. Tied to the ranked gaps.
- **What it ruled out.** An honest list of the abuse categories that do not apply to you, and why. Scope is the credibility.

## Use it (two ways)

**Easiest, no install.** Open Claude Code, then copy the block in [`PASTE-THIS.md`](PASTE-THIS.md) and paste it in. It asks you about your product and runs. Full setup steps (including the folder step Claude Code asks for) are in that file.

**As a command.** Install the plugin:

```
/plugin install github:assafkip/trust-safety-recon
```

Then run `/trust-safety-recon` in any Claude Code session.

See [`example-brief.md`](example-brief.md) for what a finished assessment looks like.

## Who built this

I build the abuse-defense systems for AI products that most teams stand up too late. This repo is the free, lighter version of the work I do paid. If you want someone to build and own the detection, policy, and escalation behind this map, that is what I do as a fractional trust and safety lead. Reach me at assaf@askconsulting.io.

## License

MIT. See [`LICENSE`](LICENSE).


---

## Built by Assaf

I spent 12 years in threat intelligence watching teams find the same failure and fix it four times. The learning never stuck. I build tools that make it stick.

This is the free version. The paid kits live at [claudedaddy.io](https://claudedaddy.io).

**Want this wired into your team's repo, or a heavier spec-and-review pipeline?** That's the consulting. [Book a call.](https://calendar.app.google/cMFvhvDsfi9iyWYy9)
