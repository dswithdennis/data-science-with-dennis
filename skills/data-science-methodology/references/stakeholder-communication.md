# Stakeholder Communication

Data science is a people business. If the user thinks it's about code and math, the career will be short. This file covers how to talk to stakeholders, how to decide what's a real project, and how to communicate results so the business can act on them.

---

## The Excel Test

The fastest way to screen a potential data science project:

> "I want you to think about your idea in your mind. Now tell me if you can solve it using Excel. Maybe you don't have all the data or maybe you don't know all the formulas. But let's assume I can get you both the data and the formulas — could you see yourself reaching a solution for your problem within Excel?"

Then wait. Give them plenty of time to answer.

**If yes → probably not a data science project.** It's most likely advanced analytics or applied statistics. Those are valuable, but they don't need a data scientist — a strong analyst can deliver them.

**If no → pay closer attention.** Ask *why* Excel falls short. The answer usually points at what kind of data science problem you actually have:
- "Because I'd need to process millions of records" → scale problem, maybe distributed computing.
- "Because I'd have to evaluate thousands of combinations" → optimization or search problem.
- "Because I don't know which factors matter" → feature selection or modeling problem.
- "Because the relationship isn't linear and keeps changing" → machine learning problem.
- "Because I need to predict, not describe" → predictive modeling problem.

The "why" answer is often more valuable than the Excel test itself. It tells you the shape of the project.

---

## Building the relationship

Stakeholders know the business better than you do. They know what the data really means, what the edge cases are, which fields are reliable, which are nominally correct but ignored in practice. You cannot skip them.

**Before modeling:**
- Shadow them if you can. A few days embedded with their team teaches you more than a month of meetings.
- Get a data dictionary from them. Don't write one yourself from looking at the columns.
- Ask about the history: "Has anyone tried to do this before? What happened?"
- Ask about the politics: "Who else cares about this outcome? Who might disagree with the results?"

**During modeling:**
- Involve them early and often. Don't disappear for three weeks and come back with a model.
- Show intermediate results, even ugly ones. Their reactions are signal.
- When something is confusing in the data, go to them first. Don't guess.

**After results:**
- They own human validation. You don't.
- Be specific in requests: "I need your team to validate 1,000 results. I estimate 2 weeks for a 3-person team." Not "can you review this when you get a chance."
- Make it easy: a simple interface or web app beats a spreadsheet they have to navigate.

---

## The "trust but verify" principle

Stakeholders will tell you things about the data that aren't quite true. This isn't malicious — it's institutional memory drift. Common examples:

- "The template hasn't changed in years." (It has. Usually a lot.)
- "Every record is complete." (A third are missing the key field.)
- "The field means X." (It used to. Now it's overloaded with three different meanings depending on which team entered it.)
- "We have 10 million records." (You have 10 million rows. 7 million are duplicates or test data.)

Always verify with samples, test queries, and actual inspection. Do this *before* committing to timelines, because surprises from this category eat projects alive.

---

## Visualizations: two audiences, two sets of rules

Visualizations for your data science team are not the same as visualizations for stakeholders. Treat them as completely separate outputs.

**For your team (internal):**
- Confusion matrices, ROC curves, PR curves
- Correlation heatmaps, distribution plots, pair plots
- Feature importance, SHAP plots, partial dependence plots
- Cluster diagrams, dimensionality reduction plots
- Loss curves, learning curves, residual plots

These are for diagnosing model quality and deciding the next step. Use whatever library is fast (matplotlib, seaborn). Polish doesn't matter.

**For stakeholders (external):**
- Bar charts comparing before/after business metrics
- Time series showing the trend the algorithm catches
- Simple maps, simple timelines, simple category breakdowns
- Dollar-value impact charts
- Volume charts (records processed, hours saved, cases flagged)

No math formulas. No technical jargon in axis labels. No confusion matrices — ever. If you're tempted to explain one, rebuild the chart around the business question instead.

**The failure mode to avoid:** Showing stakeholders a confusion matrix in a big meeting. They tune out, the meeting dies, and your next project gets harder to fund. Alas, no one stays for those meetings.

---

## Selling results

Sometimes the results are not what the business wants to hear. The model might say a pet strategy doesn't work. It might show that a favored product line underperforms. It might contradict executive intuition.

You still have to deliver the result. Some rules:

**Lead with methodology, not numbers.** "We followed a rigorous process — 8 models tested, held-out validation, stakeholder-validated labels" — before "the finding is." This primes the audience to trust the process before they evaluate the conclusion.

**Frame findings as information, not verdicts.** "The data suggests the campaign underperformed" lands better than "the campaign failed."

**Don't oversell when results are good, either.** Annie Duke's lesson: a good result doesn't prove the process was good. Report results honestly, including uncertainty.

**Be willing to be wrong in public.** If a stakeholder finds a flaw, acknowledge it. "Good catch, let me rerun that" builds more credibility than defensive justification.

---

## Demonstrating impact

This is how you prove the work was worth doing. Without it, the team's budget gets cut next year.

Common impact markers:

**Work hours saved.**
- "This automation replaces 120 hours/week of manual document review."
- Requires a baseline — know how long the old process took before you claim savings.

**Scale unlocked.**
- "We can now process 10x the loan applications with the same team."
- "The model considers 400 factors per decision; a human can weigh 5–7."

**Revenue moved.**
- "Retention rate up 3.2% in the pilot group, attributable to targeted outreach the model enabled."
- Be careful with attribution. Use control groups when possible.

**Risk reduced.**
- "False negative rate on fraud detection down 40%, estimated at $1.8M/year in prevented losses."
- Medical, fraud, safety, compliance — all high-value when you can quantify the miss cost.

**Cost avoided.**
- "Churn model reduces support escalations by routing complex cases earlier, saving ~$400K in escalation costs."

**Write an impact statement for every deployed project.** One page. Business question, approach, results, measured impact. This document:
- Protects your team's budget when leadership asks "what did you ship this year."
- Gives individual contributors portfolio material for promotion and the next job.
- Forces honesty — if you can't quantify impact, that's information too.

---

## Data security and discretion

You'll be exposed to data other teams don't see — financial, customer, employee, medical. Exercise discretion.

- Don't discuss specific records or findings in casual settings.
- Don't share datasets outside the team's need-to-know.
- Don't assume the people asking about your work have the right to know details.
- Consider including "no data breaches on our projects this year" as an annual team goal. It reinforces the culture.

Your actions on security reflect on your manager and your team. One breach tanks trust for everyone, and it's brutal to recover.

---

## When the user is doing a portfolio project

A lot of practitioners using this skill won't have real stakeholders. They're doing Kaggle, capstone projects, or learning datasets. That's fine — but they should practice the muscle anyway:

- **Invent a stakeholder.** "I'm pretending this classifier is for a bank's fraud team. The cost of a false positive is customer annoyance; the cost of a false negative is average fraud loss of $450. That's why I'm weighting recall heavily."
- **Write the impact statement as if real.** Even fictional numbers force the thinking.
- **Practice the stakeholder visualizations.** Build the bar chart you'd show a VP. Not the confusion matrix.

The stakeholder muscle is what separates someone who's ready for industry from someone who just has a degree. Practicing it on toy projects is exactly how you build it.
