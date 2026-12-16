# Monitoring

Стек мониторинга Ubuntu VM и Docker-контейнеров на основе Prometheus, 
Grafana, Node Exporter и cAdvisor.

## Запуск

Выполнить из каталога monitoring на Ubuntu VM:

```bash
sudo docker compose up -d
sudo docker compose ps
```

Для доступа к интерфейсам используется SSH-туннель на порты 9090 и 3000.

Источник данных Prometheus подключается к Grafana автоматически. Дашборд 
можно импортировать из файла dashboard.json.

## Остановка

```bash
sudo docker compose down
```

Исторические метрики и настройки Grafana сохраняются в именованных Docker 
volumes.
