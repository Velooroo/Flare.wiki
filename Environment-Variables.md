# Environment Variables

Поведение `flared` настраивается через переменные окружения. Их можно задать напрямую в shell или через `.env` файл в рабочей директории.

---

## Все переменные

| Переменная | По умолчанию | Описание |
|------------|-------------|----------|
| `FLARE_TLS_CERT` | *(auto-generated)* | Путь к TLS-сертификату (PEM) |
| `FLARE_TLS_KEY` | *(auto-generated)* | Путь к TLS-ключу (PEM) |
| `FLARE_PORT` | `7530` | TCP-порт daemon'а |
| `FLARE_GATEWAY_PORT` | `80` | HTTP-порт Gateway |
| `FLARE_APPS_DIR` | `~/.flare/apps` | Директория для хранения приложений |
| `FLARE_USER` | — | Git-логин (альтернатива `flare login`) |
| `FLARE_PASS` | — | Git-пароль или токен |
| `RUST_LOG` | `info` | Уровень логирования |

---

## Пример `.env`

```bash
# TLS — если не задано, генерируется self-signed
FLARE_TLS_CERT=/etc/letsencrypt/live/example.com/fullchain.pem
FLARE_TLS_KEY=/etc/letsencrypt/live/example.com/privkey.pem

# Порты
FLARE_PORT=7530
FLARE_GATEWAY_PORT=80

# Директория приложений
FLARE_APPS_DIR=/home/pi/.flare/apps

# Git-авторизация (опционально, как альтернатива flare login)
FLARE_USER=myuser
FLARE_PASS=ghp_xxxxx

# Логи
RUST_LOG=info
```

Шаблон: [`.env.example`](https://github.com/Velooroo/Flare/blob/main/.env.example).

---

## Уровни логирования (`RUST_LOG`)

| Значение | Описание |
|----------|----------|
| `error` | Только ошибки |
| `warn` | Предупреждения и ошибки |
| `info` | Основные события (по умолчанию) |
| `debug` | Подробный лог для отладки |
| `trace` | Максимальная детализация |

```bash
RUST_LOG=debug flared
```

---

## Приоритет настроек

1. Переменные окружения shell (наивысший приоритет)
2. `.env` файл в рабочей директории
3. `/etc/flare/.env`
4. Значения по умолчанию

---

## См. также

- [Security & TLS](./Security-TLS) — подробнее о TLS-сертификатах
- [Installation](./Installation) — systemd unit с EnvironmentFile
- [Gateway](./Gateway) — настройка порта Gateway
