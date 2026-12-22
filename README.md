# Flask Review Project (согласованный заголовок)

Flask-приложение для лабораторной работы №2

## Версия Python
Python 3.13.3

## Установка зависимостей
    python -m pip install -r requirements.txt

## Запуск сервера
    python app.py
Открыть http://127.0.0.1:8080

## Запуск тестов
    python -m pytest -q

## Доступные URL
- '/' — Приветствие
- '/about' — Описание лабораторного проекта
- '/health' — Проверка работы приложения, возвращает JSON {"status":"ok"}
