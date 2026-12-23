# Hismes Agent - Worklog

## 2026-05-08

### Добавление DuckDuckGo провайдера
**Проблема:** Веб-поиск не работал. SearXNG возвращал 403 на облачных IP Render.

**Решение:**
1. Создан `tools/web_providers/duckduckgo.py` — провайдер с ddgs библиотекой и HTTP fallback
2. Обновлён `tools/web_tools.py` — добавлена поддержка DuckDuckGo
3. Обновлён `run_hismes.py` — DuckDuckGo как бэкенд по умолчанию

**Коммиты:**
- `84d49a07` — feat: Add DuckDuckGo web search provider
- `2fb2e145` — fix: DuckDuckGo provider with HTTP fallback

### Диагностика веб-поиска
**Проблема:** После добавления DuckDuckGo поиск всё равно не работал. В логах только `SyntaxWarning`.

**Анализ:**
- Логи Hermes идут в файлы (`~/.hermes/logs/`), а не в stdout
- Render показывает только stdout
- Нет видимости вызывается ли инструмент вообще

**Решение:**
- Добавлены `print(..., flush=True)` в ключевых местах для видимости в логах Render:
  - `run_hismes.py` — при создании config.yaml
  - `web_tools.py` — в `check_web_api_key()`
  - `duckduckgo.py` — при каждом поиске

**Коммит:** `f69babc6` — debug: add stdout logging for Render diagnostics

### Создание документации
- `PROJECT_CONTEXT.md` — контекст проекта
- `WORKLOG.md` — история изменений
- `CLAUDE.md` — guidelines для coding
- Добавлено правило: автоматически обновлять WORKLOG.md после значимых изменений

**Коммит:** `f4783018` — docs: add PROJECT_CONTEXT.md, WORKLOG.md, CLAUDE.md

### Web backend не обновлялся из существующего конфига
**Проблема:** В логах `configured backend='searxng'` вместо `duckduckgo`.

**Причина:** `hismes-memory` репозиторий содержал старый `config.yaml` с `searxng`. Код добавлял web конфиг только если его нет — существующий не перезаписывался.

**Решение:** В `run_hismes.py` изменена логика — всегда обновлять `web.backend` и `web.search_backend` на актуальное значение.

**Коммит:** `85efbd8e` — fix: always update web backend in config.yaml

### Включён auto-deploy на Render
**Изменение:** Добавлен `autoDeploy: true` в `render.yaml`.

**Коммит:** `fb0e5180` — feat: enable autoDeploy on Render

### HERMES_HOME не использовался из переменной окружения
**Проблема:** Hermes не находил конфиг — `~/.hermes/config.yaml` отсутствует.

**Причина:** 
- В render.yaml была переменная `HISMES_HOME`, а не `HERMES_HOME`
- Код использовал `Path.cwd() / ".hismes"` вместо значения из env
- На Render `cwd()` = `/opt/render/project/src/`, а не `/app`

**Решение:**
1. В `run_hismes.py` — читать `HERMES_HOME` из окружения
2. В `render.yaml` — установить `HERMES_HOME=/app/.hismes`
3. Добавлено логирование `HISMES_HOME` при старте

**Коммит:** `a4a7acfd` — fix: use HERMES_HOME from env, set correct path in render.yaml

### Веб-поиск заработал!
**Результат:** После фикса HERMES_HOME, веб-поиск работает через Tavily.

**Нюанс:** Render переопределяет `HERMES_HOME` на `/opt/render/project/data` (их стандартный persistent путь). Это нормально — главное что конфиг создаётся в правильном месте.

**Коммит:** `9fe54810` — debug: add config file verification logging

---

## 2026-05-11

### Bundled skills не копировались при старте
**Проблема:** Скиллы не загружались на Render, т.к. `HERMES_HOME/skills/` был пуст.

**Причина:** Bundled skills (из `./skills/` репозитория) не копировались автоматически в `HERMES_HOME/skills/`. Hermes ожидает скиллы именно в `HERMES_HOME/skills/`, а не в директории с исходным кодом.

**Решение:**
1. Добавлена функция `copy_bundled_skills()` в `run_hismes.py`
2. Функция копирует все скиллы из `./skills/` в `$HERMES_HOME/skills/` при старте
3. Копирование происходит только если целевая директория пуста (не перезаписывает существующие)
4. Копирование идёт после клонирования memory, чтобы скиллы из памяти имели приоритет

### MCP конфигурация не сохранялась
**Проблема:** MCP серверы не работали после перезапуска.

**Причина:** MCP конфигурация должна храниться в `config.yaml` под ключом `mcp_servers`, но этот ключ не добавлялся при создании конфига.

**Решение:**
1. Добавлен ключ `mcp_servers: {}` в базовую конфигурацию
2. При объединении с существующим конфигом MCP сохраняется

### Архитектура скиллов
**Важное понимание:**
- Hermes загружает скиллы из `$HERMES_HOME/skills/` при старте
- Bundled skills (в репозитории) — это "seed" для установки
- User skills хранятся в hismes-memory репозитории
- MCP конфигурация хранится в `config.yaml` под ключом `mcp_servers`

### Конфликт путей HERMES_HOME на Render
**Проблема:** Конфиг, скиллы и MCP настройки терялись между перезапусками.

**Причина:** 
- Render автоматически устанавливает `HERMES_HOME=/opt/render/project/data` (их preset для persistent storage)
- В `render.yaml` было указано `HERMES_HOME=/app/.hismes` — конфликт!
- Memory repo клонировался в `cwd()/hismes-memory-repo` вместо `HERMES_HOME`
- Hermes использовал свой `HERMES_HOME`, а `run_hismes.py` — другой путь

**Решение:**
1. Убрано явное задание `HERMES_HOME` в `render.yaml` — пусть Render управляет
2. Добавлена переменная `HISMES_DATA_DIR` для явного переопределения если нужно
3. Memory repo теперь клонируется ВНУТЬ `HERMES_HOME/memory-repo` для персистентности
4. Добавлены комментарии в код и `render.yaml` с объяснением архитектуры путей

**Ключевые изменения в `run_hismes.py`:**
```python
# Приоритет путей:
# 1. HISMES_DATA_DIR - явная переменная для data directory
# 2. HERMES_HOME - стандартная переменная Hermes (Render preset)
# 3. cwd()/.hismes - fallback для локальной разработки

# Memory repo - ВНУТЬ HERMES_HOME для персистентности
HISMES_MEMORY_REPO = HISMES_HOME / "memory-repo"
```

**Результат:** Все данные (config.yaml, skills, MCP, memories, sessions) теперь в одном месте — `/opt/render/project/data/`

---

## TODO / Известные проблемы

1. ~~**Веб-поиск:**~~ ✅ Заработал через Tavily
2. ~~**Скиллы не загружались:**~~ ✅ Исправлено копированием bundled skills
3. ~~**MCP конфигурация терялась:**~~ ✅ Исправлено сохранением mcp_servers в config.yaml
4. ~~**Пути на Render:**~~ ✅ Исправлено использование HERMES_HOME от Render
5. **Telegram polling conflict:** Предупреждение о конфликтующих инстансах (возможно старый инстанс не остановился)

---

## 2026-05-11 (продолжение)

### Hardcoded пути ~/.hermes
**Проблема:** Некоторые файлы использовали hardcoded путь `~/.hermes` вместо `HERMES_HOME` из переменной окружения.

**Исправлено:**
1. `auto_model.py:254` - теперь использует `get_hermes_home()` с fallback на `~/.hermes`
2. `mcp_serve.py` - уже использует `get_hermes_home()` через try/except
3. `mcp_tool.py` - уже использует `HERMES_HOME` из env с fallback

**Коммит:** `fix: use HERMES_HOME in auto_model.py`

---

## 2026-05-14

### ⭐ Fresh Start от Upstream
**Проблема:** Форк отставал от upstream на 749 коммитов и не имел общей точки слияния (diverged history).

**Решение:**
1. Создана backup ветка `backup-before-fresh-start`
2. Сохранены наши файлы во временную директорию
3. Hard reset на `upstream/main`
4. Возвращены наши файлы с адаптацией под новый upstream:
   - `run_hismes.py` — адаптирован под upstream naming (ddgs вместо duckduckgo)
   - `render.yaml` — добавлен `pip install ddgs` в buildCommand
   - `PROJECT_CONTEXT.md`, `WORKLOG.md`, `CLAUDE.md` — возвращены без изменений
   - `tools/web_providers/duckduckgo.py` — удалён (upstream уже имеет ddgs.py)

**Новые фичи из upstream:**
- Session search с LLM modes (fast/guided/summary)
- Desktop GUI улучшения
- Video generation tool
- Security fixes (shell=True removal)
- Zsh completion fixes
- И многое другое...

**Важно:** Удалён наш дубликат duckduckgo.py — upstream уже имеет ddgs.py провайдер с тем же функционалом.

---

## 2026-07-31

### ⭐ Большой merge upstream (11,453 коммита)
**Контекст:** Форк отстал от upstream на 11.5k коммитов. Сделан merge через `git merge upstream/main` с backup веткой.

**Ключевое из upstream:**
- FLUX 3 видео-генерация (`tools/flux3_video_tool.py`) через Nous Portal gateway
- Улучшения доставки видео в Telegram
- Security фиксы (SQLite, voice subprocesses)
- Новые модели: Claude Sonnet 5, Kimi K3

**Конфликты:** 328 файлов. Ключевое решение в `gateway/run.py` — взяли upstream версию + сохранили наш media fallback (4 блока для VIDEO/DOCUMENT/PHOTO/AUDIO при неудачном скачивании).

**Проблемы и решения:**
1. `UA`-конфликты в `skills/ppt/ooxml/` — взяли upstream версию (stage 3)
2. Битые f-string после скрипта-резолвера (`f"{context_note}\n\n{message_text}"` с реальным переносом строки вместо `\n`) — исправлено заменой на экранированный `\n`
3. Upstream вернул `.github/workflows/` — удалили снова (деплой через Render)

### Python 3.13 для Render
**Проблема:** Render ставил Python 3.14.3, а upstream pyproject требовал `<3.14`. Сборка падала.

**Решение:** `.python-version` = `3.13` (Render читает этот файл с высшим приоритетом).

### Secret redaction
В `run_hismes.py` добавлено `security.redact_secrets: true` (принудительно при каждом старте) — ключи не утекают в чат/логи/session JSON.

### Nous Portal auth bootstrap
**Проблема:** FLUX 3 требует OAuth login в Nous Portal; на Render нет браузера.

**Решение:** `bootstrap_nous_auth()` в `run_hismes.py` — при старте пишет `$HERMES_HOME/auth.json` из env var `HERMES_AUTH_JSON_BOOTSTRAP`. Локально: `hermes auth add nous` → скопировать JSON → env var на Render.

**GitHub token:** истёк (90 дней), выпущен новый.

---

## 2026-12-22

### ⭐ Fresh Start refresh от upstream (74,281 коммита)
**Контекст:** За 5 месяцев upstream ушёл на 74k коммитов — merge был бы непрактичен (в июле 11.5k коммитов = 328 конфликтов). Использован проверенный Fresh Start подход (см. 2026-05-14).

**Безопасность:**
- Backup: `backup-before-upstream-refresh-20261222` (HEAD июля)
- Backup: `backup-wip-drift-20261222` — снапшот ВСЕГО рабочего дерева (обнаружен дрейф: 4867 modified + 107 untracked stale файлов, накопившихся между сессиями; mode changes + удалённые строки без вставок). Если что-то пропало — смотреть там.

**Что сделано:**
1. `git reset --hard upstream/main` (6875b4abf4)
2. Возвращены: `run_hismes.py`, `render.yaml`, `PROJECT_CONTEXT.md`, `WORKLOG.md`, `CLAUDE.md`
3. `.github/workflows/` удалены снова

**⚠️ НЕ переносим media fallback патч из июля** — upstream реализовал его нативно и лучше: `plugins/platforms/telegram/adapter.py:5722` «Surface a failed media download to BOTH the user (reply asking to retry) and the agent». Старый патч привязан к несуществующей структуре кода.

**Совместимость run_hismes.py проверена:**
- `python -m hermes_cli.main gateway run` — работает (`cmd_gateway` в main.py:1503)
- `auth.json` / `config.yaml` по-прежнему в `$HERMES_HOME` (hermes_cli/auth.py:484) — Nous bootstrap совместим
- `security.redact_secrets`, `auxiliary.vision` — валидные ключи нового upstream

### OpenRouter: free-модели сменились
**Проблема:** Агент не работал — модель удалена.

**Проверка через API (openrouter.ai/api/v1/models):**
- `meta-llama/llama-3.3-70b-instruct:free` — **удалена** (осталась платная)
- `google/gemini-2.0-flash-001` (наш auxiliary vision) — **удалена**
- Free-моделей осталось 14, все с tool calling

**Замены (проверены через API, tool calling + контекст):**
- Основная: `z-ai/glm-5.3:free` (text, ctx 1M) — дефолт в `run_hismes.py:49`
- Vision: `nvidia/nemotron-3.5-super-vl:free` (text+image+video, ctx 1M) — auxiliary.vision

### Дефолт модели: роутер openrouter/free вместо хардкода
**Правка пользователя:** жёстко прописывать конкретную free-модель нельзя — список постоянно ротируется. Бот ежедневно cron-скриптом выбирает оптимальную модель и пишет её в `config.yaml`.

**Решение:**
- Дефолт `HERMES_MODEL` в `run_hismes.py` → **`openrouter/free`** — роутер OpenRouter, сам выбирает из всех актуальных free-моделей (text+image, tools, ctx 200k; проверено через API). Переживает ротацию без правок кода.
- Выбор крона при рестарте/деплое **не затирается**: `create_config_yaml()` заполняет `model.default` только если он пустой (логика уже была такой — проверено при ревью).
- `HERMES_MODEL` env var из Dashboard перекрывает дефолт кода, но существующий `model.default` не трогает.
- Vision (auxiliary) оставлен принудительным: у OpenRouter нет vision-роутера, а `nvidia/nemotron-3.5-super-vl:free` принимает text+image+video.

**Урок:** free-модели — расходный материал; в дефолты кода ставить только роутеры (`openrouter/free`), не конкретные id.

### Деплой упал: No module named 'yaml' (2026-12-23)
**Симптом:** после пуша `cd841445bf` Render собрал образ, но `python run_hismes.py` упал на строке 14 (`import yaml`) — `ModuleNotFoundError: No module named 'yaml'`.

**Root cause:** upstream **убрал pyyaml из зависимостей**. Новая схема: собственный шим `hermes_yaml.py` в корне репо + `ruamel.yaml==0.18.16` с маркером `python_version >= '3.14'` (`.python-version` у upstream = 3.14). Весь upstream-код импортирует `import hermes_yaml as yaml` (`hermes_cli/config.py:30`), скрипты `scripts/check_config_yaml_readers.py` следят, чтобы прямых `import yaml` не было. Наш кастомный `run_hismes.py` — единственное место с прямым импортом, и pyyaml-совместимый шим его не покрывает: у `hermes_yaml` нет `yaml.dump()` (только `safe_dump`), а `run_hismes.py:238` использует `yaml.dump(..., default_flow_style=False, allow_unicode=True)`.

**Решение (минимальный риск, проверено тестами):**
1. `render.yaml` buildCommand: `pip install ddgs && pip install pyyaml && pip install -e ".[messaging]"` — pyyaml ставится явно на build-этапе.
2. `run_hismes.py`: `import yaml` обёрнут в try/except ImportError → `pip install pyyaml` на месте (защита от любого сдвига окружения; тест в чистом venv прошёл).
3. Заодно `render.yaml` HERMES_MODEL: мёртвый `meta-llama/llama-3.3-70b-instruct:free` → `openrouter/free` (Blueprint sync перезаписывал бы env var при каждом деплое).

**Не делали:** переход `run_hismes.py` на `import hermes_yaml as yaml` — API шима несовместим (`dump` отсутствует), а pyyaml — проверенный путь.

### Инцидент: откат песочницы к июльскому снапшоту (2026-12-23)
Песочница откатилась к снапшоту на начало сеанса: локально HEAD = `22264b064` (июль), все коммиты Fresh Start пропали, 8072 файла дрейфа вернулись в working tree. GitHub при этом не пострадал: main = `cd841445bf`, backup-ветки на месте (проверено `ls-remote`). Восстановление: `git fetch origin && git reset --hard origin/main`. Дрейф июля сохранён в `backup-wip-drift-20261222` на GitHub.

**Урок:** после каждого значимого коммита сразу пушить; состояние песочницы не переживает recycle.

### Python версия
Upstream `.python-version` = `3.14`, pyproject теперь `>=3.11,<3.15`. Наш кастомный `.python-version` (3.13) не нужен — берём upstream'овский. `PYTHON_VERSION=3.11` env var удалён из render.yaml (конфликтовал бы).

### Telegram-адаптер не поднялся после деплоя (2026-12-23)
**Симптом:** деплой прошёл, gateway поднялся, конфиг записан (`model=openrouter/free`), но `No adapter available for telegram` → бот молчит даже на `/model`.

**Разбор по коду (upstream 6875b4abf4):**
- `create_adapter()` (`gateway/platform_registry.py:641`) возвращает None молча только при `entry is None` — остальные ветки логируют WARNING. Сообщение `No adapter available` в reconcile срабатывает и когда плагин вообще не зарегистрировался.
- Платформенные плагины грузятся лениво с **дедлайном 10s на import+register()** (`plugins.load_timeout_seconds`, дефолт в `hermes_cli/plugins_loader.py`; свежая механика — #108139, #98382). Холодный старт Render free tier (boot занял 3.5 мин) легко не укладывается: адаптер 6600+ строк + python-telegram-bot. При таймауте частично импортированный модуль выметается из sys.modules (`_evict_modules`), платформа уходит в «background retry».
- messaging extra содержит `python-telegram-bot[webhooks]==22.8` — deps в порядке; `.env`-писатель включает TELEGRAM_BOT_TOKEN и переносит существующий .env.

**Фикс:**
1. `run_hismes.py`: `plugins.load_timeout_seconds: 120` в базовый конфиг и в merge-путь (только если не задан). Устраняет таймаут на холодном старте.
2. `run_hismes.py`: диагностика перед запуском gateway в stdout Render-лога: импортируемость python-telegram-bot, наличие TELEGRAM_BOT_TOKEN (длина, не значение), имена ключей .env. stdout показывает только WARNING+, поэтому причина падения раньше была невидима.

**Если после этого бот молчит:** смотреть diagnostics-строки в логе — IMPORT FAILED → проблема deps; MISSING token → переменная слетела с Dashboard; всё OK → нужен полный лог (INFO-логи gateway идут в `$HERMES_HOME/logs/`, не в stdout).

### Errno 98 на health-сервере (2026-12-23, следующий деплой)
Диагностика подтвердила: `python-telegram-bot 22.8 imports OK`, `TELEGRAM_BOT_TOKEN present (46 chars)`, `.env` с токеном на месте. Но health-сервер упал: `OSError: [Errno 98] Address already in use` на `socketserver.TCPServer(('0.0.0.0', PORT))` — без `allow_reuse_address` рестарт на том же инстансе Render ловит TIME_WAIT от прошлой жизни, health check падает, сервис циклически перезапускается.

**Фикс:** `run_http_server` — подкласс с `allow_reuse_address = True` + до 30 ретраев по 2s с логом каждой попытки. Проверено локально: 200 на GET, второй поток при занятом порте ретраит вместо смерти процесса.

### Telegram подключился, но инстанс SIGKILL'ят через ~30с после бута (2026-12-23)
Прорыв в логе 07:28: `plugins.load_timeout_seconds=120` сработал, плагин загрузился, `Connected to Telegram (polling mode)` в 07:32:08, health-сервер поднялся без Errno 98. Но в 07:32:40 — `==> Instance restarted` от Render. В логе НЕТ ни «Signal 15» (on_signal логирует), ни «Hermes exited (code X)» → процесс убит SIGKILL'ом (OOM или инфраструктура Render). Free-план = ~512MB на инстанс; смерть ровно после warm-up (пик памяти) — главный подозреваемый OOM. Альтернатива: self-update gateway (update watcher идёт в `_start_post_connect_services`, тоже сразу после warm-up).

**Инструменты (run_hismes.py):**
1. `dump_gateway_log_tail()` — хвосты `gateway.log`/`errors.log`/`update.log` из `$HERMES_HOME/logs/` в stdout: при старте («последние слова» прошлой жизни, пережившие SIGKILL) и при смерти ребёнка.
2. `memory_watchdog()` — RSS дочернего gateway каждые 60s (чтение /proc/pid/status), предупреждение при >350MB. Рост RSS перед «Instance restarted» = доказательство OOM.

**Следующий шаг:** по данным цикла — OOM → снижать память (skills/auxiliary); update-цикл → отключить; иное → править по логу.

### OOM подтверждён (2026-12-23, цикл с RSS-watchdog)
Кривая: 0 → 146 → 240 → 294MB (по 60s), «Connected to Telegram», смерть. График RAM пользователя — пик и обнуление по кругу. Update-теория отпала: `_schedule_update_notification_watch` только читает marker-файлы `.update_pending.json`, сабпроцессов не спавнит. Free-план Render = ~512MB; финальный скачок — импорт `run_agent` + схемы тулов из boot warm-up поверх ~300MB базы.

**Фикс (create_config_yaml, оба идемпотентны, чужие ключи не затирают):**
1. `agent.gateway_startup_warmup_timeout: -1` — boot warm-up (`_warm_turn_prerequisites`: импорт run_agent + схемы всех тулов + probe + model-context) отключён; по docstring деградирует в lazy init на первом ходе.
2. `agent.disabled_toolsets: [browser, computer_use, video, video_gen, image_gen, tts, connections, project, desktop_ui, catalog, onboarding]` — тяжёлые наборы не нужны telegram-боту (память boot и каждого хода; browser тянет CDP).

**Если после этого первый ход всё равно OOM'ит** — 512MB принципиально мало для нового upstream: Render Starter (2GB) или ещё резать (279 skills каталог, session history).

### Откат на «вчерашний коммит» опроверг данными (2026-12-23)
Гипотеза пользователя: «22.12 в 14:00 работал → откатимся на тот коммит». Проверка истории:
- Синк `e032690cb6` («fresh start», 74,281 upstream коммитов) закоммичен **2026-12-22 11:42**, рабочая жизнь стартовала 11:55 → она **уже была на зимнем дереве** (cd841445bf поверх синка).
- `git diff cd841445bf HEAD -- gateway/ agent/ tools/ hermes_cli/ persistence/` — **пусто**: код бота с «рабочего» коммита и текущего HEAD идентичен. Откат ничего не меняет.
- Ledger: жизнь 22.12 (pid=60, 11:55→13:50 heartbeat, RSS 172MB) завершилась **UNCLEANLY** — то есть она тоже умерла насильственно, сразу после ответа пользователю (~14:00). 172MB — это стационарный режим ДО первого хода.
- Картина: boot-транзиент ~340MB (сегодня) vs 172MB steady (22.12 через 2ч). Первый ход добавляет machinery ~200MB. 22.12 первый ход пришёл через 2ч (boot уже осел) → 172+200≈370 → влезло, ответ ушёл. Сегодня ход приходит через 1-2 мин → 340+200>512 → OOM посреди «набирает сообщение».
- Июльский форк `f3cda0ceb` (ветка backup-before-fresh-start) вообще **не содержит run_hismes.py и render.yaml** — деплой-слой появился позже; откат на него = перенос всего deploy-слоя + июльские баги. План C.

**Вердикт:** «Гермес стал тяжёлым к зиме» — верно по сути (машинерия хода не влезает в 512MB вместе с boot-транзиентом), но откат кода не лечит: тот же код вчера отвечал, потому что первый ход пришёл через 2 часа. Либо Starter 2GB, либо срезать boot-пик по данным gateway.log tail (инструментация запушена).
