# WireMock + Prometheus Metrics

WireMock standalone с экспортом метрик в формате Prometheus.  
Метрики включают статистику запросов к заглушкам и метрики JVM.

---

## Стек

| Компонент | Версия |
|---|---|
| WireMock | 3.13.2 |
| wiremock-metrics extension | 1.0.4 |
| Docker / Docker Compose | любая актуальная |

---

## Структура проекта

```
wiremock-prometheus/
├── Dockerfile                        # Кастомный образ с расширением
├── docker-compose.yml                # Запуск контейнера
├── extensions/
│   └── wiremock-metrics-1.0.4.jar   # JAR расширения для Prometheus
├── mappings/
│   └── weather.json                  # Пример заглушки
└── __files/                          # Статические файлы (опционально)
```

---

## Быстрый старт

### 1. Клонируйте репозиторий

```bash
git clone https://github.com/ВАШ_ЛОГИН/wiremock-prometheus.git
cd wiremock-prometheus
```

### 2. Скачайте JAR расширения

```powershell
# Windows (PowerShell)
Invoke-WebRequest `
  -Uri "https://repo1.maven.org/maven2/com/rasklaad/wiremock-metrics/1.0.4/wiremock-metrics-1.0.4.jar" `
  -OutFile "extensions/wiremock-metrics-1.0.4.jar"
```

```bash
# Linux / macOS
curl -L -o extensions/wiremock-metrics-1.0.4.jar \
  "https://repo1.maven.org/maven2/com/rasklaad/wiremock-metrics/1.0.4/wiremock-metrics-1.0.4.jar"
```

> **Почему JAR не в репозитории?**  
> Файл весит ~1 МБ. По правилам хорошего тона бинарные файлы не коммитят в Git — их скачивают отдельно.

### 3. Запустите

```bash
docker-compose up --build
```

---

## Проверка работы

| Что | URL | Ожидаемый результат |
|---|---|---|
| Заглушка погоды | `http://localhost:8080/weather/msk` | JSON с погодой |
| Метрики Prometheus | `http://localhost:8080/__admin/prometheus-metrics` | Текст с метриками |
| Список заглушек | `http://localhost:8080/__admin/` | JSON со стабами |

---

## Метрики

Endpoint: `http://localhost:8080/__admin/prometheus-metrics`

Доступные метрики:

**WireMock запросы** (появляются после первых обращений к заглушкам):
```
wiremock_request_totalTime_ms{method="GET",path="/weather/msk",status="200",...}
wiremock_request_serveTime_ms{...}
wiremock_request_processingTime_ms{...}
wiremock_request_responseSendTime_ms{...}
```

**JVM метрики**:
```
jvm_memory_committed_bytes{area="heap",...}
jvm_threads_live_threads
process_uptime_seconds
process_cpu_usage
```

---

## Подключение к Prometheus

Добавьте в `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'wiremock'
    metrics_path: '/__admin/prometheus-metrics'
    static_configs:
      - targets: ['localhost:8080']
```

---

## Добавление заглушек

Создайте файл `.json` в папке `mappings/`. Пример:

```json
{
  "request": {
    "method": "GET",
    "urlPath": "/api/users"
  },
  "response": {
    "status": 200,
    "jsonBody": {
      "users": [
        { "id": 1, "name": "Alice" },
        { "id": 2, "name": "Bob" }
      ]
    },
    "headers": {
      "Content-Type": "application/json"
    }
  }
}
```

После добавления файла перезапускать Docker не нужно — папка `mappings` примонтирована как volume и WireMock подхватывает изменения автоматически.

---

## Зависимости

- [WireMock](https://wiremock.org/) — mock-сервер
- [wiremock-metrics](https://github.com/rasklaad/wiremock-metrics) — расширение для Prometheus (MIT License)
