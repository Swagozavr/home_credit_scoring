# Home Credit Default Risk

Учебный проект по [соревнованию Kaggle](https://www.kaggle.com/competitions/home-credit-default-risk).

Вся работа в main.ipynb. CSV лежат в data/raw/, в Git их не загружаем. Скачайте данные с Kaggle (Data → Download All) и положите их в data/raw/.

Где что лежит:

- `main.ipynb` — канонический ноутбук, вся работа этапов секциями в конец.
- `notebooks/stage/1/<xx>.ipynb` — черновики участников (две буквы имени), закоммичены для прозрачности.
- `reports/` — короткие отчёты по этапам.

Установка и запуск из папки проекта:

```bash
pip install -r requirements.txt
jupyter lab main.ipynb
```

Ячейки запускаем сверху вниз. После объединения данные доступны в train и test. Для повторного запуска перезапускаем ядро.

Правила работы: коммиты делает только участник команды (AI их не делает, только читает Git). Сабмишен на Kaggle тоже отправляет участник — AI готовит только `submission.csv`.
