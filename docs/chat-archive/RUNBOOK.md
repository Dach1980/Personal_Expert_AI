# Запуск и план Project Expert AI

Актуальность исходников: checkout `Personal_Expert_AI`, полученный 3 декабря 2026 года; перед запуском сверяйте команды с актуальным README и соответствующими репозиториями.

## Что именно называется интерфейсом

В проекте есть два разных UI потока:

1. **Personal_Expert_AI_Web** — React/TypeScript/Vite, отдельный публичный репозиторий. Production сборка публикуется на GitHub Pages; Pages обслуживает только статические файлы. Локальный dev server запускается в каталоге клона Web:

   ```bash
   npm ci
   npm run dev
   ```

   Точные scripts и нужную версию Node проверяйте в `package.json` самого `Personal_Expert_AI_Web`. Браузерный UI не подключается напрямую к PostgreSQL, хранилищу документов или локальной LLM.

2. **Bionic fork** (`bionic-personal-expert-ai`) — отдельный серверный UI/agent runtime и PEA Adapter. Он не запускается командой Vite и не заменяет PEA API. Для его локального запуска нужны отдельные инструкции Bionic/Stack; в текущем checkout PEA соответствующие runtime зависимости не включены.

## Personal Expert AI API (FastAPI)

Из корня клона `Personal_Expert_AI`:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux/WSL:
source .venv/bin/activate
python -m pip install -e "[database,processing,llm]"
```

Настройте `.env` на основе `.env.example`: секретный пароль PostgreSQL, `DATABASE_URL`, точные `OIDC_ISSUER`, `OIDC_AUDIENCE`, `OIDC_JWKS_URL`; для локальной модели — `LM_STUDIO_BASE_URL`, `LM_STUDIO_API_KEY`, `LM_STUDIO_MODEL`. Не публикуйте `.env`.

Запуск инфраструктуры и миграций (в локальной разработке):

```bash
docker compose up -d postgres
alembic upgrade head
```

Запуск API:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Health endpoint: `http://127.0.0.1:8000/health` (путь подтверждён `app/main.py`; OpenAPI обычно доступен на `/docs`). Проверяйте доступность в браузере или `curl`. Для окружения без Keycloak/валидного JWT защищённые маршруты не станут пригодны к работе только от факта запуска API.

Запуск worker обработки документов после конфигурации БД и tenant:

```bash
personal-expert-ai-worker --tenant-id <TENANT_UUID> --worker-id local-worker-01 --watch
```

В текущем репозитории PostgreSQL доступен через `docker-compose.yml`; compose не поднимает Keycloak, Web UI, Bionic, LLM или worker автоматически. Не оставляйте тестовый пароль из compose на общей или доступной из сети машине.

## Ollama на рабочем сервере: подтверждённая конфигурация из чата

В беседе **«Проверка документации(18)»** (Conversation ID `6abee726-3608-83eb-bfce-f7229d03934c`) пользователь указал доступный в локальной рабочей сети Ollama endpoint:

```text
http://192.168.10.220:11434
```

В этой беседе перечислены модели:

```text
qwen3.5:9b
qwen3-vl:8b
```

Также зафиксированы следующие настройки и архитектурные изменения:

- параметр `VKS_OLLAMA_NUM_CTX=8192` для контекста Ollama;
- Ollama использует native `POST /api/chat`, для multimodal Vision передаются `content` как строка и `images` отдельно;
- Vision должен идти через `OllamaProvider`, а LM Studio сохраняет свой transport `/v1/chat/completions`;
- доступность установленных моделей должна определяться автоматически через Model Registry, чтобы пользователь сам выбирал модель;
- в последующих сообщениях беседы показано, что тест endpoint `/api/tags` возвращал доступные модели, а затем были внесены Provider/Registry и UI изменения.

Это сведения, отражённые в переписке, а не новая проверка доступности сервера на текущий момент. Для проверки endpoint из Windows-компьютера, где запущен VKS Expert AI, в чате использовалась команда:

```powershell
Invoke-RestMethod http://192.168.10.220:11434/api/tags
```

Для проверки сети с backend-хоста можно выполнить:

```powershell
Test-NetConnection 192.168.10.220 -Port 11434
```

или на Linux/WSL:

```bash
curl http://192.168.10.220:11434/api/tags
```

В той же переписке отмечена ошибка при обработке страницы: HTTP 400 от `http://192.168.10.220:11434/v1/chat/completions` с сообщением о том, что Ollama ожидал `messages.content` строкой, но получил массив. Причина была в том, что multimodal Vision обходил provider и посылал OpenAI-формат напрямую. В дальнейшем обсуждение описывает исправление через native `/api/chat` и regression-тест. Это историческое состояние ошибки; считать её текущей можно только после актуального прогона.

Примечание: эти детали относятся к репозиторию **VKS_Expert_AI**, из которого вырос Project Expert AI. Текущий репозиторий `Personal_Expert_AI` использует документированный LM Studio adapter; не копируйте в него переменные `VKS_OLLAMA_NUM_CTX` и адрес VKS сервера без отдельной реализации/настройки. Полный разговор сохранён в `Personal-Expert-AI/chats/Проверка-документации-18.md`.

## Исторический запуск ConstructDrawingAI (не смешивать с PEA)

В выгрузке от 23 ноября для Windows-каталога `D:\Projects\ConstructDrawingAI` зафиксирован Uvicorn backend:

```powershell
cd D:\Projects\ConstructDrawingAI
uv run uvicorn backend.app:app --reload --host 127.0.0.1 --port 8000
```

Frontend запускался отдельно через Vite (выгрузка говорит, что он работал, но точную npm-команду в доступном фрагменте не удалось надёжно восстановить). Проверялись `http://127.0.0.1:8000/openapi.json` и `/docs`; в тот момент соединение сбрасывалось, поэтому успешная работа backend на этом этапе не была подтверждена. Это команды ConstructDrawingAI, они не подходят к FastAPI `app.main:app` из текущего PEA.

## Перспективы и ближайшая последовательность

Текущий PEA уже имеет прочную основу: tenant/project модель и RLS, защищённые API, versioned upload/storage, processing queue и worker, извлечение текста/фрагментов PDF/DOCX/XLSX/PPTX, lexical search по source fragments, локальный чат через LM Studio. Frontend и Bionic поддерживаются в отдельных репозиториях.

Главный продуктовый пробел: сквозной пользовательский путь ещё не закрыт. Веб-клиент, Keycloak, Bionic adapter, PEA API, обработка документа и локальная LLM требуют интеграционного runtime acceptance. Текущий чат не подмешивает retrieval-контекст; наличие lexical search endpoint не равно готовому RAG.

Рекомендуемый порядок:

1. Завершить и повторяемо проверить login → tenant/project → document upload → processing → просмотр fragments.
2. Подключить retrieval к диалогу через backend/agent adapter, с ACL до сборки контекста и citations к исходному immutable version/fragment.
3. Добавить оценочный набор инженерных документов и проверки качества extraction/retrieval, затем embeddings/vector retrieval и reranking.
4. Выполнить live end-to-end и security тесты (изоляция tenant/project, prompt injection, сбои модели/worker), затем включать инженерные проверки и отчёты.
5. Проверить vision/VLM для графических чертежей отдельно на размеченных реальных листах; не считать OCR текстовым доказательством объектов и связей схемы.
6. Ollama можно оценивать как альтернативный локальный backend, но после provider compatibility benchmark и с конкретной рабочей конфигурацией.

Перспектива хорошая как у модульной платформы для доказательной проверки проектной документации. Сильные стороны — локальная обработка, контроль доступа, provenance и разделение UI/backend. Риски/неопределённость — завершение runtime интеграции, качество русскоязычного извлечения и схем, RAG/embeddings пока не прошли сквозную оценку, а графическая инженерная интерпретация ещё требует отдельного vision этапа. Следующий достижимый результат — не «полностью автоматическая экспертиза», а надёжный вертикальный сценарий на одном документном кейсе с источниками, изоляцией и измеряемой точностью.
