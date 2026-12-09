# Мониторинг: Grafana + Prometheus

Стек мониторинга в `docker-compose.yml`: **Prometheus** (сбор и хранение метрик), **cAdvisor**
(метрики контейнеров), **node-exporter** (метрики хоста: CPU, память, диск), **Grafana** (дашборды).
Всё внутри сети `homeserver-net`, за Traefik не выставляется — доступ только по локальному IP сервера.

## Запуск

1. В `.env` задать `GRAFANA_ADMIN_PASSWORD` (пароль администратора Grafana).
2. `docker compose up -d prometheus cadvisor node-exporter grafana`
3. Открыть `http://IP_сервера:3000`, логин `admin`, пароль из `.env`.
4. Датасорс Prometheus поднимается автоматически из
   `docker/grafana/provisioning/datasources/prometheus.yml` — в UI он нередактируемый
   (это нормально для provisioned), менять в файле и пересоздавать контейнер.
5. Проверить цели: `http://IP_сервера:9090/targets` — все три (prometheus, cadvisor,
   node-exporter) должны быть UP.

## Переменные в .env

- `GRAFANA_ADMIN_PASSWORD` — пароль админа Grafana (обязателен, без него compose не стартует);
- `GRAFANA_PORT` — хостовый порт Grafana, по умолчанию 3000 (слушает 0.0.0.0 — виден в локальной сети);
- `PROMETHEUS_DATA_PATH`, `GRAFANA_DATA_PATH` — куда складывать данные (по умолчанию
  `./volumes/prometheus/data` и `./volumes/grafana`).

## Порты

| Порт | Слушает | Доступ |
|------|---------|--------|
| 3000 | grafana | вся локальная сеть (IP сервера:3000) |
| 9090 | prometheus | только внутри docker-сети (Grafana) |
| 8080 | cadvisor | только внутри docker-сети (Prometheus) |
| 9100 | node-exporter | только внутри docker-сети (Prometheus) |

Prometheus, cAdvisor и node-exporter хостовые порты не публикуют — снаружи ничего, кроме
Grafana, не видно.

## Данные и бэкап

- Prometheus хранит метрики 15 дней (`--storage.tsdb.retention.time=15d`), бэкап не делается —
  это расходные данные, переживают потерю.
- Grafana бэкапится скриптом `scripts/backup-grafana.sh` (дашборды, настройки, датасорсы):
  останавливает контейнер, rsync в `${BACKUP_BASE}/grafana/дата`, запускает обратно,
  ротация 7 дней. Запуск из корня репозитория: `sudo scripts/backup-grafana.sh`.

## Дашборды

Импорт из [grafana.com/dashboards](https://grafana.com/grafana/dashboards/) (Dashboards → Import,
указать ID):

- **1860** — Node Exporter Full (метрики хоста);
- **14282** или **193** — cAdvisor Docker (метрики контейнеров).

## Troubleshooting

- **Grafana не открывается**: контейнер запущен (`docker compose ps grafana`); порт 3000 слушается
  (`sudo netstat -tulpn | grep :3000`); в `.env` задан `GRAFANA_ADMIN_PASSWORD`.
- **Цель DOWN в `/targets`**: смотреть логи exporter-а (`docker compose logs cadvisor`),
  контейнеры подняты (`docker compose ps`).
- **Дашборды не импортировались**: датасорс должен быть Prometheus (проверка: Connections →
  Data sources); при импорте выбрать его в поле Data source.

[Официальная документация Grafana](https://grafana.com/docs/grafana/latest/) |
[Prometheus](https://prometheus.io/docs/)