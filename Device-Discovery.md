# Device Discovery

Flare умеет автоматически находить устройства с запущенным `flared` в локальной сети через UDP broadcast.

---

## Как работает

При запуске `flare discover` CLI рассылает UDP broadcast на порт `:7001`. Все daemon'ы в сети отвечают своим адресом и именем. Результат выводится пронумерованным списком.

```
Рабочая машина                      Устройства в LAN
     │                                    │
     │  UDP broadcast → :7001             │
     │ ──────────────────────────────►   │
     │                                    │
     │  ◄─── 192.168.1.50:7530 (new)     │ flared #0
     │  ◄─── 192.168.1.75:7530 "pi2"    │ flared #1
```

---

## Команды

### Найти устройства

```bash
flare discover
# [0] 192.168.1.50:7530 (new)
# [1] 192.168.1.75:7530 raspberrypi
```

`(new)` — устройство ещё не зарегистрировано (нет токена).

### Зарегистрировать устройство

```bash
flare sync 0
# Registering token... ✓
# Name: raspberrypi
# ✓ Saved to ~/.flare/flare.conf
```

После регистрации устройство доступно по имени или индексу.

### Посмотреть зарегистрированные устройства

```bash
flare list
# [0] raspberrypi   192.168.1.50:7530
# [1] pi2           192.168.1.75:7530
```

### Удалить устройство

```bash
flare remove 0
# или по имени
flare remove raspberrypi
```

---

## Деплой на конкретное устройство

```bash
# По индексу
flare deploy user/repo --device 0

# По имени
flare deploy user/repo --device raspberrypi

# Явно указать хост (без discovery)
flare deploy user/repo --host 192.168.1.50
```

---

## Деплой на несколько устройств

> **Статус:** планируется в v0.4 (`--device all`).

---

## Если discovery не работает

**Устройство не отвечает на broadcast:**
- Проверь, запущен ли `flared` на устройстве
- Убедись, что порт `7001/udp` открыт: `sudo ufw allow 7001/udp`
- Broadcast может не работать через роутеры — используй `--host` напрямую

**За пределами локальной сети:**

UDP broadcast работает только в рамках одного L2-сегмента. Для удалённых устройств указывай хост явно:

```bash
flare deploy user/repo --host my-server.example.com
```

---

## См. также

- [Authentication](./Authentication) — как работают токены после sync
- [Quick Start](./Quick-Start) — полный пример первого деплоя
