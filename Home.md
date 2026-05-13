# Flare Wiki

**Flare** — лёгкий инструмент деплоя для edge-устройств, homelabs и IoT. Написан на Rust. Заменяет Ansible, Docker и CI-пайплайны единственным бинарником без зависимостей на целевой машине.

```
flare deploy user/my-project --device raspberrypi
```

---

## Начало работы

| Шаг | Страница |
|-----|----------|
| 1. Что такое Flare и зачем | [Overview](./Overview) |
| 2. Установка CLI и Daemon | [Installation](./Installation) |
| 3. Первый деплой за 5 минут | [Quick Start](./Quick-Start) |

---

## Основные разделы

### Конфигурация
- [`flare.toml` Reference](./flare.toml-Reference) — полный справочник по конфигу приложения
- [Environment Variables](./Environment-Variables) — переменные окружения для daemon

### Устройства
- [Device Discovery](./Device-Discovery) — UDP авто-обнаружение и регистрация
- [Authentication](./Authentication) — git-токены и device tokens

### Деплой
- [Deployment Workflow](./Deployment-Workflow) — как работает деплой изнутри
- [App Lifecycle](./App-Lifecycle) — start, stop, restart, rollback

### Инфраструктура
- [Gateway](./Gateway) — встроенный reverse proxy
- [Security & TLS](./Security-TLS) — шифрование соединений
- [Architecture](./Architecture) — устройство системы

### Справка
- [Troubleshooting](./Troubleshooting) — частые проблемы и решения
- [Known Issues](./Known-Issues) — актуальные баги и ограничения
- [Roadmap](./Roadmap) — что запланировано

---

## Текущая версия

**v0.2.1** · [Releases](https://github.com/VeloroLABS/Flare/releases) · [Changelog](./Roadmap#changelog)

---

*Apache-2.0 © [VeloroLABS](https://github.com/VeloroLABS)*
