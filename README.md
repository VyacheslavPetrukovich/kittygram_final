# Kittygram — развёртывание сервиса фотографий котов

Kittygram позволяет зарегистрироваться, создать карточку кота и добавить фотографию, окрас, год рождения и достижения. В этом учебном проекте Яндекс Практикума API на Django и интерфейс на React были частью стартового кода. Моя задача состояла в том, чтобы собрать приложение в контейнеры, настроить его развёртывание на VPS и сохранить данные пользователей между обновлениями.

## Мой вклад — контейнеризация и деплой

Я, Вячеслав Петрукович, настроил путь от коммита в `main` до обновления приложения на сервере.

- Подготовил Dockerfile бэкенда с Gunicorn и настроил запуск Django, PostgreSQL, React и Nginx через Docker Compose. Бэкенд запускается после проверки готовности PostgreSQL.
- Настроил параметры Django и подключения к базе через переменные окружения. Вынес базу, загруженные фотографии и статику в отдельные тома Docker. Nginx отдаёт интерфейс и файлы, а запросы к API и админке передаёт бэкенду.
- Настроил GitHub Actions для запуска тестов и сборки трёх образов с публикацией в Docker Hub. Отдельный Compose-файл для VPS описывает запуск из готовых образов.
- Добавил обновление контейнеров на VPS по SSH, выполнение миграций и сбор статики. После успешного деплоя workflow отправляет уведомление в Telegram.

[Dockerfile бэкенда](backend/Dockerfile) · [Локальный Compose](docker-compose.yml) · [Конфигурация Nginx](nginx/nginx.conf) · [Workflow](.github/workflows/main.yml) · [Compose для VPS](docker-compose.production.yml)

## Стек

| Компонент | Технологии |
| --- | --- |
| API и интерфейс | Python 3.12, Django 5.1, Django REST Framework, React 17 |
| Хранение данных | PostgreSQL 13, тома Docker |
| Запуск и маршрутизация | Docker Compose, Gunicorn, Nginx |
| Доставка на сервер | GitHub Actions, Docker Hub, SSH |

## Локальный запуск

Понадобятся Git, работающий Docker с плагином Compose и свободный порт 9000. На Windows запустите Docker Desktop в режиме Linux-контейнеров. Python, Node.js и PostgreSQL входят в образы контейнеров.

```sh
git clone https://github.com/VyacheslavPetrukovich/kittygram_final.git
cd kittygram_final
```

Скопируйте `.env.example` в `.env`. В PowerShell используйте `Copy-Item .env.example .env`, в Linux или macOS — `cp .env.example .env`. В копии задайте собственные значения `POSTGRES_PASSWORD` и `SECRET_KEY`. Для запуска по адресу `localhost` остальные настройки можно взять из примера.

Выполните из корня проекта:

```sh
docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
docker compose ps -a
```

Контейнер `frontend` копирует сборку React в общий том и штатно завершается с кодом 0. Приложение обслуживают `gateway`, `backend` и `db`.

Если после изменения `POSTGRES_PASSWORD` возникает ошибка аутентификации, проверьте пароль, с которым был создан том `pg_data`. Изменение `.env` задаёт пароль для новой базы. Для существующей базы используйте текущий пароль роли PostgreSQL.

## Как попробовать

1. Откройте [локальный Kittygram](http://localhost:9000/), зарегистрируйтесь и войдите в аккаунт.
2. Создайте карточку кота с именем, окрасом, годом рождения и фотографией. После сохранения карточка появится в списке.
3. Выполните `docker compose down`, а затем `docker compose up -d`. Снова откройте карточку, чтобы убедиться, что запись и фотография сохранились.

Для проверки маршрутизации откройте [`/api/cats/`](http://localhost:9000/api/cats/). Без токена API вернёт HTTP 401. Получить токен можно через `POST /api/token/login/` с полями `username` и `password`. Для запроса списка передайте `Authorization: Token <токен>`.

## Тесты

В запущенном локальном проекте выполните:

```sh
docker compose exec backend python manage.py test cats
docker compose run --rm --no-deps -e CI=true frontend npm test -- --watchAll=false --runInBand
```

Первая команда проверяет Django API, вторая — загрузку стартового экрана React. Проверки из каталога `tests/` относятся к учебной сдаче и включают запросы к развёрнутым сайтам и Docker Hub.

[Лицензия MIT](LICENSE)
