# Домашнее задание к занятию "`Базы данных в облаке`" - `Белов Михаил`

### Цель задания

На лекции вы узнали, как работать с системами управления баз данных. Теперь вы поработаете над созданием кластера и проверке работоспособности репликации в кластере. В результате выполнения этого задания вы научитесь:

- создавать кластер PostgreSQL;

- подключаться к мастеру и реплике;

- проверять работоспособность репликации в кластере

#### Создание кластера

1. Перейдите на главную страницу сервиса Managed Service for PostgreSQL.
![Managed Service for PostgreSQL](/img/managed_service_pg.png)
2. Создайте кластер PostgreSQL со следующими параметрами:
- класс хоста: s2.micro, диск network-ssd любого размера;
![host class](/img/host_class.png)
- хосты: нужно создать два хоста в двух разных зонах доступности и указать необходимость публичного доступа, то есть публичного IP адреса, для них;
![2 hosts with public IP](/img/public_ip_hosts.png)
- установите учётную запись для пользователя и базы.
![user_password](/img/user_password.png)

Остальные параметры оставьте по умолчанию либо измените по своему усмотрению.
![other settings](/img/other_settings.png)
- Нажмите кнопку «Создать кластер» и дождитесь окончания процесса создания, статус кластера = RUNNING. Кластер создаётся от 5 до 10 минут.
![cluster running](/img/cluster_running.png)

#### Подключение к мастеру и реплике
- Используйте инструкцию по подключению к кластеру, доступную на вкладке «Обзор»: cкачайте SSL-сертификат и подключитесь к кластеру с помощью утилиты psql, указав hostname всех узлов и атрибут `target_session_attrs=read-write.`

1. Установите сертификат:
```
mkdir -p ~/.postgresql && \
wget "https://storage.yandexcloud.net/cloud-certs/CA.pem" \
    --output-document ~/.postgresql/root.crt && \
chmod 0655 ~/.postgresql/root.crt
```
2. Установите зависимости:
```
sudo apt update && sudo apt install --yes postgresql-client
```
3. Подключитесь к базе данных:
```
psql "host=rc1a-ce09dja6nho1qn8i.mdb.yandexcloud.net,rc1d-vono36dvv0gtrlvp.mdb.yandexcloud.net \
    port=6432 \
    sslmode=verify-full \
    dbname=db1 \
    user=mike \
    target_session_attrs=read-write"
```
После выполнения команды введите пароль пользователя для завершения процедуры подключения.

4. Для проверки успешности подключения выполните запрос:
```
SELECT version();
```
Подробнее о подключении к базе данных в кластере PostgreSQL см. в документации.
![db connect](/img/db_connect.png)
![select version](/img/select_db_version.png)

- Проверьте, что подключение прошло к master-узлу.
```
select case when pg_is_in_recovery() then 'REPLICA' else 'MASTER' end;
```
![check connection to master](/img/master_connection_check.png)

- Посмотрите количество подключенных реплик:
```
select count(*) from pg_stat_replication;
```
![replica count](/img/replicas_count.png)

#### Проверьте работоспособность репликации в кластере
- Создайте таблицу и вставьте одну-две строки.
```
CREATE TABLE test_table(text varchar);
```
```
insert into test_table values('Строка 1');
```
- Выйдите из psql командой \q.

- Теперь подключитесь к узлу-реплике. Для этого из команды подключения удалите атрибут `target_session_attrs` и в параметре атрибут `host` передайте только имя хоста-реплики. Роли хостов можно посмотреть на соответствующей вкладке UI консоли.
![connect to replica](/img/connect_to_replica.png)

- Проверьте, что подключение прошло к узлу-реплике.
```
select case when pg_is_in_recovery() then 'REPLICA' else 'MASTER' end;
```
![replica connect check](/img/replica_connect_check.png)

- Проверьте состояние репликации
```
select status from pg_stat_wal_receiver;
```

- Для проверки, что механизм репликации данных работает между зонами доступности облака, выполните запрос к таблице, созданной на предыдущем шаге:
```
select * from test_table;
```
![select *](/img/select.png)
