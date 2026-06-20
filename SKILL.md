---
name: skill-adoption-review
description: Pre-install gate for deciding whether to ADOPT a newly found skill, plugin, MCP connector, or agent capability into your workflow — evaluates fit, not document-writing quality. Use when considering, excited about, or asking whether to install or try one, even just a pasted link. Runs an adversarial review scaled to blast radius and returns Adopt / Try cheaply / Narrow / Split / Reject with the decisive factor named, not a score.
---

# Skill Adoption Review

*Language: English (this file) | 中文版: [SKILL.zh.md](SKILL.zh.md)*

A pre-install gate for deciding whether a newly discovered skill belongs in your workflow. The decision is made **before** installation on purpose: once a skill is installed, configured, and wired into routing, almost no one removes it. Adoption is the last rational checkpoint — everything after is inertia and sunk cost. That is exactly why the gate is worth running.

**Scope boundary.** This skill answers *"should I take this on?"* — fit, cost, conflict, risk, decision. It does **not** judge how well the skill file is written. If a request is plainly about writing quality or scoring the document itself, that is a different job; this gate is about whether the capability earns a place in the workflow at all.

**Platform-neutral.** "Skill" here means any add-on capability an agent loads — a Claude Code skill, a Codex / AGENTS.md instruction set, a Qoder rule, an MCP connector, a plugin. The wording below ("trigger", "context cost", "the agent") maps to whatever your tool calls the equivalent; the reasoning is the same regardless of harness.

## Two governing principles

Every judgment in this gate traces back to two priors. State them up front and apply them throughout — when a later step feels ambiguous, resolve it by returning to these:

- **First principles over analogy.** Judge the skill from what it *fundamentally* does to the workflow — the job it serves, the bottleneck it touches, the cost it carries — not from how exciting, popular, or well-marketed it looks. Reason up from fundamentals; do not reason sideways from "everyone's using it" or "it has a lot of features."
- **Occam's razor — do not multiply entities without necessity.** A new skill must justify its own existence. Absent a real, recurring need it uniquely meets, the default is *don't add it*. Every capability already loaded is one more thing to carry, maintain, and disambiguate; fewer, sharper tools beat a crowded toolbar. The burden of proof is on adoption, never on omission.

## Two failure modes this guards against

**Excitement bias.** The user almost always arrives already wanting the thing. Running a "neutral" evaluation while that enthusiasm is in the room rationalizes *want* into *should*. So this review is **adversarial by construction**: build the strongest case *against* adoption and make the skill survive it. A neutral scorer in the presence of user excitement is a rubber stamp.

**Gate bloat.** A heavyweight audit applied to a trivial, reversible skill is itself the waste it claims to prevent. Match evaluation depth to stakes (Step 1). There is real irony in building a slow process to fight tool sprawl — don't.

## Step 0 — Declare your blind spots first

Before evaluating anything, state plainly what you do and don't know about *this* user's workflow. Your model of how they work comes from past conversations and stored context: it is recency-biased, assembled from what they happened to *discuss*, and blind both to silent routines they never mention and to counterfactuals (how their behavior would change once the new tool exists). Name the specific gaps that bear on this decision and ask the user to fill them. Do not evaluate from a posture of omniscience — overconfidence here is how a bad fit gets waved through.

## Step 1 — Triage by blast radius

Pick the lightest evaluation the stakes allow. This is single-user, self-install use, so reach/distribution is moot — estimate blast radius from two factors:

- **Reversibility** — how cleanly can it be removed, with no residue? (Read-only plus a one-command uninstall is trivial to reverse.)
- **Permissions** — read-only, or does it write files, hit the network, or hold credentials?

Then route, and say which path you're taking in one line:

- **Low blast radius** (reversible AND read-only) → **Fast filter**. Do not run the full audit. When something is this cheap to undo, the rational move is usually just to try it — the analysis costs more than the downside.
- **High blast radius** (hard to reverse, OR write / network / credential access) → **Full review**.

## Fast filter (low blast radius)

Three questions. Clean on all three → approve a trial.

1. **Real recurring job.** Is there an actual task, frequent enough to matter, that this would do? Name the job. "This is cool" is not a job. (Jobs-to-be-Done: adopt for a job, not for features — feature-driven adoption is almost always the impulse talking.)
2. **Beats the status quo.** Does it do that job meaningfully better than the user's current method? Capability already covered well = near-zero value at non-zero cost.
3. **No obvious conflict.** Does its trigger or scope plainly collide with an existing skill?

Yes / yes / yes → "Try it, here's the one thing to watch." Anything shaky → escalate to full review or recommend against.

## Full review (high blast radius)

Run all five sections. In the writeup, lead with whichever turns out decisive — don't bury it under the others.

### 1. Marginal value, not absolute capability
A skill's value is the **delta over the user's current best method**, never what it can do in isolation. Then apply the constraint test (Theory of Constraints): does it attack the user's *actual* bottleneck? Speeding up a non-bottleneck step yields zero real throughput gain even though it reads as an improvement. A positive delta on a non-bottleneck is a vanity win — flag it as such.

### 2. Portfolio cost, not unit cost
You are not evaluating one skill; you are evaluating the marginal complexity it adds to the whole system. Every added skill carries fixed overhead whether or not it's used: the context or attention budget it occupies (however your tool surfaces it — an always-loaded description, an always-on instruction file, etc.), one more thing to maintain, and N new conflicts to check against N existing skills. Treat skills as borrowed capability with a carrying cost, not a free toolbar.

### 3. Conflict check (overlap is more dangerous than gaps)
Compare the new skill's activation scope (its trigger and description, or its always-on instructions) against every existing skill. **Overlap is worse than a missing capability**: two skills with overlapping scope make the agent oscillate between them and pollute each other's boundaries, which lowers reliability across the board.

You cannot compute embeddings in a normal session, so judge overlap **qualitatively**: read the new skill's trigger phrases / instructions and description side by side with each existing skill's, and ask whether a single real user sentence could plausibly activate both. If yes, that demands an explicit reason to proceed — e.g. the two are cleanly separated by some dimension (time range, input type, or job: "decide whether to adopt" vs "score the writing"). When triggers do overlap, the fix is usually to narrow one trigger and have it explicitly defer to the other, not to ship both and hope routing sorts it out. Also test for **state contamination** (skill A writes state that misleads skill B) and **format mismatch** (A emits a Markdown table, B expects JSON).

### 4. Measure when you can — and be honest when you can't
Your *prediction* of fit is weak (see Step 0), so prefer evidence over feel. But be honest about what this harness can actually run:

- **If you can replay tasks offline** (a batch of the user's real tasks you can run twice, once with the skill and once without), do the paired eval and read the four buckets below. This is the gold standard but is rarely available in a single interactive session — do not claim you ran it if you didn't.
- **If you can't** (the normal case), say so, and instead reason through 1–2 concrete recent tasks the user actually had: would the skill have changed the outcome, and why? Label this as judgment, not measurement.

The four buckets, when a real paired eval is possible:

- **Both fail** — task too hard, or the success criterion is wrong. Uninformative about the skill.
- **Passes only with the skill** — the *only* place the skill actually creates value. Understand *why*, and whether that "why" recurs in real work.
- **Flaky / high variance** — the skill's instructions are ambiguous; it needs examples or narrowing before adoption.
- **Abnormal cost or latency** — read the execution trace and find the bottleneck.

The signal lives in the second and third buckets. The rest is noise. Adopting on "it felt better" — without either a real eval or an explicitly-flagged judgment call — is how unfit skills get in.

### 5. Cost, security, durability
- **Cost** — token and latency overhead per call, plus the standing context cost of keeping it loaded. Justified only against the bucket-two value from section 4.
- **Security / supply chain** — a skill is text the agent executes as instructions, possibly bundled with code. A skill from an untrusted source is a prompt-injection and supply-chain vector: the skill / instruction file itself can carry adversarial instructions. Before anything about sandboxing, ask **who wrote this and whether the source is trustworthy.** Then least privilege: what scope and permissions it claims, whether it can exfiltrate, and the worst case if it is malicious or simply buggy. This holds even for personal single-user use — installing someone else's skill is still running their instructions.
- **Durability** — classify the skill. **Perishable** (capability uplift): its value comes from compensating for current model limits, so a model upgrade can silently break or obsolete it — attach a re-test trigger and re-run on every upgrade. **Asset** (encoded preference / workflow): durable, evolves through normal review. Don't treat a perishable skill as permanent infrastructure.

## Output

Do **not** emit a single composite score — a number invites a rubber stamp and hides the reasoning. Output:

1. **Decision** — one of: *Adopt* · *Try cheaply* (time-boxed trial + what to watch) · *Narrow* (adopt only after restricting scope or trigger) · *Split* (break into smaller pieces) · *Reject*.
2. **The decisive factor** — the single consideration that drove the decision, stated first.
3. **The strongest surviving argument against** your decision. You ran the adversarial case; show its best remaining objection so the user can overrule you with eyes open.
4. For high-blast-radius adoptions — the re-test trigger (especially for perishable skills) and any scope narrowing required before adoption.

Respond in the user's language. Keep it blunt; name the weakest point first rather than padding with what's fine.
