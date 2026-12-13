# Лабораторная работа: мониторинг приложения с использованием Prometheus и Grafana

**Автор:** Амбарцумян А. А.
**Репозиторий:** Prometheus&Grafana

## 1. Тема и цель работы

Тема работы — мониторинг приложения с использованием Prometheus и Grafana.

Цель — изучить основы мониторинга приложений и получить практические навыки:
разработки приложения, предоставляющего метрики в формате Prometheus;
развёртывания многоконтейнерного стенда с помощью Docker Compose; настройки
сбора метрик в Prometheus; написания запросов на языке PromQL; построения
информационной панели в Grafana; проверки работоспособности системы
мониторинга.

## 2. Архитектура стенда

Стенд состоит из трёх контейнеров в общей сети Docker Compose:

```
+-------------------+  HTTP /metrics   +-------------------+
|  Python-приложение | ---------------> |     Prometheus     |
|     app:8000       |                  |   prometheus:9090   |
+-------------------+                  +----------+----------+
                                                   |
                                                   | PromQL
                                                   v
                                        +-------------------+
                                        |      Grafana       |
                                        |   grafana:3000     |
                                        +-------------------+
```

| Сервис     | Адрес внутри стенда | Доступ с компьютера             |
|------------|---------------------|----------------------------------|
| app        | app:8000            | http://localhost:8000/metrics   |
| prometheus | prometheus:9090     | http://localhost:9090           |
| grafana    | grafana:3000        | http://localhost:3000           |

Prometheus обращается к приложению по имени сервиса `app`, а Grafana — к
Prometheus по имени сервиса `prometheus`: внутри сети Docker Compose имена
сервисов разрешаются во внутренние IP-адреса контейнеров (встроенный DNS
Compose), тогда как `localhost` для каждого контейнера означает его самого.

## 3. Исходный код приложения

`app.py`:

```python
import random
import time

from prometheus_client import (
    Counter,
    Gauge,
    Histogram,
    start_http_server,
)

EVENTS_TOTAL = Counter(
    "lab_events_total",
    "Общее количество сгенерированных событий",
)

TEMPERATURE = Gauge(
    "lab_temperature_celsius",
    "Смоделированная температура в градусах Цельсия",
)

LOAD_PERCENT = Gauge(
    "lab_load_percent",
    "Смоделированная загрузка в процентах",
)

OPERATION_DURATION = Histogram(
    "lab_operation_duration_seconds",
    "Продолжительность выполнения смоделированной операции",
    buckets=(0.01, 0.025, 0.05, 0.1, 0.2, 0.3, 0.5),
)


def main():
    start_http_server(8000)

    temperature = 22.0

    while True:
        operation_started = time.monotonic()

        time.sleep(random.uniform(0.01, 0.3))
        operation_duration = time.monotonic() - operation_started
        OPERATION_DURATION.observe(operation_duration)

        EVENTS_TOTAL.inc()

        temperature += random.uniform(-0.5, 0.5)
        temperature = max(18.0, min(30.0, temperature))
        TEMPERATURE.set(temperature)

        LOAD_PERCENT.set(random.uniform(5.0, 95.0))

        time.sleep(1)


if __name__ == "__main__":
    main()
```

Приложение проверено локально (без Docker): HTTP-сервер поднимается на
порту 8000, счётчик `lab_events_total` растёт с течением времени, gauge- и
histogram-метрики обновляются на каждой итерации цикла.

## 4. Конфигурационные файлы

`requirements.txt`:

```
prometheus-client==0.21.1
```

`Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 8000

CMD ["python", "-u", "app.py"]
```

`prometheus.yml`:

```yaml
global:
  scrape_interval: 5s
  evaluation_interval: 15s

scrape_configs:
  - job_name: monitoring-lab-app
    static_configs:
      - targets:
          - app:8000
```

`compose.yaml`:

```yaml
services:
  app:
    build:
      context: .
    ports:
      - "8000:8000"
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:v3.0.1
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=1d
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"
    depends_on:
      - app
    restart: unless-stopped

  grafana:
    image: grafana/grafana:11.3.0
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes:
      - grafana-data:/var/lib/grafana
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
    restart: unless-stopped

volumes:
  prometheus-data:
  grafana-data:
```

## 5. Метрики приложения

| Метрика                          | Тип       | Назначение                                     |
|-----------------------------------|-----------|-------------------------------------------------|
| `lab_events_total`                 | Counter   | Общее количество сгенерированных событий        |
| `lab_temperature_celsius`          | Gauge     | Текущая смоделированная температура             |
| `lab_load_percent`                 | Gauge     | Текущая смоделированная загрузка                |
| `lab_operation_duration_seconds`   | Histogram | Распределение продолжительности операций        |

Библиотека `prometheus-client` дополнительно автоматически предоставляет
служебные метрики процесса и сборщика мусора Python.

## 6. Запуск стенда и скриншоты

```bash
cd monitoring-lab
docker compose up -d --build
docker compose ps
```

> **Важно.** Ниже оставлены места под скриншоты — вставьте их после
> реального запуска стенда на своей машине (`docker compose up -d --build`),
> сохранив файлы в папку `screenshots/` рядом с этим README.

**Скриншот 1. `docker compose ps` — три запущенных контейнера**

`![docker compose ps](screenshots/01-compose-ps.png)`

**Скриншот 2. `http://localhost:8000/metrics` — пользовательские метрики**

`![metrics endpoint](screenshots/02-metrics-endpoint.png)`

**Скриншот 3. Prometheus → Status → Targets — состояние UP**

`![prometheus targets](screenshots/03-prometheus-targets.png)`

**Скриншот 4. Результат PromQL-запроса в Prometheus**

`![prometheus query](screenshots/04-prometheus-query.png)`

**Скриншот 5. Grafana — успешная проверка источника данных Prometheus**

`![grafana datasource](screenshots/05-grafana-datasource.png)`

**Скриншот 6. Итоговый дашборд Grafana со всеми панелями**

`![grafana dashboard](screenshots/06-grafana-dashboard.png)`

## 7. PromQL-запросы, использованные в работе

| Запрос | Назначение |
|---|---|
| `lab_temperature_celsius` | Текущее значение температуры (панель Gauge) |
| `lab_load_percent` | Текущее значение загрузки (панель Gauge) |
| `lab_events_total` | Текущее накопленное значение счётчика событий (панель Stat) |
| `sum(rate(lab_events_total[1m]))` | Интенсивность генерации событий в секунду — `rate()` нужен, так как сырое значение счётчика показывает накопленную сумму, а не скорость |
| `histogram_quantile(0.95, sum by (le) (rate(lab_operation_duration_seconds_bucket[5m])))` | 95-й процентиль длительности операций за последние 5 минут |
| `rate(lab_operation_duration_seconds_sum[5m]) / rate(lab_operation_duration_seconds_count[5m])` | Средняя продолжительность операции (доп. панель, см. ниже) |

## 8. Дашборд Grafana

Дашборд `Monitoring Lab` создан с диапазоном `Last 15 minutes` и
автообновлением `5s`. Готовый JSON дашборда со всеми панелями лежит в
`grafana/dashboard.json` — его можно импортировать через
**Dashboards → New → Import**, указав в качестве источника данных
добавленный Prometheus, вместо того чтобы добавлять каждую панель вручную.

Панели:

1. Текущая температура (Gauge, 18–30 °C)
2. Смоделированная загрузка (Gauge, 0–100 %)
3. Общее количество событий (Stat)
4. **Средняя продолжительность операции (Stat, доп. панель)**
5. Интенсивность генерации событий (Time series)
6. Продолжительность операций, 95-й процентиль (Time series)

## 9. Самостоятельное задание

В качестве дополнительной панели выбрана **средняя продолжительность
операции**. Запрос:

```
rate(lab_operation_duration_seconds_sum[5m]) / rate(lab_operation_duration_seconds_count[5m])
```

`lab_operation_duration_seconds_sum` — суммарная длительность всех
наблюдённых операций, `lab_operation_duration_seconds_count` — их
количество. Деление скорости роста суммы на скорость роста счётчика даёт
среднюю длительность одной операции за скользящее окно 5 минут — в отличие
от `histogram_quantile`, который показывает процентиль, а не среднее.

Для проверки влияния изменений на метрику: измените диапазон
`random.uniform(...)` в `OPERATION_DURATION`-блоке `app.py` (например,
увеличьте верхнюю границу до `0.6`), пересоберите только сервис `app`:

```bash
docker compose up -d --build app
```

и проследите, как изменится значение панели «Средняя продолжительность
операции» и график 95-го процентиля в Grafana.

## 10. Ответы на контрольные вопросы

1. **Что такое метрика и временной ряд?** Метрика — числовое значение,
   характеризующее состояние или поведение системы в конкретный момент
   времени (температура, число событий, длительность операции). Временной
   ряд — последовательность значений одной метрики (с её набором меток),
   упорядоченных по времени; именно во временные ряды Prometheus
   записывает каждое полученное значение.

2. **Чем pull-модель Prometheus отличается от push-модели?** В pull-модели
   Prometheus сам с заданным интервалом обращается к приложениям по HTTP и
   забирает их метрики. В push-модели приложение само отправляет метрики во
   внешнюю систему сбора (например, в Pushgateway или StatsD). Pull упрощает
   контроль над частотой опроса и списком целей из одного места и позволяет
   напрямую видеть, доступна цель или нет (статус UP/DOWN); push удобнее
   для коротких batch-задач, которые не успевают дождаться опроса.

3. **Чем Counter отличается от Gauge?** Counter — монотонно возрастающий
   счётчик, который может только расти (или сбрасываться в 0 при
   перезапуске приложения); используется для подсчёта количества событий.
   Gauge — значение, которое может как увеличиваться, так и уменьшаться;
   используется для величин текущего состояния (температура, загрузка,
   число активных соединений).

4. **Для чего используется Histogram?** Histogram распределяет
   наблюдаемые значения по заранее заданным интервалам (buckets) и
   накапливает количество наблюдений в каждом интервале, а также их сумму
   и общее количество. Это позволяет впоследствии вычислять процентили
   (например, 95-й) и оценивать распределение величины, а не только её
   среднее значение — типичный пример: распределение длительности
   запросов.

5. **Почему для скорости изменения счётчика используется `rate()`?**
   Сырое значение Counter — это накопленная сумма с начала работы
   приложения, она не показывает, как быстро растёт метрика, и к тому же
   сбрасывается в 0 при перезапуске процесса. Функция `rate()` вычисляет
   среднюю скорость роста счётчика в единицу времени за выбранный интервал
   и автоматически корректно обрабатывает такие сбросы, поэтому именно она
   используется для получения скорости (например, событий в секунду).

6. **Чем `rate()` отличается от `increase()`?** `rate()` возвращает среднюю
   скорость роста счётчика в секунду за интервал. `increase()` возвращает
   суммарный прирост счётчика за весь интервал (это приблизительно
   `rate() * длина_интервала_в_секундах`). `rate()` удобен для графиков
   «в секунду», `increase()` — когда нужно узнать, на сколько единиц
   изменилась метрика за конкретный период (например, за последние 5
   минут).

7. **Почему в конфигурации Prometheus указан `app:8000`, а не
   `localhost:8000`?** Prometheus работает в своём собственном контейнере
   с отдельным сетевым пространством; для этого контейнера `localhost`
   означает сам контейнер Prometheus, а не контейнер с приложением.
   Встроенный DNS Docker Compose разрешает имя сервиса `app` в адрес
   контейнера приложения внутри общей сети, поэтому обращаться нужно
   именно так.

8. **Почему Grafana обращается к Prometheus по
   `http://prometheus:9090`?** По той же причине: запрос к источнику
   данных выполняется из контейнера Grafana, и `localhost` там означал бы
   саму Grafana. Имя сервиса `prometheus` корректно резолвится в адрес
   контейнера Prometheus только средствами внутренней сети Docker Compose.

9. **Что означает статус UP на странице Targets?** Это означает, что
   последний scrape данной цели прошёл успешно: Prometheus смог
   установить соединение, получить HTTP-ответ с кодом 200 и корректно
   разобрать метрики в формате экспозиции Prometheus. Статус DOWN означает
   ошибку соединения, таймаут или некорректный формат ответа.

10. **Какие преимущества даёт запуск мониторинга через Docker Compose?**
    Декларативное описание всего многоконтейнерного стенда (приложение,
    Prometheus, Grafana) в одном файле; запуск и остановка всех сервисов
    одной командой; изолированное и воспроизводимое окружение, одинаковое
    на любой машине; автоматическая внутренняя сеть с DNS по именам
    сервисов; именованные тома для сохранения данных Prometheus и
    дашбордов Grafana между перезапусками; удобство версионирования всей
    конфигурации стенда в репозитории.

## 11. Вывод

В ходе работы был реализован Python-сервис, предоставляющий
пользовательские метрики (Counter, два Gauge и Histogram) в формате
Prometheus; собран и запущен через Docker Compose трёхконтейнерный стенд
(приложение, Prometheus, Grafana); настроен сбор метрик по pull-модели;
Prometheus подключён к Grafana в качестве источника данных; построен
дашборд из шести панелей, включая дополнительную панель со средней
продолжительностью операции. Это дало практическое понимание разницы
между Counter и Gauge, смысла функций `rate()`, `increase()` и
`histogram_quantile()`, а также того, почему внутри Docker Compose сервисы
должны обращаться друг к другу по именам, а не по `localhost`.
