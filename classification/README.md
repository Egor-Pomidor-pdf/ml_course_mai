# Лабораторная №2 — классификация Titanic

- `lab02.ipynb` — решение с сохранёнными выводами, графиками и пояснениями на русском.
- `data/Titanic-Dataset.csv` — исходный датасет с Kaggle.
- `requirements.txt` — версии основных библиотек использованного окружения; JupyterLab — интерфейс для запуска.
- `lab02.pdf`, `preza.pdf` — исходные материалы курса.

## Запуск

Из папки `ml_course_mai` с существующим окружением:

```bash
source .venv/bin/activate
cd classification
python -m jupyterlab lab02.ipynb
```

Можно открыть ноутбук в VS Code и выбрать интерпретатор `ml_course_mai/.venv/bin/python`.
Выполните **Restart Kernel and Run All Cells**, чтобы воспроизвести вычисления.
Если библиотек не хватает, установите их в виртуальное окружение:

```bash
python -m pip install -r requirements.txt
```

## Методика

Локальное разбиение 80/20, `stratify=Survived`, `random_state=42`: 712 пассажиров для обучения, 179 для финального теста. Общегрупповое разбиение не предоставлено, поэтому оценки не являются результатом официального leaderboard.

Пять одинаковых CV-фолдов на обучении; подбор по F1 для выживших. Импутация, кодирование и масштабирование обучаются внутри Pipeline каждого фолда. Лучшая модель выбирается по CV до просмотра теста. Тест используется для итогового сравнения и анализа ошибок, без повторного подбора.

Сравниваются Dummy (most frequent), Decision Tree, Random Forest, Gradient Boosting, SVM и KNN. Для каждого приведены Accuracy, Precision, Recall, F1 и confusion matrix. Для дерева — train/test; для трёх древесных моделей — важности признаков; для лучшей по CV модели — ошибки по группам и отдельные пассажиры.

## Данные

Источник: https://www.kaggle.com/datasets/yasserh/titanic-dataset

Получено 31 октября 2026 года через публичный Kaggle API:
`https://www.kaggle.com/api/v1/datasets/download/yasserh/titanic-dataset`.
CSV извлечён без изменения содержимого. Его SHA256 выводится в первой вычислительной ячейке. Дополнительная загрузка при запуске не требуется.
