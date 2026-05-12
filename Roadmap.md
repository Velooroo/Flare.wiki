# Roadmap

---

## Changelog

### v0.2.1 (текущая) · февраль 2026

Патч-релиз. Подробности: [Releases](https://github.com/Velooroo/Flare/releases/tag/v0.2.1).

### v0.2

Первый публичный релиз с полным базовым workflow:

- Деплой через TCP, UDP discovery
- Поддержка GitHub, GitLab, Forgejo
- Автонастройка PostgreSQL, MySQL, SQLite
- Gateway для статических сайтов
- Health check при деплое
- Rollback (версионирование)
- `start` / `stop` / `restart` через daemon
- Авто-генерация токенов (argon2)
- Dual auth (git + device token)
- TLS (self-signed + кастомные сертификаты)
- Хуки `pre` / `post`
- Изоляция: systemd, chroot

---

## В разработке — v0.3

| Задача | Issue |
|--------|-------|
| Gateway reverse proxy для API (`[run]` приложений) | [#3](https://github.com/Velooroo/Flare/issues/3) |
| `flare start` для `[web]`-only приложений | [#1](https://github.com/Velooroo/Flare/issues/1) |
| Авто-нормализация имён с `/` | [#2](https://github.com/Velooroo/Flare/issues/2) |
| Непрерывный health monitoring (не только при деплое) | — |

---

## Запланировано — v0.4

- `--device all` — деплой на все зарегистрированные устройства
- `flare logs <app> --follow` — стриминг логов приложения
- Авто-инъекция health endpoint
- UI управления переменными окружения

---

## Будущее — v1.0+

**Dashboard**
- Веб-интерфейс управления приложениями
- Визуализация метрик

**Деплой**
- Canary deployments
- Blue-green deployment
- Multi-instance (load balancing)

**Инфраструктура**
- Plugin system
- Windows daemon
- Container support (опционально)
- Resource limits
- Auto-scaling

**Интеграции**
- Уведомления: email, Telegram, webhooks
- S3 / MinIO storage
- CLI autocomplete
- `flare check` — валидация конфига

**GitOps**
- Watch mode (авто-деплой при push)
- Secrets encryption at rest
- Service mesh

---

## Идеи в обсуждении

- Edge function runtime
- ARM64 оптимизации
- Встроенный monitoring agent
- Secrets encryption at rest

---

## Участвовать в разработке

Contributions welcome.

1. Форкни репо
2. Создай feature branch
3. Протестируй локально ([Quick Start](./Quick-Start))
4. Открой PR

→ [GitHub Issues](https://github.com/Velooroo/Flare/issues) — взять задачу  
→ [GitHub Discussions](https://github.com/Velooroo/Flare/discussions) — предложить идею
