# Home Credit Default Risk

Учебный проект по [соревнованию Kaggle](https://www.kaggle.com/competitions/home-credit-default-risk).

## Материалы проекта

- [main.ipynb](main.ipynb) – основной ноутбук с четырьмя этапами.
- [Черновики участников](notebooks/stage/2) – отдельные исследования этапа 2.
- Отчёты по этапам – [анализ данных](reports/stage1.md), [подготовка признаков](reports/stage2.md), [выбор модели](reports/stage3.md), [интерпретация и ошибки](reports/stage4.md).
- Промежуточные прогнозы – [базовая модель](reports/baseline_bya_submission.csv), [кредитная история](reports/hist_ma_submission.csv), [совместная модель](reports/joint_submission.csv).
- [final_submission.csv](reports/final_submission.csv) – итоговый прогноз для Kaggle.

## Запуск

Исходные данные находятся в `data/raw/`. Установите Git LFS и выполните команды из папки проекта.

```bash
git lfs pull
pip install -r requirements.txt
jupyter lab main.ipynb
```

Запускайте ячейки сверху вниз. При повторном обучении ячейка M-8 перезаписывает `reports/final_submission.csv`.
