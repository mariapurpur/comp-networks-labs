# Лабораторная работа № 1. Loki + Zabbix + Grafana

---

## Ход работы

### Часть 1. Настройка логирования (Nextcloud + Promtail + Loki)
#### 1. Подготовка конфигурационных файлов 

`docker-compose.yml`:

```yaml
services:

  nextcloud:
    image: nextcloud:29.0.6
    container_name: nextcloud # на это имя будет завязана настройка забикса далее, так что лучше не менять
    ports:
      - "8080:80"
    volumes:
      - nc-data:/var/www/html/data

  loki: # сервис-обработчик логов
    image: grafana/loki:2.9.0
    container_name: loki
    ports:
      - "3100:3100"
    command: -config.file=/etc/loki/local-config.yaml # запуск с дефолтным конфигом

  promtail: # сервис-сборщик логов
    image: grafana/promtail:2.9.0
    container_name: promtail
    volumes:
      - nc-data:/opt/nc_data # та же самая директория, которая монтируется в Nextcloud
      - ./promtail_config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml

  grafana: # сервис визуализации
    environment:
      - GF_PATHS_PROVISIONING=/etc/grafana/provisioning # просто
      - GF_AUTH_ANONYMOUS_ENABLED=true # дефолтные
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin # настройки
    command: /run.sh
    image: grafana/grafana:11.2.0
    container_name: grafana
    ports:
      - "3000:3000"

  postgres-zabbix:
    image: postgres:15
    container_name: postgres-zabbix
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
    volumes:
      - zabbix-db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "zabbix"]
      interval: 10s
      retries: 5
      start_period: 5s

  zabbix-server:
    image: zabbix/zabbix-server-pgsql:ubuntu-6.4-latest # непосредственно бэкенд забикса
    container_name: zabbix-back
    ports:
      - "10051:10051"
    depends_on:
      - postgres-zabbix
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
      DB_SERVER_HOST: postgres-zabbix

  zabbix-web-nginx-pgsql:
    image: zabbix/zabbix-web-nginx-pgsql:ubuntu-6.4-latest # фронтенд забикса
    container_name: zabbix-front
    ports:
      - "8082:8080" # внешний порт можно любой по своему желанию
    depends_on:
      - postgres-zabbix
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: zabbix
      POSTGRES_DB: zabbix
      DB_SERVER_HOST: postgres-zabbix
      ZBX_SERVER_HOST: zabbix-back

volumes:
  nc-data:
  zabbix-db:
```

`promtail_config.yml`:

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: system
    static_configs:
      - targets:
          - localhost
        labels:
          job: nextcloud_logs
          __path__: /opt/nc_data/*.log
```

#### 2. Запуск контейнеров и проверка статуса сервисов

Все контейнеры запущены

![Запущенные контейнеры](images/01_docker_ps.png)

#### 3. Инициализация Nextcloud и проверка генерации логов

Откроем http://localhost:8080 и инициализируем Nextcloud

![Страница инициализации Nextcloud в браузере](images/02_nextcloud_initialisation.png)

![Инициализация Nextcloud прошла успешно](images/03_nextcloud_initialised.png)

Проверим, что логи сохраняются в файл `nextcloud.log`

![Содержимое файла nextcloud.log](images/04_nextcloud_logs.png)

#### 4. Проверка захвата лог-файла агентом Promtail

Смотрим логи контейнера promtail

![Promtail подцепил нужный файл](images/05_promtail_logs.png)

### Часть 2. Настройка мониторинга (Zabbix)

#### 1. Импорт шаблона мониторинга

`template.yml`:

```yaml
zabbix_export:
  version: '6.4'
  template_groups:
    - uuid: a571c0d144b14fd4a87a9d9b2aa9fcd6
      name: Templates/Applications
  templates:
    - uuid: a615dc391a474a9fb24bee9f0ae57e9e
      template: 'Test ping template'
      name: 'Test ping template'
      groups:
        - name: Templates/Applications
      items:
        - uuid: a987740f59d54b57a9201f2bc2dae8dc
          name: 'Nextcloud: ping service'
          type: HTTP_AGENT
          key: nextcloud.ping
          value_type: TEXT
          trends: '0'
          preprocessing:
            - type: JSONPATH
              parameters:
                - $.body.maintenance
            - type: STR_REPLACE
              parameters:
                - 'false'
                - healthy
            - type: STR_REPLACE
              parameters:
                - 'true'
                - unhealthy
          url: 'http://{HOST.HOST}/status.php'
          output_format: JSON
          triggers:
            - uuid: a904f3e66ca042a3a455bcf1c2fc5c8e
              expression: 'last(/Test ping template/nextcloud.ping)="unhealthy"'
              recovery_mode: RECOVERY_EXPRESSION
              recovery_expression: 'last(/Test ping template/nextcloud.ping)="healthy"'
              name: 'Nextcloud is in maintenance mode'
              priority: DISASTER
```
Импортируем template.yml в Zabbix, в раздел Templates:

<img width="1876" height="742" alt="Снимок экрана 2026-12-01 181911" src="https://github.com/user-attachments/assets/a5411d9e-85f1-4559-8de6-9a2477628073" />

<img width="1651" height="555" alt="Снимок экрана 2026-12-01 181939" src="https://github.com/user-attachments/assets/348d0c68-51e0-4a5d-bb6d-02bcc271e436" />

#### 2. Настройка доверенных доменов (`trusted_domains`) в Nextcloud

Добавляем имя контейнера nextcloud в список доверенных доменов и проверяем результат:

<img width="70%" height="379" alt="Снимок экрана 2026-11-30 200708" src="https://github.com/user-attachments/assets/8cb77a60-acec-4efc-a947-9d9e760cd242" />

#### 3. Создание и настройка хоста в Zabbix
Создаём хост Nextcloud, добавляем его в группу Applications и привязываем шаблон Test ping template.

<img width="1553" height="746" alt="Снимок экрана 2026-12-03 161034" src="https://github.com/user-attachments/assets/a901f6fc-2c80-4352-b682-c7f6070a0cef" />

#### 4. Проверка сбора метрик (*Latest data*) и тестирование срабатывания триггера (*Maintenance mode*)

Проверяем, что Zabbix получает статус Nextcloud. В обычном режиме значение элемента Nextcloud: ping service - healthy.

<img width="1304" height="467" alt="Снимок экрана 2026-12-03 161419" src="https://github.com/user-attachments/assets/5f4cc7db-2884-4021-9eaf-7dc7a9608e50" />

Включаем режим обслуживания Nextcloud:

<img width="70%" height="178" alt="Снимок экрана 2026-12-05 135916" src="https://github.com/user-attachments/assets/19369c64-d88c-418b-a755-bc6f728db459" />

После обновления данных значение меняется на unhealthy, а триггер сообщает о переходе Nextcloud в режим обслуживания:

<img width="1323" height="465" alt="Снимок экрана 2026-12-03 161651" src="https://github.com/user-attachments/assets/8d06dadc-36a2-4e87-a831-2862a23dc39c" />

<img width="1543" height="278" alt="Снимок экрана 2026-12-03 161750" src="https://github.com/user-attachments/assets/96bcb677-7d6d-4992-a7fe-a783cbe2fe31" />

Выключаем режим обслуживания:

<img width="70%" height="178" alt="Снимок экрана 2026-12-05 140015" src="https://github.com/user-attachments/assets/1790d2a6-5356-40f2-b400-51468399e56b" />

После этого статус снова становится healthy:

<img width="70%" height="158" alt="Снимок экрана 2026-12-03 161841" src="https://github.com/user-attachments/assets/b9c0655e-3f1d-4215-9f4d-89f1abe561a7" />

### Часть 3. Интеграция и визуализация (Grafana)
#### 1. Установка и активация плагина Zabbix в Grafana

Устанавливаем плагин alexanderzobnin-zabbix-app и активируем его в Grafana.

#### 2. Подключение источника данных Loki

![Подключение источника данных Loki 1](images/adding_loki_source_1.png)
![Подключение источника данных Loki 2](images/adding_loki_source_2.png)
![Подключение источника данных Loki 3](images/adding_loki_source_3.png)
![Подключение источника данных Loki 4](images/adding_loki_source_4.png)

#### 3. Подключение источника данных Zabbix

Добавляем источник данных Zabbix, указываем адрес API:

```
docker exec grafana grafana cli plugins install alexanderzobnin-zabbix-app 6.12.0
```

Проверяем загрузку:

<img width="70%" height="140" alt="image" src="https://github.com/user-attachments/assets/11514275-9d7e-4568-b49f-07155b8845ce" />


#### 4. Проверка получения данных в разделе *Explore*

Проверяем Loki
![Explore Loki](images/explore_loki.png)

Проверяем Zabbix

Выбираем группу Applications, хост Nextcloud и элемент Nextcloud: ping service. Используем тип запроса Text, так как элемент возвращает текстовый статус.

<img width="1919" height="937" alt="image" src="https://github.com/user-attachments/assets/add2df6c-1fb1-4a0b-b5d2-99a67549006f" />

<img width="1919" height="945" alt="image" src="https://github.com/user-attachments/assets/f552b983-9a49-4eae-a5fe-f850278fb1dc" />


### Практическое задание
#### 1. Тестирование запросов к источникам данных

Запросы к Loki:

Вывод в человекочитаемом формате
![Тестирование запросов к Loki 1](images/test_loki_1.png)


Вывод графика количества логов за последние 6 часов
![Тестирование запросов к Loki 2](images/test_loki_2.png)


Вывод лога с ошибкой авторизации
![Тестирование запросов к Loki 3](images/test_loki_3.png)


Вывод всех логов уровня >= 2 (Warnings и Errors)
![Тестирование запросов к Loki 4](images/test_loki_4.png)

#### 2. Создание дашборда с таблицей логов из Loki

![Создание дашборда  Loki 1](images/dashboard_loki_1.png)
![Создание дашборда  Loki 2](images/dashboard_loki_2.png)
![Создание дашборда  Loki 3](images/dashboard_loki_3.png)
![Создание дашборда  Loki 4](images/dashboard_loki_4.png)
![Создание дашборда  Loki 5](images/dashboard_loki_5.png)

#### 3. Создание дашборда с визуализацией статуса из Zabbix

Создаём новый дашборд Grafana с источником данных Zabbix. Добавляем панель для отображения текущего статуса Nextcloud.

<img width="1919" height="954" alt="Снимок экрана 2026-12-05 135142" src="https://github.com/user-attachments/assets/397522e6-ce2c-4f86-961f-1786e07ae39e" />

Для получения текстового значения выбираем тип запроса Text, а в качестве визуализации используем Stat.

<img width="1919" height="941" alt="image" src="https://github.com/user-attachments/assets/172d5c55-dd7f-4076-b115-06b055d091da" />

Настраиваем цветовые соответствия (Value mappings):

<img width="70%" height="458" alt="image" src="https://github.com/user-attachments/assets/d4c8e31d-2f8d-4df6-91c8-e8ed16b36725" />

healthy — WORKING (зелёный);

unhealthy — MAINTENANCE (красный).

Проверяем работу панели при включении режима обслуживания Nextcloud:

<img width="70%" height="178" alt="Снимок экрана 2026-12-05 135916" src="https://github.com/user-attachments/assets/81f413eb-5059-4f6c-8067-13a7ab15e014" />

Панель показывает красный статус MAINTENANCE.

<img width="1914" height="939" alt="Снимок экрана 2026-12-05 135929" src="https://github.com/user-attachments/assets/6b75a112-a96a-4a66-9b4b-56ccd700ca57" />

Выключаем режим обслуживания:

<img width="70%" height="178" alt="Снимок экрана 2026-12-05 140015" src="https://github.com/user-attachments/assets/3db469c1-3ffc-47f1-ad87-053b1c4b20b2" />

После обновления данных панель снова показывает зелёный статус WORKING.

<img width="1919" height="948" alt="Снимок экрана 2026-12-05 140043" src="https://github.com/user-attachments/assets/3619af94-6ecd-4c73-87a8-66acaa54dc21" />

Сохраняем созданный дашборд.

<img width="50%" height="121" alt="Снимок экрана 2026-12-05 140240" src="https://github.com/user-attachments/assets/3c955836-332b-4072-9baa-140e4546a12b" />

## Ответы на контрольные вопросы

### 1. Чем SLO отличается от SLA?

SLO (Service Level Objective) - это внутренняя техническая цель команды, к которой инженеры стремятся при поддержке сервиса. Например, команда решает для себя, что сервис должен быть доступен 99,9% времени в месяц, а 95% запросов должны обрабатываться быстрее 200 миллисекунд.

SLA (Service Level Agreement) - это официальное юридическое соглашение или договор между поставщиком услуги и клиентом, в котором прописаны обязательства и реальные последствия за их нарушение (штрафы, компенсации, возврат средств). Поэтому в жизни SLA всегда ставят чуть ниже, чем SLO (например, внутренний ориентир SLO 99,95%, а в договоре SLA прописано 99,9%). Так остается запас прочности, чтобы заметить деградацию и починить систему раньше, чем компания начнет платить штрафы клиентам.

### 2. Чем отличается инкрементальный бэкап от дифференциального?

Инкрементальный бэкап сохраняет только те файлы, которые изменились или появились с момента последнего любого бэкапа (полного или предыдущего инкрементального). За счет этого он создается максимально быстро и занимает меньше всего места на диске, но для восстановления данных придется по цепочке накатывать сначала полный бэкап, а затем по очереди каждый инкрементальный снимок.

Дифференциальный бэкап каждый раз сохраняет все изменения, накопившиеся с момента последнего полного бэкапа. Со временем такие копии начинают занимать больше места и создаваться дольше, чем инкрементальные, зато восстанавливать систему гораздо проще и надежнее: достаточно взять всего два файла - последний полный бэкап и самый свежий дифференциальный.

### 3. В чем разница между мониторингом и observability?

Мониторинг и observability (наблюдаемость) - это два уровня понимания того, что происходит с системой.

Мониторинг отвечает на вопрос «Работает ли сервис прямо сейчас?». Он следит за заранее известными показателями (например, Zabbix каждую минуту проверяет статус Nextcloud) и оповещает, если что-то выходит за рамки нормы. Однако когда тревога сработала, он говорит, что сломалось, но не объясняет почему. Здесь подключается observability: это свойство системы отдавать достаточно подробных данных - метрик, логов и трассировок, - чтобы инженер мог понять первопричину любой, даже неизвестной ранее ошибки. В нашей работе за это отвечает связка Promtail + Loki + Grafana: когда статус становится красным, мы открываем сырые логи Nextcloud и видим точный контекст ошибки.
