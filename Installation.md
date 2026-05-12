# Installation

Flare состоит из двух бинарников:

- **`flare`** — CLI, устанавливается на машину разработчика
- **`flared`** — Daemon, устанавливается на целевое устройство (Raspberry Pi, VPS и т.д.)

---

## Способ 1: Скачать готовый бинарник (рекомендуется)

Перейди на страницу [Releases](https://github.com/Velooroo/Flare/releases) и скачай нужный архив для своей платформы.

```bash
# Linux x86_64
wget https://github.com/Velooroo/Flare/releases/latest/download/flare-linux-x86_64.tar.gz
tar -xzf flare-linux-x86_64.tar.gz
sudo mv flare flared /usr/local/bin/
```

> **Для Raspberry Pi (ARM):** скачай вариант `flare-linux-aarch64`.

---

## Способ 2: Собрать из исходников

Требуется [Rust](https://rustup.rs/) (stable).

```bash
git clone https://github.com/Velooroo/Flare.git
cd Flare
cargo build --release
```

Бинарники появятся в `target/release/`:
- `target/release/flare`
- `target/release/flared`

```bash
sudo cp target/release/flare target/release/flared /usr/local/bin/
```

---

## Установка Daemon на целевое устройство

Скопируй `flared` на устройство любым удобным способом:

```bash
# Через scp
scp target/release/flared pi@192.168.1.100:/usr/local/bin/

# Или скачай прямо на устройстве
ssh pi@192.168.1.100 "wget <release-url> -O /usr/local/bin/flared && chmod +x /usr/local/bin/flared"
```

### Запуск Daemon

```bash
# Запуск вручную
flared

# Daemon слушает:
# :7530 — TCP (деплой, управление)
# :7001 — UDP (авто-обнаружение)
```

### Автозапуск через systemd (опционально)

```ini
# /etc/systemd/system/flared.service
[Unit]
Description=Flare Daemon
After=network.target

[Service]
ExecStart=/usr/local/bin/flared
Restart=always
User=pi
EnvironmentFile=/etc/flare/.env

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now flared
```

---

## Проверка установки

```bash
# На машине разработчика
flare --version

# На целевом устройстве
flared --version
```

---

## Firewall

Если на устройстве включён firewall, необходимо открыть следующие порты:

```bash
sudo ufw allow 7530/tcp   # TCP — основной канал
sudo ufw allow 7001/udp   # UDP — авто-обнаружение
```

---

## Следующий шаг

→ [Quick Start](./Quick-Start) — первый деплой
