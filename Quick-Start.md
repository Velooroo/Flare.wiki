# Quick Start

Первый деплой с нуля — около 5 минут.

---

## Шаг 1. Запустить Daemon на устройстве

```bash
# На Raspberry Pi / VPS / homelab сервере
flared
# ✓ Listening on :7530 (TCP)
# ✓ Discovery on :7001 (UDP)
```

---

## Шаг 2. Настроить аутентификацию

**Git-авторизация** (для скачивания репозитория):

```bash
flare login
# Username: your-username
# Password: ghp_xxxxx   ← GitHub token или пароль Forgejo
```

**Регистрация устройства:**

```bash
# Найти устройства в локальной сети
flare discover
# [0] 192.168.1.50:7530 (new)

# Зарегистрировать устройство под индексом 0
flare sync 0
# Registering token... ✓
# Name: raspberrypi
# ✓ Saved
```

Подробнее: [Authentication](./Authentication), [Device Discovery](./Device-Discovery).

---

## Шаг 3. Добавить `flare.toml` в проект

В корне репозитория разместите файл `flare.toml`:

```toml
[app]
name    = "my-app"
version = "1.0.0"

[run]
command = "node server.js"
port    = 3000
```

Сделай коммит и запушь в репозиторий.

Полный справочник: [`flare.toml` Reference](./flare.toml-Reference).

---

## Шаг 4. Задеплоить

```bash
# По имени устройства
flare deploy user/my-project --device raspberrypi

# По индексу
flare deploy user/my-project --device 0

# С GitHub
flare deploy user/my-project --github --token ghp_xxxxx

# С Forgejo / self-hosted
flare deploy user/my-project --forge http://192.168.1.200
```

---

## Шаг 5. Управление приложением

```bash
flare start   my-app   # Запустить
flare stop    my-app   # Остановить
flare restart my-app   # Перезапустить
flare rollback my-app  # Откатить на предыдущую версию
```

---

## Что дальше

- [`flare.toml` Reference](./flare.toml-Reference) — добавить сборку, БД, хуки
- [Device Discovery](./Device-Discovery) — управление несколькими устройствами
- [Gateway](./Gateway) — раздача статических сайтов
- [Troubleshooting](./Troubleshooting) — если что-то пошло не так
