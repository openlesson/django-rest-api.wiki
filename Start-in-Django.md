## Понимание архитектуры MVC (MTV)

![MCV Architecture](https://camo.githubusercontent.com/d2c29818fbdb3d458e7f0a3751134a285507f7774641d5de7265c00635d8612f/68747470733a2f2f692e696d6775722e636f6d2f76436f664557592e706e67)

## Создание проекта и приложения

### Создание виртуального окружения, установка django

Начнем с создания папки проекта и инициализации git репозитория.

```bash
$ mkdir project
$ cd project
$ git init 
```

Теперь создадим [виртуальное окружение](https://python-scripts.com/virtualenv)

```bash
$ python -m venv venv
```

Добавляем папку venv в список исключений для git:

```bash
$ echo venv > .gitignore
```

Активируем виртуальное окружение и установим пакет [django](https://www.djangoproject.com)

```bash
$ venv\Scripts\activate
$ pip install django
```

### Создание проекта 

После установки django в окружении появляется команда django-admin, которая используется для

```bash
$ django-admin startproject todolist .
```

Другие команды django-admin:

|Команда|Описание|
|---------------|-------------------------|
|startproject   |Создать проект           |
|startapp       |Создать приложение       |
|runserver      |Запустить тестовый сервер|
|createsuperuser|Создать суперпользователя|
|makemigrations |Подготовить миграцию     |
|showmigrations |Показать подгтоволенные миграции      |
|sqlmigrate     |Отобразить sql запросы выполняемые для миграции|
|migrate        |Выполнить миграцию       |
|shell          |Запустить интерпетатор python|

## Создание приложения

В рамках проекта может быть несколько приложений

Создадим первое приложение в нашем проекте при помощи manage.py:

```bash
$ python manage.py startapp webapp
```

## Структура проекта и приложения

В проекте находятся следующие файлы:

|Файл  |Описание|
|------|------|
|manage.py|Приложение для управления жизеннным циклом проекта|
|todolist/settings.py|Настройки|
|todolist/urls.py|Глобальные маршруты|
|todolist/wsgi.py||
|todolist/\_\_init__.py||
