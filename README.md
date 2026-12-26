![Leo](leo.svg)

Разрабатываю веб-приложения и Telegram-ботов. Пишу API и фоновые задачи на Python, проектирую базы данных в PostgreSQL и собираю интерфейсы на React и TypeScript.

## [SpaceHub](https://github.com/101lLEOl101/SpaceHub) · управление коворкингами

В SpaceHub один абонемент может действовать в нескольких филиалах. На входе резидент показывает QR-код или прикладывает карту RFID. Время каждого визита списывается с общего баланса. Остаток часов виден в личном кабинете и в Telegram-боте.

Для администраторов я сделал сверку пропусков. Если QR-код отключили на входе, а в SpaceHub он всё ещё активен, администратор видит расхождение и выбирает, какую запись обновить.

[Как работает сверка](https://github.com/101lLEOl101/SpaceHub#зачем-сверять-пропуска) · [Запуск демо](https://github.com/101lLEOl101/SpaceHub#запуск-демо) · [Кабинет резидента](https://github.com/101lLEOl101/SpaceHub#личный-кабинет)

## Стек

- **Бэкенд** — Python, Django, Django REST Framework, PostgreSQL
- **Фоновые задачи и боты** — Celery, Redis, aiogram
- **Фронтенд** — TypeScript, React, Vite
- **Запуск и тестирование** — Docker Compose, unittest, Vitest, GitHub Actions

## Ранние работы

- [StudyBot](https://github.com/101lLEOl101/StudyBot) — преподаватель создаёт тесты в веб-панели, студенты проходят их в Telegram.
- [GoodChat](https://github.com/101lLEOl101/Goodchat) — социальная сеть с лентой постов, личными и групповыми чатами на Vue и Django.
