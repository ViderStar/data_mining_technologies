![Обложка: Технологии интеллектуального анализа данных, БГУИР. Дерево решений, написанное с нуля: первые три уровня и критерий Джини в каждом узле.](.github/assets/cover.ru.svg)

[English](README.md) · **Русский** · [Беларуская](README.be.md)

<p align="center">Отчёты: <a href="lab01_eda/report/main.pdf">1</a> · <a href="lab02_clustering/report/main.pdf">2</a> · <a href="lab03_decision_trees/report/main.pdf">3</a> · <a href="lab04_ensembles/report/main.pdf">4</a> · <a href="lab05_cnn/report/main.pdf">5</a> · <a href="lab06_rnn/report/main.pdf">6</a> · <a href="lab07_prophet/report/main.pdf">7</a> · <a href="uplift_modeling/report/main.pdf">uplift</a></p>

Лабораторные работы по курсу **«Технологии интеллектуального анализа данных»** магистратуры БГУИР, факультет компьютерных систем и сетей, кафедра программного обеспечения информационных технологий (ПОИТ). Преподаватель: Голда Ольга Алексеевна, к.э.н., заведующий кафедрой. Python и Jupyter; в каждой работе есть ноутбук, отчёт в LaTeX (PDF) и задание в Word. Темы: разведочный анализ, кластеризация, дерево решений с нуля, ансамбли, свёрточные и рекуррентные сети, прогноз временных рядов и дополнительная тема — uplift-моделирование.

## Лабораторные работы

| № | Работа | Что внутри | Документы |
|---|---|---|---|
| 1 | [Разведочный и предиктивный анализ данных (EDA)](lab01_eda/) | Набор Wine (178 объектов, 13 признаков): пропуски, диаграммы размаха, гистограммы, корреляции, выбросы по IQR, создание признаков, one-hot-кодирование, стандартизация и min-max-масштабирование | [Отчёт](lab01_eda/report/main.pdf) · [Ноутбук](lab01_eda/lab01_eda.ipynb) · [Задание](lab01_eda/%D0%9B%D0%A0%2001%20%D0%A0%D0%B0%D0%B7%D0%B2%D0%B5%D0%B4%D0%BE%D1%87%D0%BD%D1%8B%D0%B9%20%D0%B8%20%D0%BF%D1%80%D0%B5%D0%B4%D0%B8%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B9%20%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7%20%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85.docx) |
| 2 | [Кластеризация](lab02_clustering/) | Набор Wine: K-Means, иерархическая кластеризация (дендрограмма), DBSCAN, проекции PCA и t-SNE, метрики silhouette / Calinski-Harabasz / Davies-Bouldin, анимация K-Means | [Отчёт](lab02_clustering/report/main.pdf) · [Ноутбук](lab02_clustering/lab02_clustering.ipynb) · [Задание](lab02_clustering/%D0%9B%D0%A0%2002%20%D0%9A%D0%BB%D0%B0%D1%81%D1%82%D0%B5%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F.docx) |
| 3 | [Деревья решений](lab03_decision_trees/) | Дерево с нуля: `Node` / `Leaf`, критерий Джини, прирост информации, поиск лучшего разбиения, два критерия останова, сравнение с `sklearn` на `make_classification` (3 класса, 500 объектов) | [Отчёт](lab03_decision_trees/report/main.pdf) · [Ноутбук](lab03_decision_trees/lab03_decision_trees.ipynb) · [Задание](lab03_decision_trees/%D0%9B%D0%A0%2003%20%D0%94%D0%B5%D1%80%D0%B5%D0%B2%D1%8C%D1%8F%20%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B9.docx) |
| 4 | [Ансамбли](lab04_ensembles/) | Random Forest и Gradient Boosting на Wine: `GridSearchCV`, важность признаков, влияние `learning_rate` и `n_estimators`, анимация staged accuracy, ROC-кривые | [Отчёт](lab04_ensembles/report/main.pdf) · [Ноутбук](lab04_ensembles/lab04_ensembles.ipynb) · [Задание](lab04_ensembles/%D0%9B%D0%A0%2004%20%D0%90%D0%BD%D1%81%D0%B0%D0%BC%D0%B1%D0%BB%D0%B8.docx) |
| 5 | [Свёрточные сети (CNN)](lab05_cnn/) | CIFAR-10: базовая CNN (два свёрточных блока) и улучшенная с Batch Normalization, фильтры первого слоя и карты признаков, сравнение метрик | [Отчёт](lab05_cnn/report/main.pdf) · [Ноутбук](lab05_cnn/lab05_cnn.ipynb) · [Задание](lab05_cnn/%D0%9B%D0%A0%2005%20CNN.docx) |
| 6 | [Рекуррентные сети (RNN)](lab06_rnn/) | Отзывы IMDB, бинарная классификация: SimpleRNN, LSTM, GRU, матрицы ошибок, влияние `maxlen` и размерности эмбеддингов, ошибочно классифицированные отзывы | [Отчёт](lab06_rnn/report/main.pdf) · [Ноутбук](lab06_rnn/lab06_rnn.ipynb) · [Задание](lab06_rnn/%D0%9B%D0%A0%2006%20RNN.docx) |
| 7 | [Прогноз временных рядов](lab07_prophet/) | Air Passengers (1949–1960): декомпозиция, тест ADF, Prophet против LSTM, эксперименты с гиперпараметрами. Ноутбук на английском; ряд скачивается из сети, без сети берётся синтетический | [Отчёт](lab07_prophet/report/main.pdf) · [Ноутбук](lab07_prophet/lab07_prophet.ipynb) · [Задание](lab07_prophet/%D0%9B%D0%A0%2007%20Prophet.docx) |
| + | [Uplift-моделирование (доп.)](uplift_modeling/) | Синтетические данные маркетинговой кампании (10 000 клиентов): S-learner, T-learner, transformed outcome и Uplift Random Forest | [Отчёт](uplift_modeling/report/main.pdf) · [Ноутбук](uplift_modeling/uplift_modeling.ipynb) |

## Быстрый старт

Python 3 и [uv](https://docs.astral.sh/uv/); TensorFlow и Prophet делают установку тяжёлой.

```bash
uv venv
uv pip install -r requirements.txt
.venv/bin/jupyter lab
```

## Сборка отчёта

Общая преамбула `preamble.tex` оформлена по СТП БГУИР 01-2024 (pdflatex, babel russian). Каждый отчёт уже собран в `main.pdf`.

```bash
cd lab03_decision_trees/report
pdflatex main.tex
```

## Структура

```text
lab01_eda … lab07_prophet/  ноутбук работы, `figures/` (PNG), `report/` (`main.tex`, `main.pdf`), задание `.docx`
uplift_modeling/            ноутбук uplift, `figures/`, `report/`
preamble.tex                общая преамбула LaTeX для отчётов
requirements.txt            зависимости Python
```
