# Champion Model Search (CMS) — Template

A well-executed CMS will save you grief over the life of your career. Many teams take shortcuts here. Don't be one of them.

---

## What a CMS actually is

A CMS aims to find the best-performing model, with optimized hyperparameters, for the data that's available and the business use case you're solving.

Three things have to be defined before you start:
1. **The performance metric** — how you'll compare models.
2. **The model candidates** — which algorithms you'll try.
3. **The evaluation protocol** — how you'll avoid fooling yourself.

---

## Step 1: Define the performance metric first

Before training anything, decide how you'll score models. This is driven by the business, not by convention.

**For classification:**
- What does a false positive cost?
- What does a false negative cost?
- Are the classes balanced or imbalanced?
- Does the business want a probability or a decision?

The metric falls out of the answers. Examples:
- Fraud detection where missing fraud is catastrophic → optimize recall, or a cost-weighted metric.
- Medical screening where false positives cause expensive follow-up → balance precision and recall via F1 or F-beta.
- Marketing targeting where the cost per contact is known → expected value per contact.
- Imbalanced classification where accuracy is misleading → ROC-AUC, PR-AUC, or MCC.

**For regression:**
- Are large errors worse than small ones? → MSE or RMSE.
- Are errors symmetric or asymmetric? → MAE or a custom asymmetric loss.
- Is percentage error more meaningful than absolute? → MAPE, sMAPE, or similar.

**Document the metric choice with business justification.** "F1 because the cost of false positives and false negatives is roughly equal" is defensible. "F1 because that's what we always use" is not.

---

## Step 2: Pick the model candidates

The rule: **no stone unturned.** Do not pre-exclude models because you think they won't work. That's the Rusty But Trusty mindset trap.

For most tabular classification/regression projects, a reasonable candidate set is 6–10 models spanning these families:

- **Linear baselines** — logistic regression, linear regression, ridge, lasso, elastic net
- **Tree-based single models** — decision tree (as a baseline)
- **Tree ensembles — bagging** — random forest, extra trees
- **Tree ensembles — boosting** — gradient boosting, XGBoost, LightGBM, CatBoost
- **Instance-based** — k-nearest neighbors
- **Probabilistic** — naive Bayes (if the assumptions are anywhere near met)
- **Margin-based** — SVM (with a couple of kernel choices)
- **Neural** — a simple MLP; consider more complex architectures only if the data volume justifies it

**For academic capstone work, 13 models is a reasonable target.** For corporate work, 6–10 is typical.

**You can make educated exclusions, but document them.** "SVMs with RBF kernels would take too long on 50M rows" is a defensible exclusion. "I don't like neural networks" is not.

**Special data types need special candidates:**
- Time series → ARIMA, Prophet, exponential smoothing, plus tree methods with lag features.
- Text → traditional NLP baselines (TF-IDF + linear/tree), plus transformer-based approaches.
- Images → CNNs of varying depth, plus transfer learning from pretrained models.
- Tabular with deep learning claims → still include tree ensembles as baselines; they often win.

---

## Step 3: Hyperparameter search

Grid search is the most time-consuming part of a CMS. Plan for it in the project timeline.

**The trade-off:**
- Grid search: exhaustive, reproducible, slow.
- Random search: faster, often just as good as grid search on the important hyperparameters, still reproducible.
- Bayesian optimization (Optuna, scikit-optimize): fastest to a good answer, harder to reason about.

For a CMS where you're comparing models, random search or Bayesian is usually fine — you're not trying to squeeze the last 0.1% out of each model, you're identifying which family wins.

**What to tune per family (rough guidance):**
- Linear: regularization strength, penalty type (L1/L2/elastic net).
- Trees: max_depth, min_samples_split/leaf.
- Tree ensembles: n_estimators, max_depth, learning_rate (for boosting), subsample, colsample.
- KNN: k, distance metric, weights.
- SVM: C, kernel, gamma.
- Neural: hidden layer sizes, learning rate, regularization, batch size.

Don't tune everything. Identify the 2–4 hyperparameters per model that matter most and focus there.

---

## Step 4: Evaluation protocol

Fix this before the search begins, not after. Changing protocols mid-search is a form of p-hacking.

**The basics:**
- Hold out a test set you don't touch until the very end. Not for tuning, not for model selection — just for the final evaluation of the winning model.
- Use cross-validation for the CMS itself (stratified k-fold for classification, time-series CV for temporal data, group-aware CV if records have group structure).
- Set a random seed so the comparison is reproducible.
- Check for data leakage. If your features were computed using information from the target or from future data, your whole search is meaningless.

**For imbalanced data:** use stratified folds, and consider evaluating on a per-class basis, not just aggregate metrics.

**For temporal data:** never shuffle. Train on past, evaluate on future. Your cross-validation splits should respect time order.

---

## Step 5: Run the search and track everything

Log every run. At minimum, per run:
- Model type and hyperparameters.
- Training time.
- Cross-validation score (mean and std across folds).
- Any relevant secondary metrics (precision, recall, per-class scores for classification).
- Random seed used.

Tools that help: MLflow, Weights & Biases, or even a well-structured CSV if the project is small. The requirement is that you can reproduce any run and compare any two runs objectively.

---

## Step 6: Pick the winner, justify the choice

The highest cross-validation score is usually the winner, but not always. Consider:

- **Variance across folds.** A model with mean 0.85 / std 0.01 is safer than one with mean 0.87 / std 0.05 — the second might be overfitting to fold composition.
- **Training time.** If two models tie on accuracy and one takes 10x longer to train, that matters for operational reasons (retraining cadence, monitoring, iteration speed).
- **Inference time.** If the model needs to run in real time or at scale, a model that's 10x slower at prediction time might be disqualified even if it scores slightly better.
- **Interpretability.** Some business contexts (regulated industries, high-stakes decisions) require explainability. A slightly weaker but interpretable model may beat a stronger black box.
- **Robustness.** Does the model degrade gracefully on slightly shifted data, or does it collapse?

**Write the justification in one paragraph.** "XGBoost was chosen over the neural network because CV performance was within 0.005 of each other, but XGBoost trains in 2 minutes vs. 40, offers native feature importance for the compliance team, and has more stable performance across folds."

---

## Step 7: Final evaluation on the held-out test set

Run the winning model once on the held-out test set. Report that number.

If it's substantially worse than CV performance, something is wrong — probably leakage or fold composition. Investigate before proceeding.

If it's roughly consistent with CV performance, you have a defensible result.

---

## Step 8: Report the CMS, not just the winner

In your writeup and in stakeholder communication, show the process. A table like this beats "we picked XGBoost":

| Model | CV Score (mean ± std) | Training Time | Notes |
|-------|----------------------|---------------|-------|
| Logistic Regression | 0.782 ± 0.008 | 5s | Baseline |
| Random Forest | 0.831 ± 0.012 | 45s | |
| XGBoost | 0.854 ± 0.006 | 2m | **Chosen** |
| LightGBM | 0.852 ± 0.007 | 1m | Close second |
| Neural Network (MLP) | 0.849 ± 0.018 | 40m | High variance, long training |
| SVM (RBF) | 0.812 ± 0.009 | 12m | |
| KNN | 0.776 ± 0.011 | 20s | |
| Naive Bayes | 0.721 ± 0.006 | 2s | |

This is what a defensible methodology looks like. When someone asks "why XGBoost," you don't say "it's what I always use" — you show the table.

---

## Short version

1. Pick the metric based on business cost of errors, not convention.
2. Try 6–10 models spanning algorithm families.
3. Tune the 2–4 hyperparameters per model that actually matter.
4. Use proper cross-validation with a final held-out test set.
5. Log everything.
6. Pick the winner based on performance *and* operational factors.
7. Evaluate once on held-out.
8. Report the whole table, not just the winner.

Do this on every project. Yes, every one. This is the diligent work that lets you sleep at night.
