## Понимание архитектуры MVC (MTV)

![MCV Architecture](https://camo.githubusercontent.com/d2c29818fbdb3d458e7f0a3751134a285507f7774641d5de7265c00635d8612f/68747470733a2f2f692e696d6775722e636f6d2f76436f664557592e706e67)

## Создание проекта и приложения

### Создание виртуального окружения, установка django

Создадим папку с проектом, создадим [виртуальное окружение](https://python-scripts.com/virtualenv)

```bash
$ mkdir project
$ cd project
$ python -m venv venv
```

Активируем виртуальное окружение и установим пакет [django](https://www.djangoproject.com)

```bash
$ venv\Script\Acivate.ps
$ pip install django
```

### Создание проекта 

После установки django 

```bash
$ django-admin createproject site
```
