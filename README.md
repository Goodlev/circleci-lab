# circleci-lab

Лабораторная работа №4 по курсу «Разработка и анализ требований».
Тема: автоматизация доставки проекта (CI/CD) с помощью CircleCI.

## Состав проекта

| Файл | Назначение |
| --- | --- |
| `app.py` | Простое Python-приложение (арифметические функции) |
| `test_app.py` | Тесты для приложения (pytest) |
| `requirements.txt` | Зависимости проекта |
| `pytest.ini` | Настройки pytest, генерация JUnit-отчёта |
| `pyproject.toml` | Настройки форматтера black |
| `.circleci/config.yml` | Конфигурация пайплайна CircleCI |
| `.github/workflows/ci.yml` | Та же настройка на GitHub Actions |

## Что делает пайплайн

Workflow `build-and-test` состоит из двух параллельных job'ов:

1. **test** — устанавливает зависимости и запускает `pytest`;
   результат тестов сохраняется через `store_test_results`.
2. **lint** — устанавливает зависимости и проверяет форматирование
   командой `black --check .`.

Зависимости pip кэшируются (`restore_cache` / `save_cache`) по контрольной
сумме `requirements.txt`, что ускоряет повторные сборки.

## Аналог на GitHub Actions

Та же схема (тесты + линтер параллельно, с кэшем pip) описана в
`.github/workflows/ci.yml`. GitHub Actions не требует отдельной регистрации:
workflow запускается автоматически при push в `main` и при pull request.
Результаты видны во вкладке **Actions** репозитория, кэш pip управляется
параметром `cache: "pip"` в `actions/setup-python`.

## Локальный запуск

```bash
python -m pip install -r requirements.txt
python -m pytest
python -m black --check .
```

## Публикация и подключение CircleCI

```bash
git init
git add .
git commit -m "Lab 4: Python app, tests and CircleCI config"
git branch -M main
git remote add origin https://github.com/<ваш-логин>/circleci-lab.git
git push -u origin main
```

После push нужно войти на https://circleci.com через GitHub, выбрать проект
`circleci-lab` и нажать **Set Up Project** → **Add config manually**
(файл `.circleci/config.yml` уже присутствует в репозитории).
