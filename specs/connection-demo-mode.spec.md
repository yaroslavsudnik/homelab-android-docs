# `connection-demo-mode.spec.md` — Подключение сервисов и Demo Mode (`:feature:connection`)

## 1. ⚡ Паспорт домена и Таблица жестких цифр/лимитов (Quick Reference)

| Параметр / Политика | Значение | Источник факта | Где применяется / Бизнес-смысл |
| :--- | :--- | :--- | :--- |
| `SCHEME_POLICY` | **`https-only`** (http, localhost, IP-литералы, `user:pass@` запрещены) | Итерация 1 | `HttpsUrlValidator` в `:core:model` — запрос не уходит на небезопасный адрес |
| `TEST_CONNECTION_TIMEOUT_CONNECT` | **5000 мс** | Итерация 1 | `NetworkClientFactory` (`:core:network`), connect |
| `TEST_CONNECTION_TIMEOUT_READ` | **10000 мс** | Итерация 1 | `NetworkClientFactory`, read |
| `TEST_CONNECTION_TIMEOUT_WRITE` | **5000 мс** | Итерация 1 | `NetworkClientFactory`, write |
| `DEMO_MODE_ARTIFICIAL_DELAY` | **800 мс** | Итерация 1 | `DemoConnectionRepository` — имитация сетевой задержки |
| `DEMO_MODE_ENABLED_BY_DEFAULT` | **`true`** | Итерация 1 |Первый запуск: приложение работает без сервера |
| `URL_DEBOUNCE_MILLIS` | **300 мс** | Итерация 1 |Валидация URL в ViewModel (`debounce`), текст в поле — мгновенно |
| `URL_MIN_LENGTH` / `URL_MAX_LENGTH` | **10 / 2048** символов | Итерация 1 | `ConnectionLimits` + `HttpsUrlValidator` |
| `API_KEY_MIN_LENGTH` / `API_KEY_MAX_LENGTH` | **10 / 512** символов | Итерация 1 |Валидация API Key / пароля AdGuardHome |
| `API_KEY_MASK_VISIBLE_CHARS` | **4** | Итерация 1 | `ServiceUiState.toString()` — только последние 4 символа |
| `CONNECTION_CHECK_CACHE_TTL` | **300000 мс (5 мин)** | Итерация 1 | `ConnectionStatusCache` — успешный статус без повторного запроса |
| `MAX_RETRIES_CONNECTION` | **3** | Итерация 1 | `RetryPolicy` — только IO / timeout / 5xx, `4xx` не ретраятся |
| `RETRY_BASE_DELAY_MILLIS` / `RETRY_BACKOFF_MULTIPLIER` / `RETRY_JITTER_RATIO` | **500 мс / 2.0 / 0.2** | Итерация 1 | Технические константы backoff в `RetryPolicy` |
| `DATASTORE_SCHEMA_VERSION` | **1** | Итерация 1 | `:core:datastore` — явные `DataStoreMigration`, без деструктивного фолбэка |

## 2. 🎯 Суть домена и Пользовательские сценарии (User Flows)

Домен: первый и единственный экран первого запуска. Пользователь подключает два **независимых** внешних self-hosted сервиса — **LiteLLM** (OpenAI-совместимый прокси, проверка `GET {base}/v1/models`) и **AdGuardHome** (Control API v1, проверка `GET {base}/control/status`) — либо остаётся в **Demo Mode**, который включён по умолчанию. Экран **никогда не блокирует вход**: пустой блок сервиса — легальное состояние, а не ошибка.

1. **Первый запуск (Demo ON).** Приложение стартует с `demoMode = true`, оба сервиса `Empty`, на карточках чип «DEMO». «Проверить» отвечает `Connected` через ~800 мс **без единого сетевого вызова**; «Продолжить» ведёт на `DashboardRoute`.
2. **Настройка LiteLLM.** Ввод Base URL (debounce 300 мс → валидация) → ввод API Key (≥ 10 символов) → `Save` (URL в DataStore, ключ в Tink) → `TestConnection` → `Checking` → `Connected` + латентность, либо `Error` с причиной (`401` → «Неверный ключ», `404` → «Неверный Base URL», timeout → «Превышено время ожидания»).
3. **Настройка AdGuardHome.** Аналогично: Base URL + логин + пароль (Basic-auth). Проверка и сохранение **не зависят** от состояния LiteLLM — можно настроить только AdGuardHome.
4. **Только один сервис (Partial Configured).** LiteLLM `Connected`, AdGuardHome `Empty` — легальное состояние, переход на дашборд разрешён.
5. **Переключение Demo → Real.** После успешной проверки человек выключает `Switch` Demo Mode: `ConnectionRepositoryRouter` через `flatMapLatest` переключает источник на `RealConnectionRepository` **без пересоздания ViewModel**; последующие проверки идут в сеть.
6. **Возврат в Demo Mode.** Тогл `ON` возвращает демо-источник; сохранённые реальные URL/секреты **не удаляются** (Demo влияет только на сетевые вызовы).

**Альтернативные ветки:**
- **«Продолжить без проверки»** — `TextButton` внизу экрана: переход на `DashboardRoute` без валидации обоих сервисов (экран не блокирует вход).
- **`ClearService`** — очищает URL + секрет **только** выбранного сервиса; второй остаётся нетронутым.
- **Оффлайн** — глобальный Snackbar «Нет соединения с интернетом» + `Retry`; Demo Mode остаётся доступен.
- **Информация** — иконка в TopAppBar открывает bottom sheet с пояснением про Demo Mode (одноразовый `SideEffect`).

## 3. 🛡️ Бизнес-инварианты и Матрица пограничных состояний (Edge Cases & States)

| Состояние | LiteLLM | AdGuardHome | Demo Mode | Общий экран |
| :--- | :--- | :--- | :--- | :--- |
| **Loading** | Секция в скелетоне | Секция в скелетоне | Ещё не прочитан → UI считает `ON` (fail-safe) | Скелетоны 2 карточек + `LinearProgressIndicator` под TopAppBar |
| **Empty (per-service)** | Поля пусты, чип `Idle`, «Проверить» disabled | Независимо: поля пусты, чип `Idle` | Может быть `ON` или `OFF` | Второй сервис может быть `Empty`, пока первый `Connected` |
| **Error: таймаут** | «Превышено время ожидания», кнопка «Повторить» | То же независимо | `OFF` (или `ON` — тогда fake-успех) | Snackbar не обязателен; ошибка живёт в секции |
| **Error: 401/403** | `401` «Проверьте ключ», `403` «Доступ запрещён» (без retry) | `401` «Неверный логин/пароль», `403` «Доступ запрещён» | `OFF` | Текст ошибки **разный** для каждого кода — не общий «Ошибка» |
| **Error: 5xx** | «Сервис недоступен» (до 3 попыток, backoff 500 мс ×2, jitter 20%) | То же независимо | `OFF` | Snackbar + `Retry`, Demo Mode остаётся доступен |
| **Error: невалидный URL** | Подсказка под полем (`NOT_HTTPS` / `IP_LITERAL` / `LOCAL_HOST` / `TOO_SHORT`), «Проверить» disabled | То же независимо | `ON` или `OFF` | Запроса **не было**; локальная валидация, `Error.InvalidUrl` |
| **Demo Mode** | Поля замаскированы/`dimmed`, но редактируемы; Test Connection = fake success 800 мс | То же независимо | `ON`, чип «DEMO» на каждой карточке | Подпись «Демо-проверка»; сеть не используется |
| **Partial Configured** | `Connected` | `Empty` (или наоборот) | Любой | Легальное состояние: Continue to dashboard разрешён |

Инварианты: `Save`/`TestConnection`/`ClearService` действуют **только** на один `ServiceKind`; секрет читается из Tink-хранилища в момент вызова, никогда не логируется и не попадает в State/кэш (`secretDraft` очищается после `Save`/`TestConnection`); `CancellationException` всегда пробрасывается; ни один хост/IP/ключ не хардкодится.

**Визуальные состояния `StatusChip` (одна карточка = один независимый статус):**

| `ServiceStatusUi` | Подпись | Визуал / правила |
| :--- | :--- | :--- |
| `Idle` | «Не проверено» | `surfaceVariant` / `onSurfaceVariant`; «Проверить» disabled, если URL пуст |
| `Checking` | «Проверяем…» | `secondaryContainer` + `CircularProgressIndicator` 16dp; поля `readOnly`, кнопка disabled |
| `Connected` | «Подключено» | `tertiaryContainer` + иконка-галочка; метаданные «Проверено N мин назад · X мс» |
| `Error` | Причина (`401`/`403`/`404`/timeout/5xx) | `errorContainer` + supporting text под полем + `TextButton` «Повторить» |

## 4. 🔗 Связанные таргеты и контракты (Cross-Platform Links)

- **Затронутый таргет:** только `android` (`backend`, `web`, `infra` в Итерации 1 не затрагиваются).
- **Контракты:** `API_CONTRACTS.md` — LiteLLM `GET {base}/v1/models` (Bearer, `200/401/403/404/429/5xx`), AdGuardHome `GET {base}/control/status` (Basic, `200/401/403/404/5xx`), маппинг в `ConnectionFailure` (п. 1.2).
- **Дизайн:** Material 3 (Compose); навигация — 3 вкладки MVP `Dashboard` / `Chat` / `Connection`.
- **Политика безопасности:** секреты — только Tink AEAD (AES256-GCM, keyset под мастер-ключом `android-keystore://homelab_tink_master_key`) в `:core:datastore`; `EncryptedSharedPreferences` **не используется**; никакие ключи в репозитории не хранятся.

**Связанные модули:**

| Модуль | Роль в домене |
| :--- | :--- |
| `:core:model` | `ServiceKind`, `ConnectionFailure`, `HttpsUrlValidator`, `ConnectionLimits` |
| `:core:datastore` | `SettingsRepository`, `SecretStore`, `DemoModeProvider` (Tink AEAD) |
| `:core:network` | `LiteLlmProbe`, `AdGuardProbe`, `RetryPolicy`, `ConnectionStatusCache` |
| `:feature:connection` | `ConnectionState`, `ServiceUiState`, `ConnectionIntent`, `ConnectionRepositoryRouter` |
| `:core:navigation` | `ConnectionRoute`, `DashboardRoute`, `AppNavigator` |
| `:core:designsystem` | токены (spacing 4/8/12/16/24/32, радиусы 16/12/8), `StatusChip`, `ServiceSectionCard`, `PasswordField`, `DemoModeBanner` |
