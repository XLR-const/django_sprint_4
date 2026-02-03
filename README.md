# Блогикум часть 3
## Мануал по установке
### Установка (Windows):

#### 1. Подготовка окружения (Python 3.13.1):
Разверните виртуальное окружение и установите зависимости (Django 4.2.10 если что подтянется автоматически из requirements.txt):

```
python -m venv venv
source venv/Scripts/activate  # Для Windows: venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

#### 2. Запуск (Django 4.2.10):
Перейдите в папку blogicum, подготовьте базу и запустите сервер:

```
cd blogicum
python manage.py migrate
python manage.py loaddata db.json
python manage.py runserver
```
