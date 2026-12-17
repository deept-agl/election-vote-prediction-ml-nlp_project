# Election Vote Prediction and NLP in Python: 7 classifiers on exit-poll data + inaugural speech text analysis

**Part 1 predicts whether a voter picks Labour or Conservative from a 1,525-person exit poll, comparing Logistic Regression, LDA, KNN, Naive Bayes, Random Forest, AdaBoost and Gradient Boosting (best: 83.5% accuracy, 0.899 AUC). Part 2 uses NLTK to analyse the inaugural speeches of Roosevelt (1941), Kennedy (1961) and Nixon (1973): cleaning, stop words, word frequencies and word clouds.**

---

## What this project does

**Part 1: classification**
- Data: `Election_Data.xlsx`, 1,525 voters × 9 features: age, national and household economic condition ratings, ratings of Blair and Hague, Europe score, political knowledge, gender.
- EDA, outlier check, encoding of `vote` and `gender`, VIF for multicollinearity, 70/30 split.
- 7 models, plus tuned versions, compared on accuracy, precision, recall, F1 and ROC/AUC.

**Part 2: text analytics**
- Speeches from NLTK's `inaugural` corpus.
- Character, word and sentence counts, lower-casing, punctuation removal, stop words and lemmatization, then the top words per speech, a word cloud each and lexical dispersion plots.

## Workflow

```mermaid
flowchart LR
    subgraph P1["Part 1 · ML"]
        X[Election_Data.xlsx] --> E["EDA · encode · VIF"] --> SP[70/30 split] --> M["LR · LDA · KNN · NB<br/>RF · AdaBoost · GBoost 🏆"] --> R["Accuracy · F1 · AUC"]
    end
    subgraph P2["Part 2 · NLP"]
        N["NLTK inaugural corpus<br/>1941 · 1961 · 1973"] --> PR["Clean · tokenize<br/>stop words · lemmatize"] --> FQ["Top words"] --> WC[Word clouds]
    end
```

## Prerequisites

- Python 3.9+ and Jupyter
- `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`, `matplotlib`, `seaborn`, `nltk`, `wordcloud`, `openpyxl`

## Setup and run

```bash
git clone https://github.com/deept-agl/election-vote-prediction-ml-nlp_project.git
cd election-vote-prediction-ml-nlp_project
pip install pandas numpy scipy statsmodels scikit-learn matplotlib seaborn nltk wordcloud openpyxl jupyter
python -c "import nltk; nltk.download('inaugural'); nltk.download('stopwords'); nltk.download('punkt'); nltk.download('wordnet')"
jupyter notebook ML_Deepti_Agrawal_Project.ipynb
```

The notebook reads **`Election_Data (1).xlsx`**, but the file in the repo is `Election_Data.xlsx`. Rename the file or change that `read_excel` line. The full write-up is `ML_Project_Report_Deepti_Agrawal.docx`.

## Results

**Best model: Gradient Boosting**, test accuracy 83.5%, AUC 0.899.

- Strongest predictors: Europe score and the Blair and Hague ratings.
- Eurosceptic voters and voters who rate the economy poorly lean Conservative. Voters who rate Blair highly lean Labour.

**Speeches:** Roosevelt's top words are *nation, life, people*. Kennedy's are *world, side, power*. Nixon's are *America, peace, world*.

## Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError: Election_Data (1).xlsx` | Rename `Election_Data.xlsx` or edit the path in the notebook. |
| `LookupError: Resource inaugural not found` | Run the `nltk.download(...)` line above. |
| `ModuleNotFoundError: wordcloud` | `pip install wordcloud` |

## What you'll learn

- Comparing linear, distance-based, probabilistic and ensemble classifiers
- Multicollinearity checks with VIF
- Basic NLP with NLTK: tokenizing, stop words, frequency distributions and word clouds
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
