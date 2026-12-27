# Insurance Claim Fraud Detection

WIE3007 Data Mining group project (2026/2027 Semester 1).

Our project aims to predict whether a Malaysian motor insurance claim is fraudulent (`is_fraud`) at the moment it is submitted, before any investigation. The dataset is 2,000 synthetic claims (8% fraud); the course minimum is 1,000. The Decision Tree is the baseline, compared against Logistic Regression, MLP, Random Forest and XGBoost. Every model is trained twice: once on structured data only, and once with AI-extracted narrative features added.

## Team responsibilities

| Member | Models | Main task | Notebooks | Hands over |
|---|---|---|---|---|
| Member 1 (repo lead) | Decision Tree, Logistic Regression | Define fraud, simulate the claims and their incident descriptions, validate the data, audit GitHub contributions | `01_simulation`, `05_dt_lr` | Raw, clean and pilot CSVs, description prompt, data dictionary, 4 prediction files |
| Member 2 | MLP | Clean the data, run EDA, create the fixed split and preprocessing, integrate the final notebook | `02_cleaning_eda`, `04_preprocessing`, `06_mlp` | Cleaned CSV, split IDs, model-ready inputs, 2 prediction files |
| Member 3 | Random Forest | Extract AI features from incident descriptions and validate them, write the AI disclosure, assemble the video | `03_ai_features`, `07_random_forest` | AI feature CSV, validation sample, agreement scores, prompts, 2 prediction files and Random Forest results |
| Member 4 | XGBoost | Share the evaluation code, compare all ten runs, explain the selected model, assemble the report | `08_xgboost`, `09_evaluation` | Comparison table, plots, interpretation, final report |

Each member also writes their own report section, records about a quarter of the presentation and reviews another member's pull request (M1 reviews M2, M2 reviews M3, M3 reviews M4, M4 reviews M1).

## Notebook pipeline

After preprocessing, the model notebooks (05–08) can run independently. Evaluation uses their test predictions.

| # | Notebook | Owner | Reads | Writes |
|---|---|---|---|---|
| 01 | simulation | M1 | `data/descriptions/` (from ChatGPT, see below) | `data/raw/claims_raw.csv`, `data/clean/claims_clean.csv`, `data/internal/claims_internal.csv`, `data/internal/briefs/`, `data/pilot/claims_pilot_100.csv` |
| 02 | cleaning_eda | M2 | `data/raw/claims_raw.csv` | `data/interim/claims_cleaned.csv`, `data/interim/split_ids.csv` (claim_id, train/val/test) |
| 03 | ai_features | M3 | `data/interim/claims_cleaned.csv` and `data/interim/split_ids.csv` | `data/ai_features/ai_features.csv` (claim ID and four features), validation files in `data/interim/` |
| 04 | preprocessing | M2 | outputs of 02 and 03 | `data/model_input/{structured,ai}_{tree,scaled}.csv` |
| 05–08 | dt_lr, mlp, random_forest, xgboost | M1, M2, M3, M4 | `data/model_input/` | `results/predictions/<model>_<featureset>.csv` |
| 09 | evaluation | M4 | `results/predictions/` | `results/comparison.csv`, plots |

Every prediction file has the same columns: `claim_id, y_true, fraud_probability, predicted_label`. Each model notebook also reports its settings and validation scores to Member 4.

### Narrative features and validation

For preprocessing, use [ai_features.csv](data/ai_features/ai_features.csv). It contains one row per claim. Qwen2.5-3B-Instruct classifies incident type and damage severity. Gemini 2.5 Flash checks for timing conflicts and missing details. Only the initial description supplies evidence for these labels. Missing descriptions receive `Unclear` for all four features.

- [Extraction prompts](prompts/extraction_prompts.md) document the categories and decision rules.
- [Human annotations](data/interim/ai_validation_sample_100_completed.csv) cover 100 sampled claims. [Agreement results](data/interim/agreement.csv) report agreement and Cohen’s kappa for each feature.
- By default, rerunning extraction stages a candidate file at `data/interim/ai-feature/ai_features.csv`. Check it before setting `UPDATE_TEAM_FILES = True` to publish the shared file. Existing model inputs can be used without rerunning extraction.

### Random Forest

[Run the Random Forest notebook](notebooks/07_random_forest.ipynb) after preprocessing. It uses the fixed split of 1,400 training, 300 validation and 300 test claims.

| Feature set | Input under `data/model_input/` | Test predictions for evaluation |
|---|---|---|
| Structured (32 predictors) | `structured_tree.csv` | [random_forest_structured.csv](results/predictions/random_forest_structured.csv) |
| With narrative features (47 predictors) | `ai_tree.csv` | [random_forest_ai.csv](results/predictions/random_forest_ai.csv) |

The two models use the 32 and 47 shared predictors directly. Repeated stratified cross-validation screens 67 configurations per feature set, including the earlier reference settings. Candidates include pooled forests and separate forests fitted by the existing reported severity level. No claim-to-value ratios or extra columns are used.

Eight finalists per feature set are compared by validation average precision. New finalists average five seeds, while the reference forest keeps its original seed. Validation F1 determines the cutoff under a provisional limit of 30 reviews. Test results are retrospective because the same holdout was viewed earlier. Training diagnostics use 25 paired splits and do not modify predictions.

The [Random Forest results folder](results/random_forest/) contains the search results, selected settings, metrics, permutation importance, comparison plot and two validation files. Use only the two test prediction files linked above for the final comparison.

## Repository structure

```
insurance-claim-fraud/
├─ README.md
├─ notebooks/        01_simulation.ipynb … 09_evaluation.ipynb
├─ data/
│  ├─ raw/  clean/  pilot/  internal/  descriptions/  model_input/
│  ├─ interim/        claims_cleaned.csv, split_ids.csv and validation files
│  └─ ai_features/    ai_features.csv
├─ prompts/          LLM/SLM prompts and model names
└─ results/
   ├─ predictions/    test predictions for evaluation
   └─ decision_tree/  logistic_regression/  random_forest/  (model results)
```

## How we collaborate

### Working copy: Google Drive + Colab
- The project folder `My Drive/insurance-claim-fraud/` has the same layout as this repository.
- Member 1 shares that folder with the team as Editor. Each member opens it from "Shared with me" and chooses **Organize → Add shortcut → My Drive**, so the path `/content/drive/MyDrive/insurance-claim-fraud` works for everyone.
- Notebooks run in Google Colab only. The first cells mount Drive, and every output is saved straight into `data/` or `results/`, so the next notebook can read it right away.
- Each member edits only their own notebooks and writes only their own output files. Never overwrite another member's files.

### Official record: GitHub
- `main` is protected. Each member works on a separate branch for their task. The AI feature and Random Forest branches are `m3-ai-features` and `m3-random-forest`, respectively.
- After a working stage, upload the notebook (run, with its outputs) and the output files it produced to your branch. In Colab, File → Save a copy in GitHub commits the notebook. Upload the CSVs on GitHub with Add file → Upload files.
- Open a pull request into `main`. Your assigned reviewer comments before it is merged.
- Each member makes at least 6 meaningful commits between Weeks 5 and 13. Write commit messages that say what changed, e.g. `Add fraud scenario assignment and leakage check`.
- Never commit secrets. Put API keys in Colab Secrets (the key icon) and read them with `userdata.get(...)`.

### Shared rules
- The target column is `is_fraud`. `claim_id`, the raw text and the `data/internal/` files are never model inputs.
- `data/internal/` holds generation details (`fraud_scenario`, true repair cost, the planned narrative issues). Only Member 1 uses it. Member 3's extraction never sees it.
- The 70/15/15 train/validation/test split is fixed once by Member 2 and used by everyone.
- Tune settings and thresholds on validation data only. Use test data only for the final reported results.
- PR-AUC is the primary metric. Precision, recall, F1 and ROC-AUC are also reported.

## Data simulation method (Member 1)

The dataset is generated by **conditional probability simulation**, following the PaySim approach: real-world rules and distributions are written down first, then each record is generated step by step, and each attribute depends on the ones generated before it. All 30 business rules (BR01–BR30) come from the team's generation rules document. All probabilities live in one `CONFIG` cell, and the random seed is 42.

1. **Policyholders:** age from a weighted age-group distribution. Driving experience and customer tenure are constrained by age (experience ≤ age − 17; tenure ≤ (age − 18) × 12 months).
2. **Vehicles:** type and original price, then vehicle age. Market value = original price depreciated 8–15% a year (minimum 10% of price), with a small condition variation.
3. **Policy:** policy age (0–364 days) consistent with tenure. Sum insured = market value × 0.90–1.10, rounded to RM100.
4. **Claim history:** prior claims ~ Poisson, with a rate that grows with tenure. Prior rejections ~ Binomial(prior claims, 0.10).
5. **Fraud label:** exactly 160 frauds (8%), sampled with *soft* weights. A new policy, prior rejections, many prior claims and a young driver each make fraud more likely, but none of them decides it. The frauds are split into three scenarios: inflated amount (50%, 80 claims), fabricated incident (30%, 48) and pre-existing damage (20%, 32).
6. **Incident:** type, severity, hour and reporting delay, with probabilities that shift slightly by scenario. For example, fabricated incidents happen at night more often and are reported later.
7. **Amounts:** true repair cost = market value × a damage ratio set by severity. Claim amount = repair cost × variation: 0.85–1.20 for genuine claims, 1.6–3.0 for inflated ones. Claims are capped at sum insured.
8. **Evidence:** dashcam, police report and photo availability by incident type and severity. Fabricated claims have lower availability.
9. **Overlap (BR27):** 10% of genuine claims get one fraud-like trait (high amount, late report, no evidence or night-time incident), so that no single feature separates the classes.
10. **Narrative plan:** each claim may get a planned narrative issue (temporal inconsistency, missing details, incident type mismatch, severity mismatch). This happens for 8% of genuine claims and 40–60% of frauds. It never mentions fraud.
11. **Incident descriptions (GenAI):** the notebook saves the claim facts and planned issue as 20 brief files of 100 claims (`data/internal/briefs/`). Each file goes through ChatGPT with the prompt in `prompts/description_prompt.md`, and the replies are saved to `data/descriptions/`. On the next run the notebook checks that every claim has exactly one description, reports word counts, flags banned words (fraud, fake, staged…), and merges the text in by `claim_id`. The saved descriptions are the fixed record, so they are never regenerated.
12. **Validation:** asserts check every business rule. A quick Decision Tree leakage check must score ROC-AUC below 0.97, so the data cannot be predicted by a simple rule.
13. **Outputs:** the rows are shuffled and the clean data is saved first. Then controlled quality issues are added (2% missing experience and tenure, 1% missing descriptions, 2% inconsistent vehicle-type capitalisation, unknown hours for some parked and vandalism claims, 1% unknown evidence), and the raw file and a stratified 100-claim pilot (92 genuine, 8 fraud) are saved.

**Assumptions to report:** the 8% fraud rate, the scenario effects and the evidence probabilities are simulation assumptions, not real Malaysian statistics.

## AI usage

- Member 1: Claude assists in code writing in notebook 01. The description prompt for textual attributes is enhanced by claude. ChatGPT act as the GenAI for generation of the incident descriptions.
- Member 3: Qwen2.5-3B-Instruct and Gemini 2.5 Flash extracted narrative features. ChatGPT assisted with coding, debugging, verification, report drafting and README edits. A human reviewer independently labelled the validation sample.
