# `flare.toml` Reference

`flare.toml` — это конфигурационный файл приложения, который кладётся в **корень репозитория**. Daemon читает его после скачивания архива и на основе него выполняет сборку, настройку БД, запуск и регистрацию сайта.

> **Важно:** файл должен называться именно `flare.toml` и лежать в корне репо. Если файл не найден — деплой завершится ошибкой.

---

## Структура файла

```toml
[app]       # обязательно
[build]     # опционально — шаги сборки
[run]       # опционально — запуск процесса
[web]       # опционально — статический сайт / reverse proxy
[database]  # опционально — БД
[hooks]     # опционально — хуки до/после деплоя
[isolation] # опционально — изоляция процесса
```

Минимально необходим только блок `[app]`. Остальные секции подключаются по необходимости.

---

## `[app]` — метаданные приложения

**Обязательный блок.**

```toml
[app]
name    = "my-app"
version = "1.0.0"
```

| Поле      | Тип    | Обязательное | Описание                                                              |
|-----------|--------|:------------:|-----------------------------------------------------------------------|
| `name`    | string | ✅           | Имя приложения. Используется в командах `start`, `stop`, `rollback`   |
| `version` | string | ✅           | Версия. Используется для каталогов версий при rollback                |

> **Именование:** избегай слэша `/` в имени. В командах управления (`flare stop`) слэш нужно заменять на `_`. Автоматическая нормализация появится в v0.3 ([#2](https://github.com/Velooroo/Flare/issues/2)).

---

## `[build]` — шаги сборки

Опциональный блок. Выполняется **до** `[run]` и `[web]` сразу после распаковки архива.

```toml
[build]
command = "npm install && npm run build"
```

| Поле      | Тип    | Описание                                                   |
|-----------|--------|------------------------------------------------------------|
| `command` | string | Shell-команда сборки. Выполняется в директории приложения  |

**Примеры:**

```toml
# Node.js
[build]
command = "npm ci && npm run build"

# Python
[build]
command = "pip install -r requirements.txt"

# Rust
[build]
command = "cargo build --release"
```

---

## `[run]` — запуск приложения

Описывает долгоживущий процесс. После деплоя daemon запускает `command` и следит за ним.

```toml
[run]
command = "node server.js"
port    = 3000
```

| Поле      | Тип    | Обязательное | Описание                                                   |
|-----------|--------|:------------:|------------------------------------------------------------|
| `command` | string | ✅           | Команда запуска процесса                                    |
| `port`    | int    | ❌           | Порт, на котором слушает приложение (используется Gateway) |

**Примеры:**

```toml
# Express.js
[run]
command = "node dist/index.js"
port    = 3000

# Flask (с gunicorn)
[run]
command = "gunicorn -w 4 app:app"
port    = 8000

# Скомпилированный бинарь
[run]
command = "./target/release/my-server"
port    = 8080
```

> **Ограничение v0.2:** `flare start` / `flare stop` работают **только** для приложений с блоком `[run]`. Для `[web]`-only приложений эти команды пока не поддерживаются ([#1](https://github.com/Velooroo/Flare/issues/1)).

---

## `[web]` — статический сайт

Регистрирует приложение в встроенном Gateway (HTTP `:80`). Подходит для React/Vue/Svelte билдов и любых статических файлов.

```toml
[web]
domain = "mysite.local"
root   = "./public"
```

| Поле     | Тип    | Обязательное | Описание                                                   |
|----------|--------|:------------:|------------------------------------------------------------|
| `domain` | string | ✅           | Виртуальный хост. Gateway маршрутизирует запросы по нему   |
| `root`   | string | ✅           | Путь к директории со статическими файлами (от корня репо)  |

**Пример — SPA после сборки:**

```toml
[build]
command = "npm run build"

[web]
domain = "dashboard.local"
root   = "./dist"
```

Необходимо добавить домен в `/etc/hosts` на машине разработчика или настроить локальный DNS:
```
192.168.1.100  dashboard.local
```

> **Статус:** раздача статики работает. Reverse proxy для API-приложений (через `[run]`) — в разработке, появится в v0.3 ([#3](https://github.com/Velooroo/Flare/issues/3)).

---

## `[database]` — автонастройка БД

Daemon автоматически создаёт базу данных перед запуском приложения.

```toml
[database]
type = "postgres"
name = "myapp_db"
```

| Поле   | Тип    | Обязательное | Значения                      | Описание           |
|--------|--------|:------------:|-------------------------------|--------------------|
| `type` | string | ✅           | `postgres`, `mysql`, `sqlite` | Тип СУБД           |
| `name` | string | ✅           | любая строка                  | Имя создаваемой БД |

**Примеры:**

```toml
# PostgreSQL
[database]
type = "postgres"
name = "production_db"

# SQLite (не требует сервера)
[database]
type = "sqlite"
name = "app.db"

# MySQL
[database]
type = "mysql"
name = "myapp"
```

> Для PostgreSQL и MySQL на устройстве должен быть запущен соответствующий сервер. Flare создаёт БД, но не устанавливает СУБД.

---

## `[hooks]` — хуки деплоя

Позволяют выполнить произвольные команды до и после деплоя.

```toml
[hooks]
pre  = "echo 'Starting deploy...'"
post = "systemctl reload nginx"
```

| Поле   | Тип    | Описание                                |
|--------|--------|-----------------------------------------|
| `pre`  | string | Выполняется **до** распаковки и сборки  |
| `post` | string | Выполняется **после** успешного запуска |

**Примеры использования:**

```toml
[hooks]
pre  = "pg_dump myapp_db > /backups/pre-deploy.sql"
post = "curl -X POST https://hooks.slack.com/... -d '{\"text\":\"Deployed!\"}'"
```

---

## `[isolation]` — изоляция процесса

Определяет механизм изоляции для `[run]`-процесса.

```toml
[isolation]
type = "systemd"
```

| Поле   | Тип    | Значения            | Описание                                       |
|--------|--------|---------------------|------------------------------------------------|
| `type` | string | `systemd`, `chroot` | Механизм изоляции. По умолчанию — без изоляции |

`systemd` — создаёт unit-файл и запускает через systemd. Рекомендуется для production.  
`chroot` — запускает процесс в chroot-окружении.

---

## Полные примеры

### Минимальный (скрипт без сборки)

```toml
[app]
name    = "hello"
version = "1.0.0"

[run]
command = "python3 server.py"
port    = 5000
```

### Node.js API с базой данных

```toml
[app]
name    = "api-server"
version = "2.1.0"

[build]
command = "npm ci && npm run build"

[run]
command = "node dist/server.js"
port    = 3000

[database]
type = "postgres"
name = "api_db"

[hooks]
post = "echo 'Deploy complete'"

[isolation]
type = "systemd"
```

### React SPA (статический сайт)

```toml
[app]
name    = "frontend"
version = "1.0.0"

[build]
command = "npm run build"

[web]
domain = "myapp.local"
root   = "./dist"
```

### Fullstack (фронт + бэк + БД)

```toml
[app]
name    = "fullstack"
version = "0.5.0"

[build]
command = "npm run build:all"

[run]
command = "node backend/dist/index.js"
port    = 4000

[web]
domain = "myapp.local"
root   = "./frontend/dist"

[database]
type = "sqlite"
name = "app.db"

[hooks]
pre  = "echo 'Deploying fullstack app...'"
post = "echo 'Done!'"
```

---

## Порядок выполнения при деплое

```
1. [hooks] pre
2. Распаковка архива в ~/.flare/apps/<name>/versions/<timestamp>/
3. [build] command
4. [database] — создание БД (если задано)
5. [run] command    ← запуск процесса
   [web]            ← регистрация в Gateway
6. Health check
7. [hooks] post
```

---

## См. также

- [Authentication](./Authentication) — настройка git-токена и device token
- [Gateway](./Gateway) — как работает встроенный reverse proxy
- [App Lifecycle](./App-Lifecycle) — `start`, `stop`, `restart`, `rollback`
- [examples/](https://github.com/Velooroo/Flare/tree/main/examples) — готовые конфиги в репозитории
