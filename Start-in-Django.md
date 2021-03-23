# Быстрый старт в Django

Здесь приводится краткая инструкция по созданию простейшего приложения для управления задачами на Django

## Понимание архитектуры MVC (MTV)

Model-View-Controller — схема разделения данных приложения, пользовательского интерфейса и управляющей логики на три отдельных компонента: модель, представление и контроллер — таким образом, что модификация каждого компонента может осуществляться независимо[*](https://ru.wikipedia.org/wiki/Model-View-Controller).

* Модель (Model) предоставляет данные и реагирует на команды контроллера, изменяя своё состояние.
* Представление (View/Template) отвечает за отображение данных модели пользователю, реагируя на изменения модели.
* Контроллер (Controller/View) интерпретирует действия пользователя, оповещая модель о необходимости изменений.

![MCV Architecture](https://camo.githubusercontent.com/d2c29818fbdb3d458e7f0a3751134a285507f7774641d5de7265c00635d8612f/68747470733a2f2f692e696d6775722e636f6d2f76436f664557592e706e67)

## Создание проекта и приложения

### Создание виртуального окружения, установка django

Начнем с создания папки проекта и инициализации git репозитория.

```bash
$ mkdir project
$ cd project
$ git init 
```

Создадим ветку dev и перейдем на нее

```bash
$ git checkout -b dev
```

Теперь создадим [виртуальное окружение](https://python-scripts.com/virtualenv)

```bash
$ python -m venv venv
```

Добавляем папку venv, временные файлы и другие папки в список исключений для git:

```bash
$ echo venv > .gitignore
$ echo .idea >> .gitignore
$ echo *.pyc >> .gitignore
$ echo __pycache__ >> .gitignore
$ echo .vscode >> .gitignore
$ echo .history >> .gitignore
```

Активируем виртуальное окружение и установим пакет [django](https://www.djangoproject.com)

```bash
$ venv\Scripts\activate
$ pip install django
```

Хорошей практикой является наличие файла requirements.txt, в котором представлены все внешние зависимости проекта.

Для создания данного файла воспольуемся pip:

```bash
$ pip freeze > requirements.txt
```

Зафиксируем все изменения в git (в дальнейшем этот шаг не будет упоминаться)

```bash
$ git add .
$ git commit -m "Init project" 
``` 

### Создание проекта 

После установки django в окружении появляется команда django-admin, которая используется для

```bash
$ django-admin startproject todolist .
```

Другие [команды](https://docs.djangoproject.com/en/3.1/ref/django-admin/) django-admin:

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

В проекте `todolist` находятся следующие файлы:

|Файл  |Описание|
|------|------|
|manage.py|Приложение для управления жизеннным циклом проекта|
|todolist/settings.py|Настройки|
|todolist/urls.py|Глобальные маршруты|
|todolist/wsgi.py|Необходим для деплоя проекта на веб сервер|
|todolist/\_\_init__.py|Пустой файл указывающий на то, что эта папка является пакетом|

В файл `settings.py` нужно добавить наше приложение:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'webapp' # добавить эту строчку
]
```

В созданном приложении `webapp` есть следующие файлы:

|Файл|Описание|
|------|------|
|webapp/models.py|Модели|
|webapp/views.py|Представления|
|webapp/urls.py|Маршруты для приложения (создается отдельно)|
|webapp/tests.py|Тесты|
|webapp/apps.py|Само приложение|
|webapp/admin.py|Админка|
|webapp/\_\_init__.py|Пустой файл указывающий на то, что эта папка является пакетом|

## Создание суперпользователя

Перед запуском тестового сервера выполним миграцию и создадим суперепользователя:

```bash
$ python manage.py migrate
```

В результате выполения этой команды появится база данных в виде файла `db.sqlite3` формата `sqlite`

Создаем суперпользователя:

```bash
$ python manage.py createsuperuser
```

После выполнения этой команды необходимо будет ответить на ряд вопросов:

```bash
Username (leave blank to use 'max'): admin
Email address: admin@mail.com
Password:
Password (again):
Superuser created successfully.
```

## Запуск тестового сервера

Теперь можно запустить тестовый сервер для проверки работоспособности приложения:

```bash
$ python manage.py runsever
```

## Админка

После запуска приложения можно открыть барузер по адресу [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
и убедиться в корректности работы приложения

Админ панель сайта доступна по адресу: [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
В ней возможно управлять группами и пользователями

## Представления (View)

В самом простом случае [представление - это функция](https://djbook.ru/rel3.0/topics/http/views.html), которая принимает в качестве параметра Web Request и возвращает Web Response.

Добавть функцию в файл `webapp/views.py`:

```python
from django.http import HttpResponse

def hello(request):
    html = "<html><body>Hello Python World!</body></html>"
    return HttpResponse(html)
```

## Маршруты

Но прежде, чем этот метод отработает, его необходимо зарегестрировать (привязать к определенному url) urls.py:

```python
from webapp import views # добавить эту строчку

urlpatterns = [
    path("hello/", views.hello), # добавить эту строчку
    path('admin/', admin.site.urls),
]
```

Теперь можно зайти на страницу по адресу [http://127.0.0.1:8000/hello/](http://127.0.0.1:8000/hello/) и убедиться, что на ней крсуется надпись `Hello Python World!`

## Шаблоны

В действительности писать HTML в python не удобно, поэтому вместо этого мы вынесем весь HTML во внешний файл, который называется шаблоном.

Создадим папку templates в корне нашего проекта:

```bash
$ mkdir templates
```

Теперь необходимо, что бы эта папка стала известа для django, для чего зарегестрируем в файле `settings.py`

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [os.path.join(BASE_DIR, 'templates')], # необходимо изменить эту строчку
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

В папку templates добавим файл index.html, после чего создадим еще одно представление:

```python
def home(request):
    return render(request, 'index.html')
```

а также добавим путь к нему в файле `urls.py`:

```python
urlpatterns = [
    path("", views.home), # новая строка
    path("hello/", views.hello),
    path('admin/', admin.site.urls),
]
```

Теперь на главной странице [http://127.0.0.1:8000/](http://127.0.0.1:8000/) будет отображаться содержимое шаблона `index.html`

## Модели

Django поставляется со встроенной [ORM](https://ru.wikipedia.org/wiki/ORM) так, как это избавляет программиста от написания вручную SQL запросов.

Вместо SQL будем создавать классы моделей (на основе которых будут созданы соответсвующие таблицы)

Модели описываем в модуле `models.py` нашего приложения.

Опишим первую модель, которую назовем `Task`:

```python
from django.db import models


class Task(models.Model):
    title = models.CharField(max_length=100, null=False)
    description = models.TextField()
    choices = (('H', 'HIGH'), ('M', 'MEDIUM'), ('L', 'LOW'))
    priority = models.CharField(max_length=1, choices=choices)
    created = models.DateTimeField(auto_now_add=True)
    updated = models.DateTimeField(auto_now=True)
```

После добавления модели мы должны внести изменения в базу данных. 

Вначале создадим миграцию:

```bash
$ python manager.py makemigrations
```

Вывод будет таким:

```bash
Migrations for 'webapp':
  webapp\migrations\0001_initial.py
    - Create model Task
```

Таким образом в папке `webapp\migations` появился файл миграции `0001_initial.py` со следующим содержимым:

```python
from django.db import migrations, models


class Migration(migrations.Migration):

    initial = True

    dependencies = [
    ]

    operations = [
        migrations.CreateModel(
            name='Task',
            fields=[
                ('id', models.AutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('title', models.CharField(max_length=100)),
                ('description', models.TextField()),
                ('priority', models.CharField(choices=[('H', 'HIGH'), ('M', 'MEDIUM'), ('L', 'LOW')], max_length=1)),
                ('created', models.DateTimeField(auto_now_add=True)),
                ('updated', models.DateTimeField(auto_now=True)),
            ],
        ),
    ]
```

Прежде, чем применять миграцию посмотрим, какой SQL запрос будет выполнен в базе данных:

```bash
$ python .\manage.py sqlmigrate webapp 0001
```

Вывод (отформатированный):

```bash
BEGIN;
--
-- Create model Task
--
CREATE TABLE "webapp_task" 
(
   "id" integer NOT NULL PRIMARY KEY AUTOINCREMENT, 
   "title" varchar(100) NOT NULL, 
   "description" text NOT NULL, 
   "priority" varchar(1) NOT NULL, 
   "created" datetime NOT NULL, 
   "updated" datetime NOT NULL
);
COMMIT;
```

Теперь можем смело применять миграцию:

```bash
$ python manage.py migrate webapp 0001
```

## Добавляем модель в админ панель

Для возможности работы с созданной моделью в админ панели, [зарегестрируем](https://docs.djangoproject.com/en/3.1/ref/contrib/admin/) ее в модуле `admin.py`:

```python
from django.contrib import admin
from .models import Task


class TaskAdmin(admin.ModelAdmin):
    list_display = ('title', 'created', 'priority')
    list_filter = ('priority', )
    date_hierarchy = 'created'
    pass


admin.site.register(Task, TaskAdmin)
```

Теперь при открытии админ панели по адресу [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/) кроме групп и пользователей появляется новая сущьность `Tasks`.

## Один ко Многим

Отношение один ко многим реализуется путем добавления аттрибута типа [ForeignKey()](https://docs.djangoproject.com/en/3.1/ref/models/fields/#django.db.models.ForeignKey)

Добавим отношение между Task и User. Таким образом задача будет ассоциирована с пользователем:

```python
from django.contrib.auth.models import User
from django.db import models


class Task(models.Model):
    title = models.CharField(max_length=100, null=False)
    description = models.TextField()
    choices = (('H', 'HIGH'), ('M', 'MEDIUM'), ('L', 'LOW'))
    priority = models.CharField(max_length=1, choices=choices)
    created = models.DateTimeField(auto_now_add=True)
    updated = models.DateTimeField(auto_now=True)
    user = models.ForeignKey(User, on_delete=models.CASCADE, default=None, null=True) # новый код

    def __str__(self):
        return f'{self.title}'
```

После изменений модели обязательно необходимо применить миграцию

## Многие ко Многим

Для добавления отношения многие ко многим используем аттрибут типа [ManyToManyField()](https://docs.djangoproject.com/en/3.1/ref/models/fields/#django.db.models.ForeignKey)

Реализуем следующую логику: для каждой задачи могут быть заданы несколько тегов, в то же время несколько тегов могут относиться к одной задаче.

Вносим изменения в модуль `models.py` и не забываем про миграции и про модуль `admin.py`

```python
from django.contrib.auth.models import User
from django.db import models


class Task(models.Model):
    title = models.CharField(max_length=100, null=False)
    description = models.TextField()
    choices = (('H', 'HIGH'), ('M', 'MEDIUM'), ('L', 'LOW'))
    priority = models.CharField(max_length=1, choices=choices)
    created = models.DateTimeField(auto_now_add=True)
    updated = models.DateTimeField(auto_now=True)
    user = models.ForeignKey(User, on_delete=models.CASCADE, default=None, null=True)
    tasks = models.ManyToManyField('Tag') # отношение многие ко многим

    def __str__(self):
        return f'{self.title}'


class Tag(models.Model):
    name = models.CharField(max_length=100, unique=True, null=False, blank=False)

    def __str__(self):
        return f'{self.name}'
```

