# CHANGELOG.md — Вечный архив релизов (Release Notes)

## 📦 Release `v0.2.0` (2026-12-08) — Зафиксированные платформы: `android`
### Итерация 2 — «Дашборд статусов сервисов» (`:feature:dashboard`)
- **Readiness-слой:** `LiteLlmHealthProbe.probe` (GET `/health/readiness` без ключа, fallback `/health/liveliness` на 404) и `AdGuardStatusProbe.probe` (GET `/control/status`, Basic), `@Readiness`-квалификатор со вторым `OkHttpClient`/`Retrofit` (3000/5000/3000), `DashboardStatusCache` (ConcurrentHashMap, TTL 60 с, `Failed` не кэшируется).
- **Data-слой и роутинг:** `RealDashboardRepository` (параллельные пробы через `Semaphore`), `DemoDashboardRepository`, `DashboardRepositoryRouter` через `DemoAwareRepository`.
- **MVI и поллинг:** `DashboardViewModel` с lifecycle-хуками `onStart()`/`onStop()` — фоновый опрос каждые 30 с, refresh-on-resume при возрасте снапшота > 15 с, один опрос в полёте.
- **UI:** stateless `DashboardScreen` с `PullToRefreshBox`, `LazyColumn` по карточкам (ключ = kind), 2 скелетона только при первом входе, Empty-экран с CTA, чип фонового поллинга и DEMO-чип; `DashboardUiText` — 7 функций маппинга без Compose; `AppNavigator.toConnection(kind)` в `:core:navigation`; 43 строки в `strings.xml`.
- **Качество:** 51+ юнит-тестов (RealRepository, DemoRepository, Router, ViewModel, UiText); ветка `feature/dashboard`, все 4 этапа [x], последний коммит `68a5968`.

### Итерация 3 — «Чат с моделями LiteLLM через SSE» (`:feature:chat`)
- **Сетевой SSE-слой:** SSE-профиль OkHttp (10000/60000/15000), DTO чанков (`@Serializable`, snake_case), `LiteLlmChatStreamClient` — watchdog 1-го токена 30 с / общий 180 с, обработка `[DONE]`/`finish_reason`, обрыв без `[DONE]` → `truncated`, реконнект ≤ 2 только до 1-го токена; `LiteLlmModelsProbe`.
- **Data-слой:** `RealChatRepository` — токен из `SecretStore` в момент вызова, `HttpsUrlValidator` до сети (https-only), кэш моделей 300 с; `DemoChatRepository`; `ChatRepositoryRouter`.
- **MVI:** Orbit MVI `ChatViewModel` — мультидиалоговость в памяти сессии, один стрим-владелец `activeStreamConversationId`, троттлинг дельт 50 мс.
- **UI:** stateless `ChatScreen` + `ChatRoute` — шторка диалогов, пузыри сообщений, композер с капом 4000 символов, `ChatUiText` в `@StringRes`; wiring `composable<ChatRoute>` в `:app`; 38 строк в `strings.xml`.
- **Качество:** 34 юнит-теста `:feature:chat` зелёные, полная регрессия `testDebugUnitTest` BUILD SUCCESSFUL; ветка `feature/chat`, все 4 этапа [x], последний коммит `96d398e`.

### Итерация 4 — «Багфиксы LiteLLM и композера чата»
- **Readiness-проба:** `LiteLlmApi.health()` → `readiness()` (`/health/readiness`) + `liveliness()` (`/health/liveliness`); при 404 — fallback на liveliness, `5xx` → `Degraded`, `401/403` → `Failed` без fallback, `latencyMs` = сумма обоих запросов; +3 теста к `LiteLlmHealthProbeTest`.
- **Стриминг чата:** фикс потери `stream`/`max_tokens`/`temperature` в запросе (`Json` без `encodeDefaults = true` уходил non-streaming → `Unknown(200)`), логирование `Level.HEADERS` в debug, `completed`-guard и `restartFirstTokenWatchdog()` в SSE-клиенте; `:core:network` 85 → 90 тестов.
- **Композер и IME:** композер прижат к клавиатуре (`Scaffold` с `navigationBarsPadding().imePadding()`, `consumeWindowInsets`, скрытие `AppBottomBar` при видимой клавиатуре), Send выровнен с полем ввода, счётчик символов под `Row`; ветки `bugfix/litellm-health-readiness`, `bugfix/chat-composer-ime`, последний коммит `9d93c98`.

### Итерация 5 — «Багфикс дрожания ввода в композере чата»
- **Фикс джиттера:** `ChatViewModel.promptChanged` — синхронный `intent { reduce { … } }` без `launch(dispatchers.default)` (многопоточный дефолт ломал порядок keystrokes); `ChatComposer` — локальный `TextFieldValue` через `rememberSaveable(stateSaver = TextFieldValue.Saver)`, внешние изменения `state.prompt` подтягиваются `LaunchedEffect`.
- **Качество:** 5 новых тестов, включая регрессию порядка keystrokes на `LifoTestDispatcher` (RED подтверждён до фикса); `:feature:chat` 41 тест, failures=0; ветка `bugfix/chat-composer-jitter`, коммиты `69bfbf6` → `7691a01`.

---

## 📦 Release `v0.1.0` (2026-11-30) — Зафиксированные платформы: `android`
### Итерация 1 — «Архитектурный скелет + Connection & Demo Mode»
- **Каркас и сборка:** multi-module Gradle-скелет из 9 модулей, единый `gradle/libs.versions.toml`, convention plugins (`homelab.*`), Hilt-граф, JUnit 5, `HomelabNavHost` со стартовым `ConnectionRoute` и заглушками `DashboardRoute`/`ChatRoute` (`fef7bf8`).
- **Доменная модель и валидация:** чистые JVM-модули `:core:model`/`:core:common` с моделями подключения (`ServiceKind`, `ServiceConfig`, `ConnectionFailure`, `ConnectionTestResult` и др.), `HttpsUrlValidator` (https-only), `DispatcherProvider`, `DemoModeGate`/`DemoAwareRepository` (`fef7bf8`).
- **Шифрованное хранилище и настройки:** `EncryptedSecretStore` на Tink AEAD (AES256-GCM, keyset в Android Keystore, формат `v1:<base64>`), версионирование схемы DataStore с миграцией, per-service `SettingsRepository`, `DemoModeProvider` с дефолтом Demo Mode `ON` (`c57e89b`).
- **Сеть и probes:** `NetworkClientFactory` (таймауты 5/10/5 с, без автоматических retry OkHttp), `LiteLlmProbe` (`GET /v1/models`, Bearer) и `AdGuardProbe` (`GET /control/status`, Basic), маппинг HTTP/IO/TLS/timeout в `ConnectionFailure`, `RetryPolicy` (до 3 попыток, только IO/timeout/5xx, backoff с jitter), `ConnectionStatusCache` (TTL 300000 мс) (`4039e28`).
- **Data-слой и роутинг Demo/Real:** `RealConnectionRepository`, `DemoConnectionRepository` (delay 800 мс, без сетевых зависимостей), `ConnectionRepositoryRouter` на `flatMapLatest` по `DemoModeGate` — переключение Demo/Real в рантайме без пересоздания ViewModel (`4039e28`).
- **MVI-слой:** Orbit MVI 9.x (`ConnectionState`/`Intent`/`SideEffect`/`ViewModel`), независимые per-service состояния, debounce валидации URL 300 мс, маскирование секрета, очистка `secretDraft` после `Save`/`TestConnection`; DI-фикс биндинга `AeadProvider` (`ff5ef4e`, `0aeb3c8`).
- **UI и дизайн-токены:** M3-токены light/dark в `:core:designsystem`, stateless `ConnectionScreen` со всеми состояниями матрицы, `@Preview` light+dark, `StatusChip`/`ServiceSectionCard`/`PasswordField`/`DemoModeBanner`, `AppBottomBar` (3 вкладки Dashboard/Chat/Connection), wiring `ConnectionRoute` в `HomelabNavHost` (`ffe4433`, `615995e`, `9601884`, `ab34f02`, `b8e9e40`, `b20d56e`).
- **Качество:** 153 unit-теста зелёные, `assembleDebug` зелёный; MockWebServer-покрытие probe/retry/маппинга, orbit-test/Turbine/MockK на переходы состояний VM.
