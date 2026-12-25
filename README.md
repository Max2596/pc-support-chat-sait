# КРЕМНИЙ · Чат-бот поддержки магазина комплектующих для ПК

Fullstack-приложение: **FastAPI (Python)** + **ванильный JavaScript (ES-модули)**.
Пользователь регистрируется, пишет в чат и получает ответы бота «Чип» —
консультанта по доставке, оплате, гарантии, подбору и совместимости железа.

## Возможности

1 Регистрация и вход: bcrypt-хэши паролей + JWT-токены
2 Чат с ботом: ключевые слова/шаблоны + ответ по умолчанию, обе реплики сохраняются в БД
3 Несколько сессий на пользователя, история, проверка владельца (403/404)
4 REST **и** WebSocket `/ws/chat` (JSON, проверка JWT при подключении)
5 SQLAlchemy 2 (async) + Alembic-миграции (БД создаётся миграциями, в т.ч. автоматически при старте)
6 Pydantic-валидация (пустые строки, длины, UUID), единые обработчики ошибок
7 Логирование запросов и ошибок: консоль + `backend/logs/app.log`
8 7 автотестов на временной SQLite-базе (pytest + httpx)
9 Фронтенд: CSS-переменные, псевдоклассы/псевдоэлементы, адаптив, Enter-отправка,
  индикатор «бот печатает» с блокировкой ввода, очистка чата с возможностью вернуть диалог,
  звуки с кнопкой mute, тосты, localStorage

## Стек

Backend: FastAPI, SQLAlchemy 2 (aiosqlite), Alembic, Pydantic v2, PyJWT, bcrypt.
Frontend: HTML5, CSS3, JavaScript ES-модули (без сборки и зависимостей).

## Структура

```
backend/   app/{core,db,schemas,api,services}, alembic/, tests/
frontend/  index.html, css/style.css, js/{config,storage,api,sound,ui,auth,chat,main}.js
```

## Установка и запуск

Требуется **Python 3.10+** (рекомендуется 3.11/3.12).

```bash
cd backend

# 1. Виртуальное окружение
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# 2. Зависимости
pip install -r requirements.txt

# 3. Настройки (необязательно, но желательно)
# Скопируй .env.example в .env и поменяй JWT_SECRET:
python -c "import secrets; print(secrets.token_hex(32))"

# 4. Миграции (создадут backend/chat.db).
#    При AUTO_MIGRATE=true выполняются и автоматически при старте сервера.
alembic upgrade head

# 5. Запуск
uvicorn app.main:app --reload
```

Открой:

| URL | Что это |
|---|---|
| http://127.0.0.1:8000/ | Сайт (фронтенд раздаётся самим FastAPI) |
| http://127.0.0.1:8000/docs | Swagger UI — интерактивная документация |
| http://127.0.0.1:8000/redoc | ReDoc |
| http://127.0.0.1:8000/health | Проверка живости |

> Фронтенд можно также открыть через VS Code **Live Server** (порт 5500) —
> CORS настроен, `js/config.js` сам направит запросы на `127.0.0.1:8000`.
> Просто двойным кликом (`file://`).



## Тесты

```bash
cd backend
python -m pytest -v
```

Каждый тест получает собственную временную SQLite-базу (фикстуры в `tests/conftest.py`).

## API

| Метод | Путь | Описание | Auth |
|---|---|---|---|
| POST | `/auth/register` | Регистрация → JWT | — |
| POST | `/auth/login` | Вход → JWT | — |
| GET | `/auth/me` | Текущий пользователь | Bearer |
| POST | `/chat/session` | Новая сессия (+приветствие бота) | Bearer |
| GET | `/chat/sessions` | Список моих сессий | Bearer |
| POST | `/chat/message` | Сообщение → ответ бота (обе в БД) | Bearer |
| GET | `/chat/history/{session_id}` | История (только владелец) | Bearer |
| WS | `/ws/chat?token=…&session_id=…` | Двусторонний JSON-чат | JWT в query |

Ошибки: `401` нет/невалидный токен · `403` чужая сессия · `404` сессии нет ·
`409` имя занято · `422` пустой текст / некорректный UUID / длины строк.

### Примеры (curl)

```bash
# Регистрация
curl -X POST http://127.0.0.1:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"neo_2077","password":"secret123"}'

# Вход
curl -X POST http://127.0.0.1:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"neo_2077","password":"secret123"}'
# → скопируй access_token

TOKEN="вставь_токен"

# Новая сессия
curl -X POST http://127.0.0.1:8000/chat/session \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{}'
# → скопируй session.id

SID="вставь_uuid_сессии"

# Сообщение
curl -X POST http://127.0.0.1:8000/chat/message \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d "{\"session_id\":\"$SID\",\"text\":\"Какая у вас гарантия?\"}"

# История
curl http://127.0.0.1:8000/chat/history/$SID -H "Authorization: Bearer $TOKEN"
```

### WebSocket (консоль браузера на сайте)

```js
const token = JSON.parse(localStorage.getItem("kremniy.token"));
const sid = JSON.parse(localStorage.getItem("kremniy.session"));
const ws = new WebSocket(`ws://127.0.0.1:8000/ws/chat?token=${token}&session_id=${sid}`);
ws.onmessage = (e) => console.log(JSON.parse(e.data)); // ready → typing → reply
ws.onopen = () => ws.send(JSON.stringify({ text: "Сколько стоит доставка?" }));
```

## Что понимает бот

доставка · оплата/рассрочка · гарантия · возврат · статус заказа · видеокарты ·
процессоры · память · SSD/HDD · блоки питания · материнские платы · совместимость ·
сборка ПК под бюджет · цены/скидки · адрес/график · оператор · привет/спасибо/пока.
Без совпадений — вежливый ответ по умолчанию с подсказками.

## PostgreSQL (необязательно)

```bash
pip install asyncpg
# в backend/.env:
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/kremniy
alembic upgrade head
```

## Безопасность

- Пароли: SHA-256 → bcrypt (соль на каждый пароль)
- JWT HS256 с истечением срока; в проде обязательно смени `JWT_SECRET` и используй HTTPS
- Доступ к истории — только владельцу сессии