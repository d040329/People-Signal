# HRTech

Учебный проект о текучести сотрудников. Мы изучаем исторические данные IBM HR и сравниваем две модели: логистическую регрессию и случайный лес. Это исследование учебного набора, а не прогноз увольнений конкретных людей и не инструмент для кадровых решений.

## Данные

Используется синтетический набор IBM HR Analytics Employee Attrition & Performance. Его можно скачать с [Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) и положить в `data/raw/WA_Fn-UseC_-HR-Employee-Attrition.csv`.

Демо-KPI создаются отдельно и нужны только для демонстрации интерфейса. В обучение модели они не входят.

## Запуск

Нужен Python 3.12. В PowerShell из папки проекта выполните:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m src.data.eda
```

Чтобы открыть дашборд, запустите локальный сервер:

```powershell
py -3.12 -m http.server 8765 --bind 127.0.0.1
```

Откройте в браузере <http://127.0.0.1:8765/app/>. Остановить сервер можно сочетанием `Ctrl+C`.

## Обучение моделей

Из папки проекта по очереди запустите:

```powershell
python -m src.data.split_data
python -m src.models.train_baselines
python -m src.models.analyze_train_oof
python -m src.models.analyze_features_errors
```

Результаты сохраняются в `reports/`. Подробности о данных, методике и ограничениях — в папке `docs/`.
