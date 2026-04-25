# The Phases — Detailed Guide

Read this file when helping with a specific phase of a data science project. Each section covers: what the phase is for, what questions to ask, what to produce, and common mistakes.

The phases in order:
1. Ideation
2. Data Sourcing & Preparation
3. Data Enrichment
4. Data Labeling (for supervised work)
5. Exploratory Data Analysis (EDA) + Visualization (first pass)
6. Model Design ⇄ Interpret Results (the loop)
7. Visualization (second pass)
8. Deployment
9. Demonstrating Impact

---

## 1. Ideation

**Purpose:** Decide if there is actually a data science project here, and if so, define it clearly enough that the work is defensible later.

**Before writing any code, you need answers to:**
- What is the business question? (Not "predict churn" — "identify which customers are likely to cancel in the next 30 days so the retention team can intervene.")
- Who is the stakeholder? Who is going to use the output, and who is paying for it?
- What is the target metric, and why? What does a false positive cost the business? A false negative?
- How will we know this project was worth doing? (Hours saved, revenue retained, risk reduced, scale unlocked.)
- Is this even a data science problem?

**The Excel test.** Ask: "If you had all the data and all the formulas, could you solve this in Excel?" If yes, it's probably advanced analytics or applied statistics, not data science. If no — and you can explain *why* Excel falls short — you might have a real data science project.

**Common mistakes at this phase:**
- Jumping to "what model should I use" before there's a defined question.
- Letting the stakeholder hand you a solution instead of a problem. "Build me a classifier" is a solution. "I can't figure out which leads are worth my sales team's time" is a problem.
- Skipping the cost analysis of errors. You can't pick a metric without knowing what errors cost.
- Accepting a vague success criterion. "Better than we're doing now" isn't enough — you need a number.

**Output of this phase:** A one-page problem statement that includes the business question, stakeholder, target metric (with justification), success criteria, and a rough plan for data sources. If the user is doing a portfolio project, write this anyway — the muscle of producing this document is what matters.

---

## 2. Data Sourcing & Preparation

**Purpose:** Get the data, in a repeatable way, into a place you can actually work with.

Real-world data is not clean and usually comes from multiple sources. Academia institutionalized iris, Titanic, MNIST — datasets you'll never see again in the wild.

**Work backward.** Start with storage, then sourcing.
- Storage: Where will the data live? How much do you need now? How much in 6 months? Who else on the team needs access?
- Sourcing: Where does each piece come from? ODBC database, JSON API, PDF files, SFTP drop, Slack messages someone saved to a folder? What's the refresh cadence? Who owns each source?

**Trust but verify.** Stakeholders will tell you the data is clean, the schema hasn't changed in years, and every record is complete. Ask for samples. Visit the file locations. Run test imports on unstructured data. Do this *before* you commit to the project timeline, because this is where surprises come from.

**Repeatable and consistent.** Production pipelines need CRUD operations:
- Create: new records as they arrive
- Read: queries for modeling use
- Update: corrections to existing records
- Delete: usually a logical delete with a flag, not an actual delete

Approach data tasks with a programming mindset, not a scripting mindset. Classes with a main entry point, not a notebook cell.

**Get the data dictionary.** Stakeholders know what the columns mean — you don't. A field called `status` could be anything. Write down the meaning of each field, the allowed values, the source of truth, and who to ask when it doesn't match reality.

**Common mistakes:**
- Assuming people will hand over data freely. They won't. You'll get "who are you, I need to talk to your boss, how long have you been here" pushback, and that's normal.
- Skipping data dictionaries because "the columns are self-explanatory." They aren't.
- Writing one-off extraction scripts when you need a pipeline, or vice versa.
- Not accounting for privacy/legal constraints (HIPAA, GDPR, cross-border transfer rules) up front.

**Output of this phase:** A working pipeline (or pipeline plan) with a data dictionary, sample data loaded, and an estimate of how much more data is available or incoming.

---

## 3. Data Enrichment

**Purpose:** Add *width* to your data. You already have depth (rows); enrichment is about columns — features that didn't exist but can be derived.

This phase goes by many names: data wrangling, data munging, data transforms, feature engineering. Don't get hung up on which term fits. The point is: **never accept data at face value.** There are almost always additional features you can extract in a statistically defensible way.

**Two directions for enrichment:**

**Derived from existing fields.** A single timestamp can yield:
- AM/PM flag
- Morning/afternoon/evening bucket
- Day of week
- Weekday/weekend flag
- Season
- Holiday flag
- Days since a reference event
- Time-to-next-event

That's one field becoming ten. Do this for every field where it makes sense.

**External data joined in.** Sometimes the signal isn't in your internal data at all. Examples:
- Retail sales models benefit from weather, local events, and macroeconomic indicators.
- Stock prediction models might use bid/ask depth tables rather than just price history.
- Customer models often benefit from geographic or demographic context joined from external sources.

**Be creative.** This is one of the phases where creativity is most valuable and most underused. If everyone on earth were just following a recipe, nobody would find new insights. The novel features are usually where the competitive advantage lives.

**Common mistakes:**
- Stopping at "the data looks fine" — it always looks fine until you try to model with it.
- Adding features without a statistical rationale (data leakage is the nightmare case).
- Failing to document what each engineered feature means and how it was computed, so nobody can reproduce the work.

**Output of this phase:** An enriched dataset with documented transformations — each new column has a name, a definition, and a derivation that can be explained to a stakeholder.

---

## 4. Data Labeling

**Purpose:** For supervised learning, attach ground-truth labels to records. For unsupervised, this phase is skipped or replaced with defining what "interesting" means.

**The world is not labeled.** Academia pretended it was. It is not. Labeling is slow, expensive, and relies on stakeholder time.

**Best practices:**
- **Pick a labeling team carefully.** These same people will become your human validation team later. Choose well.
- **Three independent labelers, majority rules.** This is the gold standard for confidence in labels. If unanimous consensus is needed for your use case, use that instead.
- **Realistic fallback.** If you can't get three independent labelers, you'll likely get one-labeler-per-record with records split up. That introduces bias and error — accept the reality, set expectations with stakeholders, and document the impact on the algorithm.
- **Build good tooling.** A smooth labeling interface (even a small web app) gets you more labels and better labels. A bad one gets you nothing. Invest here.

**Protect the gold master.** Once records are human-validated, they go into a clean, protected training set. Treat it like production data. Don't let dirty data back in.

**Common mistakes:**
- Having the data scientist label the data themselves. You're not the domain expert. The stakeholder team is.
- Rushing labeling to hit a project deadline. Rushed labels mean bad training data means bad model means project restart.
- Skipping the inter-rater reliability check.

**Output of this phase:** A labeled training set with documented inter-rater agreement and a gold master ready for modeling.

---

## 5. Exploratory Data Analysis (EDA) + Visualization (first pass)

**Purpose:** Actually get to know the dataset before you model with it. This is where you find the problems, the surprises, and the patterns that will drive feature engineering and model choice.

EDA is not optional. Every hour spent here saves several hours of modeling debugging later. Most horror stories in data science — "we trained for a week and then realized the target column had leakage" — come from skipping or rushing this phase.

**EDA checklist for tabular data (do in order):**

1. **Shape and types.** `df.shape`, `df.dtypes`, `df.info()`. Does the row count match what the stakeholder said? Are the types what you'd expect? A "numeric" column stored as object is usually a sign of hidden nulls, commas, or currency symbols.
2. **Summary stats.** `df.describe()` for numeric, `df.describe(include='object')` for categorical. Look at the min/max — any impossible values? Look at std — any suspiciously zero variance columns?
3. **Missing data pattern.** Not just counts — the shape of missingness. Are missing values concentrated in certain rows, certain columns, certain sources, certain time periods? Is the missingness random (MCAR), conditional (MAR), or informative (MNAR)? The missingness pattern often reveals something about the data collection process.
4. **Distributions.** Histograms for numeric features. Value counts for categorical. Look for: bimodality, heavy tails, zero-inflation, suspicious spikes at round numbers, categorical values that should be the same but aren't (e.g., "USA" / "U.S.A." / "United States").
5. **Outliers.** IQR, z-score, or domain thresholds. Outliers can be data entry errors, real rare events, or signal — don't automatically drop them.
6. **Duplicates.** Exact duplicates are easy. Near-duplicates on business keys matter too.
7. **Relationships.** Correlation matrix for numeric features. Pairplots for manageable-sized datasets. Cross-tabs for categorical pairs.
8. **Target variable** (for supervised work). Class balance for classification — if 99/1, your metric choices just got constrained. Distribution for regression — skewed targets may need transformation.
9. **Target vs. features.** Boxplots of numeric features grouped by target class. Grouped means for regression. This is where you spot the variables that might actually carry signal.
10. **Temporal patterns** (if any time dimension). Trend. Seasonality. Stationarity checks. Structural breaks. Timezone consistency. Gap detection.

**Why each data scientist builds their own toolbox here.** Reading about pandas is not the same as sitting down with a messy dataset at a coffee shop and figuring out why three columns won't join cleanly. EDA is the phase where the toolbox gets built — by practice, on real messy data, without an instructor telling you what to look at. For students and new practitioners, this practice is the difference between "has a degree" and "can actually do the work."

**Write down your findings.** Every surprise you find during EDA should be captured — a notebook cell, a markdown file, a comment in the code. These findings drive feature engineering, drive conversations with stakeholders ("did you know 3% of your records have misspellings in the `status` field?"), and show up in the final writeup.

**Two audiences, same as always.** EDA visualizations are for the data science team — pandas plots, seaborn defaults, no polish. If something from EDA needs to be shown to stakeholders, rebuild it for them. A boxplot of outliers is internal; "3% of our transactions have data entry errors, costing us an estimated $X per year" is external.

**Common mistakes:**
- Running `df.describe()` and calling it EDA. That's the first minute, not the whole phase.
- Skipping missingness patterns and just imputing or dropping.
- Not visualizing target vs. features — you miss the obvious signal columns and the leakage columns at the same time.
- Treating EDA as a one-time activity. You'll come back to EDA multiple times as features get added, as new data arrives, as models surface questions.

**Output of this phase:** A documented set of findings about the data — its shape, its quirks, its relationships, and any data quality issues that need addressing before modeling. This document is also input for stakeholder conversations and for your own feature engineering choices.

---

## 6. Model Design ⇄ Interpret Results (the loop)

**Purpose:** Find the model that best solves the business problem, with defensible choices at every step.

This is where the bulk of the work lives. Do not rush to get here, and don't expect it to finish quickly once you're in it.

**Champion Model Search (CMS).** See `cms-template.md` for the concrete workflow. Key points:
- Try 6–10 models per project.
- Define the performance metric before training, based on business cost of errors.
- Grid search hyperparameters.
- No stone unturned — don't pre-exclude models because of the Rusty But Trusty trap.

**The loop.** Model Design and Interpret Results form a cycle. You train, you evaluate, you look at errors, you refine features or the model or the metric, and you train again. Human validation from stakeholders feeds back into this loop — their feedback shapes the next iteration.

**When to stop the loop.** The finish line becomes opaque in this phase. You stop when:
- The model meets the business success criterion defined in Ideation.
- Stakeholders are satisfied with the results they've validated.
- Marginal improvement per iteration has fallen below a reasonable threshold.
- Time/budget constraints force a decision.

Negotiate the stopping condition with stakeholders — don't declare it unilaterally.

**Common mistakes:**
- Picking a model first and then evaluating (that's model selection, not a search).
- Ignoring the second pass of features — sometimes the result shows you need different data, and you have to go back to Enrichment.
- Declaring victory on the training set. Hold out data. Cross-validate.
- Forgetting to log experiments. The CMS is worthless if you can't compare runs.

**Output of this phase:** A selected model, a table of all models tried with their performance, a justification for the winner, and human-validated results on held-out data.

---

## 7. Visualization (second pass)

**Purpose:** Communicate results — to stakeholders, to the broader team, to anyone who will consume the output.

**This visualization is for stakeholders, not the data science team.** Different rules apply:
- No confusion matrices, no correlation heatmaps, no cluster diagrams, no ROC curves, no math formulas. Those are for your team.
- Show business impact in business terms: dollars, hours, units, percentages relative to baseline.
- Use visual storytelling. A chart should answer a business question, not display a statistic.
- Simple beats clever. A bar chart that lands beats a fancy visualization that doesn't.

If you find yourself tempted to explain a confusion matrix to a stakeholder, stop. Rebuild the visualization around the business outcome.

---

## 8. Deployment

**Purpose:** Get the model into production, where it actually affects decisions.

This is where "you can't deploy a notebook" becomes real. Production needs:
- Python as an OOP language, not scripts — real classes, real module structure.
- Running from an IDE and a CLI, not a notebook cell.
- Logging, error handling, monitoring.
- Scheduled execution or API endpoints.
- Model versioning and the ability to roll back.

The iterative development process from phase 6 doesn't stop at deployment — it continues as new data arrives and the business changes. Plan for retraining cadence from day one.

**Common mistakes:**
- Handing a notebook to an engineering team and calling it deployed.
- Not defining monitoring. If you don't watch model drift, you won't notice when it breaks.
- Tight coupling between the model and a specific data source. Sources change. Abstract early.

---

## 9. Demonstrating Impact

**Purpose:** Prove the work was worth doing, in terms the business cares about.

No professors are handing out grades. The grade is business impact, expressed in one of these forms:

- **Work hours saved.** Did the algorithm automate a task that used to take human effort? Quantify it — "this replaces 120 hours/week of manual review."
- **Scale unlocked.** Can you now process volume that was previously impossible? "We can now review 10x the loan applications with the same team."
- **Revenue moved.** Did the model drive more sales, better retention, lower fraud? Attribute carefully — don't claim revenue that would have happened anyway.
- **Risk reduced.** Did you cut false negatives in a context where misses are expensive (medical, fraud, safety)? Put it in dollars if you can.
- **Cost avoided.** Churn reduction, error reduction, fine avoidance.

**Every project should have a written impact statement** once deployed. This is how you defend your team's budget next year, and how individual contributors build a career.

**Common mistakes:**
- Claiming impact that the model didn't actually cause (confounding with other interventions).
- Reporting accuracy or F1 as "the impact." Those are technical metrics. The business doesn't care.
- Declaring victory too early, before the model has been in production long enough to prove itself.

---

## How to navigate the phases in a real conversation

Usually the user will land in the middle of the process — they'll say something like "I have this CSV, can you help me build a classifier?" That's a phase-6 question from someone who hasn't done phase 1. Don't refuse to help, but don't just jump to phase 6 either. Walk them back:

- "Before we pick a model, let's talk about the problem. What decision is this classifier supposed to support?"
- "What does a wrong answer cost? That's going to determine which metric we optimize for."
- "Have you looked at the data yet? Let's do a quick EDA first."

Then, once the earlier phases are sketched out (even briefly), execute the modeling with full methodology awareness. The goal is not bureaucracy — it's making sure the work is defensible when someone asks why.
