# Лабораторная работа №1: HA Postgres Cluster

## Цель работы
Целью данной лабораторной работы является развёртывание и настройка высокодоступного кластера Postgres по схеме ниже с помощью Docker, Patroni, Zoo и HAProxy.  

<img width="982" height="675" alt="image" src="https://github.com/user-attachments/assets/fec9d399-e948-455b-9aaa-c2791d35ccbf" />  

---
## Ход работы

### Часть 1: Поднимаем Postgres

1. Создали Dockerfile (немного исправленный).
```
FROM postgres:15

RUN apt-get update -y && \
    apt-get install -y --no-install-recommends \
        netcat-openbsd python3-pip curl python3-psycopg2 python3-venv iputils-ping && \
    rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /opt/patroni-venv && \
    /opt/patroni-venv/bin/pip install --upgrade pip && \
    /opt/patroni-venv/bin/pip install "patroni[zookeeper]<4" psycopg2-binary

COPY postgres0.yml /postgres0.yml
COPY postgres1.yml /postgres1.yml

ENV PATH="/opt/patroni-venv/bin:$PATH"
USER postgres
```

2. Создаём docker-compose.yml.
```
name: ha-pg-cluster

services:
  pg-master:
    build: .
    image: localhost/postgres:patroni
    container_name: pg-master
    hostname: pg-master
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      PGDATA: '/var/lib/postgresql/data/pgdata'
    expose:
      - 8008
      - 5432
    ports:
      - "55433:5432"                  # 5433 был занят :(
      - "8008:8008"
    volumes:
      - pg-master:/var/lib/postgresql/data
    command: patroni /postgres0.yml
    networks: [pgnet]

  pg-slave:
    build: .
    image: localhost/postgres:patroni
    container_name: pg-slave
    hostname: pg-slave
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      PGDATA: '/var/lib/postgresql/data/pgdata'
    expose:
      - 8008
      - 5432
    ports:
      - "5434:5432"
      - "8009:8008"
    volumes:
      - pg-slave:/var/lib/postgresql/data
    command: patroni /postgres1.yml
    networks: [pgnet]

  zoo:
    image: confluentinc/cp-zookeeper:7.7.1
    container_name: zoo
    hostname: zoo
    restart: always
    ports:
      - "2181:2181"
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    networks: [pgnet]

networks:
  pgnet:
    name: pgnet

volumes:
  pg-master:
  pg-slave:
```

3. Создаём конфиг для первой ноды (postgres0.yml).
```
scope: my_cluster
name: postgresql0

restapi:
  listen: 0.0.0.0:8008
  connect_address: pg-master:8008

zookeeper:
  hosts:
    - zoo:2181

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 10485760
    primary_start_timeout: 300
    synchronous_mode: true
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: "on"
        wal_keep_size: 128MB
        max_wal_senders: 10
        max_replication_slots: 10
        wal_log_hints: "on"
        archive_mode: "always"
        archive_timeout: 1800s
        archive_command: mkdir -p /tmp/wal_archive && test ! -f /tmp/wal_archive/%f && cp %p /tmp/wal_archive/%f
  pg_hba:
    - local all all trust
    - host replication replicator 0.0.0.0/0 md5
    - host all all 0.0.0.0/0 md5

postgresql:
  listen: 0.0.0.0:5432
  connect_address: pg-master:5432
  data_dir: /var/lib/postgresql/data/postgresql0
  bin_dir: /usr/lib/postgresql/15/bin
  pgpass: /tmp/pgpass0
  authentication:
    replication:
      username: replicator
      password: rep-pass
    superuser:
      username: postgres
      password: postgres
  parameters:
    unix_socket_directories: '.'

watchdog:
  mode: off

tags:
  nofailover: false
  noloadbalance: false
  clonefrom: false
  nosync: false
```
4. И конфиг для второй ноды (postgres1.yml), который в целом является тем же самым, что и для первой, но вместо pg-master:8008 мы делаем pg-slave:8008. Указываем в postgresql data_dir как postgresql1, а не postgresql0.

5. Заранее создадим haproxy.cfg, потому что если он не будет существовать в момент up, то Docker создаст папку с таким именем и всё упадёт. 
```
global
    maxconn 100
    log stdout format raw local0 info

defaults
    log global
    mode tcp
    retries 3
    timeout client 30m
    timeout connect 4s
    timeout server 30m
    timeout check 5s

listen stats
    mode http
    bind *:7000
    stats enable
    stats uri /
    stats refresh 5s

listen postgres
    bind *:5432
    option httpchk
    http-check send meth GET uri /primary
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server pg_master pg-master:5432 maxconn 100 check port 8008
    server pg_slave  pg-slave:5432  maxconn 100 check port 8008

listen postgres_read
    bind *:5435
    option httpchk
    http-check send meth GET uri /replica
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server pg_master pg-master:5432 maxconn 100 check port 8008
    server pg_slave  pg-slave:5432  maxconn 100 check port 8008
```

6. Теперь пробуем деплоить и смотрим как распределились роли.

<img width="1074" height="328" alt="image" src="https://github.com/user-attachments/assets/0d64bf80-e7a4-4e29-8b55-4de0a84b9646" />  
<img width="1078" height="208" alt="image" src="https://github.com/user-attachments/assets/9f77cf6e-ee2b-4592-9051-46be913ae562" />  
<img width="1175" height="189" alt="image" src="https://github.com/user-attachments/assets/77bbe046-4f4a-4432-951f-398f6f570778" />  
<img width="1896" height="892" alt="image" src="https://github.com/user-attachments/assets/fa612483-f5ac-48c4-938f-1eed3c6191cb" />  
<img width="1893" height="1043" alt="image" src="https://github.com/user-attachments/assets/e845c7ea-00db-4320-a803-837deecd9e8e" />

Видим из скриншотов, что всё запустилось как надо, и лидером является master, а рабом — slave. Ура!

### Часть 2: Проверяем репликацию

1. Возьмём в качестве клиента pgAdmin 4. Сначала создадим два сервера и на всякий случай проверим, что действительно лидером является pg-master.

<img width="1172" height="360" alt="image" src="https://github.com/user-attachments/assets/b54e1155-4405-4bef-aadb-ff800ff38e6b" />  
<img width="312" height="280" alt="image" src="https://github.com/user-attachments/assets/d4cde937-8621-408c-b390-f58789573d03" />  

2. Создадим таблицу и наполним её.

<img width="661" height="400" alt="image" src="https://github.com/user-attachments/assets/24b08297-4d55-4ea6-99f4-3fb2d509bb04" />  
<img width="655" height="401" alt="image" src="https://github.com/user-attachments/assets/52e218ba-a7f5-463f-97d7-d244f2a09442" />  
<img width="655" height="571" alt="image" src="https://github.com/user-attachments/assets/ae9c0049-e58f-432a-b7e6-d065aec06011" />  
<img width="954" height="439" alt="image" src="https://github.com/user-attachments/assets/fda86d0d-1c1a-4811-a0e1-1c4e83fc5fc6" />  
<img width="692" height="494" alt="image" src="https://github.com/user-attachments/assets/7bb3d1e2-3d7c-4251-9150-65f06bbc0c77" />

3. Теперь зайдём в pg-slave и заметим, что действительно произошла магия и создалась такая же таблица с такими же данными.

<img width="655" height="555" alt="image" src="https://github.com/user-attachments/assets/7eca978e-6083-43b5-8833-b94b75a6cb81" />

4. Попробуем добавить запись и вообще удалить эту таблицу. Как и ожидается, этого сделать не получается.

<img width="740" height="389" alt="image" src="https://github.com/user-attachments/assets/16c82b27-b97f-4378-944c-10403f8a5aff" />  
<img width="658" height="390" alt="image" src="https://github.com/user-attachments/assets/5a4d83f4-e996-402c-89c8-50972900c785" />

### Часть 3: Делаем высокую доступность

1. Добавим HAProxy в docker-compose.yml. Для этого достаточно вставить небольшой блок кода в уже существующую версию.
```
  haproxy:
    image: haproxy:3.0
    container_name: postgres_entrypoint
    hostname: postgres_entrypoint
    restart: always
    ports:
      - "55432:5432"                    # та же самая проблема, что и раньше
      - "5435:5435"
      - "7000:7000"
    depends_on:
      - pg-master
      - pg-slave
      - zoo
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
    networks: [pgnet]
```

2. Проверим, что всё поднимется как раньше и HAProxy тоже запустится без проблем. Как видим, всё заработало, и хоть HAProxy показывает ошибку, он работает, и это видно в дальнейшей работе с pgAdmin 4.

<img width="374" height="166" alt="image" src="https://github.com/user-attachments/assets/9de266fa-29ff-463f-a143-898eaeb30749" />  
<img width="1900" height="203" alt="image" src="https://github.com/user-attachments/assets/3b37d192-7016-4329-b37a-88d26deaac47" />  
<img width="1863" height="695" alt="image" src="https://github.com/user-attachments/assets/e9efa63c-2321-49b9-ac2b-5f8112985e21" />

3. Создадим сервер для HAProxy в pgAdmin 4 по аналогии с прошлым.

<img width="666" height="430" alt="image" src="https://github.com/user-attachments/assets/25671d17-f5fc-4e8a-b8d5-d1a0b189493d" />  
<img width="662" height="430" alt="image" src="https://github.com/user-attachments/assets/6c902fad-4e79-4376-8b49-e273b21c0b45" />

4. Profit!

### Задание

1. Из вот такой красивой таблички уточняем, кто у нас лидер. Видим, что это pg-master, и выключать доступ мы будем именно до него.

<img width="1072" height="139" alt="image" src="https://github.com/user-attachments/assets/9959c829-7042-4167-8442-c785189ade03" />

2. Убиваем pg-master с помощью `docker stop pg-master`. Видим следующую картину в agAdmin 4.

<img width="773" height="315" alt="image" src="https://github.com/user-attachments/assets/f4d9fc57-c72a-4555-bce5-3602a7cda371" />

3. Переподключимся и проверим, что чтение и запись работают. Как видим, лидер поменялся на pg-slave.

<img width="671" height="426" alt="image" src="https://github.com/user-attachments/assets/bef1bd88-ec95-4efd-9f62-fe8dfe515988" />  
<img width="958" height="435" alt="image" src="https://github.com/user-attachments/assets/268c24e2-e53f-4887-8fe7-21312c251547" />  
<img width="778" height="441" alt="image" src="https://github.com/user-attachments/assets/43e33e2b-c119-4129-87de-ad3d29f9b491" />

4. Проверим потерю данных.

<img width="823" height="427" alt="image" src="https://github.com/user-attachments/assets/248984c9-dd00-4c86-b2a1-8f8dc49eef7c" />

Как видим, всё получилось :)

## Ответы на контрольные вопросы

1. Порты 8008 и 5432 вынесены в разные директивы, expose и ports. По сути, если записать 8008 в ports, то он тоже станет exposed. В чем разница?

**Ответ:** Директива expose лишь декларирует, какие порты слушает контейнер, и по сути является метаданными. В общей пользовательской сети контейнеры и так видят все слушающие порты друг друга, поэтому health-check HAProxy к REST API Patroni по адресу pg-master:8008 работает без всякой публикации. Директива ports же создаёт реальное NAT-правило вида хост:контейнер и делает порт доступным с хоста, а при биндинге на 0.0.0.0 и из локальной сети, при этом публикация автоматически подразумевает expose. Именно поэтому 8008 был дополнительно вынесен в ports, чтобы проверять endpoint /primary через curl с Windows, а порт 5432 опубликован как 55433 и 5434 для подключения pgAdmin.

2. При обычном перезапуске композ-проекта, будет ли сбилден заново образ? А если предварительно отредактировать файлы postgresX.yml? А если содержимое самого Dockerfile? Почему?

**Ответ:** Ни обычный перезапуск композ-проекта, ни предварительная правка postgresX.yml, ни правка самого Dockerfile сами по себе пересборку не запускают. Compose не отслеживает содержимое контекста сборки и собирает образ только в том случае, если образа с указанным тегом нет локально либо если явно передан флаг --build. При явной пересборке изменённый YAML инвалидирует кэш начиная со слоя COPY, так как ключом кэша для COPY/ADD является хэш содержимого файлов, — тяжёлые слои apt и pip при этом берутся из кэша, и сборка занимает секунды. Правка же Dockerfile инвалидирует кэш с изменённой инструкции и всех последующих, поскольку ключом кэша для RUN служит текст команды. Отсюда следуют два вывода: поскольку конфиги вшиты в образ через COPY, для применения их изменений нужны пересборка и пересоздание контейнеров, а параметры секции bootstrap.dcs применяются только при первичной инициализации кластера и далее хранятся в ZooKeeper.
