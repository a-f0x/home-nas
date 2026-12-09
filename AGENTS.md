# AGENTS.md

Домашний NAS-стек на docker compose: Traefik (reverse proxy + Let's Encrypt), Seafile, Navidrome,
qBittorrent, dufs (static), MariaDB, Redis. Кода, тестов, линтеров и CI нет — только инфраструктурный
конфиг и bash-скрипты. Единственная проверка изменений без запуска стенда: `docker compose config --quiet`.

## Структура

- `docker-compose.yml` — все сервисы в одном файле, сеть `homeserver-net`.
- `docker/traefik/traefik.yml` — статическая конфигурация Traefik (entrypoints, провайдеры, ACME).
- `docker/traefik/traefik-dynamic.yml` — динамическая конфигурация Traefik: роутер dashboard и
  middleware basicAuth (файл провайдер `file`, watch).
- `scripts/` — backup/restore для Seafile, Navidrome, qBittorrent.
- `docs/` — гайды по настройке.
- `.env` (gitignored) — создать из `.env.example`. `volumes/` — рантайм-данные, gitignored.

## Команды

- Использовать `docker compose` (плагин v2). Бинаря `docker-compose` нет.
- Все команды и скрипты запускать из корня репозитория: compose ищет `docker-compose.yml` только в CWD,
  а скрипты не делают `cd`.
- Валидация без запуска: `docker compose config --quiet`. Требует заполненный `.env`: как минимум
  переменные с `:?` (`SEAFILE_MYSQL_DB_PASSWORD`, `SEAFILE_SERVER_HOSTNAME`, `STATIC_ADMIN_PASSWORD`)
  и `SEAFILE_VOLUME` — без него ломается volume-маунт Seafile.
- Логи: `docker compose logs -f <сервис>`; статус: `docker compose ps`.

## Грабли

- Имена контейнеров отличаются от имён сервисов: `db` → контейнер `mariadb`, `qbittorrent` → контейнер
  `torrent`. Скрипты используют имена сервисов в `docker compose stop/start`, а имена контейнеров —
  в `docker exec`.
- qBittorrent работает в `network_mode: host`: вне `homeserver-net` и не за Traefik. WebUI на хостовом
  порту `QBITTORRENT_LOCAL_PORT` (по умолчанию 8082).
- Traefik: `exposedByDefault: false` — новый сервис попадает под прокси только с меткой
  `traefik.enable=true`. Редирект HTTP→HTTPS и Let's Encrypt (HTTP-01 через порт 80) заданы в
  `docker/traefik/traefik.yml`. Dashboard защищён basic auth: роутер и middleware в
  `docker/traefik/traefik-dynamic.yml`, пользователи — в файле htpasswd
  (`TRAEFIK_DASHBOARD_HTPASSWD` в `.env`, по умолчанию `./volumes/traefik/htpasswd`).
  Файл `volumes/traefik/acme.json` должен иметь права 600.
- В `.env` символ `$` в паролях экранировать как `$$` (интерполяция compose).
- Скрипты бэкапа: требуют root (перезапускаются через sudo), читают `.env` из корня репозитория,
  на время бэкапа останавливают контейнер, пишут в `${BACKUP_BASE}` (из `.env`), ротация 7 дней.
  Скрипты `restore-*` интерактивные и деструктивные — заменяют текущие данные.

## Замечания по докам

- `docs/SAMBA.md`: Samba ставится на хост вручную, в compose её нет. Пользователь в конфиге —
  плейсхолдер `nasuser`, укажите своего.
