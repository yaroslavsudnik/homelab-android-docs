# `dashboard.spec.md` — Главный экран статуса сервисов (`:feature:dashboard`, Итерация 2)

## 1. ⚡ Паспорт домена и Таблица жестких цифр/лимитов (Quick Reference)

| Параметр / Политика | Значение | Источник факта | Где применяется / Бизнес-смысл |
| :--- | :--- | :--- | :--- |
| `DASHBOARD_POLL_INTERVAL_MS` / `DASHBOARD_REFRESH_ON_RESUME_MAX_AGE_MS` | **`30_000` мс / `15_000` мс** | Настоящая спецификация | Тик поллинга (только в `STARTED`) и немедленный refresh-on-resume в `DashboardViewModel` |
| `DASHBOARD_CACHE_TTL_MS` / `DASHBOARD_STALE_AFTER_MS` | **`60_000` мс / `120_000` мс** | `API_CONTRACTS.md` §2.4 | TTL `DashboardStatusCache` (свежий снапшот без сети) и порог пометки «Устарело N мин» |
| Readiness-таймауты `READINESS_CONNECT / READ / WRITE` | **`3000 / 5000 / 3000` мс** | `API_CONTRACTS.md` §1 | Отдельный `@Readiness` `OkHttpClient`/`Retrofit`; `TEST_CONNECTION_*` = `5000/10000/5000` **не меняются** |
| Путь readiness LiteLLM | **`/health/readiness`** (fallback `/health/liveliness` **только** на `404`) | Настоящая спецификация | `HEALTH_PATH` (значение исправлено), `LIVELINESS_PATH`; ≤ 2 HTTP-запроса за тик, `latencyMs` при fallback = сумма обоих |
| `DASHBOARD_MAX_RETRIES` (+ backoff) | **`1` попытка**; 500 мс ×2.0, jitter 0.2; `4xx` — **0** ретраев | `API_CONTRACTS.md` §1, §2.4 | `RetryPolicy(maxAttempts = 1)` — ровно один запрос на тик; дефолтный backoff не срабатывает |
| `DASHBOARD_MAX_PARALLEL_PROBES` | **`2`** | `API_CONTRACTS.md` §2.4 | `Semaphore` в `RealDashboardRepository`: LiteLLM + AdGuardHome одновременно |
| `DASHBOARD_MAX_SERVICE_CARDS` | **`4`** | `API_CONTRACTS.md` §2.4 | Предел карточек; пагинации нет, `LazyColumn` с `key = { it.kind }` |
| `DEMO_MODE_ARTIFICIAL_DELAY_MS` | **`800` мс** | Итерация 1 (существующая константа) | `DemoDashboardRepository`: fake-success без сети, поллинга в Demo нет |
| Окно «ключ проверен» (`CONNECTION_CHECK_CACHE_TTL_MS`) | **`300_000` мс (300 с)** | Итерация 1 (существующая), новой константы нет | Бейдж «ключ не проверен» на карточке LiteLLM, если нет свежего успеха Test Connection |
| «Сконфигурирован» сервис / миграции | `baseUrl` непустой **И** `hasSecret == true`; новых ключей DataStore и миграций — **0** | `API_CONTRACTS.md` §2.2, §2.4 | `DashboardRepository.configuredServices`; дашборд читает только существующие `ServiceSettings` |

## 2. 🎯 Суть домена и Пользовательские сценарии (User Flows)

**Назначение.** Read-only главный экран после настройки подключения: по одной readiness-карточке на сервис (**LiteLLM** и **AdGuardHome** — обе карточки входят в MVP, AdGuardHome не откладывается), с `version`/`protection_enabled`, латентностью, типизированной причиной ошибки и автообновлением поллингом каждые 30 с только пока экран в `STARTED`.

**Границы итерации (отложено в `3. Backlog`):** Room-персистентность снапшотов и uptime-график 24 ч; фоновый опрос WorkManager и push; write-операции AdGuard Control API (protection on/off, пауза блокировки); метрики LiteLLM (модели, spend/usage, `/key/info`, бюджеты); кастомные health-check URL и ручная сортировка карточек; виджет и Quick-Settings Tile; фокус на конкретном сервисе после `toConnection(kind)` (параметр зарезервирован). `backend` / `web` / `infra` не затрагиваются.

**Happy Path.** Тап по вкладке `Dashboard` → `isInitialLoading = true`, два скелетона → `DemoModeGate.isDemo` читается eagerly (fail-safe `true`) → каждый сервис проверяется на «сконфигурирован» (`baseUrl` непустой **и** `hasSecret`) → снапшот свежее 60 с рисуется из `DashboardStatusCache` без сети, иначе параллельно (семафор на 2): `GET {litellm_base_url}/health/readiness` **без `Authorization`** (при `404` — один fallback на `/health/liveliness`) и `GET {adguard_base_url}/control/status` с Basic → чип `CONNECTED`, «Только что · N мс», у AdGuardHome `version` + «Защита вкл/выкл», у LiteLLM бейдж «ключ не проверен», если успех Test Connection старше 300 с → запись в кэш → тик каждые 30 с; `PullToRefreshBox` и кнопка «Повторить» делают один внеплановый опрос (второй параллельный не запускается); уход с экрана (`ON_STOP`) отменяет корутину.

**Альтернативные ветки:**
1. **Возврат на экран.** Если снапшот старше 15 с — refresh сразу в `onStart()`, иначе ждём ближайший тик.
2. **Ручная перезагрузка.** `DashboardIntent.Refresh` (PullToRefresh / «Повторить») — один опрос, `isRefreshing = true`, тонкий индикатор в `TopAppBar` во время фонового поллинга.
3. **Тап по карточке / Empty CTA.** `OpenConnection(kind)` → `NavigateToConnection(kind)` → `AppNavigator.toConnection(kind)`; при полностью пустом экране — `OpenConfigureConnection` → `toConnection(null)`.
4. **Переключение Demo ↔ Real** на экране Connection: `DashboardRepositoryRouter` меняет источник через `flatMapLatest` **без пересоздания ViewModel**, сразу выполняется `loadSnapshot()`.
5. **Частичная конфигурация.** Один сервис сконфигурирован, второй `Idle` («Не подключён») — легальное состояние, карточки независимы.

## 3. 🛡️ Бизнес-инварианты и Матрица пограничных состояний (Edge Cases & States)

| Состояние | Условие | Что показывает UI | Реакция / восстановление |
| :--- | :--- | :--- | :--- |
| **Loading** | `isInitialLoading = true` (первый вход, кэш пуст) | Ровно 2 скелетона карточек; чипы не рисуем | По первому снапшоту `isInitialLoading = false`; повторные тики скелетоны не возвращают |
| **Empty** | нет ни одного сконфигурированного сервиса | Карточки `Idle` «Не подключён» + CTA «Настроить подключение» | `OpenConfigureConnection` → `ConnectionRoute`; после сохранения карточки становятся readiness-живыми |
| **Error / Offline** | пер-сервис: `Failed(...)`; полный offline: **все** сконфигурированные дали `Failed(Network\|Timeout)` | Чип `ERROR` + типизированная причина; `5xx` → `DEGRADED` → чип `ERROR` «Сервис недоступен (code)»; при полном offline — **один** Snackbar «Нет соединения с интернетом» + последний снапшот с пометкой «Устарело N мин» (> 120 с) | `401/403/404/429` — без ретрая (кнопка «Повторить»); timeout/`IOException` — следующий тик или «Повторить»; `Failed` в кэш не пишется |
| **Demo Mode** | `demoMode = true` (fail-safe до первого эмита) | Fake-success обоих сервисов через 800 мс, `version = "demo"`, `protectionEnabled = true`; DEMO-чип + `dimmed = 0.72f`; **ноль сетевых вызовов**, поллинга нет | Тогл на Connection переключает репозиторий без пересоздания VM и сразу делает `loadSnapshot()` |

**Состояния одной карточки (`ServiceStatusUi` → чип `StatusChip`):**

| `ServiceStatusUi` | Подпись | Визуал / правило |
| :--- | :--- | :--- |
| `Idle` | «Не подключён» | Сервис не сконфигурирован (`baseUrl` пуст или секрета нет) — сетевого вызова нет |
| `Checking` | «Проверяем…» | Первый опрос/refresh в полёте; при фоновом тике вместо него — индикатор в `TopAppBar` |
| `Connected` | «Подключено» | `Ready`: «Только что · N мс»; у AdGuardHome `version` + «Защита вкл/выкл»; у LiteLLM бейдж «ключ не проверен» |
| `Degraded` | «Сервис недоступен (code)» | `5xx`; маппится на `ServiceStatusChip.ERROR` (новых чипов нет) |
| `Error` | Типизированная причина (`401`/`403`/`404`/`429`/timeout/`Network`); `401` от LiteLLM — аномалия ingress/proxy, а не неверный ключ (readiness идёт без `Authorization`) | Чип `ERROR` + supporting text + `TextButton` «Повторить» |

**Ключевые решения:**

1. Readiness ≠ аутентификация: `/health/readiness` LiteLLM **не проверяет ключ** (публичный эндпоинт; `/health` — аутентифицированный model-health, тратит токены и не используется), поэтому зелёный чип никогда не означает «ключ рабочий» — за это отвечает только бейдж «ключ не проверен» (окно 300 с от успеха Test Connection на экране Connection).
2. Отдельный readiness-профиль клиентов (`3000/5000/3000`, `maxAttempts = 1`) введён, чтобы тик каждые 30 с не «съедался» десяти­секундным Test-Connection-таймаутом; `TEST_CONNECTION_*` остаются нетронутыми.
3. `PullToRefreshBox` — поверх поллинга, а не вместо него: ручной refresh не отменяет и не дублирует тик (один опрос в полёте).
4. Поллинг только в `STARTED`: фоновая работа приложения, WorkManager и уведомления — вне итерации.
5. Кэш только успешных и `Degraded`-исходов (TTL 60 с): `Failed` не кэшируется, иначе восстановление сервиса не увидели бы ни тик, ни «Повторить».
6. AdGuardHome-карточка остаётся в MVP (её готовность проверяется самим readiness-запросом с Basic, поэтому бейдж «ключ не проверен» для неё не вводится).
7. Demo Mode — fake-success 800 мс с `dimmed = 0.72f` и DEMO-чипом: экран можно показать и протестировать без единого сетевого вызова.
8. Никакой персистентности истории: снапшот живёт в памяти процесса, график за 24 ч — Backlog.

**Инварианты (в т.ч. безопасности):** `configured` = `baseUrl` непустой **И** `hasSecret`; readiness LiteLLM — строго `GET {litellm_base_url}/health/readiness` **без `Authorization`**, fallback на `/health/liveliness` **только** при `404` (≤ 2 запроса за тик, без ретрая); `401/403` трактуются как аномалия ingress/proxy и дают `ERROR` с существующим текстом (новых строк нет), поэтому бейдж «ключ не проверен» обязателен при отсутствии свежего успеха за 300 с; `markVerified` вызывается **только** для `ADGUARD_HOME`; секреты читаются из Tink (`SecretStore`) в момент вызова и не попадают в `State`, кэш и логи; порядок карточек фиксирован (`LITELLM`, `ADGUARD_HOME`), длина ≤ 4; поллинг живёт **только** в `STARTED` (`onStart()`/`onStop()` идемпотентны); один опрос в полёте; `4xx` не ретраятся; `CancellationException` пробрасывается всегда; хосты и ключи не хардкодятся; новых ключей DataStore и миграций схемы нет.

**Режим дизайна: `Zero-Design`.** Только существующие компоненты `:core:designsystem` (`ServiceSectionCard`, `StatusChip`, `DemoModeBanner`) и токены spacing/radius; `DEGRADED` маппится на `ServiceStatusChip.ERROR`, новых визуальных статусов и компонентов нет.

**Тестовая стратегия:** `DashboardUiText` — чистый маппинг без Compose и Robolectric (`chipStatus`, `failureRes`, `isKeyUnverified`, `isEmpty`, `latencyLabel`, `capturedLabel`); VM/репозитории — JUnit 5 + MockK + Turbine + `orbit-test` + `kotlinx-coroutines-test` (ждать состояние через `stateFlow.first { … }`, не `advanceUntilIdle()`); probes/кэш — `MockWebServer` с укороченными `NetworkTimeoutConfig` и `maxAttempts = 1` (кейсы: `200` без `Authorization`, `5xx → Degraded`, `429` без ретрая, `404 → liveliness 200 → Ready`, `404 → liveliness 503 → Degraded`, `404 → liveliness 404 → Failed(NotFound)`, `401` без fallback (`requestCount == 1`), TTL 60 с, `Failed` не кэшируется); `DashboardScreen` — `@Preview` light/dark, `nowEpochMs` параметром. Проверки этапов: `./gradlew :core:model:test :core:network:testDebugUnitTest --quiet`, `./gradlew :feature:dashboard:testDebugUnitTest --quiet`, `./gradlew testDebugUnitTest detekt --continue`.

## 4. 🔗 Связанные таргеты и контракты (Cross-Platform Links)

- **Затронутый таргет:** только `android`.
- **Контракты (сигнатуры не дублируем):** `API_CONTRACTS.md` — §1 (эндпоинты readiness-пробов и профили таймаутов), §1.2.1 (readiness-маппинг кодов в карточку), §1.3 (границы ответственности и что отложено), §2.1 (модели `ReadinessResult`/`DashboardSnapshot`/`DashboardState`/`ServiceCardUi`), §2.2 (пробы, кэш, репозитории, VM, `AppNavigator.toConnection`, `@Readiness`), §2.3 (интенты/сайд-эффекты), §2.4 (`DashboardLimits`).

| Модуль | Вклад в домен |
| :--- | :--- |
| `:core:model` | `DashboardLimits` (все константы таблицы выше), `ServiceKind`, `ConnectionFailure` |
| `:core:network` | `LiteLlmApi.health`, `LiteLlmHealthProbe`, `AdGuardStatusProbe`, `ReadinessResult`, `DashboardStatusCache`, `@Readiness`-профиль |
| `:feature:dashboard` | domain/data/presentation фичи, `DashboardViewModel` (поллинг), `DashboardScreen` |
| `:core:navigation` | `DashboardRoute`, аддитивный `AppNavigator.toConnection(kind)` |
| `:app` | `DashboardRoute` вместо `ComingSoonScreen`, зависимость на `:feature:dashboard` |
| `:core:designsystem` | `ServiceSectionCard`, `StatusChip`, `DemoModeBanner`, токены (Zero-Design) |
