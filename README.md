# AI Trainer

Day 32: AI-тренер внутри сервиса.

## Слои

- `apps/api` — Fastify, SQLite/JSON-хранилище, tools, RAG и DeepSeek agent;
- `apps/web` — React + Vite;
- `apps/mobile` — Expo React Native;
- `packages/contracts` — Zod-схемы;
- `packages/api-client` — общий типизированный клиент;
- `infra` — Docker Compose, Caddy, bootstrap VPS.

## Что умеет помощник

Read-инструменты:
- `search_exercises`
- `filter_exercises`
- `count_exercises`
- `list_workouts`
- `search_knowledge` (RAG)

Изменяющие инструменты:
- `create_workout`
- `update_workout`
- `add_exercise_to_workout`

Они выполняются только после `POST /api/agent/confirm` с `approve: true`.

## Запуск

```powershell
npm install
npm run dev:api
npm run dev:web
```

API: `http://127.0.0.1:8787`  
Web: `http://127.0.0.1:5173`

Для мобильного приложения:

```powershell
$env:EXPO_PUBLIC_API_URL="http://10.0.2.2:8787"
npm run dev:mobile
```

## Переменные

- `DEEPSEEK_API_KEY` или `api_key.txt`;
- `DEEPSEEK_MODEL=deepseek-chat`;
- `PORT=8787`;
- `DATA_FILE=/data/trainer.json`.

## RAG

`minisearch` индексирует методические материалы и описания упражнений.
Перед вызовом модели релевантные фрагменты добавляются в system prompt.
