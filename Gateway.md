# Gateway

Flare daemon включает встроенный HTTP-сервер на порту `:80`, который обслуживает статические сайты по виртуальным хостам.

---

## Как работает

Gateway читает секцию `[web]` из `flare.toml` при деплое и регистрирует маршрут: `domain` → `root`.

Входящий HTTP-запрос с заголовком `Host: mysite.local` направляется в соответствующую директорию со статическими файлами.

```
Браузер
   │  GET / HTTP/1.1
   │  Host: mysite.local
   ▼
Gateway (:80)
   │
   ├─ mysite.local → ~/.flare/apps/user_site/current/public/
   └─ other.local  → ~/.flare/apps/user_other/current/dist/
```

---

## Конфигурация

В `flare.toml` проекта:

```toml
[web]
domain = "mysite.local"
root   = "./public"
```

Полный пример с предварительной сборкой:

```toml
[app]
name    = "my-site"
version = "1.0.0"

[build]
command = "npm run build"

[web]
domain = "mysite.local"
root   = "./dist"
```

---

## Настройка DNS

### Локальная сеть (`/etc/hosts`)

На машине разработчика необходимо добавить запись в `/etc/hosts`:

```
# /etc/hosts
192.168.1.100  mysite.local
```

### Локальный DNS (dnsmasq)

Если в сети есть dnsmasq:

```
# /etc/dnsmasq.conf
address=/mysite.local/192.168.1.100
```

После этого `http://mysite.local` будет доступен со всех устройств в сети.

---

## Несколько сайтов на одном устройстве

Gateway поддерживает несколько виртуальных хостов одновременно — каждое приложение регистрирует свой домен.

```toml
# project-a/flare.toml
[web]
domain = "app-a.local"
root   = "./dist"
```

```toml
# project-b/flare.toml
[web]
domain = "app-b.local"
root   = "./build"
```

После деплоя обоих проектов оба домена работают параллельно.

---

## Текущие ограничения

| Функция | Статус |
|---------|--------|
| Раздача статических файлов | ✅ Работает |
| Виртуальные хосты | ✅ Работает |
| Reverse proxy для `[run]`-приложений | 🚧 В разработке (v0.3, [#3](https://github.com/Velooroo/Flare/issues/3)) |
| HTTPS на Gateway | 📋 Планируется |
| Кастомный порт Gateway | ✅ Через `FLARE_GATEWAY_PORT` |

---

## Переменные окружения

```bash
FLARE_GATEWAY_PORT=8080   # Изменить порт Gateway (по умолчанию 80)
```

Подробнее: [Environment Variables](./Environment-Variables).

---

## См. также

- [`flare.toml` Reference → \[web\]](./flare.toml-Reference#web--статический-сайт)
- [Security & TLS](./Security-TLS) — HTTPS для основного канала CLI↔Daemon
- [Environment Variables](./Environment-Variables)
