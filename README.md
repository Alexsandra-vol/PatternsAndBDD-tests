📝 Практическая работа: создание отчёта по результатам тестирования
Описание проекта
Проект представляет собой тестирование REST API сервиса заметок Note API с использованием Python, Pytest, BDD и паттернов проектирования.
В рамках практической работы реализован автоматический запуск тестов через GitHub Actions и формирование отчёта Allure с публикацией на GitHub Pages.
📦 Состав проекта
PatternsAndBDD-main-main/ — основная папка проекта.
main.py — FastAPI-приложение.
database.py — работа с хранилищем заметок.
models.py — модели данных.
requirements.txt — зависимости проекта.
features/ — BDD-сценарии.
pages/ — Page Object.
factories/ — фабрики тестовых данных.
.github/workflows/tests.yml — автоматизация тестирования и публикации отчёта.
🚀 Запуск проекта
1. Клонирование репозитория
git clone https://github.com/Alexsandra-vol/PatternsAndBDD-tests.git
cd PatternsAndBDD-tests
cd PatternsAndBDD-main-main
2. Установка зависимостей
python -m venv venv
Для Windows:
venv\Scripts\activate
Установка библиотек:
pip install -r requirements.txt
pip install allure-pytest
3. Запуск FastAPI
python -m uvicorn main:app --reload
Документация API:
http://127.0.0.1:8000/docs
4. Запуск автоматических тестов
В отдельном терминале, находясь в папке проекта:
python -m pytest -v --alluredir=allure-results
🧪 Тестовые сценарии
Реализовано 5 тестовых сценариев:
Создание новой заметки.
Получение списка заметок.
Получение заметки по идентификатору.
Обновление заметки.
Удаление заметки.
⚙️ GitHub Actions
Настроен автоматический запуск тестирования при:
Push в ветку main.
Создании Pull Request в ветку main.
Ручном запуске workflow.
После успешного выполнения тестов автоматически формируется Allure Report и публикуется через GitHub Pages.
📊 Результаты тестирования
Всего тестовых сценариев: 5.
Успешно пройдено: 5.
Процент успешного выполнения: 100%.
📈 Allure Report
Опубликованный отчёт:
[https://alexsandra-vol.github.io/PatternsAndBDD-tests/🔗 Репозиторий](https://alexsandra-vol.github.io/PatternsAndBDD-tests/)
https://github.com/Alexsandra-vol/PatternsAndBDD-tests
