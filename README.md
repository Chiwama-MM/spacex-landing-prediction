# SpaceX Falcon 9 landing prediction

An end-to-end data science project that predicts whether a Falcon 9 first stage will land, from data collection through SQL and visual analysis to a tuned model comparison.

![Python 3.13](https://img.shields.io/badge/Python-3.13-2a78d6?style=flat-square&labelColor=3d444d) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Chiwama-MM/spacex-landing-prediction/blob/main/notebooks/07-model-comparison.ipynb)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/model-comparison-dark.png">
  <img alt="Bar chart of test and cross-validation accuracy for four models. Decision tree, logistic regression and SVM all score 0.83 on the test set; KNN scores 0.61. On 10-fold cross-validation the decision tree leads with 0.89." src="docs/images/model-comparison-light.png" width="100%">
</picture>

## Why

SpaceX prices a Falcon 9 launch at about 62 million dollars, against 165 million or more from other providers, largely because it reuses the first stage. If you can predict whether the first stage will land, you can estimate what a launch really costs, which is useful to anyone bidding against SpaceX.

## What I built

I worked through the full pipeline in seven notebooks, each producing the input for the next:

1. **Collect** launch records from the public SpaceX REST API and resolve the rocket, launchpad, payload and core IDs into usable fields.
2. **Scrape** the Falcon 9 launch tables from Wikipedia with BeautifulSoup as a second source.
3. **Wrangle** the data, fill missing payload mass and turn the raw landing outcomes into a binary label.
4. **Query** the launch records in SQLite to answer exploratory questions about sites, payloads and boosters.
5. **Visualise** how flight number, payload, orbit and launch site relate to landing success, then one-hot encode the features.
6. **Map** the launch sites with Folium, cluster successes and failures per site and measure distances to the coast, railways, highways and towns.
7. **Model**: tune logistic regression, SVM, a decision tree and KNN with 10-fold grid search, then compare them on a held-out test set.

After filtering to Falcon 9, the data holds 90 launches from three sites (CCAFS SLC 40: 55, KSC LC 39A: 22, VAFB SLC 4E: 13). Two thirds of first stages landed (0.667).

## Results

Test set: 18 launches. Cross-validation: 10 folds over the remaining 72.

| Model | CV accuracy | Test accuracy | Test F1 | Test Jaccard |
|---|---|---|---|---|
| Logistic regression | 0.82 | 0.83 | 0.89 | 0.80 |
| Decision tree | 0.89 | 0.83 | 0.89 | 0.80 |
| SVM (linear kernel) | 0.77 | 0.83 | 0.89 | 0.80 |
| KNN (k = 3) | 0.66 | 0.61 | 0.70 | 0.53 |

Three models tie on the test set, each getting 15 of 18 launches right, and all three errors for logistic regression are failed landings predicted as landings. With a tie on accuracy I chose logistic regression: it is the simplest model, it is quick to train, and it returns probabilities (test log loss 0.30) that can feed a cost estimate directly. The decision tree's higher cross-validation score is worth a second look with a larger test set.

## How it works

```mermaid
flowchart LR
  A[SpaceX API] --> C[Wrangling and labels]
  B[Wikipedia scrape] --> C
  C --> D[SQL EDA]
  C --> E[Visual EDA and features]
  C --> F[Folium site maps]
  E --> G[Model comparison]
```

## Run it

Python 3.13 was used; any recent Python 3 should work.

```bash
git clone https://github.com/Chiwama-MM/spacex-landing-prediction.git
cd spacex-landing-prediction
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab notebooks/
```

Each notebook reads its input from a hosted copy of the previous stage's output, so they can be run in any order. Notebooks write their outputs to `data/`.

## Repository layout

```
notebooks/   01-data-collection-api … 07-model-comparison
data/        intermediate CSVs produced by notebooks 01, 02, 03 and 05, plus launch-site coordinates
docs/        README chart and an exported Folium map
```

The Folium maps do not render in GitHub's notebook viewer. Open `docs/maps/launch-sites-clusters.html` in a browser, or run notebook 06 locally or in Colab.

## Limitations and next steps

- The test set is only 18 launches, so one misclassified launch moves accuracy by about 0.06. The three-way tie says more about the test size than about the models. Repeated cross-validation would be a fairer comparison.
- In the model notebook the `StandardScaler` output is not assigned back to `X`, so the models were trained on unscaled features. That mostly hurts KNN and SVM. Fixing it and re-running is the first next step.
- The decision tree search uses a random splitter without a fixed seed, so its scores change slightly between runs.
- The data is a fixed snapshot (a 2021 Wikipedia revision and the API data at the time of collection), so recent launches are not included.

## Data & credits

- Launch data from the public [SpaceX REST API](https://github.com/r-spacex/SpaceX-API) (v4) and the Wikipedia article [List of Falcon 9 and Falcon Heavy launches](https://en.wikipedia.org/wiki/List_of_Falcon_9_and_Falcon_Heavy_launches) (CC BY-SA).
- The project follows the structure of the IBM Applied Data Science Capstone (IBM SkillsNetwork). The notebook templates, some helper code and the hosted intermediate datasets are IBM's. The code completing each step, the results and the model choice are mine.
- Map tiles © OpenStreetMap contributors.

## Licence

My code is released under the MIT licence (see [LICENSE](LICENSE)). IBM template material remains IBM's.
