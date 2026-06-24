# SecurityMisconfig

## Описание
SECURE_SSL_REDIRECT=False, HSTS не настроен.

## Запуск
```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 8053
```
Откройте http://127.0.0.1:8053/

Порт: 8053
Тема: Ошибки в security settings
