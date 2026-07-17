# Dataset Import

`backend/scripts/seed_dataset.py` loads `Dataset/` into the existing Postgres schema.
Already run once end-to-end (Postgres 16 + migrations `0001`→`0003`) to confirm it
works cleanly. Results below are from that real run.

## Run it yourself

```bash
cd backend
pip install -r requirements.txt
alembic upgrade head
python scripts/seed_dataset.py --dataset-dir ../Dataset
```

## Mapping

| Dataset CSV          | Rows  | Loaded into        | Notes |
|-----------------------|------:|---------------------|-------|
| `social_posts.csv`    | 5,000 | `posts`             | main dataset: platform (`X`→twitter), sentiment, hashtags, engagement counts, `issue_category` inferred from `incident_id`→`incidents.csv` name |
| `locations.csv`       | 50    | `locations`         | dedup by name |
| `categories.csv` + `keywords.csv` | 15 + 180 | `keywords` | category name mapped to the app's `IssueCategory` enum |
| `alerts.csv`          | 300   | `alerts`            | linked to imported posts (`post_id`) and users (`assigned_to`) |
| `flagged_users.csv`   | 100   | `social_accounts`   | `is_monitored=True`, `risk_score`→`influence_score`, reason/status folded into `bio` |
| `users.csv`           | 30    | `users`             | password hashes in the CSV aren't bcrypt, so all imported accounts get a reissued demo password: **`Demo@1234`** (their real email + original job title, stored in `department`) |

Not loaded — no matching table in the schema, reference/synthetic-generation data only: `hashtags.csv`, `usernames.csv`, `post_templates.csv`, `incidents.csv` (folded into posts via `incident_id`), and the `.xlsx` duplicates of files above.

## Verified output (actual run against a live Postgres instance)

Row counts after import:

| table | rows |
|---|---|
| locations | 50 |
| keywords | 176 (4 duplicate terms skipped) |
| users | 30 |
| posts | 5,000 |
| social_accounts | 100 |
| alerts | 300 |

Sentiment by platform:

| platform | positive | neutral | negative |
|---|---|---|---|
| Facebook | 347 | 333 | 992 |
| Instagram | 347 | 343 | 972 |
| Twitter (X) | 305 | 324 | 1,037 |

Posts by issue category: civic 1,278 · traffic 1,212 · other 675 · accident 482 · police 424 · road_safety 331 · waterlogging 318 · crime 280.

Top locations by post volume: Patancheru (125), Madhapur (118), Financial District (117), Dilsukhnagar (116), Kompally (113).

Alerts by severity × status show a roughly even spread across active/acknowledged/resolved at every severity level (low 69, medium 81, high 78, critical 72 total alerts) — consistent with synthetic test data rather than a real incident skew.
