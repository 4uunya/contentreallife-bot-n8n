# ContentRealLife Bot — n8n workflow

Telegram-бот на n8n: генерация контент-идей через LLM (Groq), подписка Pro через Telegram Stars, админ-панель.

## Стек
- n8n (Code nodes + HTTP Request nodes, без лишних коннекторов)
- Supabase — хранение юзеров, идей, платежей
- Groq (LLM) — генерация идей
- Telegram Bot API — приём сообщений, инвойсы Stars

## Функционал
- Генерация идей по нише/теме пользователя
- Лимит 3 бесплатных запроса в день, сброс по дате
- Оплата Pro через Telegram Stars (invoice → pre_checkout → успешный платёж → активация)
- Админ-команды: `/admin`, `/stats`, `/give_pro`, `/find`, `/broadcast`

## Перед импортом в n8n
Workflow не хранит секретов — все ключи берутся из **Global Variables** n8n:

| Переменная | Назначение |
|---|---|
| `SUPABASE_URL` | URL проекта Supabase |
| `SUPABASE_KEY` | service role key Supabase |
| `TG_BOT_TOKEN` | токен Telegram-бота |

Также нужно:
1. Заменить `YOUR_TELEGRAM_ID` в коде ноды **Router** (`ADMIN_IDS`) на свой Telegram ID.
2. Привязать своё credential в ноде **Telegram Trigger** (сейчас там плейсхолдер `REPLACE_WITH_TELEGRAM_CRED_ID`).

## Импорт
n8n → Workflows → Import from File → `contentreallife-bot-v2.json`
