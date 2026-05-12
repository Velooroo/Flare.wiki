# Security & TLS

Все соединения между CLI и Daemon защищены TLS по умолчанию. Никакой дополнительной настройки для локального использования не требуется.

---

## Режимы TLS

### Локальная сеть (self-signed)

При первом запуске `flared` автоматически генерирует самоподписанный сертификат. Настройка не нужна.

```bash
flared
# ✓ TLS: auto-generated self-signed certificate
```

### Production / Internet (Let's Encrypt или свой сертификат)

Укажи пути к сертификатам через переменные окружения или в `.env`:

```bash
FLARE_TLS_CERT=/etc/letsencrypt/live/yourdomain/fullchain.pem
FLARE_TLS_KEY=/etc/letsencrypt/live/yourdomain/privkey.pem
```

Daemon автоматически загрузит сертификаты при старте.

---

## `.env` файл

Daemon читает `.env` из рабочей директории или `/etc/flare/.env`:

```bash
# TLS Certificates
FLARE_TLS_CERT=/path/to/cert.pem
FLARE_TLS_KEY=/path/to/key.pem

# Daemon port (default: 7530)
FLARE_PORT=7530

# Log level
RUST_LOG=info
```

Шаблон: [`.env.example`](https://github.com/Velooroo/Flare/blob/main/.env.example) в репозитории.

---

## Аутентификация

Помимо TLS, каждое соединение проверяет токен устройства:

- Токены генерируются случайно (32 байта, CSPRNG)
- На daemon хранятся только **argon2id-хэши** — plain-токен daemon никогда не видит
- Токен передаётся только внутри TLS-соединения

Подробнее: [Authentication](./Authentication).

---

## Модель угроз

| Угроза | Защита |
|--------|--------|
| Перехват трафика | TLS-шифрование всех TCP-соединений |
| Несанкционированный деплой | Токены с argon2id-хэшированием |
| Компрометация токена | Токены можно сбросить и перевыпустить |
| UDP discovery спуфинг | Discovery только находит устройства; деплой требует токен |

---

## Рекомендации для production

- Используй Let's Encrypt или корпоративный CA вместо self-signed
- Регулярно ротируй device token'ы (`flare sync` переписывает токен)
- Ограничь доступ к порту `7530` на firewall — только доверенные IP
- Для публичного интернета рассмотри VPN как дополнительный слой

---

## Переменные окружения

Полный список: [Environment Variables](./Environment-Variables).

---

## См. также

- [Authentication](./Authentication)
- [Environment Variables](./Environment-Variables)
- [Installation → Firewall](./Installation#firewall)
