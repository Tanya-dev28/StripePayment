# Stripe Checkout на Django

Тестовый проект интеграции Stripe Checkout. Django создаёт сессию оплаты для отдельного товара или заказа с несколькими позициями. Товары и заказы можно создать через Django Admin.

## Локальный запуск

Нужны Python 3.12 или новее, PostgreSQL и ключи тестового режима Stripe.

```bash
git clone https://github.com/Tanya-dev28/StripePayment.git
cd StripePayment
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

В PowerShell используйте `Copy-Item .env.example .env` и запускайте команды Python через `./.venv/Scripts/python.exe`.

В `.env` задайте `STRIPE_SECRET_KEY` для тестового секретного ключа Stripe, `PUBLISHABLE_KEY` для тестового публикуемого ключа и `SECRET_KEY_DJANGO` для Django. Укажите параметры своей базы PostgreSQL через `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` и `DB_PORT`.

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Откройте `http://127.0.0.1:8000/admin/`, добавьте товар и перейдите на `/item/<id>/`. Для тестовой оплаты используйте карту `4242 4242 4242 4242`, будущую дату окончания и любой трёхзначный CVC.

## Запуск через Docker Compose

Заполните `.env` тестовыми ключами. В репозитории файл сборки назван `dockerfile`. На файловых системах с учётом регистра создайте локальную копию `Dockerfile` перед запуском.

```bash
cp dockerfile Dockerfile
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

## Маршруты

| Метод и путь | Назначение |
| --- | --- |
| `GET /item/<id>/` | Страница товара с кнопкой оплаты |
| `GET /buy/<id>/` | Создание Checkout Session для товара и возврат `session_id` |
| `GET /order/<order_id>/` | Создание Checkout Session для заказа и возврат `session_id` |
| `GET /success/` и `GET /cancel/` | Страницы возврата из Checkout |
| `/admin/` | Управление товарами и заказами |


## Сценарий оплаты

```mermaid
sequenceDiagram
    participant B as Браузер
    participant D as Django
    participant S as Stripe
    B->>D: Запрос на оплату товара или заказа
    D->>S: Создание Stripe Checkout Session
    S-->>D: Идентификатор сессии
    D-->>B: Идентификатор сессии
    B->>S: Переход на страницу Stripe Checkout
    S-->>B: Возврат на /success/ или /cancel/
```
