![Cover: Data Mining Technologies at BSUIR. A decision tree built from scratch, first three levels, with Gini impurity at each node.](.github/assets/cover.en.svg)

**English** · [Русский](README.ru.md) · [Беларуская](README.be.md)

<p align="center">Reports: <a href="lab01_eda/report/main.pdf">1</a> · <a href="lab02_clustering/report/main.pdf">2</a> · <a href="lab03_decision_trees/report/main.pdf">3</a> · <a href="lab04_ensembles/report/main.pdf">4</a> · <a href="lab05_cnn/report/main.pdf">5</a> · <a href="lab06_rnn/report/main.pdf">6</a> · <a href="lab07_prophet/report/main.pdf">7</a> · <a href="uplift_modeling/report/main.pdf">uplift</a></p>

Lab assignments for the course **Data Mining Technologies** (Технологии интеллектуального анализа данных) of the BSUIR master's programme, Faculty of Computer Systems and Networks, Department of Information Technology Software (ПОИТ). Instructor: Olga A. Golda (PhD in Economics, Head of the Department). Python and Jupyter notebooks; each lab has a notebook, a LaTeX report in Russian (PDF) and the assignment as a Word file. The labs cover exploratory analysis, clustering, decision trees written from scratch, ensembles, convolutional and recurrent networks, time-series forecasting, plus one extra topic: uplift modelling.

## Labs

| № | Lab | What is inside | Documents |
|---|---|---|---|
| 1 | [Exploratory and predictive data analysis (EDA)](lab01_eda/) | Wine dataset (178 samples, 13 features): missing values, box plots, histograms, correlations, IQR outliers, feature engineering, one-hot encoding, standard and min-max scaling | [Report](lab01_eda/report/main.pdf) · [Notebook](lab01_eda/lab01_eda.ipynb) · [Task](lab01_eda/%D0%9B%D0%A0%2001%20%D0%A0%D0%B0%D0%B7%D0%B2%D0%B5%D0%B4%D0%BE%D1%87%D0%BD%D1%8B%D0%B9%20%D0%B8%20%D0%BF%D1%80%D0%B5%D0%B4%D0%B8%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B9%20%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85.docx) |
| 2 | [Clustering](lab02_clustering/) | Wine dataset: K-Means, hierarchical clustering (dendrogram), DBSCAN, PCA and t-SNE projections, silhouette / Calinski-Harabasz / Davies-Bouldin scores, K-Means animation | [Report](lab02_clustering/report/main.pdf) · [Notebook](lab02_clustering/lab02_clustering.ipynb) · [Task](lab02_clustering/%D0%9B%D0%A0%2002%20%D0%9A%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F.docx) |
| 3 | [Decision trees](lab03_decision_trees/) | Tree from scratch: `Node` / `Leaf`, Gini impurity, information gain, best split search, two stopping rules, comparison with `sklearn` on `make_classification` (3 classes, 500 objects) | [Report](lab03_decision_trees/report/main.pdf) · [Notebook](lab03_decision_trees/lab03_decision_trees.ipynb) · [Task](lab03_decision_trees/%D0%9B%D0%A0%2003%20%D0%94%D0%B5%D1%80%D0%B5%D0%B2%D1%8C%D1%8F%20%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B9.docx) |
| 4 | [Ensembles](lab04_ensembles/) | Random Forest and Gradient Boosting on Wine: `GridSearchCV`, feature importance, effect of `learning_rate` and `n_estimators`, staged accuracy animation, ROC curves | [Report](lab04_ensembles/report/main.pdf) · [Notebook](lab04_ensembles/lab04_ensembles.ipynb) · [Task](lab04_ensembles/%D0%9B%D0%A0%2004%20%D0%90%D0%BD%D1%81%D0%B0%D0%BC%D0%B1%D0%BB%D0%B8.docx) |
| 5 | [Convolutional networks (CNN)](lab05_cnn/) | CIFAR-10: baseline CNN (two conv blocks) and an improved one with Batch Normalization, first-layer filters and feature maps, metric comparison | [Report](lab05_cnn/report/main.pdf) · [Notebook](lab05_cnn/lab05_cnn.ipynb) · [Task](lab05_cnn/%D0%9B%D0%A0%2005%20CNN.docx) |
| 6 | [Recurrent networks (RNN)](lab06_rnn/) | IMDB reviews, binary classification: SimpleRNN, LSTM, GRU, confusion matrices, effect of `maxlen` and embedding size, misclassified reviews | [Report](lab06_rnn/report/main.pdf) · [Notebook](lab06_rnn/lab06_rnn.ipynb) · [Task](lab06_rnn/%D0%9B%D0%A0%2006%20RNN.docx) |
| 7 | [Time-series forecasting](lab07_prophet/) | Air Passengers (1949–1960): decomposition, ADF test, Prophet versus LSTM, hyperparameter experiments. The notebook is in English; it downloads the series and falls back to a synthetic one when offline | [Report](lab07_prophet/report/main.pdf) · [Notebook](lab07_prophet/lab07_prophet.ipynb) · [Task](lab07_prophet/%D0%9B%D0%A0%2007%20Prophet.docx) |
| + | [Uplift modelling (extra)](uplift_modeling/) | Synthetic marketing-campaign data (10 000 clients): S-learner, T-learner, transformed outcome and Uplift Random Forest | [Report](uplift_modeling/report/main.pdf) · [Notebook](uplift_modeling/uplift_modeling.ipynb) |

## Quick start

Python 3 with [uv](https://docs.astral.sh/uv/); TensorFlow and Prophet make the install large.

```bash
uv venv
uv pip install -r requirements.txt
.venv/bin/jupyter lab
```

## Build a report

The shared preamble `preamble.tex` follows BSUIR STP 01-2024 (pdflatex, Russian babel). Each report is already compiled to `main.pdf`.

```bash
cd lab03_decision_trees/report
pdflatex main.tex
```

## Layout

```text
lab01_eda … lab07_prophet/  lab notebook, `figures/` (PNGs), `report/` (`main.tex`, `main.pdf`), task `.docx`
uplift_modeling/            uplift notebook, `figures/`, `report/`
preamble.tex                shared LaTeX preamble for the reports
requirements.txt            Python dependencies
```
