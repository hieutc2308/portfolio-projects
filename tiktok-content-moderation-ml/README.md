# TikTok Content Moderation ML

> Google Advanced Data Analytics capstone simulation using a synthetic TikTok dataset. This is not a production deployment or direct client engagement with TikTok.

## Objective

Explore whether a classifier can distinguish videos that present a **claim** from videos that present an **opinion**, helping a moderation team prioritize reports for human review.

This model does **not** determine whether content is true, harmful, or in violation of platform policy. Human moderation remains the decision-maker.

## Dataset

The coursework dataset contains 19,382 synthetic published-video records and 12 fields, including claim status, transcription text, author status, video duration, and engagement counts.

- 19,084 labeled records
- 9,608 claims (50.3%)
- 9,476 opinions (49.7%)
- 298 records without a claim-status label

The synthetic dataset is committed at [`data/tiktok_dataset.csv`](./data/tiktok_dataset.csv) so the notebook can run without a separate download step.

## Approach

1. Audit missingness, target balance, distributions, outliers, and account-status segments.
2. Compare claim and opinion engagement patterns with view/like scatterplots.
3. Prepare structured and transcript n-gram features, then use a 60/20/20 train-validation-test split.
4. Tune Random Forest and XGBoost with five-fold cross-validation.
5. Select the champion by recall for the claim class, then evaluate it once on the untouched test holdout.

## EDA findings

- **Data quality:** Missing values appeared across seven fields; 298 rows without a claim-status label were excluded from supervised evaluation.
- **Target coverage:** The labeled subset was close to balanced at 50.3% claims and 49.7% opinions, so class rebalancing was not the primary modeling lever.
- **Distribution shape:** Views, likes, and comments were right-skewed. Opinion engagement clustered below 1,000, while claim videos occupied a much higher range.
- **Outliers:** IQR checks found 2,343 high-view, 3,468 high-like, 3,732 high-share, 3,733 high-download, and 3,882 high-comment records; these viral-content tails were retained.
- **Segmentation:** Verified users were fewer but more likely to post opinions; claim authors were more often under review or banned.
- **Engagement gap:** Claims averaged 501,029 views (median 501,555); opinions averaged 4,956 views (median 4,953). Both statistics indicate an approximately 101× gap, not only a handful of viral claim videos.
- **Modeling implication:** The audit combined transcript, duration, account-status, and behavioral features. The unusually strong engagement separation also became a key deployment caveat.

## Results

| Evidence | Result |
| --- | --- |
| Champion model | Random Forest |
| Claim recall | 0.995 |
| Test holdout | 3,817 records |
| Test errors | 5 |
| Highest-ranked signals | Views, likes, shares, downloads, comments |

Random Forest test confusion matrix:

| Actual / predicted | Opinion | Claim |
| --- | ---: | ---: |
| Opinion | 1,926 | 2 |
| Claim | 3 | 1,886 |

## Limitations

- The dataset is synthetic; the observed engagement separation is unlikely to transfer directly to production.
- Engagement may be unstable or unavailable when a report first arrives.
- Claim status is not the same as misinformation or policy violation.
- A real deployment would require temporal holdouts, drift monitoring, false-negative monitoring, report-history features, and human-in-the-loop controls.

## Repository layout

```text
tiktok-content-moderation-ml/
├── data/           # Synthetic CSV dataset
├── notebooks/      # Sanitized reproducible notebook
├── requirements.txt
└── README.md
```

## Local setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

The notebook is a sanitized implementation assembled from the original Notion code cells. It removes course prompts, private links, environment-specific paths, and executed outputs while preserving the EDA and modeling workflow.
