# Home Credit Default Risk

Учебный проект по [соревнованию Kaggle](https://www.kaggle.com/competitions/home-credit-default-risk).

Вся работа в main.ipynb. Пока в нём только чтение и объединение данных, EDA делаем дальше сами. CSV лежат в `data/` и хранятся в Git LFS. Для загрузки файлов установите Git LFS и выполните `git lfs pull` из папки проекта.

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
