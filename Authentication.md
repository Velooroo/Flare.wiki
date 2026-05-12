# Authentication

Flare использует **двойную аутентификацию**: отдельно для git-репозитория и отдельно для устройства.

---

## Git-аутентификация

Используется для скачивания репозитория с GitHub, GitLab, Forgejo и других git-серверов.

### Настройка

```bash
flare login
# Username: myuser
# Password: ghp_xxxxx
```

Credentials сохраняются в `~/.flare/auth.toml` на машине разработчика.

### Поддерживаемые источники

| Источник | Флаг деплоя | Примечание |
|----------|-------------|------------|
| GitHub | `--github --token ghp_xxx` | Personal Access Token |
| Forgejo / Gitea | `--forge http://ip` | Логин + пароль или токен |
| GitLab | `--forge https://gitlab.com` | Personal Access Token |
| Любой git | `--forge <url>` | Базовая HTTP-авторизация |

### GitHub Token

Минимальные права токена: `repo` (для приватных репозиториев) или `public_repo` (для публичных).

Создать: GitHub → Settings → Developer settings → Personal access tokens.

---

## Device-аутентификация

Используется для соединения CLI с daemon'ом на устройстве. Автоматически генерируется при первом `sync`.

### Как это работает

```
flare sync 0
     │
     ├─ 1. CLI генерирует случайный 32-байтовый токен
     ├─ 2. Хэширует его через argon2
     ├─ 3. Отправляет хэш на daemon
     │
     ▼
flared (на устройстве)
     │
     ├─ 4. Сохраняет хэш в ~/.flare/daemon_tokens.toml
     │
     ▼
CLI (машина разработчика)
     │
     └─ 5. Сохраняет plain-токен в ~/.flare/flare.conf
```

При каждом деплое CLI отправляет plain-токен → daemon проверяет его через argon2-хэш.

### Команды

```bash
# Найти устройства в сети
flare discover
# [0] 192.168.1.50:7530 (new)
# [1] 192.168.1.75:7530 raspberrypi

# Зарегистрировать устройство
flare sync 0

# Посмотреть список зарегистрированных устройств
flare list

# Удалить устройство
flare remove 0
```

### Хранилище токенов

**На машине разработчика** (`~/.flare/flare.conf`):
```toml
[[devices]]
name    = "raspberrypi"
host    = "192.168.1.50:7530"
token   = "plain_token_here"
```

**На устройстве** (`~/.flare/daemon_tokens.toml`):
```toml
[[tokens]]
hash = "$argon2id$v=19$..."
```

---

## Сброс токена

Если токен скомпрометирован или потерян:

```bash
# На устройстве: удалить все токены
rm ~/.flare/daemon_tokens.toml

# На машине разработчика: повторная регистрация
flare sync 0
```

---

## Безопасность

- Токены генерируются криптографически случайным образом (32 байта)
- Хранятся только хэши (argon2id) — daemon никогда не видит plain-токен
- Все соединения защищены TLS — токен не передаётся в открытом виде

Подробнее о TLS: [Security & TLS](./Security-TLS).

---

## Troubleshooting

**"Invalid token"** → повтори sync: `flare sync 0`

**"No devices configured"** → необходимо выполнить `flare discover && flare sync 0`

Подробнее: [Troubleshooting](./Troubleshooting).
