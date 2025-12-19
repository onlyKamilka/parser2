Job Parser — парсер вакансий на Django
Веб-приложение для сбора и анализа вакансий с помощью HeadHunter API.
🚀 Быстрый запуск

1. Клонирование и установка

bash

# Скачать проект
git clone https://github.com/ваш-аккаунт/django-parser-mvp.git
cd django-parser-mvp

# Создание виртуального окружения
python -m venv venv

# Активация окружения (на Windows Git Bash)
source venv/Scripts/activate

# Установка зависимостей
pip install -r requirements.txt
2. Настройка базы данных

bash

# Применение миграций
python manage.py migrate

# Создание суперпользователя
python manage.py createsuperuser
# Введите имя, email и пароль
3. Запуск сервера

bash

python manage.py runserver
🔗 Доступные интерфейсы

раздел	URL	описание
Админ-панель	
http://127.0.0.1:8000/admin/
Управление вакансиями и задачами парсинга
API вакансий	
http://127.0.0.1:8000/api/vacancies/
REST API для вакансий
API задач	
http://127.0.0.1:8000/api/tasks/
REST API для задач парсинга
Веб-интерфейс вакансий	
http://127.0.0.1:8000/vacancies/
Просмотр списка вакансий
📋 Как начать работу

1. Создание задачи парсинга

Перейдите в админку:
http://127.0.0.1:8000/admin/
В разделе Parser App → Parse Tasks нажмите «Добавить задачу»
Укажите параметры:
Заголовок: например, «Python вакансии»
Источник: HeadHunter
Запрос: «Python разработчик»
Регион: Москва
Сохраните
2. Запуск парсинга

Через админку: нажмите кнопку «Запустить парсинг» у нужной задачи
Или через командную строку:
bash

python manage.py runparser --all
3. Просмотр результатов

В админке: Parser App → Vacancies
Через API: отправьте GET-запрос на
http://127.0.0.1:8000/api/vacancies/
В браузере: откройте
http://127.0.0.1:8000/vacancies/
🔧 Основные команды

bash

# Создание и применение миграций
python manage.py makemigrations parser_app
python manage.py migrate

# Запуск парсера
python manage.py runparser --all          # все задачи
python manage.py runparser --task-id 1    # конкретная задача

# Тестирование
python manage.py test parser_app
🗂 Структура проекта


django-parser-mvp/
├── config/                  # настройки Django
├── parser_app/              # главное приложение
│   ├── models.py            # модели вакансий и задач
│   ├── admin.py             # панель администратора
│   ├── services/            # логика парсинга
│   └── templates/           # HTML шаблоны
├── manage.py
└── requirements.txt         # зависимости
🛠 Технологии

Backend: Django 6.0 + Django REST Framework
Парсинг: requests + HeadHunter API
База данных: SQLite
Фронтенд: Django Templates + Bootstrap
📞 API фильтрации

Примеры запросов для фильтрации вакансий:

/api/vacancies/?min_salary=100000
/api/vacancies/?area=Москва
/api/vacancies/?skills=Python,Django
/api/vacancies/?company=Яндекс
