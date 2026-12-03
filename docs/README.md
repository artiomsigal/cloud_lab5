# Лабораторная работа №5. Облачные базы данных. Amazon RDS

**ФИО:** Артем Сигал  
**Группа:** Ia2403  

Цель работы — развернуть Amazon RDS for PostgreSQL в приватных подсетях, проверить доступ через группы безопасности и репликацию, затем восстановить строки после учебного удаления.

## Схема Части 1

![Схема размещения PostgreSQL](architecture.png)

![Редактируемая схема Draw.io](architecture.drawio)

В консоли AWS подтверждены VPC `timecapsule-dev-vpc` и приватные подсети ЛР3. Перед запуском проверены квоты региона. Для EC2 On-Demand Standard использовалось 4 из 32 vCPU, для RDS — 0 из 40 экземпляров. Ресурсы Части 1 получают префикс `lab5-` и тег `Lab=lab5`.

## 1. Размещение и доступ к базе

| Параметр | Настройка |
| --- | --- |
| DB subnet group | `lab5-db-subnets` с `timecapsule-dev-private-a` (10.24.10.0/24, `eu-central-1a`) и `timecapsule-dev-private-b` (10.24.11.0/24, `eu-central-1b`) |
| Группа клиента | `lab5-web-sg`, привязана к EC2 `lab5-web-server`, принимает SSH только от `timecapsule-dev-bastion-sg` |
| Группа RDS | `lab5-rds-sg`, единственный входящий доступ — `TCP 5432` от `lab5-web-sg` |

![Две приватные подсети в DB subnet group](screenshots/task1-subnets.png) ![Группа RDS](screenshots/task1-rds-sg.png) 
![Порт и источник входящего правила](screenshots/task1-rds-rule.png)

**Почему правило с Security Group удобнее IP?** Правило распространяется на допустимые сетевые интерфейсы, связанные с группой. Замена EC2 или его приватного IP не требует переписывать допуск к RDS, если новый интерфейс включён в ту же группу.

**Зачем две подсети?** Группа RDS должна покрывать как минимум две зоны региона. Основной экземпляр в этой работе занимает одну зону, а вторая подсеть позволяет разместить реплику отдельно. ![Документация AWS про RDS в VPC](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html)

## 2. Создание RDS

Конфигурация `lab5-db` (статус `Available`): PostgreSQL `18.7-R1` (последняя версия в списке консоли при создании), шаблон Sandbox, Single-AZ в `eu-central-1a`, `db.t4g.micro`, gp3 20 ГиБ, автомасштабирование хранилища выключено. База `lab5`, пользователь `dbadmin`, срок хранения резервных копий 7 дней. Шифрование и защита от удаления включены. Публичный доступ выключен. Пароль сгенерирован AWS и введён в скрытое приглашение `psql`. В отчёте и скриншотах пароль отсутствует.

![Статус Available](screenshots/task2-status.png) 
![Конфигурация базы](screenshots/task2-configuration.png)  
![Подключение](screenshots/task2-connectivity.png) 
![Резервные копии](screenshots/task2-backups.png) 
![Контрольное подключение с bastion](screenshots/task2-denied-bastion.png)

**Как проверить ограничение доступа?** Сверить `Publicly accessible = No` и единственный inbound на `5432` от клиентской группы. Затем выполнить успешный вход по `psql` с сервера в этой группе и контрольное подключение к порту с bastion без этой группы. Контрольная проверка отличает ограничение Security Group от простого отсутствия маршрута с локального компьютера.

**Почему выбрана зона a?** Её задаёт условие для основного экземпляра. Зона b остаётся для реплики. При этом основной экземпляр работает в режиме Single-AZ.

**От чего защищает deletion protection?** Она блокирует удаление экземпляра через RDS, пока функция включена. SQL-команды, в том числе `DELETE`, обрабатываются PostgreSQL независимо от настройки. ![Удаление экземпляра RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html)

## 3. Подключение и учебная таблица

Для задания создан `lab5-web-server` (`i-05e3e277b44976ce4`, `t3.micro`, Amazon Linux 2023) с приватным IPv4 `10.24.0.193` в подсети `timecapsule-dev-public-a`. Его единственная группа безопасности — `lab5-web-sg`. Пакет PostgreSQL устанавливается через user data. Для SSH запущен существующий `timecapsule-dev-bastion`.

С веб-сервера выполнено:

```bash
psql "host=<endpoint> user=dbadmin dbname=lab5 sslmode=require"
```

```sql
SELECT version();
\conninfo
CREATE TABLE notes (
  id         SERIAL PRIMARY KEY,
  body       VARCHAR(100) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
INSERT INTO notes (body) VALUES ('first'), ('second'), ('third');
SELECT * FROM notes ORDER BY id;
```

С EC2 команда `getent ahostsv4` разрешила endpoint в `10.24.10.60`. Локальный системный DNS в ответ на `dig` вернул `SERVFAIL` без A-записи. Повторный запрос с локального компьютера через `1.1.1.1` вернул ту же A-запись `10.24.10.60`. Подключение по TCP с bastion без группы клиента завершилось тайм-аутом (`124`). С EC2 запрос `SELECT version()` вернул PostgreSQL 18.7. `\conninfo` подтвердил порт 5432, пользователя `dbadmin` и TLS 1.3. В таблице `notes` получены три строки.

![Учебный веб-сервер](screenshots/task3-web-instance.png) 
![Версия PostgreSQL и TLS](screenshots/task3-connection.png) 
![Создание таблицы и три строки](screenshots/task3-notes.png)  
![DNS на EC2](screenshots/task3-dns-remote.png) 
![Системный DNS](screenshots/task3-dns-local.png) 
![Локальный запрос через 1.1.1.1](screenshots/task3-dns-local-public-resolver.png)

## 4. Реплика для чтения

Создана `lab5-db-replica` (статус `Available`): источник `lab5-db`, зона `eu-central-1b`, класс `db.t4g.micro`, та же клиентская схема доступа, без публичного доступа и защиты от удаления.

На реплике через её endpoint:

```sql
SELECT pg_is_in_recovery();
SELECT * FROM notes ORDER BY id;
INSERT INTO notes (body) VALUES ('from replica');
```

На основной базе:

```sql
SELECT pg_is_in_recovery();
INSERT INTO notes (body) VALUES ('fourth');
```

Основная база вернула `false`, реплика — `true`. Первая выборка реплики вернула `first`, `second` и `third`. Попытка `INSERT` на реплике завершилась ошибкой `cannot execute INSERT in a read-only transaction`. После записи `fourth` на основной базе повторная выборка реплики вернула все четыре строки. С вкладки Monitoring открыт исходный график CloudWatch. При периоде 1 минута статистика Average около 10:45 UTC показывала отставание примерно 8–9 секунд.

**Почему INSERT должен завершиться ошибкой?** Реплика применяет журнал основной базы и обслуживает запросы чтения. Запись в таблицу в режиме recovery запрещена. **Чем это отличается от Multi-AZ?** Обычная read replica асинхронна и имеет свой endpoint для чтения. Резервный экземпляр в конфигурации Multi-AZ DB instance синхронно получает изменения, служит для автоматического переключения при отказе и не обслуживает клиентские чтения. ![Реплики RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html), ![Конфигурации Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

![Реплика в eu-central-1b](screenshots/task4-replica.png) 
![SQL на реплике и отказ записи](screenshots/task4-replica-sql.png) 
![Проверка основной базы](screenshots/task4-primary-sql.png) 
![Строка fourth на реплике](screenshots/task4-fourth.png)
![График ReplicaLag](screenshots/task4-replica-lag.png)

## 5. Восстановление после ошибки

1. Основная база подтвердила наличие четырёх строк. `SELECT now() AT TIME ZONE 'UTC';` зафиксировал `2026-12-02 10:44:37.906713 UTC`. Консоль восстановления принимает время с точностью до секунды.
2. Примерно через минуту `DELETE FROM notes;` вернул `DELETE 4`. Основная база показала `0` через `SELECT count(*)`, а выборка на реплике вернула `(0 rows)`.
3. После подтверждения очистки AWS удалил реплику. Последняя доступная точка достигла `12:46:47 UTC+02:00` (`10:46:47 UTC`). В форме **Restore to point in time** введено `12:44:37 UTC+02:00`, то есть `10:44:37 UTC`. Доли секунды отброшены в пределах секунды, в которую в таблице были все четыре строки.
4. Восстановлен Single-AZ `lab5-db-restore` класса `db.t4g.micro` в `eu-central-1a`, с `lab5-db-subnets` и `lab5-rds-sg`, без публичного доступа и защиты от удаления. Запрос через отдельный endpoint (`10.24.10.208`) вернул исходные строки `first`, `second`, `third`, `fourth` с прежними идентификаторами и временем создания. Консоль подтвердила `Available`.
5. Восстановленная копия удалена без финального снимка и без сохранения автоматических резервных копий.

**Почему реплика не спасает данные?** Она воспроизводит подтверждённый `DELETE` из журнала, поэтому строки исчезают и на ней. **Почему восстановление создаёт новую базу?** RDS применяет журналы до заданного времени в отдельном экземпляре. Исходный экземпляр остаётся доступным для сравнения, а восстановленные данные можно проверить перед переносом. 
![Восстановление RDS на заданный момент](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html)

![Четыре строки и время UTC](screenshots/task5-before-delete.png) 
![Удаление четырёх строк](screenshots/task5-after-delete.png) 
![Пустая таблица на реплике](screenshots/task5-replica-empty.png) 
![Доступный диапазон PITR](screenshots/task5-latest-restore-time.png) 
![Выбранная точка восстановления](screenshots/task5-restore-time-setting.png) 
![Состояние восстановленной базы](screenshots/task5-restored-rds.png) 
![Четыре восстановленные строки](screenshots/task5-restored-notes.png)

## Сводка и очистка

| Ресурс | Итоговое состояние |
| --- | --- |
| `lab5-db-replica` | Удалена после проверки, что реплика применила учебный `DELETE`. |
| `lab5-db-restore` | Удалена после проверки восстановления четырёх строк. Финальный снимок и автоматические резервные копии не сохранены. |
| `lab5-db` | Защита от удаления отключена после проверки копии. База удалена без финального снимка и без сохранения автоматических резервных копий. |
| `lab5-db-subnets`, `lab5-rds-sg`, `lab5-web-sg` | Удалены после освобождения зависимостей. Исходные приватные подсети ЛР3 использовались через группу подсетей RDS. |
| `lab5-web-server` и корневой EBS `vol-0e4762b145e0e0d32` | EC2 в состоянии `Terminated`, корневой том отсутствует в списке EBS. |
| `timecapsule-dev-bastion` | По отдельному подтверждению возвращён в исходное состояние `Stopped`. |

- [x] Проверить `Databases (0)` в регионе `eu-central-1`.
- [x] Проверить отсутствие сохранённых резервных копий, ручных и системных снимков.
- [x] Подтвердить удаление группы подсетей, обеих групп безопасности и временного EC2.

![Пустой список RDS](screenshots/task5-cleanup.png) 
![Группа подсетей удалена](screenshots/task5-subnets-removed.png) 
![Клиентская группа удалена](screenshots/task5-security-removed.png) 
![EC2 Terminated](screenshots/task5-web-terminated.png) 
![Сохранённые бэкапы отсутствуют](screenshots/task5-backups-removed.png) 
![Системные снимки отсутствуют](screenshots/task5-snapshots-removed.png)
