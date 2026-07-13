# Portfolio Projects

Public implementation companions for the case studies in [Tran Chi Hieu's portfolio](https://github.com/hieutc2308/hieutc2308). Each project folder is self-contained and mirrors the story, evidence, methodology, and limitations shown on the portfolio site.

## Current case studies

| Project | What it demonstrates | Public artifacts |
| --- | --- | --- |
| [TikTok Content Moderation ML](./tiktok-content-moderation-ml) | EDA, feature preparation, Random Forest/XGBoost comparison, holdout evaluation, and responsible ML interpretation for claim-prioritization coursework | Sanitized notebook, synthetic CSV dataset, dependency list |

## TikTok Content Moderation ML at a glance

- **Context:** Google Advanced Data Analytics capstone simulation using a synthetic TikTok dataset; not a client engagement or production deployment.
- **Dataset:** 19,382 published-video records and 12 fields; 19,084 labeled rows split between 9,608 claims and 9,476 opinions.
- **EDA:** Missingness across seven fields, near-balanced labels, right-skewed engagement with retained viral-content tails, account-status segmentation, and an approximately 101× claim/opinion median-view gap informed feature preparation and model interpretation.
- **Model selection:** Random Forest was selected over XGBoost using claim recall as the prioritization metric.
- **Holdout result:** 0.995 claim recall and five errors on a 3,817-record test set.
- **Interpretation:** Engagement features dominated the predictive signal, so production use would require temporal validation, drift monitoring, and human review.

Read the [project README](./tiktok-content-moderation-ml/README.md) for the full methodology, model results, and limitations. The runnable notebook is at [`notebooks/tiktok_moderation_ml.ipynb`](./tiktok-content-moderation-ml/notebooks/tiktok_moderation_ml.ipynb).

## Publishing rules

- Keep each project self-contained in a top-level folder.
- Never commit secrets, raw client data, private links, or restricted course artifacts.
- Commit raw data only when redistribution is authorized; otherwise document where an authorized user should place it locally.
- Keep public claims traceable to the project README, notebook, or published portfolio evidence.
