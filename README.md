# ClickHouse Helm Chart

Helm chart для развертывания ClickHouse в Kubernetes.

## Описание

Chart разворачивает ClickHouse в виде StatefulSet с поддержкой персистентного хранилища, настройки пользователей через ConfigMap и Secret, а также health checks.

## Техническое решение

### Компоненты

- **StatefulSet** — управление подами ClickHouse с гарантированным порядком развертывания
- **Service** — ClusterIP сервис для доступа к ClickHouse (HTTP 8123, Native 9000)
- **Service (Headless)** — для прямого доступа к подам по DNS
- **ConfigMap** — конфигурация пользователей и общие настройки
- **Secret** — пароли пользователей в base64
- **PVC** — персистентное хранилище для данных (10Gi по умолчанию)
- **ServiceAccount** — сервисный аккаунт для пода
- **PodDisruptionBudget** — гарантия доступности при обновлениях

### Особенности

- Пароли хранятся в Kubernetes Secret и монтируются через файлы
- Конфигурация пользователей через `users.d/custom-users.xml`
- Health checks (liveness/readiness) на `/ping`
- Поддержка настройки ресурсов, nodeSelector, affinity

## Установка

### Базовая установка

```bash
helm install clickhouse ./clickhouse-chart
```

### Установка с выбором версии клика

```bash
helm install clickhouse ./clickhouse-chart --set image.tag={version eg 25.11}
```

### Установка с указанием пользователей и паролей

```bash
helm install clickhouse ./clickhouse-chart \
  --set users[0].name=admin --set users[0].password=secret123 \
  --set users[1].name=readonly --set users[1].password=readonly456
```

Или через файл `values.yaml` (см. секцию "Настройка").

## Тестовые пользователи

По умолчанию создаются:
- `default` — без пароля, с правами управления доступом
- `admin` — пароль `admin123`
- `readonly` — пароль `readonly123`

### Обновление

```bash
helm upgrade clickhouse ./clickhouse-chart
```

### Удаление

```bash
helm uninstall clickhouse
```

## Настройка

Основные параметры в `values.yaml`:

- `replicaCount` — количество реплик (по заданию 1)
- `image.tag` — версия образа ClickHouse
- `storage.size` — размер хранилища
- `users` — список пользователей и паролей
- `resources` — лимиты CPU/памяти

## Доступ к ClickHouse

После установки:

```bash
# Получить имя сервиса
kubectl get svc

# Проброс порта
kubectl port-forward svc/clickhouse-chart 8123:8123

# Подключение
curl http://localhost:8123
```




