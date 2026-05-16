# AutoDeploy

Инфраструктура на сервере: **приватный Docker Registry** с HTTP Basic Auth и **Watchtower** для автоматического обновления контейнеров после `docker push`.

Приложение (например `fastapi-app`) в этот compose **не входит** — оно запускается отдельно, но должно использовать образ из registry и метку Watchtower.

## Состав

| Сервис       | Контейнер        | Порт  | Назначение                          |
|--------------|------------------|-------|-------------------------------------|
| `registry`   | `local-registry` | 5000  | Хранение образов                    |
| `watchtower` | `watchtower`     | —     | Pull новых образов и перезапуск     |

## Требования

- Docker Engine 29+ и Docker Compose v2
- На хосте в `/etc/docker/daemon.json` для HTTP-registry:

```json
{
  "insecure-registries": ["localhost:5000", "195.24.71.148:5000"]
}
```

После изменения: `systemctl restart docker`.

## Первоначальная настройка

### 1. Переменные окружения

Создайте `.env` в корне проекта:

```env
REGISTRY_USER=registry
REGISTRY_PASSWORD=<сгенерированный_пароль>
REGISTRY_HTTP_SECRET=<случайная_строка_hex>
```

Сгенерировать пароль и `htpasswd`:

```bash
mkdir -p registry/auth
REGISTRY_PASSWORD=$(openssl rand -base64 24 | tr -d '/+=' | head -c 32)
docker run --rm --entrypoint htpasswd httpd:2-alpine -Bbn registry "$REGISTRY_PASSWORD" > registry/auth/htpasswd
chmod 600 registry/auth/htpasswd
```

### 2. Учётные данные для Watchtower

```bash
docker login localhost:5000 -u registry
mkdir -p docker-config
cp ~/.docker/config.json docker-config/config.json
chmod 600 docker-config/config.json
```

В `config.json` должны быть записи для `localhost:5000` и публичного адреса registry (например `195.24.71.148:5000`).

### 3. Запуск

```bash
docker compose up -d
docker compose ps
```

## Registry

- URL: `http://<host>:5000`
- Логин/пароль: из `.env`
- Удаление образов из UI/API включено (`REGISTRY_STORAGE_DELETE_ENABLED=true`)

Проверка:

```bash
curl -u registry:<password> http://localhost:5000/v2/_catalog
```

## Watchtower

Используется образ **`nickfedor/watchtower`** (форк; `containrrr/watchtower` несовместим с Docker Engine 29+).

Включён режим **только контейнеры с меткой**:

```yaml
WATCHTOWER_LABEL_ENABLE=true
```

На контейнере приложения обязательна метка (имя **без опечаток**):

```yaml
labels:
  - "com.centurylinklabs.watchtower.enable=true"
```

> Неверный ключ `com.centalinklabs...` Watchtower **не увидит**.

Образ приложения на сервере должен быть из registry, например:

```text
195.24.71.148:5000/fastapi-app:latest
```

Тег контейнера должен совпадать с тегом, в который вы пушите (`latest` или `APP_VERSION`).

## Цикл разработки

На машине разработки (Makefile проекта приложения):

```bash
make build-push   # build → tag → push в registry (:APP_VERSION и :latest)
```

На сервере Watchtower каждые ~5 с проверяет digest; при изменении — pull и пересоздание контейнера с меткой.

Логи:

```bash
docker logs watchtower -f
```

## Структура репозитория

```text
AutoDeploy/
├── docker-compose.yml   # registry + watchtower
├── .env                 # секреты (не в git)
├── registry/
│   └── auth/htpasswd    # не в git
├── registry-data/       # данные registry (не в git)
└── docker-config/       # config.json для Watchtower (не в git)
```

## Безопасность

- Registry работает по **HTTP**; пароль передаётся в открытом виде. Для продакшена рекомендуется HTTPS (reverse proxy + TLS).
- Не коммитьте `.env`, `registry/auth/`, `docker-config/`, `registry-data/`.
