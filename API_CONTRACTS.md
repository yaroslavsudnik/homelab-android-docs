# API_CONTRACTS.md — Единый реестр межплатформенных контрактов и API

## 1. Внешние контракты (провайдер — внешний self-hosted сервис, потребитель — `android`)

> **Общие правила для всех строк ниже:**
> - **TLS обязателен.** Только `https://`. Клиент **не** отправляет запрос на `http://`, на IP-литерал, на `localhost` / `*.local` — такой Base URL отсекается локальным валидатором (`HttpsUrlValidator`) и в UI уходит `Error.InvalidUrl` **без сетевого вызова**.
> - **Таймауты (из спеки, не менять):** `TEST_CONNECTION_TIMEOUT_CONNECT = 5000 мс`, `TEST_CONNECTION_TIMEOUT_READ = 10000 мс`, `TEST_CONNECTION_TIMEOUT_WRITE = 5000 мс`.
> - **Ретраи:** `MAX_RETRIES_CONNECTION = 3` (итого до 3 попыток) — **только** для `IOException` / `SocketTimeout` / `5xx`. Коды `4xx` детерминированы и **не** ретраятся.
> - **Readiness-профиль дашборда (отдельный `@Readiness` `OkHttpClient`/`Retrofit`):** таймауты `READINESS_CONNECT_TIMEOUT_MS = 3000`, `READINESS_READ_TIMEOUT_MS = 5000`, `READINESS_WRITE_TIMEOUT_MS = 3000`, `DASHBOARD_MAX_RETRIES = 1` (одна попытка), `4xx` не ретраятся. Профили **не пересекаются**: `TEST_CONNECTION_*` (5000/10000/5000) остаются как есть.
> - **Кэш:** результат успешной проверки валиден `CONNECTION_CHECK_CACHE_TTL = 300000 мс` (in-memory, per-service). Readiness-снапшот дашборда кэшируется отдельно на `DASHBOARD_CACHE_TTL_MS = 60000` мс.
> - **Секреты** (Bearer token, Basic-пароль) читаются из Tink-хранилища (`:core:datastore`) в момент вызова, никогда не логируются и не попадают в кэш.
> - **Сервисы независимы:** каждый проверяется и сохраняется отдельно; отсутствие настроек у второго сервиса не блокирует проверку первого.

| Эндпоинт / Контракт | Провайдер | Потребители | Request / Params | Response / Статусы |
| :--- | :--- | :--- | :--- | :--- |
| `GET {litellm_base_url}/v1/models` — **основной probe LiteLLM** | LiteLLM Proxy (внешний self-hosted, OpenAI-совместимый) | `android` (`:core:network` → `LiteLlmProbe`) | Path: `<base>/v1/models` (base нормализован без хвостового `/`). Headers: `Authorization: Bearer <api_key>`, `Accept: application/json`. Таймауты 5000/10000/5000 мс, до 3 попыток только на IO/5xx | `200` → `Success` (+ `data.size` как деталь «N моделей»); `401` → `Error.Unauthorized` (ключ неверен/отозван); `403` → `Error.Forbidden` (ключ валиден, нет прав); `404` → `Error.NotFound` (Base URL указывает не на LiteLLM или неверный префикс пути); `429` → `Error.RateLimited` (без ретрая, просим повторить позже); `5xx` → `Error.Server` (с ретраями); timeout → `Error.Timeout`; `IOException`/DNS/TLS → `Error.Network` |
| `GET {litellm_base_url}/health/readiness` — **readiness-probe дашборда** | LiteLLM Proxy (внешний self-hosted, OpenAI-совместимый) | `android` (`:core:network` → `LiteLlmHealthProbe`; потребитель — `:feature:dashboard`) | Path: `<base>/health/readiness` (base нормализован без хвостового `/`); **fallback только на `404`** → `<base>/health/liveliness` (`LiteLlmHealthProbe.LIVELINESS_PATH`), ровно одна дополнительная попытка, итого ≤ 2 HTTP-запроса за тик. Headers: **без `Authorization`** — секрет не читается вообще (гарантируется сигнатурой `probe(baseUrl)` без `ServiceCredentials`). Таймауты readiness-профиля 3000/5000/3000 мс, `DASHBOARD_MAX_RETRIES = 1` | `200` → `Ready` (сервис жив, тело игнорируется); `5xx`/`503` → `Degraded` (процесс отвечает, backend/БД недоступны) **без fallback**; `401/403` → `Failed(Unauthorized/Forbidden)` **без fallback** (аномалия ingress/proxy — ключ приложение не отправляет); `404` readiness → один запрос на `/health/liveliness`: `200` → `Ready`, `503` → `Degraded(503)`, `404`/прочее → `Failed(...)`; `429` → `Failed(RateLimited)`; timeout → `Failed(Timeout)`; `IOException`/DNS/TLS → `Failed(Network)`. Fallback-запрос **не ретраится** (`maxAttempts = 1` на каждый вызов). `latencyMs` при fallback — суммарное время обоих запросов. **API-ключ не проверяет:** дашборд рисует бейдж «ключ не проверен», пока `lastVerifiedAtEpochMs` (Test Connection) не свежее 300 с |
| `GET {adguard_base_url}/control/status` — **probe AdGuardHome** | AdGuardHome (внешний self-hosted, Control API v1) | `android` (`:core:network` → `AdGuardProbe`) | Path: `<base>/control/status`. Headers: `Authorization: Basic base64(<username>:<password>)`, `Accept: application/json`. Таймауты 5000/10000/5000 мс, до 3 попыток только на IO/5xx | `200` → `Success` (+ `version`, `protection_enabled` как деталь); `401` → `Error.Unauthorized` (неверные user/password); `403` → `Error.Forbidden` (клиент не в `allowed_clients` / read-only); `404` → `Error.NotFound` (Base URL не указывает на AdGuardHome); `5xx` → `Error.Server`; timeout → `Error.Timeout`; `IOException`/TLS → `Error.Network` |
| `GET {adguard_base_url}/control/status` — **readiness-probe дашборда** | AdGuardHome (Control API v1) | `android` (`:core:network` → `AdGuardStatusProbe`; потребитель — `:feature:dashboard`) | Path: `<base>/control/status`. Headers: `Authorization: Basic base64(<username>:<password>)` (пароль читается из Tink **в момент вызова**), `Accept: application/json`. Таймауты readiness-профиля 3000/5000/3000 мс, `DASHBOARD_MAX_RETRIES = 1` | `200` → `Ready` (+ `version`, `protection_enabled`); `401` → `Failed(Unauthorized)`; `403` → `Failed(Forbidden)`; `404` → `Failed(NotFound)`; `429` → `Failed(RateLimited)`; `5xx` → `Degraded`; timeout → `Failed(Timeout)`; `IOException`/TLS → `Failed(Network)` |
| `POST {litellm_base_url}/v1/chat/completions` — **стриминг чата (SSE)** | LiteLLM Proxy (внешний self-hosted, OpenAI-совместимый) | `android` (`:core:network` → `LiteLlmChatStreamClient`; потребитель — `:feature:chat`) | Path: `<base>/v1/chat/completions` (base нормализован без хвостового `/`). Headers: `Authorization: Bearer <api_key>` (ключ читается из `SecretStore` в момент вызова), `Accept: text/event-stream`, `Content-Type: application/json`, `Accept-Encoding: identity`, `Cache-Control: no-cache`. Тело: `{"model": "<id>", "messages": [{"role": "user\|assistant", "content": "…"}], "stream": true, "max_tokens": 1024, "temperature": 0.7}`. Все три поля (`stream`/`max_tokens`/`temperature`) сериализуются **явно** (`Json { encodeDefaults = true }`, §1.4.10): вырезание дефолтов превращает ответ в non-streaming JSON. Таймауты **SSE-профиля** `10000 / 60000 / 15000` мс (`@Sse`, третий `OkHttpClient`), реконнекты ≤ 2 только до первого токена | `200 text/event-stream` → поток чанков (§1.4) → `ChatStreamEvent.Completed`; ошибка **до** открытия стрима — обычный HTTP/JSON: `401` → `Failed(Unauthorized)`, `403` → `Failed(Forbidden)`, `404` → `Failed(NotFound)` (Base URL не LiteLLM), `429` → `Failed(RateLimited)`, `5xx` → `Failed(ServerError)`, timeout → `Failed(Timeout)`, `IOException`/DNS/TLS → `Failed(Network)`. Полная таблица — §1.5 |

### 1.1. Обоснование выбора основного probe LiteLLM (`/v1/models` вместо `/health`)
1. **Валидация ключа.** `/health` в LiteLLM — аутентифицированный model-health эндпоинт (реальные тестовые запросы к каждому деплойменту, тратит токены), а его публичные `/health/readiness` и `/health/liveliness` ключ не проверяют вовсе. `/v1/models` возвращает `401/403`, то есть проверяет ровно то, ради чего существует кнопка Test Connection.
2. **Подтверждение реального маршрута.** `/v1/models` — тот же OpenAI-совместимый префикс, который приложение будет использовать для чата (`/v1/chat/completions`). Успешный ответ подтверждает TLS, reverse-proxy-путь и авторизацию одним запросом.
3. **Бюджет времени.** Один round-trip вместо двух (`/health` + `/v1/models`) укладывается в `READ = 10000 мс` даже с ретраями.

### 1.2. Маппинг HTTP/транспорт → UI-статус (`ConnectionFailure` в `:core:model`)

| Код / Событие | `ConnectionFailure` | UI-статус (чип) | Retry |
| :--- | :--- | :--- | :--- |
| `200` | — (`Success`) | `Success` + латентность | — |
| `401` | `Unauthorized` | `Error` — «Проверьте ключ / пароль» | Нет |
| `403` | `Forbidden` | `Error` — «Доступ запрещён» | Нет |
| `404` | `NotFound` | `Error` — «Неверный Base URL» | Нет |
| `429` | `RateLimited` | `Error` — «Слишком много запросов» | Нет (вручную) |
| `5xx` | `ServerError(code)` | `Error` — «Сервис недоступен» | Да, до 3 |
| `SocketTimeout` / connect timeout | `Timeout` | `Error` — «Превышено время ожидания» | Да, до 3 |
| `IOException` / DNS / TLS handshake | `Network` | `Error` — «Нет соединения» | Да, до 3 |
| Локальная валидация URL | `InvalidUrl(reason)` | `Error` в поле ввода | Запроса не было |
| Нет секрета | `MissingCredentials` | `Error` — «Введите ключ» | Запроса не было |

> Та же таблица кодов применяется к стриму чата (`POST /v1/chat/completions`): те же `ConnectionFailure` заворачиваются в `ChatStreamEvent.Failed` — типизированный маппинг стрима и `finish_reason` зафиксирован в §1.5.

### 1.2.1. Readiness-маппинг дашборда (`ReadinessResult` в `:core:network`, readiness-профиль §1)

| Код / событие | `ReadinessResult` | Карточка дашборда | Retry |
| :--- | :--- | :--- | :--- |
| `200` LiteLLM `/health/readiness` | `Ready(latencyMs)` | `CONNECTED`, «Только что · N мс» + бейдж «ключ не проверен», если нет свежего Test Connection | — |
| `200` AdGuardHome `/control/status` | `Ready(latencyMs, version, protectionEnabled)` | `CONNECTED`, `version` + «Защита вкл/выкл» | — |
| `5xx` (любой readiness-эндпоинт) | `Degraded(latencyMs, code)` | `DEGRADED` → чип `ERROR`, «Сервис недоступен (code)» | 1 (кнопка «Повторить») |
| `401` AdGuardHome | `Failed(Unauthorized)` | `ERROR` — «Проверьте пароль» | Нет |
| `403` AdGuardHome | `Failed(Forbidden)` | `ERROR` — «Доступ запрещён» | Нет |
| `401/403` LiteLLM `/health/readiness` | `Failed(Unauthorized)` / `Failed(Forbidden)` | `ERROR` с существующим текстом («Проверьте ключ» / «Доступ запрещён»): аномалия ingress/proxy, fallback не выполняется, новых строк нет | Нет |
| `404` LiteLLM `/health/readiness` | — (промежуточный шаг) | Fallback на `/health/liveliness`: `200` → `Ready`, `503` → `Degraded(503)`, `404` → `Failed(NotFound)`, остальное — по общему мапперу; итого ≤ 2 запроса | Нет |
| `404` на обоих путях LiteLLM | `Failed(NotFound)` | `ERROR` — «Неверный Base URL» | Нет |
| `429` | `Failed(RateLimited)` | `ERROR` — «Слишком много запросов» | Нет (вручную) |
| timeout | `Failed(Timeout)` | `ERROR` — «Превышено время ожидания» | Да (следующий тик / «Повторить») |
| `IOException` / DNS / TLS | `Failed(Network)` | `ERROR` — «Нет соединения» | Да (следующий тик / «Повторить») |
| Нет `baseUrl` или `hasSecret` | — (запроса не было) | `IDLE` — «Не подключён» | — |
| Все сконфигурированные сервисы дали `Failed(Network\|Timeout)` | — | Один Snackbar «Нет соединения с интернетом» + последний снапшот с пометкой «Устарело N мин» | Да (следующий тик) |

### 1.3. Границы ответственности контракта
- **Не наш сервис:** LiteLLM и AdGuardHome разворачиваются вне этой экосистемы; `backend` / `web` / `infra` таргеты в этой итерации **не затрагиваются**.
- **Совместимость:** если self-hosted LiteLLM закрыт прокси с иным префиксом (`/llm/v1/models`), пользователь указывает соответствующий Base URL — клиент только добавляет `/v1/models`, `/health/readiness` (+ fallback `/health/liveliness` при `404`) и `/control/status` к нормализованному base.
- **Никакого хардкода:** ни один хост, IP или ключ не зашивается в код — только `https://`-адрес из DataStore, введённый пользователем.
- **Дашборд (`:feature:dashboard`, Итерация 2):** потребитель — только `android`. Read-эндпоинты `/health` и `/control/status`; write-операции AdGuard Control API (protection on/off, пауза), метрики LiteLLM (`/key/info`, spend/usage) и кастомные health-check URL в эту итерацию **не входят** (Backlog). `backend` / `web` / `infra` не затрагиваются.
- **Чат (`:feature:chat`, Итерация 3):** потребитель — только `android`. Список моделей берётся из уже существующего `GET /v1/models` (§1, тот же путь и тот же ключ, readiness-профиль `3000/5000/3000`, кэш `CONNECTION_CHECK_CACHE_TTL_MS = 300 000` мс, ≤ `CHAT_MAX_MODELS = 50` моделей); стрим — `POST /v1/chat/completions` (§1.4–§1.5). Персистентность диалогов, мультимодальные вложения, tool-calls/function-calling, системные промпты из UI, `usage`-биллинг и стриминг в фоне вне экрана в эту итерацию **не входят** (Backlog). `backend` / `web` / `infra` не затрагиваются.
- **Буферизация SSE reverse-proxy (риск, не наш сервис):** если LiteLLM стоит за nginx/traefik с включённой буферизацией, токены приходят одним пакетом в конце и «печатающийся» ответ не виден. Клиент обязан отправлять `Accept-Encoding: identity` (иначе gzip-прокси копит поток), а на стороне админа должен быть `proxy_buffering off` для `/v1/chat/completions`. Признак в UI — единственный `Delta` с полным текстом перед `[DONE]`; лечится только на сервере, в приложении не обходится.

### 1.4. Формат SSE-чанка (`POST /v1/chat/completions`)

1. **Транспорт.** `Content-Type: text/event-stream`; одно событие = строка `data: <json>` + пустая строка-разделитель. Кадры `: keep-alive` (комментарий), события с пустыми `data` и чанки без `choices` **игнорируются** (не порождают `Delta` и не сбрасывают таймаут первого токена) (watchdog сбрасывает **только** непустой `delta.reasoning_content`, п. 2).
2. **Поля чанка (только используемые):** `choices[0].delta.content` (может быть `null`/`""` — `Delta` не эмитится), `choices[0].delta.reasoning_content` (reasoning-модели; приходит при пустом `content`: **liveness-сигнал** — перезапускает 30-секундный watchdog первого токена, но **не** является первым токеном: `firstTokenReceived` не выставляется, реконнекты разрешены, `Delta`/`charsEmitted`/`truncated` не меняются, в UI не показывается), `choices[0].delta.role` (приходит в первом чанке, в UI не отображается), `choices[0].finish_reason` (`stop` / `length` / `content_filter`; в промежуточных чанках `null`), `usage` (может отсутствовать; приходит в последнем чанке — **не обязателен** и не влияет на `Completed`). Неизвестные поля игнорируются (`Json { ignoreUnknownKeys = true }`).
3. **`data: [DONE]`** → `ChatStreamEvent.Completed(finishReason = STOP, truncated = false)`, затем `EventSource.cancel()` и закрытие канала: стрим живёт ровно до `[DONE]`.
4. **`finish_reason`** → `stop` = `Completed(STOP, truncated = false)`; `length` = `Completed(LENGTH, truncated = true)` (UI «ответ обрезан»); `content_filter` = `Completed(CONTENT_FILTER, truncated = true)` (отдельный текст); неизвестное значение = `Completed(UNKNOWN, truncated = true)`. После любого `finish_reason` клиент закрывает `EventSource` сам — ждать `[DONE]` не обязательно. После терминального события все последующие кадры игнорируются (`completed`-guard): хвостовой `delta:{"role":"assistant","content":""}` после `finish_reason` не порождает событий и не меняет счётчики.
5. **Обрыв без `[DONE]`** (`onClosed` / `onFailure` **после** первого токена) → `Completed(UNKNOWN, truncated = true)`: полученный текст сохраняется, сообщение помечается «остановлено/обрезано». Токены не теряются и не дублируются: реконнекта после первого токена нет.
6. **Ошибка до первого токена** → `ChatStreamEvent.Failed(ConnectionFailure)` (§1.5) с реконнектом по правилам §1.4.7.
7. **Реконнекты.** `CHAT_MAX_RECONNECTS = 2`, backoff 500 мс ×2.0, jitter 0.2 — **только** `IOException` / `SocketTimeout` / `5xx` и **только** до первого токена; `4xx` → 0 реконнектов. Счётчик попыток живёт в `stream()` (вне `flow { }`), поэтому каждая повторная попытка — новый `EventSource`, а не продолжение старого.
8. **Таймауты.** `CHAT_FIRST_TOKEN_TIMEOUT_MS = 30_000` (watchdog до первого `Delta` → `Failed(Timeout)`), `CHAT_MAX_STREAM_DURATION_MS = 180_000` (общий watchdog → `cancel()` + `Completed(UNKNOWN, truncated = true)`), SSE-профиль клиента `10000 / 60000 / 15000`.
9. **Границы текста.** `ChatMessage.text` ≤ `CHAT_MAX_MESSAGE_CHARS = 8000`: дальше дельты отбрасываются, сообщение помечается `isTruncated = true`. Наружу уходит только типизированный `Flow<ChatStreamEvent>` — сырой JSON и `data:`-строки не покидают `:core:network`.
10. **Тело запроса.** `stream`, `max_tokens`, `temperature` — дефолты DTO, и они **обязаны** попадать в тело: `Json { encodeDefaults = true }` в `:core:network` DI — часть контракта запроса. Без `encodeDefaults` kotlinx-serialization вырезает дефолтные поля, уходит `{"model":…,"messages":[…]}` и LiteLLM отвечает обычным JSON вместо SSE (баг «Unexpected endpoint error / Code 200»). Точечный `@EncodeDefault` отклонён: нужен трижды + `@OptIn(ExperimentalSerializationApi)`; `encodeToString` в `LiteLlmChatStreamClient` — единственная точка сериализации запросов.

### 1.5. Маппинг SSE/HTTP стрима чата → `ChatStreamEvent` (`:feature:chat`)

| Код / событие | `ChatStreamEvent` | Сообщение в пузыре ассистента | Реконнект |
| :--- | :--- | :--- | :--- |
| `401` | `Failed(Unauthorized)` | «Проверьте ключ» | Нет (0) |
| `403` | `Failed(Forbidden)` | «Доступ запрещён» | Нет (0) |
| `404` | `Failed(NotFound)` | «Неверный Base URL» | Нет (0) |
| `429` | `Failed(RateLimited)` | «Слишком много запросов» | Нет (0) |
| `5xx` | `Failed(ServerError(code))` | «Сервис недоступен (code)» | Да, до 2 (до первого токена) |
| `SocketTimeout` / нет первого токена за 30 с | `Failed(Timeout)` | «Превышено время ожидания» | Да, до 2 (до первого токена) |
| `IOException` / DNS / TLS | `Failed(Network)` | «Нет соединения» | Да, до 2 (до первого токена) |
| `2xx` без `text/event-stream` (LiteLLM ответил обычным JSON) | `Failed(Unknown(200))` | Текущий generic-текст ошибки с кодом `200` (внятный текст — Backlog) | Нет (0): `okhttp-sse` отдаёт `onFailure(code = 200)`, `200` не в `500..599` → терминально |
| Нет `baseUrl` / нет секрета | `Failed(MissingCredentials)` | CTA «Настроить подключение» | Запроса не было |
| Невалидный URL (`HttpsUrlValidator`) | `Failed(InvalidUrl(reason))` | Ошибка в поле/баннере | Запроса не было |
| `finish_reason = length` | `Completed(LENGTH, truncated = true)` | «Ответ обрезан» (текст сохраняется) | Нет |
| `finish_reason = content_filter` | `Completed(CONTENT_FILTER, truncated = true)` | «Ответ заблокирован фильтром» | Нет |
| Обрыв после первого токена (без `[DONE]`) | `Completed(UNKNOWN, truncated = true)` | «Остановлено» + сохранённый текст | Нет |
| `[DONE]` / `finish_reason = stop` | `Completed(STOP, truncated = false)` | Обычный пузырь | Нет |
| Отмена (`Stop` / `ON_STOP` / смена scope) | канал закрывается, `CancellationException` пробрасывается | «Остановлено» + сохранённый текст | Нет |

## 2. Внутренние контракты модулей (публичные типы, интерфейсы, состояния, лимиты)

> Фиксируются **публичные объявления** модулей платформы: имена, поля, типы, обязательность, дефолты и сигнатуры — **без тел, без реализации и без приватных деталей**. Реализация, её внутренние структуры и тела функций здесь не описываются.

### 2.1. Типы данных и структуры (модели, DTO, сущности, схемы)

| Тип | Поле / Вариант | Тип поля | Обяз. | Дефолт | Смысл / инвариант |
| :--- | :--- | :--- | :---: | :--- | :--- |
| `ReadinessResult` — sealed, `:core:network` (`…network.readiness`) | `Ready` | `data class Ready(latencyMs: Long, version: String? = null, protectionEnabled: Boolean? = null)` | да | — | `2xx`: сервис жив. `version` / `protectionEnabled` заполняет **только** AdGuardHome |
| | `Degraded` | `data class Degraded(latencyMs: Long, code: Int)` | да | — | `5xx`: процесс отвечает, backend (модели) недоступен |
| | `Failed` | `data class Failed(failure: ConnectionFailure)` | да | — | Любая типизированная ошибка транспорта / `4xx` |
| `CachedReadiness` — `:core:network` | `result` | `ReadinessResult` | да | — | Хранятся только `Ready` и `Degraded`; `Failed` не кэшируется никогда |
| | `capturedAtEpochMs` | `Long` | да | — | Момент записи `clock.millis()` |
| `StatusDto` — **расширение** `:core:network.api.adguard` | `protectionEnabled` | `Boolean` | да | `false` | `@SerialName("protection_enabled")`; аддитивно, `AdGuardProbe` не меняет поведение |
| `ServiceReadiness` — enum, `:feature:dashboard.domain` | `UNKNOWN`, `READY`, `DEGRADED`, `ERROR` | — | да | `UNKNOWN` | Доменный статус карточки (без UI-зависимостей) |
| `ServiceHealth` — `:feature:dashboard.domain` | `kind` | `ServiceKind` | да | — | Ключ карточки и `LazyColumn.key` |
| | `readiness` | `ServiceReadiness` | да | `UNKNOWN` | |
| | `latencyMs` | `Long?` | нет | `null` | Латентность последнего опроса |
| | `failure` | `ConnectionFailure?` | нет | `null` | Заполнен только при `ERROR`/`DEGRADED` |
| | `version` | `String?` | нет | `null` | AdGuardHome `version` |
| | `protectionEnabled` | `Boolean?` | нет | `null` | AdGuardHome `protection_enabled` |
| | `keyVerifiedAtEpochMs` | `Long?` | нет | `null` | `ServiceSettings.lastVerifiedAtEpochMs`; бейдж «ключ не проверен» считается **только** для `LITELLM` |
| `DashboardSnapshot` — `:feature:dashboard.domain` | `capturedAtEpochMs` | `Long` | да | — | Время снапшота (для «Только что» / «Устарело N мин») |
| | `services` | `List<ServiceHealth>` | да | `emptyList()` | Фиксированный порядок: `LITELLM`, `ADGUARD_HOME`; длина ≤ `DASHBOARD_MAX_SERVICE_CARDS` |
| | `isOffline` | `Boolean` | да | `false` | `true`, если все сконфигурированные сервисы вернули `Failed(Network\|Timeout)` |
| | `fromCache` | `Boolean` | да | `false` | Снапшот собран из `DashboardStatusCache` без сетевых вызовов |
| `DashboardState` — `@Immutable`, `:feature:dashboard.presentation` | `demoMode` | `Boolean` | да | `true` | Fail-safe: до первого эмита считаем Demo |
| | `isInitialLoading` | `Boolean` | да | `true` | Скелетоны рисуются только при первом входе |
| | `isRefreshing` | `Boolean` | да | `false` | Тонкий индикатор в `TopAppBar` + `PullToRefreshBox` |
| | `isOffline` | `Boolean` | да | `false` | Общий Snackbar + пометка устаревания |
| | `cards` | `List<ServiceCardUi>` | да | `emptyList()` | ≤ `DASHBOARD_MAX_SERVICE_CARDS`, порядок стабилен |
| | `capturedAtEpochMs` | `Long?` | нет | `null` | |
| `ServiceCardUi` — `@Immutable` | `kind` | `ServiceKind` | да | — | |
| | `configured` | `Boolean` | да | `false` | `baseUrl` непустой **и** `hasSecret` |
| | `status` | `ServiceStatusUi` | да | `ServiceStatusUi.Idle` | |
| | `latencyMs` | `Long?` | нет | `null` | |
| | `failure` | `ConnectionFailure?` | нет | `null` | |
| | `version` | `String?` | нет | `null` | |
| | `protectionEnabled` | `Boolean?` | нет | `null` | |
| | `keyVerifiedAtEpochMs` | `Long?` | нет | `null` | |
| `ChatRole` — enum, `:core:model` | `USER`, `ASSISTANT` | — | да | — | Роль автора сообщения; `system` в этой итерации не отправляется |
| `ConversationId` — value class, `:core:model` | `value` | `String` | да | — | Стабильный ключ диалога и `LazyColumn.key`; живёт только в памяти сессии |
| `ChatMessage` — `:core:model` | `id` | `String` | да | — | Ключ сообщения в списке |
| | `role` | `ChatRole` | да | — | |
| | `text` | `String` | да | `""` | ≤ `CHAT_MAX_MESSAGE_CHARS`; при переполнении — `isTruncated = true` |
| | `createdAtEpochMs` | `Long` | да | — | |
| | `failure` | `ConnectionFailure?` | нет | `null` | Типизированная причина неудачного ответа |
| | `isStreaming` | `Boolean` | да | `false` | Дельты ещё идут (пузырь «печатает…») |
| | `isTruncated` | `Boolean` | да | `false` | `length` / `content_filter` / обрыв без `[DONE]` / лимит 8000 символов |
| | `stopped` | `Boolean` | да | `false` | Пользователь нажал `Stop` или ушёл с экрана (отличается от сетевого обрыва) |
| `ChatConversation` — `:core:model` | `id` | `ConversationId` | да | — | |
| | `title` | `String?` | нет | `null` | Автогенерация из первого промпта, ≤ `CHAT_TITLE_MAX_CHARS`; `null` = «Новый диалог» |
| | `messages` | `List<ChatMessage>` | да | `emptyList()` | Хранится ≤ `CHAT_MAX_HISTORY_MESSAGES` (старые отбрасываются) |
| | `createdAtEpochMs` | `Long` | да | — | |
| | `updatedAtEpochMs` | `Long` | да | — | Сортировка списка диалогов (свежие сверху) |
| `ChatStreamEvent` — sealed, `:core:model` | `Delta` | `data class Delta(val text: String)` | да | — | Инкремент `delta.content`; пустые дельты не эмитятся |
| | `Completed` | `data class Completed(val finishReason: ChatFinishReason, val truncated: Boolean)` | да | — | Терминальное событие стрима (в т.ч. обрыв и `length`) |
| | `Failed` | `data class Failed(val failure: ConnectionFailure)` | да | — | Терминальная ошибка **до** первого токена |
| `ChatFinishReason` — enum, `:core:model` | `STOP`, `LENGTH`, `CONTENT_FILTER`, `UNKNOWN` | — | да | `UNKNOWN` | Маппинг `finish_reason` (§1.4.4) |
| `ChatCompletionRequestDto` — `:core:network.api.litellm` | `model` | `String` | да | — | `@SerialName("model")` |
| | `messages` | `List<ChatMessageDto>` | да | — | Контекст ≤ `CHAT_MAX_CONTEXT_MESSAGES` |
| | `stream` | `Boolean` | да | `true` | Всегда `true`: конвертер Retrofit не стримит, поэтому только SSE; сериализуется в тело всегда (`encodeDefaults = true`) |
| | `maxTokens` | `Int` | да | `1024` | `@SerialName("max_tokens")`; значение `CHAT_MAX_TOKENS`; сериализуется в тело всегда (`encodeDefaults = true`) |
| | `temperature` | `Double` | да | `0.7` | `CHAT_TEMPERATURE`; сериализуется в тело всегда (`encodeDefaults = true`) |
| `ChatMessageDto` — `:core:network.api.litellm` | `role` | `String` | да | — | `USER → "user"`, `ASSISTANT → "assistant"` |
| | `content` | `String` | да | — | |
| `ChatCompletionChunkDto` — `:core:network.api.litellm` | `choices` | `List<ChatChoiceDto>` | да | `emptyList()` | Пустой список = keep-alive/служебный чанк, игнорируется |
| `ChatChoiceDto` | `delta` | `ChatDeltaDto?` | нет | `null` | |
| | `finishReason` | `String?` | нет | `null` | `@SerialName("finish_reason")` |
| `ChatDeltaDto` | `content` | `String?` | нет | `null` | `null` → чанк игнорируется |
| | `role` | `String?` | нет | `null` | Приходит в первом чанке, в UI не отображается |
| | `reasoningContent` | `String?` | нет | `null` | `@SerialName("reasoning_content")`; liveness-сигнал первого токена, в UI не отображается |
| `UsageDto` | `promptTokens` / `completionTokens` / `totalTokens` | `Int` | нет | `0` | `@SerialName("prompt_tokens"/"completion_tokens"/"total_tokens")`; в UI не используется |
| `ChatModelsResult` — sealed, `:core:network.chat` | `Success` | `data class Success(val models: List<String>)` | да | — | ≤ `CHAT_MAX_MODELS`, порядок сервера, дубликаты отброшены |
| | `Failure` | `data class Failure(val failure: ConnectionFailure)` | да | — | Список моделей недоступен |
| `ChatState` — `@Immutable`, `:feature:chat.presentation` | `demoMode` | `Boolean` | да | `true` | Fail-safe до первого эмита |
| | `isInitialLoading` | `Boolean` | да | `true` | Первая загрузка списка моделей |
| | `isOffline` | `Boolean` | да | `false` | Один Snackbar на переход `false → true` |
| | `configured` | `Boolean` | да | `false` | `baseUrl` LiteLLM непустой **и** `hasSecret` |
| | `conversations` | `List<ConversationUi>` | да | `emptyList()` | ≤ `CHAT_MAX_CONVERSATIONS`, порядок `updatedAtEpochMs DESC` |
| | `activeConversationId` | `ConversationId?` | нет | `null` | `null` = Empty-состояние (диалогов нет) |
| | `models` | `List<String>` | да | `emptyList()` | ≤ `CHAT_MAX_MODELS` |
| | `selectedModel` | `String?` | нет | `null` | Если пользователь не менял — первая модель списка |
| | `isModelsLoading` | `Boolean` | да | `false` | |
| | `modelsFailure` | `ConnectionFailure?` | нет | `null` | Ошибка списка моделей (CTA «Повторить» / «Настроить подключение») |
| | `prompt` | `String` | да | `""` | ≤ `CHAT_PROMPT_MAX_CHARS` (обрезка в `PromptChanged`) |
| | `activeStreamConversationId` | `ConversationId?` | нет | `null` | Диалог-владелец единственного стрима (`CHAT_MAX_CONCURRENT_STREAMS = 1`) |
| | `isConversationsSheetOpen` | `Boolean` | да | `false` | `ModalBottomSheet` со списком диалогов |
| `ConversationUi` — `@Immutable`, `:feature:chat.presentation` | `id` | `ConversationId` | да | — | `LazyColumn.key` в шторке |
| | `title` | `String?` | нет | `null` | `null` → `stringResource(R.string.chat_conversation_untitled)` |
| | `messages` | `List<ChatMessageUi>` | да | `emptyList()` | ≤ `CHAT_MAX_HISTORY_MESSAGES` |
| | `updatedAtEpochMs` | `Long` | да | — | |
| | `isStreaming` | `Boolean` | да | `false` | Индикатор в списке диалогов |
| `ChatMessageUi` — `@Immutable`, `:feature:chat.presentation` | `id` / `text` / `createdAtEpochMs` | `String` / `String` / `Long` | да | — | Копия `ChatMessage` для UI |
| | `role` | `ChatRole` | да | — | |
| | `failure` | `ConnectionFailure?` | нет | `null` | |
| | `isStreaming` | `Boolean` | да | `false` | |
| | `isTruncated` | `Boolean` | да | `false` | |
| | `stopped` | `Boolean` | да | `false` | |

### 2.2. Интерфейсы и сигнатуры (контракты слоёв и модулей)

| Интерфейс / Функция | Сигнатура | Вход | Выход | Ошибки / побочные эффекты | Смысл |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `LiteLlmApi.health` | `@GET suspend fun health(@Url url: String): Response<Unit>` | абсолютный `<base>/health/readiness` или `<base>/health/liveliness` | `Response<Unit>` | Исключений не бросает, кроме `CancellationException`; тело игнорируется (`Unit` — встроенный конвертер Retrofit); одна попытка на вызов | Readiness **без** `Authorization` |
| `LiteLlmHealthProbe.probe` | `suspend fun probe(baseUrl: String): ReadinessResult` | `baseUrl` (без секрета) | `ReadinessResult` | `4xx/5xx` → типизированный результат; `404` readiness → второй запрос на liveliness; `CancellationException` пробрасывается | Секрет физически недоступен: параметра с credentials нет; ≤ 2 HTTP-запроса |
| `AdGuardStatusProbe.probe` | `suspend fun probe(baseUrl: String, credentials: ServiceCredentials.Basic): ReadinessResult` | `baseUrl` + Basic | `ReadinessResult` | То же; `5xx` → `Degraded` | Readiness AdGuardHome c `version`/`protection_enabled` |
| `DashboardStatusCache.get` | `fun get(kind: ServiceKind): CachedReadiness?` | `kind` | `CachedReadiness?` | `null`, если записи нет или она старше `DASHBOARD_CACHE_TTL_MS` | Потокобезопасно (`ConcurrentHashMap`, записи неизменяемы) |
| `DashboardStatusCache.put` | `fun put(kind: ServiceKind, result: ReadinessResult)` | `kind`, результат | — | `ReadinessResult.Failed` игнорируется (не кэшируется) | |
| `DashboardStatusCache.latestCapturedAtEpochMs` | `fun latestCapturedAtEpochMs(): Long?` | — | максимальный `capturedAtEpochMs` | — | Для пометки «Устарело N мин» |
| `DashboardStatusCache.invalidate` / `clear` | `fun invalidate(kind: ServiceKind)` / `fun clear()` | | | | Сброс при смене настроек сервиса |
| `DashboardRepository.demoMode` | `val demoMode: Flow<Boolean>` | — | поток режима | — | Источник — `DemoModeGate` |
| `DashboardRepository.configuredServices` | `val configuredServices: Flow<Set<ServiceKind>>` | — | набор сконфигурированных | Переключается в рантайме (`flatMapLatest`) | `baseUrl` непустой **и** `hasSecret` |
| `DashboardRepository.loadSnapshot` | `suspend fun loadSnapshot(): DashboardSnapshot` | — | снапшот | Не бросает, кроме `CancellationException`; побочно пишет кэш | Свежий кэш (< 60 с) или параллельный опрос |
| `RealDashboardRepository` | `class RealDashboardRepository @Inject constructor(settings: SettingsRepository, secrets: SecretStore, healthProbe: LiteLlmHealthProbe, adGuardProbe: AdGuardStatusProbe, cache: DashboardStatusCache, clock: Clock, dispatchers: DispatcherProvider) : DashboardRepository` | | | `markVerified` **не** вызывается для `LITELLM` | Параллельность ограничена `Semaphore(DASHBOARD_MAX_PARALLEL_PROBES)` |
| `DemoDashboardRepository` | `class DemoDashboardRepository @Inject constructor(settings: SettingsRepository) : DashboardRepository` | | | `delay(DEMO_MODE_ARTIFICIAL_DELAY_MS)`, ноль сетевых вызовов | `Ready` для обоих сервисов |
| `DashboardRepositoryRouter` | `class DashboardRepositoryRouter @Inject constructor(gate: DemoModeGate, @RealImpl real: DashboardRepository, @DemoImpl demo: DashboardRepository) : DashboardRepository` | | | Делегат `DemoAwareRepository` | Единственная реализация, которую видит DI-граф |
| `DashboardViewModel.onStart` / `onStop` | `fun onStart()` / `fun onStop()` | — | — | Идемпотентны; `onStop()` отменяет job поллинга | Lifecycle-хуки, **не** интенты: поллинг живёт только в `STARTED` |
| `DashboardViewModel.onIntent` | `fun onIntent(intent: DashboardIntent)` | интент | — | `postSideEffect` только из `intent`-блока | |
| `DashboardRoute` | `@Composable fun DashboardRoute(navigator: AppNavigator, modifier: Modifier = Modifier, viewModel: DashboardViewModel = hiltViewModel())` | | | `sideEffectFlow` → snackbar / навигация | Stateful Route |
| `DashboardScreen` | `@Composable fun DashboardScreen(state: DashboardState, onIntent: (DashboardIntent) -> Unit, modifier: Modifier = Modifier, snackbarHostState: SnackbarHostState = remember { SnackbarHostState() }, nowEpochMs: Long = System.currentTimeMillis())` | | | Stateless, `PullToRefreshBox` (`@OptIn(ExperimentalMaterial3Api::class)`) | + `@Preview` light/dark |
| `DashboardUiText` — `internal object` | `fun statusRes(status: ServiceStatusUi): Int` / `fun chipStatus(status: ServiceStatusUi): ServiceStatusChip` / `fun failureRes(failure: ConnectionFailure?): Int?` / `fun isKeyUnverified(card: ServiceCardUi, nowEpochMs: Long): Boolean` / `fun isEmpty(state: DashboardState): Boolean` / `fun latencyLabel(latencyMs: Long?): MetadataLabel?` / `fun capturedLabel(capturedAtEpochMs: Long?, nowEpochMs: Long): MetadataLabel?` | | | Чистый маппинг без Compose | Тестируется без Robolectric |
| `AppNavigator.toConnection` | `fun toConnection(kind: ServiceKind? = null)` | `kind` (зарезервирован) | — | `ComposeAppNavigator`: `navigate(ConnectionRoute) { launchSingleTop = true }` | Аддитивно к `toDashboard()` / `toChat()` / `back()` |
| `@Readiness` — qualifier, `:core:network.di` | `@Qualifier @Retention(BINARY) annotation class Readiness` | — | — | Помечает `NetworkTimeoutConfig` / `Retrofit` / `LiteLlmApi` / `AdGuardApi` / `RetryPolicy` readiness-профиля | Два профиля таймаутов не конфликтуют в Hilt |
| `LiteLlmChatStreamClient` — `:core:network.chat` | `class LiteLlmChatStreamClient @Inject constructor(@Sse client: OkHttpClient, json: Json)`; `internal`-шов конструктора — дополнительный последний параметр `log: (String) -> Unit = {}`; `fun stream(baseUrl: String, bearerToken: String, request: ChatCompletionRequestDto): Flow<ChatStreamEvent>` | нормализованный `baseUrl`, **сырой** токен (без `Bearer `), DTO запроса | холодный `Flow<ChatStreamEvent>` | Не бросает: транспорт → `Failed`; `CancellationException` пробрасывается; отмена scope → `finally { cleanup() }` (в коде нет `awaitClose`); `2xx` без `text/event-stream` → `Failed(Unknown(code))` — зафиксированное поведение, не баг | Единственное место SSE (`callbackFlow` + `RealEventSource`), не Retrofit |
| `LiteLlmModelsProbe.listModels` — `:core:network.chat` | `suspend fun listModels(baseUrl: String, bearerToken: String): ChatModelsResult` | `baseUrl` + сырой токен | `ChatModelsResult` | `4xx/5xx` → `Failure`; `CancellationException` пробрасывается | Список моделей через `@Readiness LiteLlmApi.models` + `@Readiness RetryPolicy` (1 попытка) |
| `@Sse` — qualifier, `:core:network.di` | `@Qualifier @Retention(BINARY) annotation class Sse` | — | — | Помечает `NetworkTimeoutConfig` (10000/60000/15000) и третий `OkHttpClient` | Третий профиль клиентов; `Retrofit` для SSE не создаётся |
| `ChatRepository.demoMode` — `:feature:chat.domain` | `val demoMode: Flow<Boolean>` | — | поток режима | — | Источник — `DemoModeGate` |
| `ChatRepository.listModels` | `suspend fun listModels(): ChatModelsResult` | — | список моделей | Не бросает, кроме `CancellationException`; кэш 300 с в `RealChatRepository` | |
| `ChatRepository.stream` | `fun stream(request: ChatStreamRequest): Flow<ChatStreamEvent>` | `model` + контекст диалога | поток событий | `Failed(MissingCredentials/InvalidUrl)` без сетевого вызова | Контекст уже урезан VM до `CHAT_MAX_CONTEXT_MESSAGES` |
| `ChatStreamRequest` — `:feature:chat.domain` | `data class ChatStreamRequest(val model: String, val messages: List<ChatMessage>)` | — | — | — | Доменный запрос: без DTO и без токена |
| `RealChatRepository` | `class RealChatRepository @Inject constructor(settings: SettingsRepository, secrets: SecretStore, modelsProbe: LiteLlmModelsProbe, streamClient: LiteLlmChatStreamClient, clock: Clock, dispatchers: DispatcherProvider) : ChatRepository` | | | Токен читается **в момент вызова**; `HttpsUrlValidator` до сети; кэш списка 300 с (ключ — `baseUrl`) | |
| `DemoChatRepository` | `class DemoChatRepository @Inject constructor() : ChatRepository` | | | `delay(DEMO_MODE_ARTIFICIAL_DELAY_MS)` → фиксированный список моделей; эхо-ответ по «токенам» каждые `CHAT_DEMO_TOKEN_INTERVAL_MS`; **0 сетевых вызовов** | |
| `ChatRepositoryRouter` | `class ChatRepositoryRouter @Inject constructor(gate: DemoModeGate, @RealImpl real: ChatRepository, @DemoImpl demo: ChatRepository) : ChatRepository` | | | `demoMode` / `stream` — через `delegate.observe` (`flatMapLatest`); `listModels` — `delegate.call` | Единственная реализация, которую видит DI-граф |
| `ChatIdFactory` — `:feature:chat.domain` | `interface ChatIdFactory { fun newConversationId(): ConversationId; fun newMessageId(): String }`; `class UuidChatIdFactory @Inject constructor() : ChatIdFactory` | | | Идентификаторы не генерируются в VM — тесты детерминированы | |
| `ChatViewModel.onStart` / `onStop` | `fun onStart()` / `fun onStop()` | — | — | Идемпотентны; `onStop()` отменяет стрим и загрузку моделей | Lifecycle-хуки, **не** интенты |
| `ChatViewModel.onIntent` | `fun onIntent(intent: ChatIntent)` | интент | — | `postSideEffect` только из `intent`-блока | |
| `ChatRoute` | `@Composable fun ChatRoute(navigator: AppNavigator, modifier: Modifier = Modifier, viewModel: ChatViewModel = hiltViewModel())` | | | `sideEffectFlow` → snackbar / `toConnection(LITELLM)`; `LifecycleEventObserver` | Stateful Route |
| `ChatScreen` | `@Composable fun ChatScreen(state: ChatState, onIntent: (ChatIntent) -> Unit, modifier: Modifier = Modifier, snackbarHostState: SnackbarHostState = remember { SnackbarHostState() }, listState: LazyListState = rememberLazyListState(), nowEpochMs: Long = System.currentTimeMillis())` | | | Stateless; `ModalBottomSheet` под `@OptIn(ExperimentalMaterial3Api::class)`; `@Preview` light/dark | |
| `ChatUiText` — `internal object` | `fun failureRes(failure: ConnectionFailure?): Int` / `fun failureCodeArg(failure: ConnectionFailure?): Int?` / `fun isEmpty(state: ChatState): Boolean` / `fun canSend(state: ChatState): Boolean` / `fun isStreamingElsewhere(state: ChatState): Boolean` / `fun noticeRes(message: ChatMessageUi): Int?` / `fun suggestionRes(): List<Int>` | | | Чистый маппинг без Compose | Тестируется без Robolectric |
| `AppNavigator.toChat` | `fun toChat()` — **без изменений** | — | — | `:core:navigation` в Итерации 3 не правится | Список диалогов живёт в `ModalBottomSheet` внутри экрана: новый роут не нужен |

### 2.3. Состояния, события и коды ошибок

| Состояние / Событие / Ошибка | Значение | Источник | Переход / Реакция UI или клиента |
| :--- | :--- | :--- | :--- |
| `ServiceStatusUi` (sealed) | `Idle`, `Checking`, `Connected`, `Degraded`, `Error` | `DashboardViewModel` | `Idle` → «Не подключён»; `Checking` → чип `CHECKING`; `Connected` → `CONNECTED`; `Degraded` → чип `ERROR` + «Сервис недоступен»; `Error` → чип `ERROR` + типизированная причина |
| `DashboardIntent.Refresh` | `data object` | PullToRefresh / кнопка «Повторить» | Один внеплановый опрос; параллельный тик не запускается, если опрос уже в полёте |
| `DashboardIntent.OpenConfigureConnection` | `data object` | CTA полного Empty | `postSideEffect(NavigateToConnection(null))` |
| `DashboardIntent.OpenConnection` | `data class OpenConnection(val kind: ServiceKind)` | Тап по карточке | `postSideEffect(NavigateToConnection(kind))` |
| `DashboardSideEffect.NavigateToConnection` | `data class NavigateToConnection(val kind: ServiceKind? = null)` | VM | `navigator.toConnection(kind)` |
| `DashboardSideEffect.ShowOfflineMessage` | `data object` | VM, **только** на переходе в `isOffline` | Один Snackbar «Нет соединения с интернетом» (не повторяется на каждом тике) |
| Demo Mode переключён на Connection | `DemoModeGate.isDemo` меняется | `DemoAwareRepository.observe` (`flatMapLatest`) | Источник данных меняется без пересоздания VM; сразу после переключения выполняется `loadSnapshot()` |
| `ChatIntent.LoadModels` | `data object` | `onStart` / кнопка «Повторить» | Перезагрузка списка моделей (свежий кэш < 300 с отдаётся без сети); параллельный вызов не стартует |
| `ChatIntent.SelectModel` | `data class SelectModel(val model: String)` | `ExposedDropdownMenu` | Меняет `selectedModel`; на идущий стрим не влияет |
| `ChatIntent.PromptChanged` | `data class PromptChanged(val value: String)` | `TextField` | Обрезка до `CHAT_PROMPT_MAX_CHARS` |
| `ChatIntent.Send` | `data object` | Кнопка `Send` | `Idle → Sending`: сообщение пользователя + пустой пузырь ассистента; **игнорируется**, если `activeStreamConversationId != null` (side effect `ShowStreamBusy`); при `activeConversationId == null` сначала создаёт диалог |
| `ChatIntent.Stop` | `data object` | Кнопка `Stop` (48dp) | Отменяет job стрима: `Completed` не приходит, сообщение фиксируется `stopped = true`, `Send` снова активен |
| `ChatIntent.Retry` | `data object` | «Повторить» у ошибки | Удаляет неудачный пузырь ассистента и повторяет последний промпт пользователя; запрещён при активном стриме |
| `ChatIntent.NewConversation` | `data object` | `+` в `TopAppBar`/шторке | Создаёт пустой диалог (`title = null`) и делает его активным; при `conversations.size >= CHAT_MAX_CONVERSATIONS` — `ShowMessage(R.string.chat_conversations_limit)` и ничего не создаётся |
| `ChatIntent.SelectConversation` | `data class SelectConversation(val id: ConversationId)` | Тап в шторке | Только меняет `activeConversationId`: идущий стрим **не отменяется** и продолжает писать в свой диалог |
| `ChatIntent.DeleteConversation` | `data class DeleteConversation(val id: ConversationId)` | Свайп/иконка удаления в шторке | Если удаляется диалог-владелец стрима — сначала `job.cancel()` (`stopped = true`); при удалении активного активируется самый свежий оставшийся, иначе `activeConversationId = null` (Empty) |
| `ChatIntent.OpenConversations` / `DismissConversations` | `data object` | Иконка списка в `TopAppBar` | Открывает/закрывает `ModalBottomSheet`; стрим не затрагивает |
| `ChatIntent.OpenConnection` | `data object` | CTA «Настроить подключение» | `postSideEffect(NavigateToConnection)` |
| `ChatSideEffect.NavigateToConnection` | `data object` | VM | `navigator.toConnection(ServiceKind.LITELLM)` |
| `ChatSideEffect.ShowOfflineMessage` | `data object` | VM, **только** на переходе `isOffline false → true` | Один Snackbar «Нет соединения с интернетом» |
| `ChatSideEffect.ShowStreamBusy` | `data object` | VM, `Send` при стриме в другом диалоге | Snackbar «Дождитесь ответа в другом диалоге» |
| `ChatSideEffect.ShowMessage` | `data class ShowMessage(@StringRes val id: Int, val args: List<String> = emptyList())` | VM | Лимит диалогов и прочие разовые сообщения |
| Состояние одного ответа | `Idle → Sending → Streaming → Completed \| Failed \| Stopped` | `ChatViewModel` | `Sending` — запрос ушёл, токенов нет (`isStreaming = true`, текст пуст); `Streaming` — дельты доклеиваются (`CHAT_STREAM_FLUSH_INTERVAL_MS = 50`); `Completed` — `[DONE]`/`finish_reason`; `Failed` — `ChatStreamEvent.Failed`; `Stopped` — `Stop` / `ON_STOP` / удаление диалога |
| Переключение Demo ↔ Real | `DemoModeGate.isDemo` меняется | `ChatRepositoryRouter` (`flatMapLatest`) | Источник меняется без пересоздания VM; идущий стрим переезжает на новый источник (старый `EventSource` закрывается отменой `flatMapLatest`) |
| Уход с экрана (`ON_STOP`) | `ChatViewModel.onStop()` | `ChatRoute` (`LifecycleEventObserver`) | Активный стрим отменяется, сообщение фиксируется `stopped = true`; переключение диалогов **внутри** экрана стрим не отменяет |

### 2.4. Лимиты, константы и точки расширения

| Константа / Лимит / Точка расширения | Значение | Где объявлена | Смысл |
| :--- | :--- | :--- | :--- |
| `DashboardLimits.POLL_INTERVAL_MS` | `30_000L` | `:core:model` (`DashboardLimits`) | Тик поллинга; работает **только** в `STARTED` |
| `DashboardLimits.REFRESH_ON_RESUME_MAX_AGE_MS` | `15_000L` | `:core:model` | При `ON_START` — немедленный refresh, если снапшот старше 15 с |
| `DashboardLimits.CACHE_TTL_MS` | `60_000L` | `:core:model` | TTL `DashboardStatusCache`; свежий снапшот отдаётся без сети |
| `DashboardLimits.STALE_AFTER_MS` | `120_000L` | `:core:model` | Порог пометки «Устарело N мин» |
| `DashboardLimits.READINESS_CONNECT_TIMEOUT_MS` | `3_000L` | `:core:model` | Readiness-профиль (connect) |
| `DashboardLimits.READINESS_READ_TIMEOUT_MS` | `5_000L` | `:core:model` | Readiness-профиль (read) |
| `DashboardLimits.READINESS_WRITE_TIMEOUT_MS` | `3_000L` | `:core:model` | Readiness-профиль (write) |
| `DashboardLimits.MAX_RETRIES` | `1` | `:core:model` | Число **попыток** (семантика как у `MAX_RETRIES_CONNECTION = 3`): ровно один запрос |
| `DashboardLimits.MAX_PARALLEL_PROBES` | `2` | `:core:model` | `Semaphore` параллельных readiness-опросов |
| `DashboardLimits.MAX_SERVICE_CARDS` | `4` | `:core:model` | Предел карточек; пагинации нет, `LazyColumn` с `key = kind` |
| `ConnectionLimits.DEMO_MODE_ARTIFICIAL_DELAY_MS` | `800L` | `:core:model` (существующая) | Задержка Demo-ответа; поллинга в Demo нет |
| `ConnectionLimits.CONNECTION_CHECK_CACHE_TTL_MS` | `300_000L` | `:core:model` (существующая) | Окно «ключ проверен» для бейджа «ключ не проверен» — новой константы не вводим |
| Новые ключи DataStore / миграции | — | — | **Не нужны**: дашборд читает только существующие `ServiceSettings` |
| `ChatLimits.SSE_CONNECT_TIMEOUT_MS` | `10_000L` | `:core:model` (`ChatLimits`) | `@Sse`-профиль (connect); `TEST_CONNECTION_*` и readiness-профиль не меняются |
| `ChatLimits.SSE_READ_TIMEOUT_MS` | `60_000L` | `:core:model` | `@Sse`-профиль (read) |
| `ChatLimits.SSE_WRITE_TIMEOUT_MS` | `15_000L` | `:core:model` | `@Sse`-профиль (write) |
| `ChatLimits.FIRST_TOKEN_TIMEOUT_MS` | `30_000L` | `:core:model` | Watchdog до первого `Delta` → `Failed(Timeout)` |
| `ChatLimits.MAX_STREAM_DURATION_MS` | `180_000L` | `:core:model` | Общий watchdog стрима → `cancel()` + `Completed(UNKNOWN, truncated = true)` |
| `ChatLimits.MAX_RECONNECTS` | `2` | `:core:model` | Повторные `EventSource` только до первого токена; `4xx` → 0 |
| `ChatLimits.RETRY_BASE_DELAY_MS` | `500L` | `:core:model` | Backoff base (значения из спецификации; `RetryPolicy` их наружу не отдаёт) |
| `ChatLimits.RETRY_MULTIPLIER` | `2.0` | `:core:model` | Backoff multiplier |
| `ChatLimits.RETRY_JITTER_RATIO` | `0.2` | `:core:model` | Backoff jitter |
| `ChatLimits.MAX_TOKENS` | `1024` | `:core:model` | `max_tokens` в теле запроса |
| `ChatLimits.TEMPERATURE` | `0.7` | `:core:model` | `temperature` в теле запроса (`Double`) |
| `ChatLimits.PROMPT_MAX_CHARS` | `4000` | `:core:model` | Лимит `TextField` (`PromptChanged` обрезает ввод) |
| `ChatLimits.MAX_MESSAGE_CHARS` | `8000` | `:core:model` | Предел текста одного сообщения; дальше `isTruncated = true` |
| `ChatLimits.MAX_HISTORY_MESSAGES` | `40` | `:core:model` | Хранимые сообщения на диалог (старые отбрасываются) |
| `ChatLimits.MAX_CONTEXT_MESSAGES` | `20` | `:core:model` | Последних сообщений в `messages[]` запроса |
| `ChatLimits.STREAM_FLUSH_INTERVAL_MS` | `50L` | `:core:model` | Троттлинг доклейки дельт в State |
| `ChatLimits.STREAM_BUFFER_SIZE` | `64` | `:core:model` | `buffer()` между SSE-клиентом и VM |
| `ChatLimits.MAX_CONCURRENT_STREAMS` | `1` | `:core:model` | Один `EventSource` на VM: стрим принадлежит своему диалогу |
| `ChatLimits.MAX_CONVERSATIONS` | `20` | `:core:model` | Предел диалогов в памяти сессии; создание сверх лимита блокируется |
| `ChatLimits.TITLE_MAX_CHARS` | `40` | `:core:model` | Автогенерация title из первого промпта и предел его длины |
| `ChatLimits.MAX_MODELS` | `50` | `:core:model` | `take(50)` из `GET /v1/models` |
| `ChatLimits.DEMO_TOKEN_INTERVAL_MS` | `60L` | `:core:model` | Интервал «токенов» эхо-ответа в Demo |
| `ConnectionLimits.DEMO_MODE_ARTIFICIAL_DELAY_MS` | `800L` | `:core:model` (существующая) | Задержка Demo-ответа перед первым «токеном» |
| `ConnectionLimits.CONNECTION_CHECK_CACHE_TTL_MS` | `300_000L` | `:core:model` (существующая) | TTL кэша списка моделей — новую константу-дубль не вводим |
| Новые ключи DataStore / миграции (чат) | — | — | **Не нужны**: диалоги живут в памяти сессии; `:core:datastore` / `:core:database` не меняются |

