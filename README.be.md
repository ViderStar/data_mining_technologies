![Вокладка: Тэхналогіі інтэлектуальнага аналізу даных, БДУІР. Дрэва рашэнняў, напісанае з нуля: першыя тры ўзроўні і крытэрый Джыні ў кожным вузле.](.github/assets/cover.be.svg)

[English](README.md) · [Русский](README.ru.md) · **Беларуская**

<p align="center">Справаздачы: <a href="lab01_eda/report/main.pdf">1</a> · <a href="lab02_clustering/report/main.pdf">2</a> · <a href="lab03_decision_trees/report/main.pdf">3</a> · <a href="lab04_ensembles/report/main.pdf">4</a> · <a href="lab05_cnn/report/main.pdf">5</a> · <a href="lab06_rnn/report/main.pdf">6</a> · <a href="lab07_prophet/report/main.pdf">7</a> · <a href="uplift_modeling/report/main.pdf">uplift</a></p>

Лабараторныя работы па курсе **«Тэхналогіі інтэлектуальнага аналізу даных»** магістратуры БДУІР, факультэт камп'ютарных сістэм і сетак, кафедра праграмнага забеспячэння інфармацыйных тэхналогій (ПЗІТ). Выкладчык: Голда Вольга Аляксееўна, к.э.н., загадчык кафедры. Python і Jupyter; у кожнай рабоце ёсць нататнік, справаздача ў LaTeX (PDF) і заданне ў Word. Тэмы: даследчы аналіз, кластарызацыя, дрэва рашэнняў з нуля, ансамблі, згорткавыя і рэкурэнтныя сеткі, прагназаванне часавых шэрагаў і дадатковая тэма — uplift-мадэляванне.

## Лабараторныя работы

| № | Работа | Што ўнутры | Дакументы |
|---|---|---|---|
| 1 | [Даследчы і прадказальны аналіз даных (EDA)](lab01_eda/) | Набор Wine (178 аб'ектаў, 13 прыкмет): прапускі, дыяграмы размаху, гістаграмы, карэляцыі, выкіды па IQR, стварэнне прыкмет, one-hot-кадаванне, стандартызацыя і min-max-маштабаванне | [Справаздача](lab01_eda/report/main.pdf) · [Нататнік](lab01_eda/lab01_eda.ipynb) · [Заданне](lab01_eda/%D0%9B%D0%A0%2001%20%D0%A0%D0%B0%D0%B7%D0%B2%D0%B5%D0%B4%D0%BE%D1%87%D0%BD%D1%8B%D0%B9%20%D0%B8%20%D0%BF%D1%80%D0%B5%D0%B4%D0%B8%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B9%20%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85.docx) |
| 2 | [Кластарызацыя](lab02_clustering/) | Набор Wine: K-Means, іерархічная кластарызацыя (дэндраграма), DBSCAN, праекцыі PCA і t-SNE, метрыкі silhouette / Calinski-Harabasz / Davies-Bouldin, анімацыя K-Means | [Справаздача](lab02_clustering/report/main.pdf) · [Нататнік](lab02_clustering/lab02_clustering.ipynb) · [Заданне](lab02_clustering/%D0%9B%D0%A0%2002%20%D0%9A%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F.docx) |
| 3 | [Дрэвы рашэнняў](lab03_decision_trees/) | Дрэва з нуля: `Node` / `Leaf`, крытэрый Джыні, прырост інфармацыі, пошук лепшага падзелу, два крытэрыі спынення, параўнанне з `sklearn` на `make_classification` (3 класы, 500 аб'ектаў) | [Справаздача](lab03_decision_trees/report/main.pdf) · [Нататнік](lab03_decision_trees/lab03_decision_trees.ipynb) · [Заданне](lab03_decision_trees/%D0%9B%D0%A0%2003%20%D0%94%D0%B5%D1%80%D0%B5%D0%B2%D1%8C%D1%8F%20%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B9.docx) |
| 4 | [Ансамблі](lab04_ensembles/) | Random Forest і Gradient Boosting на Wine: `GridSearchCV`, важнасць прыкмет, уплыў `learning_rate` і `n_estimators`, анімацыя staged accuracy, ROC-крывыя | [Справаздача](lab04_ensembles/report/main.pdf) · [Нататнік](lab04_ensembles/lab04_ensembles.ipynb) · [Заданне](lab04_ensembles/%D0%9B%D0%A0%2004%20%D0%90%D0%BD%D1%81%D0%B0%D0%BC%D0%B1%D0%BB%D0%B8.docx) |
| 5 | [Згорткавыя сеткі (CNN)](lab05_cnn/) | CIFAR-10: базавая CNN (два згорткавыя блокі) і палепшаная з Batch Normalization, фільтры першага пласта і карты прыкмет, параўнанне метрык | [Справаздача](lab05_cnn/report/main.pdf) · [Нататнік](lab05_cnn/lab05_cnn.ipynb) · [Заданне](lab05_cnn/%D0%9B%D0%A0%2005%20CNN.docx) |
| 6 | [Рэкурэнтныя сеткі (RNN)](lab06_rnn/) | Водгукі IMDB, бінарная класіфікацыя: SimpleRNN, LSTM, GRU, матрыцы памылак, уплыў `maxlen` і памернасці эмбедынгаў, памылкова класіфікаваныя водгукі | [Справаздача](lab06_rnn/report/main.pdf) · [Нататнік](lab06_rnn/lab06_rnn.ipynb) · [Заданне](lab06_rnn/%D0%9B%D0%A0%2006%20RNN.docx) |
| 7 | [Прагназаванне часавых шэрагаў](lab07_prophet/) | Air Passengers (1949–1960): дэкампазіцыя, тэст ADF, Prophet супраць LSTM, эксперыменты з гіперпараметрамі. Нататнік па-англійску; шэраг спампоўваецца з сеткі, без сеткі бярэцца сінтэтычны | [Справаздача](lab07_prophet/report/main.pdf) · [Нататнік](lab07_prophet/lab07_prophet.ipynb) · [Заданне](lab07_prophet/%D0%9B%D0%A0%2007%20Prophet.docx) |
| + | [Uplift-мадэляванне (дад.)](uplift_modeling/) | Сінтэтычныя даныя маркетынгавай кампаніі (10 000 кліентаў): S-learner, T-learner, transformed outcome і Uplift Random Forest | [Справаздача](uplift_modeling/report/main.pdf) · [Нататнік](uplift_modeling/uplift_modeling.ipynb) |

## Хуткі старт

Python 3 і [uv](https://docs.astral.sh/uv/); TensorFlow і Prophet робяць устаноўку цяжкой.

```bash
uv venv
uv pip install -r requirements.txt
.venv/bin/jupyter lab
```

## Зборка справаздачы

Агульная прэамбула `preamble.tex` аформлена па СТП БДУІР 01-2024 (pdflatex, babel russian). Кожная справаздача ўжо сабрана ў `main.pdf`.

```bash
cd lab03_decision_trees/report
pdflatex main.tex
```

## Структура

```text
lab01_eda … lab07_prophet/  нататнік работы, `figures/` (PNG), `report/` (`main.tex`, `main.pdf`), заданне `.docx`
uplift_modeling/            нататнік uplift, `figures/`, `report/`
preamble.tex                агульная прэамбула LaTeX для справаздач
requirements.txt            залежнасці Python
```
