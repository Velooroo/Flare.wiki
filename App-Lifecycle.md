# App Lifecycle

Управление приложениями после деплоя.

---

## Команды

```bash
flare start   <app>   # Запустить приложение
flare stop    <app>   # Остановить приложение
flare restart <app>   # Перезапустить приложение
flare rollback <app>  # Откатить на предыдущую версию
```

Где `<app>` — значение поля `name` из `[app]` секции `flare.toml`.

> **Именование:** если имя приложения содержит `/`, используй `_` вместо него.  
> Пример: репо `user/my-app` → команда `flare stop user_my-app`.  
> Автонормализация появится в v0.3 ([#2](https://github.com/Velooroo/Flare/issues/2)).

---

## `flare start`

Запускает команду из секции `[run]` в `flare.toml`.

```bash
flare start my-app
# Starting my-app... ✓
```

> **Ограничение v0.2:** работает только для приложений с секцией `[run]`.  
> Для `[web]`-only приложений не поддерживается ([#1](https://github.com/Velooroo/Flare/issues/1)).

---

## `flare stop`

Останавливает процесс приложения. PID берётся из `state.toml`.

```bash
flare stop my-app
# Stopping my-app... ✓
```

---

## `flare restart`

Эквивалентно `stop` + `start`. Полезно после изменения конфигурации без нового деплоя.

```bash
flare restart my-app
# Stopping my-app... ✓
# Starting my-app... ✓
```

---

## `flare rollback` {#rollback}

Переключает `current` symlink на предыдущую версию и перезапускает приложение.

```bash
flare rollback my-app
# Rolling back my-app...
# current: versions/1716800000 → versions/1716790000
# Restarting... ✓
```

**Как хранятся версии:**

```
~/.flare/apps/my-app/
├── current -> versions/1716800000/   ← активная версия
└── versions/
    ├── 1716800000/                   ← последний деплой
    └── 1716790000/                   ← предыдущий (цель rollback)
```

Rollback доступен только на **одну версию назад**. Хранение большего числа версий — в roadmap.

---

## State файл

Daemon хранит состояние каждого приложения в `~/.flare/apps/<name>/state.toml`:

```toml
pid    = 12345
status = "running"   # running | stopped | crashed
```

---

## Изоляция процессов

Если в `flare.toml` задан блок `[isolation]`, процесс управляется через соответствующий механизм:

**`systemd`:** daemon создаёт и управляет systemd unit'ом. `start`/`stop` вызывают `systemctl start/stop`.

**`chroot`:** процесс запускается в изолированном окружении.

---

## См. также

- [`flare.toml` Reference](./flare.toml-Reference) — секции `[run]` и `[isolation]`
- [Deployment Workflow](./Deployment-Workflow) — как приложение запускается при деплое
- [Troubleshooting](./Troubleshooting) — если команды не работают
