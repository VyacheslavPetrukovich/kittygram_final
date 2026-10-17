# Kittygram

Сервис для публикации фотографий котов и их достижений.

- Kittygram: https://kittygram.prohomework.ru/
- Taski: https://taski.prohomework.ru/

## Стек

Python, Django, Django REST Framework, PostgreSQL, React,
Gunicorn, Nginx, Docker Compose, GitHub Actions.

Оба проекта размещены на одном VPS FirstByte.
Внешний Nginx обеспечивает HTTPS и маршрутизацию по доменам.

## Локальный запуск

Создайте `.env` по образцу `.env.example`, задайте собственные
SECRET_KEY и пароль PostgreSQL. Из корня проекта выполните:

```bash
docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
```

Приложение доступно на http://localhost:9000/.

## CI/CD

Push в main запускает проверку стиля и тесты, сборку и публикацию
трёх образов в Docker Hub, обновление контейнеров на VPS,
миграции, сбор статики и Telegram-уведомление.

Секреты автоматизации хранятся в GitHub Actions Secrets.
Данные PostgreSQL и фотографии сохраняются в Docker volumes.