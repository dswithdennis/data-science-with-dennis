# Mindset Traps to Catch Yourself Falling Into

Every data scientist falls into these. The difference between a good one and a bad one is whether they catch themselves. Name the trap out loud when you see it — both in your own work and when the user is about to commit one.

---

## Mindset traps vs. statistical biases

First, a distinction worth making clear:

**Statistical biases** are errors in how data is collected, measured, or analyzed. Selection bias, confirmation bias, survivorship bias, sampling bias, response bias, confounding bias, reporting bias, measurement bias — these are a whole field of study in their own right. They live in statistics coursework and every data scientist should know them cold. This file does not cover those.

**Mindset traps** are habits of thought about the *practice* of data science — how you pick models, how you reuse code, how you evaluate new tools. They're behavioral patterns, not statistical concepts. They lead to undefensible methodology even when the statistics are clean.

Both categories matter. Don't confuse them.

---

## A foundation: your own thinking is the first thing to check

Before the four named traps, the foundation: you have blind spots you don't know you have. Every human does. The scientific method exists to compensate for this, and data science is the scientific method applied to data.

Three phrases that help keep a mind open:
- "I am open to debate on this."
- "I am happy to be wrong on that."
- "But, of course, I could be wrong."

These are not hedges. They are the scientific method spoken out loud. Use them when making a recommendation, especially one the stakeholder might push back on. A defensive data scientist is a bad data scientist.

The most powerful phrase in the whole field is "maybe I'm wrong." People who can't say it don't belong in this work.

---

## Code Snippet Sniper

**The trap:** Reusing code from another project because "the data looks similar."

**Why it's wrong:** Every dataset is unique. The code from the last project silently encoded assumptions about the last project's data — its scale, its distributions, its missing-data pattern, its outliers, its feature relationships. When you paste that code onto a new dataset, you inherit all those assumptions without examining them.

**Compound mistake:** If you assume the data is similar, you'll also assume the project timeline is similar, and you'll give stakeholders a bad estimate. Now you're over budget *and* you have a flawed model.

**The fix:** Start every project from a blank slate. You can use the *ideas* from past projects — "last time we tried X, Y, Z models and tree-based methods won" — but rebuild the code against the new data.

**Example of catching it:** "I could reuse the preprocessing from the churn project here, but that data was customer-level monthly and this is transaction-level daily. Different aggregation logic, different leakage risks. Starting fresh."

---

## Rusty But Trusty

**The trap:** Always using the same model because you're comfortable with it. "I always use XGBoost." "Logistic regression has never let me down."

**Why it's wrong:** Models are tools. You are standing in front of a toolbox. A tool is right or wrong for the data and the question in front of you — not for you personally. Having a favorite model is no more defensible than a doctor having a favorite diagnosis.

**The fix:** Run a Champion Model Search on every project. Let the data pick the model. See `cms-template.md` for how to structure this.

**Example of catching it:** "I was about to just fit a random forest and call it done. That's Rusty But Trusty. Let me set up a CMS with linear models, tree ensembles, gradient boosting, and a simple neural net — then we'll see what the data actually prefers."

**Hard truth:** If you find yourself always recommending the same model class, that's the trap. Even if that model class is usually strong, "usually" is not a defensible answer when a stakeholder asks "why this model."

---

## Whitepaper Warrior

**The trap:** Reading a paper and immediately implementing it in your next project.

**Why it's wrong:** Papers are ideas, not validated practice. There are several failure modes:
- The theory in the paper might be wrong or oversold (publication bias toward positive results — note, this *is* a real statistical bias, separate from the mindset trap).
- You might misunderstand the approach or its preconditions.
- The implementation might have bugs or differ from the paper in subtle ways.
- The approach might work on the paper's data and fail on yours.

**The fix:** Read papers. Let them sit. Let the field replicate the results. Wait for the approach to be adopted into a reputable library, or at least independently validated by multiple teams. *Then* consider it for a project.

**Example of catching it:** "I read a great paper last week on using diffusion models for tabular data. I'd love to try it, but it's from one lab with one dataset and no replication yet. Let me file this and check back in six months. For now we'll use methods with more track record."

---

## Bleeding Edge Billy

**The trap:** Using the newest tool, library, or technique because it just came out.

**Why it's wrong:** Novelty is not a selection criterion. New tools have bugs. New tools have immature documentation. New tools have small communities, which means fewer people to learn from when you get stuck. "Just released" usually means "not yet battle-tested."

Equally wrong: ignoring new tools entirely because you're loyal to the old ones. That's its own trap.

**The fix:** Use the right tool for the job. Evaluate new tools on their merits — not because they're new, not because they're old. Ask: does this tool solve a problem my current stack doesn't? Is it stable enough to depend on? Does my team know how to use it or support it?

**Example of catching it:** "I saw a new library that does automated feature engineering. Tempting. But the maintainer is one person, the last release was eight months ago, and our existing pandas pipeline works. Not worth the risk for this project."

---

## How mindset traps combine

The worst projects usually suffer from multiple traps at once. A classic failure mode:

> "I read a whitepaper on this last week [Whitepaper Warrior], so I grabbed my notebook from the last project [Code Snippet Sniper] and ran my usual random forest [Rusty But Trusty] in this new AutoML library I just installed [Bleeding Edge Billy]."

All four in one sentence. Every decision was driven by something other than the data and the question. The result — whatever it is — cannot be defended on methodology, because there was no methodology.

Catch this in your own work and in the user's. Name the traps out loud. It's not condescending — it's scientific practice.

---

## The meta-trap: defending your methodology too hard

One more: if the user (or you) starts defending a choice by citing the methodology itself rather than the data, that's a warning sign. Methodology is a discipline, not a shield. "We ran a CMS" doesn't mean the CMS was well-designed. "We have a gold master" doesn't mean it's well-curated. Be willing to critique your own methodology, not just your results.

Three phrases again:
- "I am open to debate on this."
- "I am happy to be wrong on that."
- "But, of course, I could be wrong."
