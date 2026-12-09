# `chat.spec.md` — Чат с моделями LiteLLM через SSE (`:feature:chat`, Итерация 3)

## 1. ⚡ Паспорт домена и Таблица жестких цифр/лимитов (Quick Reference)

| Параметр / Политика | Значение | Источник факта | Где применяется / Бизнес-смысл |
| :--- | :--- | :--- | :--- |
| SSE-таймауты `CHAT_SSE_CONNECT / READ / WRITE` + watchdog'и `CHAT_FIRST_TOKEN_TIMEOUT_MS` / `CHAT_MAX_STREAM_DURATION_MS` | **`10 000 / 60 000 / 15 000` мс** и **`30 000` мс / `180 000` мс** | `API_CONTRACTS.md` §1, §1.4.8 | `@Sse` — третий `OkHttpClient` через `NetworkClientFactory`; watchdog до первого `Delta` и общий лимит стрима; `TEST_CONNECTION_*` и `@Readiness` **не меняются** |
| `CHAT_MAX_RECONNECTS` (+ backoff) | **`2`** попытки; `500` мс ×2.0, jitter `0.2`; `4xx` → **`0`**; после первого токена → **`0`** | `API_CONTRACTS.md` §1.4.7 | Только `IOException` / `SocketTimeout` / `5xx` и только **до** первого токена; каждая попытка — новый `EventSource` |
| `CHAT_MAX_TOKENS` / `CHAT_TEMPERATURE` | **`1024`** / **`0.7`** | `API_CONTRACTS.md` §2.4 | Поля `max_tokens` / `temperature` тела `POST /v1/chat/completions` |
| `CHAT_PROMPT_MAX_CHARS` / `CHAT_MAX_MESSAGE_CHARS` | **`4000`** / **`8000`** символов | `API_CONTRACTS.md` §1.4.9 | Обрезка ввода в `PromptChanged` / предел текста ответа, дальше `isTruncated = true` |
| `CHAT_MAX_HISTORY_MESSAGES` / `CHAT_MAX_CONTEXT_MESSAGES` | **`40`** / **`20`** | `API_CONTRACTS.md` §2.4 | Хранимые сообщения на диалог (старые отбрасываются) / последних сообщений в `messages[]` запроса |
| `CHAT_STREAM_FLUSH_INTERVAL_MS` / `CHAT_STREAM_BUFFER_SIZE` | **`50`** мс / **`64`** | `API_CONTRACTS.md` §2.3, §2.4 | Троттлинг доклейки дельт в `State` и `buffer()` между SSE-клиентом и VM |
| `CHAT_MAX_CONCURRENT_STREAMS` / `CHAT_MAX_CONVERSATIONS` / `CHAT_TITLE_MAX_CHARS` | **`1`** / **`20`** / **`40`** | Настоящая спецификация | Один `EventSource` на VM (владелец — `activeStreamConversationId`); предел диалогов в памяти; title из первого промпта |
| `CHAT_MAX_MODELS` + TTL списка моделей | **`50`** моделей; TTL — переиспользуется `CONNECTION_CHECK_CACHE_TTL_MS = 300 000` мс | `API_CONTRACTS.md` §1.3, §2.4 | `GET /v1/models` (readiness-профиль), `take(50)`, дубликаты отброшены; новой константы-дубля нет |
| Demo Mode: задержка / интервал «токена» / персистентность | **`800`** мс (`DEMO_MODE_ARTIFICIAL_DELAY_MS`) / **`60`** мс (`CHAT_DEMO_TOKEN_INTERVAL_MS`); новых ключей DataStore и миграций — **`0`** | Итерация 1 (существующая константа) | `DemoChatRepository`: эхо-ответ по «токенам», 0 сетевых вызовов; диалоги живут только в памяти сессии |

## 2. 🎯 Суть домена и Пользовательские сценарии (User Flows)

**Назначение.** Streaming-чат с моделями self-hosted LiteLLM (OpenAI-совместимый `POST /v1/chat/completions`): список моделей из `GET /v1/models`, отправка промпта, «печатающийся» ответ по SSE, кнопка `Stop`, **мультидиалоговость внутри одного экрана** (список диалогов в памяти сессии). Read-only по отношению к инфраструктуре: `backend` / `web` / `infra` не затрагиваются.

**Границы итерации (отложено в `3. Backlog`):** персистентность диалогов (Room/DataStore: история, выбранная модель, восстановление после убийства процесса); tool-calls / function calling; мультимодальность (изображения в промптах); системные промпты из UI; `usage`-биллинг; стриминг в фоне вне экрана. Риск `proxy_buffering off` на reverse-proxy — зона ответственности админа (см. §3).

**Happy Path (с мультидиалоговостью).** Вкладка `Chat` → `isInitialLoading = true` → `DemoModeGate.isDemo` читается eagerly (fail-safe `true`) → сервис «сконфигурирован» (`baseUrl` LiteLLM непустой **и** `hasSecret`) → `GET /v1/models` (кэш < 300 с отдаётся без сети) → `selectedModel` = первая модель списка → пользователь печатает промпт (`PromptChanged` режет до 4000) → `Send`: при `activeConversationId == null` сначала создаётся диалог, добавляется сообщение пользователя + пустой пузырь ассистента (`isStreaming = true`) → `POST /v1/chat/completions` (`stream: true`, `max_tokens: 1024`, `temperature: 0.7`, контекст ≤ 20 сообщений) → дельты доклеиваются в `State` не чаще чем раз в 50 мс → `data: [DONE]` (или `finish_reason`) → `Completed`, `EventSource.cancel()`, `activeStreamConversationId = null`, `Send` снова активен → при первом промпте диалога генерируется `title` (≤ 40 симв.). Иконка списка в `TopAppBar` → `ModalBottomSheet` с диалогами (свежие сверху, индикатор стрима) → `+` создаёт диалог, тап переключает, идущий стрим **не** отменяется и продолжает писать в свой диалог.

**Альтернативные ветки:**
1. **`Send` при чужом стриме.** Если `activeStreamConversationId != null` и это не текущий диалог — интент **игнорируется** + `ShowStreamBusy` («Дождитесь ответа в другом диалоге»).
2. **`Stop`.** Отменяет job стрима: `Completed` не приходит, текст сохраняется, сообщение фиксируется `stopped = true`, `Send` снова активен.
3. **Удаление диалога.** Если удаляется диалог-владелец стрима — сначала `job.cancel()` (`stopped = true`); при удалении активного активируется самый свежий оставшийся, иначе `activeConversationId = null` (Empty).
4. **`Retry`.** Удаляет неудачный пузырь ассистента и повторяет последний промпт; запрещён при активном стриме.
5. **Смена модели во время стрима** (`ExposedDropdownMenu`) — меняет `selectedModel`, на идущий стрим не влияет.
6. **Уход с экрана (`ON_STOP`).** `onStop()` отменяет активный стрим и загрузку моделей (`stopped = true`); переключение диалогов **внутри** экрана стрим не отменяет.
7. **Переключение Demo ↔ Real** на экране Connection: `ChatRepositoryRouter` меняет источник через `flatMapLatest` без пересоздания VM, старый `EventSource` закрывается отменой.

## 3. 🛡️ Бизнес-инварианты и Матрица пограничных состояний (Edge Cases & States)

| Состояние | Условие | Что показывает UI | Реакция / восстановление |
| :--- | :--- | :--- | :--- |
| **Loading** | `isInitialLoading = true` (первый вход, список моделей не загружен); отдельно `isStreaming = true` | Скелетон/спиннер списка моделей; пузырь «печатает…» при пустом тексте ассистента | Первый ответ `LoadModels` снимает `isInitialLoading`; дельты снимают «печатает…» по первому `Delta` |
| **Empty** | `activeConversationId = null` (диалогов нет) **или** список моделей пуст/недоступен | 3 чипа-подсказки + CTA «Настроить подключение»; при ошибке списка — `modelsFailure` + «Повторить» | `Send` сам создаёт диалог; `OpenConnection` → `navigator.toConnection(LITELLM)`; `LoadModels` по «Повторить» |
| **Error / Offline** | пер-сообщение: `ChatStreamEvent.Failed(failure)`; список моделей: `ChatModelsResult.Failure`; полный offline — `Failed(Network\|Timeout)` | Типизированный текст в пузыре + `TextButton` «Повторить»; при переходе `isOffline false → true` — **один** Snackbar «Нет соединения с интернетом» | `4xx` — без реконнекта; `5xx`/timeout/`IOException` — до 2 попыток только до первого токена; затем `Retry` вручную |
| **Demo Mode** | `demoMode = true` (fail-safe до первого эмита) | Фиксированный список моделей и эхо-ответ «токенами» каждые 60 мс после 800 мс; DEMO-чип + `dimmed = 0.72f`; **ноль сетевых вызовов** | Тогл на Connection переключает репозиторий без пересоздания VM |

**Формат SSE и маппинг ошибок (детали — `API_CONTRACTS.md` §1.4 и §1.5).** Ключевые правила: `data: [DONE]` → `Completed(STOP, truncated = false)` + `EventSource.cancel()`; `delta.content = null`/`""` — чанк **игнорируется**, **кроме** непустого `reasoning_content`, который перезапускает 30-секундный watchdog первого токена, не становясь первым токеном (`firstTokenReceived` не выставляется, реконнекты до первого видимого токена остаются разрешены, `charsEmitted`/`truncated` не меняются, в UI не показывается); после терминального события все последующие кадры игнорируются (`completed`-guard), поэтому хвостовой `delta:{"role":"assistant","content":""}` после `finish_reason` не порождает событий; кадры `: keep-alive`, пустые `data` и чанки без `choices` **игнорируются**; `finish_reason`: `stop` → `STOP`, `length` → `LENGTH` + «ответ обрезан», `content_filter` → `CONTENT_FILTER`, неизвестное → `UNKNOWN` (все `truncated = true`, кроме `stop`); **обрыв без `[DONE]` после первого токена → `Completed(UNKNOWN, truncated = true)`** — текст сохраняется, реконнекта нет; `usage` не обязателен и не влияет на `Completed`; неизвестные поля игнорируются (`ignoreUnknownKeys`); `2xx` без `text/event-stream` (LiteLLM ответил обычным JSON) → `Failed(Unknown(200))` — зафиксированное поведение; наружу из `:core:network` выходит только `Flow<ChatStreamEvent>`.

**Тело запроса.** `stream`/`max_tokens`/`temperature` — дефолты DTO, поэтому они **обязаны** сериализоваться в тело явно (`Json { encodeDefaults = true }` в `:core:network` DI, `API_CONTRACTS.md` §1.4.10). Без `encodeDefaults` kotlinx-serialization вырезает дефолтные поля, уходит `{"model":…,"messages":[…]}` и LiteLLM отвечает обычным JSON вместо SSE (баг «Unexpected endpoint error / Code 200»).

**Состояния одного ответа (`ChatMessageUi`, переход `Idle → Sending → Streaming → Completed | Failed | Stopped`):**

| Состояние | Условие | Что в UI | Реконнект / восстановление |
| :--- | :--- | :--- | :--- |
| `Sending` | запрос ушёл, `Delta` ещё нет (`isStreaming = true`, `text = ""`) | Пузырь «печатает…» | watchdog 30 с → `Failed(Timeout)` (до 2 попыток) |
| `Streaming` | дельты доклеиваются (троттлинг 50 мс, `buffer = 64`) | Текст растёт, кнопка `Send` заменена на `Stop` (48dp) | обрыв **после** первого токена — без реконнекта |
| `Completed` | `[DONE]` или `finish_reason` | Обычный пузырь; при `truncated = true` — подпись «ответ обрезан» / «заблокирован фильтром» | — |
| `Failed` | `ChatStreamEvent.Failed(failure)` (только **до** первого токена) | Типизированный текст + «Повторить» (`Retry`) | `Retry` убирает неудачный пузырь и повторяет промпт |
| `Stopped` | `Stop` / `ON_STOP` / удаление диалога-владельца | Сохранённый текст + подпись «остановлено» (`stopped = true`) | вручную новым `Send` |

**Ключевые решения (мультидиалоговость):**

1. Диалоги живут **в памяти сессии**: `Map<ConversationId, ChatConversation>` в `ChatViewModel`, лимит 20; `Room`/`DataStore` не трогаем, миграций нет — после убийства процесса история теряется (осознанно, Backlog).
2. Переключение — `ModalBottomSheet` **внутри** экрана: `:core:navigation` не меняется, новый роут не вводится (`AppNavigator.toChat()` без изменений).
3. `title` автогенерируется из первого промпта (≤ 40 симв.), `null` = «Новый диалог»; сортировка — `updatedAtEpochMs DESC`.
4. **Один стрим-владелец** (`CHAT_MAX_CONCURRENT_STREAMS = 1`, `activeStreamConversationId`): `SelectConversation` стрим **не** отменяет, `Send` в другом диалоге игнорируется с `ShowStreamBusy`, удаление диалога-владельца отменяет стрим (`stopped = true`).
5. Троттлинг 50 мс + `buffer(64)` — State не перерисовывается на каждый токен, но и не отстаёт от потока.
6. Лимиты памяти: ≤ 40 сообщений на диалог (старые отбрасываются), ≤ 20 сообщений в контексте запроса, ≤ 8000 символов на сообщение.
7. Demo Mode — эхо-ответ «токенами» каждые 60 мс после 800 мс: весь UX стрима (включая `Stop` и обрезку) репроducible без сети.

**Инварианты (в т.ч. безопасности):** API-токен читается из `SecretStore` **в момент вызова** и не попадает в `State`, `toString()`, логи и сообщения об ошибках; URL — только через `HttpsUrlValidator` (https-only), хосты и ключи не хардкодятся; SSE открыт **только** в `:core:network` (`callbackFlow` + `RealEventSource`, не Retrofit) и привязан к `viewModelScope`, `EventSource.cancel()` в `awaitClose`; `CancellationException` пробрасывается всегда; `onStart()`/`onStop()` идемпотентны; идентификаторы создаёт `ChatIdFactory` (не VM); строки — только `strings.xml` модуля; цвета — только токены `:core:designsystem`; новых ключей DataStore и миграций схемы — 0. **Риск вне нашего кода:** при включённой буферизации nginx/traefik токены приходят одним пакетом (`Accept-Encoding: identity` обязателен, на стороне админа нужен `proxy_buffering off` для `/v1/chat/completions`) — в приложении не обходится.

**Режим дизайна: `Zero-Design`.** Только локальные `@Composable` в `:feature:chat.ui` на токенах `:core:designsystem` (`AppSpacing`, `AppRadius`, `AppSize.minTouchTarget = 48dp`, `MaterialTheme.colorScheme`) + существующие `DemoModeBanner`/`StatusChip`; новых токенов и hex-литералов нет.

**Тестовая стратегия:** `ChatUiText` — чистый маппинг без Compose и Robolectric (`failureRes`, `failureCodeArg`, `isEmpty`, `canSend`, `isStreamingElsewhere`, `noticeRes`, `suggestionRes`); VM — JUnit 5 + MockK + Turbine + `orbit-test` + `kotlinx-coroutines-test` (ждать через `stateFlow.first { … }`); обязательные кейсы мультидиалоговости: `SelectConversation` не отменяет стрим, `Send` при чужом стриме → `ShowStreamBusy`, удаление владельца → `stopped = true`, лимит 20 диалогов; SSE — `MockWebServer` с укороченными таймаутами (обязательные тесты: реконнект `retryWhen` **только** до первого токена и закрытие стрима при отмене scope; плюс `[DONE]`, `finish_reason = length`, обрыв без `[DONE]`, `delta.content = null`, keep-alive). Проверки этапов: `./gradlew :core:model:test :core:network:testDebugUnitTest --quiet`, `./gradlew :feature:chat:testDebugUnitTest --quiet`, `./gradlew testDebugUnitTest --continue` (JDK 17).

## 4. 🔗 Связанные таргеты и контракты (Cross-Platform Links)

- **Затронутый таргет:** только `android`.
- **Контракты (сигнатуры не дублируем):** `API_CONTRACTS.md` — §1 (строка `POST /v1/chat/completions` + `GET /v1/models`, заголовки и SSE-профиль), §1.3 (границы и что отложено), §1.4 (формат SSE-чанка), §1.5 (маппинг кодов → `ChatStreamEvent`), §2.1 (`ChatMessage`/`ChatConversation`/`ChatStreamEvent`/DTO/`ChatState`/`ConversationUi`/`ChatMessageUi`), §2.2 (`LiteLlmChatStreamClient`, `LiteLlmModelsProbe`, `@Sse`, `ChatRepository`, `ChatIdFactory`, `ChatViewModel`, `ChatRoute`/`ChatScreen`/`ChatUiText`), §2.3 (интенты/сайд-эффекты/состояния ответа), §2.4 (`ChatLimits`).

| Модуль | Вклад в домен |
| :--- | :--- |
| `:core:model` | `ChatLimits` (все константы таблицы выше), `ChatRole`, `ConversationId`, `ChatMessage`, `ChatConversation`, `ChatStreamEvent`, `ChatFinishReason` |
| `:core:network` | DTO чата, `@Sse`-профиль (третий `OkHttpClient`), `LiteLlmChatStreamClient` (SSE), `LiteLlmModelsProbe`, `ChatModelsResult` |
| `:feature:chat` | domain/data/presentation фичи, `ChatViewModel` с диалогами в памяти, `ChatScreen` + `ModalBottomSheet` |
| `:core:navigation` | `ChatRoute` — **без изменений** (`:core:navigation` в Итерации 3 не правится) |
| `:app` | `composable<ChatRoute>` вместо `ComingSoonScreen`, зависимость на `:feature:chat` |
| `:core:designsystem` | Токены spacing/radius/size, `DemoModeBanner`, `StatusChip` (Zero-Design, новых токенов нет) |
