# Настройка Traefik и HTTPS

Traefik — reverse proxy: принимает HTTP/HTTPS на 80/443, сам получает сертификаты Let's Encrypt
и раздаёт контейнеры по поддоменам. Настройка в этом репозитории: статический конфиг
`docker/traefik/traefik.yml`, роутер dashboard — `docker/traefik/traefik-dynamic.yml`,
домены сервисов — в `.env` (`SEAFILE_SERVER_HOSTNAME`, `NAVIDROME_DOMAIN`, `STATIC_DOMAIN`).

## Чек-лист при первом запуске

1. **DNS**: A-записи для каждого поддомена (`files`, `music`, `static`) на внешний IP.
   Проверка: `dig files.yourdomain.com`.
2. **Роутер**: пробросить порты 80 и 443 на локальный IP сервера.
   Порт 8080 (dashboard) **не** пробрасывать.
3. **Email Let's Encrypt**: `email:` в `docker/traefik/traefik.yml` — на свой ящик.
4. **Права на acme.json**: `chmod 600 volumes/traefik/acme.json` — иначе Traefik не сохранит
   сертификаты.
5. **Пароль dashboard**: `htpasswd -nb admin your-password > volumes/traefik/htpasswd`
   (путь можно переопределить через `TRAEFIK_DASHBOARD_HTPASSWD` в `.env`), затем
   `docker compose restart traefik`.

## New service

Добавить контейнер под прокси — labels в `docker-compose.yml` по образцу seafile
(`traefik.enable=true`, роутер с `Host(...)`, entrypoint `websecure`, certresolver `letsencrypt`),
A-запись в DNS, `docker compose up -d`.

## Troubleshooting

- **Сертификат не получается**: порт 80 проброшен и доступен извне (`telnet yourdomain.com 80`);
  DNS резолвится; логи `docker compose logs traefik | grep -i acme`; права на acme.json 600.
- **Dashboard не открывается**: контейнер запущен (`docker compose ps traefik`); порт 8080 слушается
  (`sudo netstat -tulpn | grep :8080`); файл htpasswd существует и непустой.
- **«Too many certificates» от Let's Encrypt** (лимит 5 сертификатов в неделю на домен):
  для тестов добавить в `certificatesResolvers.letsencrypt.acme` строку
  `caServer: "https://acme-staging-v02.api.letsencrypt.org/directory"`, после тестов убрать
  и пересоздать acme.json (`rm` + `touch` + `chmod 600`, затем `docker compose restart traefik`).

[Официальная документация Traefik](https://doc.traefik.io/traefik/)