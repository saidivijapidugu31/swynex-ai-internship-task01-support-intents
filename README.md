# Swynex Grow — Curriculum V2 / Task 01: Support Intents and Test Cases

> **Notice:** All data in this submission is fictional/synthetic practice data created for a simulated support knowledge assistant exercise. No real user records, credentials, or production systems are used.

## 1. Overview & Deliverables
This package contains the deliverables for **Task 01: Define support intents and test cases**:
- `intent_matrix.csv` — Intent grouping matrix mapping each intent (`password reset`, `billing question`, `unknown request`, plus a clearly labeled synthetic boundary example) to record counts, sample questions, reference answers, expected actions (`answer`, `route to support`, `abstain`), answer/routing rules, and abstention rules.
- `validation_results.csv` — Populated validation log based on `validation-template.csv` covering normal input (`T01`), missing/empty input (`T02`), and constraint violation (`T03`) with expected results, observed results, pass/fail status, and evidence.
- `working_practice_data.csv` — Working copy of the 24 supplied records with an explicit `source_type` label (`synthetic_practice_input`) and no silent replacement of missing values.
- Original input reference copies included in the archive: `practice-data.csv`, `data-dictionary.csv`, `validation-template.csv`, and `mock-input.json`.

## 2. Tools & Environment Setup
- **Language & Libraries:** Python 3 with `pandas`, `json`, and `zipfile` in a local sandbox environment.
- **Reproducing the Run:**
  1. Place `practice-data.csv`, `data-dictionary.csv`, and `validation-template.csv` in a working folder.
  2. Run the validation and matrix generation script using Python (`pandas`).
  3. Inspect `intent_matrix.csv`, `validation_results.csv`, and `working_practice_data.csv`.

## 3. Original-to-Output Workflow
1. **Ingest & Verify Schema:** Loaded `practice-data.csv` (24 records, 5 fields: `case_id`, `intent`, `question`, `reference_answer`, `expected_action`) and `data-dictionary.csv` as strings without auto-imputing blanks.
2. **Create Working Copy:** Saved `working_practice_data.csv` separately from `practice-data.csv` so raw inputs remain untouched.
3. **Group by Intent & Define Policies:** Aggregated records by `intent` (8 records each for `password reset` -> `answer`, `billing question` -> `route to support`, and `unknown request` -> `abstain`), and documented explicit answer, routing, and abstention criteria in `intent_matrix.csv`. Added one explicitly labeled synthetic boundary entry (`SYNTH-0025`) to illustrate out-of-scope abstention.
4. **Execute Validation Cases (`T01`–`T03`):** Tested a normal record (`T01`), an empty/missing-field record (`T02`), and an invalid `expected_action` constraint violation (`T03`), recording outcomes in `validation_results.csv`.

## 4. Assumptions & Limitations
- **Synthetic & Repetitive Practice Data:** `practice-data.csv` contains 24 rows consisting of 8 repeated cycles of 3 fictional templates (`CASE-0001` through `CASE-0024`); real-world support traffic will have broader phrasing variance and edge cases.
- **No Silent Imputation:** Missing or blank values in required fields are flagged as validation failures rather than silently filled.
- **Action Taxonomy Constraint:** Valid `expected_action` values are restricted to `answer`, `route to support`, and `abstain`; any other value is rejected as a constraint violation.
- **Offline Sandbox Scope:** No external APIs, live ticketing systems, or real user/customer data were accessed.
