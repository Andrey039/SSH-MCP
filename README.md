# SSH MCP (HTTP) — выполнение команд через system SSH

Это небольшой MCP-сервер, который поднимает HTTP endpoint `/mcp` и предоставляет tool **`ssh_exec`**.
Tool позволяет выполнять команды на удалённом хосте через системный `ssh` (OpenSSH), например для управления сервером,
диагностики, запуска `apt`, чтения логов и т.п.

**Важно:** это “инструментальные руки” для LLM/клиентов, поэтому обязательно подумай о безопасности:
- не открывай порт в интернет без авторизации/файрвола
- лучше использовать SSH-туннель или доступ только из локальной сети
- лучше ограничить команды allowlist’ом (можем добавить)

---

## Что есть в репозитории

- `server.js` — точка входа, слушает порт (по умолчанию `8081`)
- `src/app.js` — логика MCP методов `tools/list` и `tools/call`
- `src/lib/shell.js` — безопасное экранирование строки для `bash -lc '...'`
- `scripts/install-deps-debian.sh` — установка пакетов для Debian/Ubuntu
- `scripts/setup-localhost-ssh.sh` — настройка passwordless SSH для `root@127.0.0.1`
- `scripts/curl-examples.sh` — примеры запросов curl

---

## Установка (Debian/Ubuntu)

### 1) Пакеты ОС

```bash
apt-get update
apt-get install -y nodejs npm openssh-server openssh-client
```

Либо одной командой через скрипт:

```bash
bash scripts/install-deps-debian.sh
```

### 2) Node зависимости

```bash
npm install
```

---

## Настройка SSH прав (чтобы не просил пароль)

Если ты вызываешь tool с:

```json
{ "host": "root@127.0.0.1" }
```

…то MCP делает SSH на **самого себя**. Чтобы `ssh` не спрашивал пароль, нужно настроить ключи:

```bash
bash scripts/setup-localhost-ssh.sh
```

Проверка:

```bash
ssh root@127.0.0.1 "echo OK"
```

---

## Запуск сервера

По умолчанию порт `8081`:

```bash
npm start
```

Или явно:

```bash
PORT=8081 node server.js
```

В логах:

```
SSH MCP listening on port 8081
```

---

## Примеры curl команд

### tools/list

```bash
curl http://192.168.183.78:8081/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

### Создать директорию /666

```bash
curl http://192.168.183.78:8081/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc":"2.0",
    "id":2,
    "method":"tools/call",
    "params":{
      "name":"ssh_exec",
      "arguments":{
        "host":"root@127.0.0.1",
        "command":"mkdir -p /666"
      }
    }
  }'
```

### Установить mc

```bash
curl http://192.168.183.78:8081/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc":"2.0",
    "id":3,
    "method":"tools/call",
    "params":{
      "name":"ssh_exec",
      "arguments":{
        "host":"root@127.0.0.1",
        "command":"apt-get update && apt-get install -y mc"
      }
    }
  }'
```

### Проверка результата

```bash
curl http://192.168.183.78:8081/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc":"2.0",
    "id":4,
    "method":"tools/call",
    "params":{
      "name":"ssh_exec",
      "arguments":{
        "host":"root@127.0.0.1",
        "command":"ls -ld /666 && mc --version"
      }
    }
  }'
```

---

## Подключение к LM Studio (важный момент)

Так как сервер живёт **на другом хосте**, `stdio` транспорт в LM Studio не подойдёт.
Используй подключение по HTTP URL (если в твоей версии LM Studio это доступно) и укажи:

```
http://192.168.183.78:8081/mcp
```

Если LM Studio требует SSE-режим (GET /mcp с `text/event-stream`) — скажи, допилим transport под конкретный handshake.

---

## Лицензия

MIT
# SSH-MCP
