# Модель базы данных системы автополива

Модель базы данных системы удалённого управления автополивом
Архитектура компонентов, бизнес-процессы, API и WebSocket-протокол рассматриваются в отдельных документах.

## 1. Назначение БД

База данных обеспечивает постоянное хранение учётных записей, устройств, растений, настроек и расписаний полива, измерений датчиков, журналов команд, событий полива, уведомлений и входящих сообщений контроллеров. Доступ к данным осуществляется серверным приложением через слой DAO.
В качестве физической СУБД используется SQLite. Файл original.postgresql.sql является альтернативной исходной схемой и не определяет текущую физическую модель. Описываемая схема содержит 11 пользовательских таблиц.

## 2. ER-диаграмма

На рисунке 1 приведена физическая ER-модель SQLite из 11 таблиц в нотации Мартина. Прямоугольники обозначают таблицы и их атрибуты, линии - связи, реализованные внешними ключами. Символы на концах линий показывают обязательность и кратность участия записей в связях.

![Диаграмма](images/database_image1.png)

#### Рисунок 1 - ER-диаграмма базы данных системы автополива в нотации Мартина

## 3. Описание сущностей и таблиц

Общая логика модели: пользователь (users) владеет устройствами (devices), к каждому устройству привязаны растения (plants). Для растения хранятся настройки (plant_settings), расписания (watering_schedules), показания влажности почвы (soil_readings) и события полива (watering_events).

На уровне устройства отдельно хранятся измерения окружающей среды (environment_readings), команды, направленные контроллеру (device_commands), и принятые от него сообщения (device_messages). Уведомления пользователю отражаются в notification_logs.

Важно: запись о команде, входящее сообщение контроллера и событие полива - три разных вида данных. Статус «sent» означает отправку команды, но сам по себе не доказывает включение насоса. Для подтверждения исполнения необходим достоверный ответ или событие от ESP32.

| **Таблица**          | **Назначение**                                                                                      |
|----------------------|-----------------------------------------------------------------------------------------------------|
| users                | Учётные записи пользователей, данные для аутентификации и признак активности.                       |
| devices              | Зарегистрированные контроллеры ESP32, привязанные к пользователям.                                  |
| plants               | Растения (слоты 1–3) контроллера.                                                                   |
| plant_settings       | Режим и ограничения полива для отдельного растения.                                                 |
| watering_schedules   | Расписания с временем, длительностью и днями недели.                                                |
| soil_readings        | История измерений влажности почвы по растениям.                                                     |
| environment_readings | История температуры и влажности воздуха по устройствам.                                             |
| device_commands      | Журнал команд сервер - устройство и их статусов.                                                    |
| watering_events      | Записи о запусках и результатах полива, включая причину запуска.                                    |
| notification_logs    | Данные о сообщениях/уведомлениях пользователю, наличие таблицы не подтверждает реализацию доставки. |
| device_messages      | Журнал входящих WebSocket-сообщений от устройства.                                                  |

## 4. Атрибуты и типы данных

#### `users`

| **Атрибут**   | **Тип SQLite** | **Назначение / ограничения**                  |
|---------------|----------------|-----------------------------------------------|
| user_id       | INTEGER        | Идентификатор пользователя · PK               |
| email         | TEXT           | Уникальный адрес электронной почты · NOT NULL |
| password_hash | TEXT           | Хеш пароля, не открытый пароль · NOT NULL     |
| full_name     | TEXT           | Имя пользователя                              |
| created_at    | TEXT           | Время создания записи · NOT NULL, DEFAULT     |
| is_active     | INTEGER        | Признак активности (0/1) · NOT NULL, DEFAULT  |

#### `devices`

| **Атрибут**  | **Тип SQLite** | **Назначение / ограничения**                       |
|--------------|----------------|----------------------------------------------------|
| device_id    | TEXT           | Строковый идентификатор контроллера · PK, NOT NULL |
| user_id      | INTEGER        | Владелец устройства · FK, NOT NULL                 |
| name         | TEXT           | Название устройства · NOT NULL                     |
| location     | TEXT           | Место размещения                                   |
| mac_address  | TEXT           | MAC-адрес, уникален, если задан                    |
| is_active    | INTEGER        | Признак активности · NOT NULL, DEFAULT             |
| last_seen_at | TEXT           | Время последней активности                         |
| created_at   | TEXT           | Время регистрации · NOT NULL, DEFAULT              |

#### `plants`

| **Атрибут**  | **Тип SQLite** | **Назначение / ограничения**                             |
|--------------|----------------|----------------------------------------------------------|
| plant_id     | INTEGER        | Идентификатор растения · PK                              |
| device_id    | TEXT           | Устройство, к которому привязано растение · FK, NOT NULL |
| plant_number | INTEGER        | Номер слота на устройстве: 1–3 · NOT NULL                |
| name         | TEXT           | Название растения · NOT NULL                             |
| species      | TEXT           | Вид растения                                             |
| location     | TEXT           | Место размещения                                         |
| description  | TEXT           | Описание                                                 |
| is_active    | INTEGER        | Признак активности · NOT NULL, DEFAULT                   |

#### `plant_settings`

| **Атрибут**        | **Тип SQLite** | **Назначение / ограничения**                                                              |
|--------------------|----------------|-------------------------------------------------------------------------------------------|
| plant_id           | INTEGER        | PK и FK на plants · PK, FK, NOT NULL                                                      |
| watering_mode      | INTEGER        | Режим: 0 - ручной, 1 - расписание, 2 - влажность, 3 - комбинированный · NOT NULL, DEFAULT |
| moisture_threshold | INTEGER        | Порог влажности почвы, 0–100%                                                             |
| max_watering_time  | INTEGER        | Положительное целое, единица времени должна быть согласована с протоколом ESP32           |
| is_active          | INTEGER        | Признак активности · NOT NULL, DEFAULT                                                    |
| updated_at         | TEXT           | Время изменения · NOT NULL, DEFAULT                                                       |

#### `watering_schedules`

| **Атрибут**      | **Тип SQLite** | **Назначение / ограничения**                 |
|------------------|----------------|----------------------------------------------|
| schedule_id      | INTEGER        | Идентификатор расписания · PK                |
| plant_id         | INTEGER        | Растение · FK, NOT NULL                      |
| start_time       | TEXT           | Время начала, строка времени · NOT NULL      |
| duration_seconds | INTEGER        | Продолжительность в секундах, \>0 · NOT NULL |
| days_of_week     | TEXT           | JSON-массив целых 1–7 · NOT NULL             |
| is_active        | INTEGER        | Признак активности · NOT NULL, DEFAULT       |

#### `soil_readings`

| **Атрибут** | **Тип SQLite** | **Назначение / ограничения**        |
|-------------|----------------|-------------------------------------|
| reading_id  | INTEGER        | Идентификатор измерения · PK        |
| plant_id    | INTEGER        | Растение · FK, NOT NULL             |
| moisture    | NUMERIC(5,2)   | Влажность почвы, 0–100% · NOT NULL  |
| measured_at | TEXT           | Время измерения · NOT NULL, DEFAULT |

#### `environment_readings`

| **Атрибут** | **Тип SQLite** | **Назначение / ограничения**        |
|-------------|----------------|-------------------------------------|
| env_id      | INTEGER        | Идентификатор измерения · PK        |
| device_id   | TEXT           | Устройство · FK, NOT NULL           |
| temperature | NUMERIC(5,2)   | Температура воздуха                 |
| humidity    | NUMERIC(5,2)   | Влажность воздуха, 0–100%           |
| measured_at | TEXT           | Время измерения · NOT NULL, DEFAULT |

#### `device_commands`

| **Атрибут**   | **Тип SQLite** | **Назначение / ограничения**                                      |
|---------------|----------------|-------------------------------------------------------------------|
| command_id    | INTEGER        | Идентификатор команды · PK                                        |
| device_id     | TEXT           | Устройство-получатель · FK, NOT NULL                              |
| plant_id      | INTEGER        | Растение, если команда адресная · FK                              |
| command_type  | TEXT           | Тип команды · NOT NULL                                            |
| parameters    | TEXT           | JSON-объект, хранимый как TEXT · NOT NULL, DEFAULT                |
| status        | TEXT           | created / sent / confirmed / failed / unknown · NOT NULL, DEFAULT |
| sent_at       | TEXT           | Время отправки                                                    |
| executed_at   | TEXT           | Время выполнения при наличии подтверждения                        |
| error_message | TEXT           | Текст ошибки                                                      |

#### `watering_events`

| **Атрибут**  | **Тип SQLite** | **Назначение / ограничения**                                 |
|--------------|----------------|--------------------------------------------------------------|
| event_id     | INTEGER        | Идентификатор события · PK                                   |
| plant_id     | INTEGER        | Растение · FK, NOT NULL                                      |
| command_id   | INTEGER        | Связанная команда, если есть · FK                            |
| schedule_id  | INTEGER        | Связанное расписание, если есть · FK                         |
| triggered_by | TEXT           | manual / schedule / moisture · NOT NULL                      |
| start_time   | TEXT           | Начало полива                                                |
| end_time     | TEXT           | Окончание полива                                             |
| volume       | NUMERIC(10,2)  | Объём воды, если известен                                    |
| status       | TEXT           | requested / confirmed / failed / unknown · NOT NULL, DEFAULT |
| reason       | TEXT           | Причина / комментарий                                        |

#### `notification_logs`

| **Атрибут**     | **Тип SQLite** | **Назначение / ограничения**                |
|-----------------|----------------|---------------------------------------------|
| notification_id | INTEGER        | Идентификатор уведомления · PK              |
| user_id         | INTEGER        | Получатель · FK, NOT NULL                   |
| plant_id        | INTEGER        | Связанное растение, если есть · FK          |
| type            | TEXT           | Тип уведомления · NOT NULL                  |
| message         | TEXT           | Текст сообщения · NOT NULL                  |
| sent_at         | TEXT           | Время отправки, если есть                   |
| is_read         | INTEGER        | Признак прочтения (0/1) · NOT NULL, DEFAULT |

#### `device_messages`

| **Атрибут** | **Тип SQLite** | **Назначение / ограничения**           |
|-------------|----------------|----------------------------------------|
| message_id  | INTEGER        | Идентификатор входящего сообщения · PK |
| device_id   | TEXT           | Отправивший контроллер · FK, NOT NULL  |
| command     | TEXT           | Имя команды / тип сообщения · NOT NULL |
| data        | TEXT           | Содержимое сообщения · NOT NULL        |
| received_at | TEXT           | Время получения · NOT NULL             |

## 5. Первичные и внешние ключи

| **Таблица**          | **PK**          | **FK - родитель**                                                                                                    |
|----------------------|-----------------|----------------------------------------------------------------------------------------------------------------------|
| users                | user_id         | \-                                                                                                                   |
| devices              | device_id       | user_id - users(user_id)                                                                                             |
| plants               | plant_id        | device_id - devices(device_id)                                                                                       |
| plant_settings       | plant_id        | plant_id - plants(plant_id)                                                                                          |
| watering_schedules   | schedule_id     | plant_id - plants(plant_id)                                                                                          |
| soil_readings        | reading_id      | plant_id - plants(plant_id)                                                                                          |
| environment_readings | env_id          | device_id - devices(device_id)                                                                                       |
| device_commands      | command_id      | plant_id, device_id - plants(plant_id, device_id), device_id - devices(device_id)                                    |
| watering_events      | event_id        | schedule_id - watering_schedules(schedule_id), command_id - device_commands(command_id), plant_id - plants(plant_id) |
| notification_logs    | notification_id | plant_id - plants(plant_id), user_id - users(user_id)                                                                |
| device_messages      | message_id      | device_id - devices(device_id)                                                                                       |

Для device_commands предусмотрен составной FK (plant_id, device_id) - plants(plant_id, device_id). Это предотвращает привязку команды к растению другого устройства, когда plant_id указан. В plants для этого создан UNIQUE(plant_id, device_id).

## 6. Связи и кардинальности

| **Связь**                            | **Кардинальность** | **Пояснение**                                                                              |
|--------------------------------------|--------------------|--------------------------------------------------------------------------------------------|
| users - devices                      | 1 : 0..N           | У каждого устройства ровно один владелец, у пользователя может не быть устройств.          |
| users - notification_logs            | 1 : 0..N           | Каждое уведомление принадлежит одному пользователю.                                        |
| devices - plants                     | 1 : 0..N           | Каждое растение принадлежит одному устройству, до трёх слотов по plant_number.             |
| devices - environment_readings       | 1 : 0..N           | Измерения воздуха привязаны к устройству.                                                  |
| devices - device_commands            | 1 : 0..N           | Команды адресованы устройству.                                                             |
| devices - device_messages            | 1 : 0..N           | Входящие сообщения привязаны к устройству.                                                 |
| plants - plant_settings              | 1 : 0..1           | У растения может быть не более одной записи настроек, наличие не обязательно на уровне FK. |
| plants - watering_schedules          | 1 : 0..N           | У растения может быть несколько расписаний.                                                |
| plants - soil_readings               | 1 : 0..N           | Множество измерений влажности почвы.                                                       |
| plants - device_commands             | 1 : 0..N           | Команда может не иметь plant_id, связь для адресных команд необязательна.                  |
| plants - watering_events             | 1 : 0..N           | Каждое событие полива относится к одному растению.                                         |
| plants - notification_logs           | 1 : 0..N           | Уведомление может быть без plant_id.                                                       |
| device_commands - watering_events    | 1 : 0..N           | Событие может не ссылаться на команду.                                                     |
| watering_schedules - watering_events | 1 : 0..N           | Событие может не ссылаться на расписание.                                                  |

## 7. Ограничения целостности

Уникальность: users.email, devices.mac_address (когда задан), пара plants(device_id, plant_number), пара plants(plant_id, device_id).

Допустимые значения: plants.plant_number in {1,2,3}, plant_settings.watering_mode in {0,1,2,3}, moisture_threshold, soil_readings.moisture, environment_readings.humidity in \[0,100\].

Длительности: watering_schedules.duration_seconds \> 0, plant_settings.max_watering_time \> 0 (если задано).

Расписания: days_of_week - непустой JSON-массив длиной 1–7, содержащий целые числа от 1 до 7, корректность элементов контролируется триггерами INSERT/UPDATE. Уникальность дней внутри массива текущая схема не проверяет.

Команды: status in {created, sent, confirmed, failed, unknown}, parameters - корректный JSON-объект, executed_at допускается только при sent_at и не раньше него.

События полива: triggered_by in {manual, schedule, moisture}, status in {requested, confirmed, failed, unknown}, volume ≥ 0, end_time не раньше start_time.

Внешние ключи и каскады удаления: ON DELETE CASCADE, RESTRICT и SET NULL заданы в DDL отдельно для каждой связи, фактическое выполнение обеспечивается PRAGMA foreign_keys = ON.

Временные метки по умолчанию записываются как ISO-подобные TEXT со смещением +03:00, единая политика времени должна соблюдаться приложением при ручной записи значений.

Ограничения БД подтверждают только допустимость сохраняемых значений. Наличие статуса confirmed или поля executed_at не доказывает фактическое исполнение команды контроллером без отдельного подтверждения по протоколу. Аналогично наличие notification_logs не доказывает отправку push-уведомления.

## 8. Физическая модель SQLite и SQL DDL

Физическая модель включает 11 таблиц, индексы для внешних ключей и выборок по времени, а также два триггера проверки дней недели. Ниже приведён SQL DDL .

- SQLite-адаптация предоставленной PostgreSQL-схемы, 10 исходных таблиц.
- Массив days_of_week и JSONB parameters хранятся в TEXT с проверкой JSON.
- Все даты, создаваемые приложением/значениями по умолчанию, используют UTC+03:00.

```sql
PRAGMA foreign_keys = ON,

CREATE TABLE IF NOT EXISTS users (

user_id INTEGER PRIMARY KEY AUTOINCREMENT,

email TEXT NOT NULL UNIQUE CHECK (length(email) <= 255),

password_hash TEXT NOT NULL,

full_name TEXT CHECK (full_name IS NULL OR length(full_name) <= 150),

created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f+03:00','now','+3 hours')),

is_active INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0,1))

),

CREATE TABLE IF NOT EXISTS devices (

device_id TEXT PRIMARY KEY NOT NULL CHECK (length(device_id) BETWEEN 1 AND 100),

user_id INTEGER NOT NULL,

name TEXT NOT NULL CHECK (length(name) <= 100),

location TEXT CHECK (location IS NULL OR length(location) <= 150),

mac_address TEXT UNIQUE CHECK (mac_address IS NULL OR length(mac_address) <= 17),

is_active INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0,1)),

last_seen_at TEXT,

created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f+03:00','now','+3 hours')),

FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE RESTRICT

),

CREATE TABLE IF NOT EXISTS plants (

plant_id INTEGER PRIMARY KEY AUTOINCREMENT,

device_id TEXT NOT NULL,

plant_number INTEGER NOT NULL CHECK (typeof(plant_number) = 'integer' AND plant_number BETWEEN 1 AND 3),

name TEXT NOT NULL CHECK (length(name) <= 100),

species TEXT CHECK (species IS NULL OR length(species) <= 100),

location TEXT CHECK (location IS NULL OR length(location) <= 150),

description TEXT,

is_active INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0,1)),

FOREIGN KEY (device_id) REFERENCES devices(device_id) ON DELETE RESTRICT,

UNIQUE (device_id, plant_number),

UNIQUE (plant_id, device_id)

),

CREATE TABLE IF NOT EXISTS plant_settings (

plant_id INTEGER PRIMARY KEY NOT NULL,

watering_mode INTEGER NOT NULL DEFAULT 0 CHECK (typeof(watering_mode) = 'integer' AND watering_mode BETWEEN 0 AND 3),

moisture_threshold INTEGER CHECK (moisture_threshold IS NULL OR (typeof(moisture_threshold) = 'integer' AND moisture_threshold BETWEEN 0 AND 100)),

max_watering_time INTEGER CHECK (max_watering_time IS NULL OR (typeof(max_watering_time) = 'integer' AND max_watering_time BETWEEN 1 AND 2147483647)),

is_active INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0,1)),

updated_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f+03:00','now','+3 hours')),

FOREIGN KEY (plant_id) REFERENCES plants(plant_id) ON DELETE CASCADE

) WITHOUT ROWID,

CREATE TABLE IF NOT EXISTS watering_schedules (

schedule_id INTEGER PRIMARY KEY AUTOINCREMENT,

plant_id INTEGER NOT NULL,

start_time TEXT NOT NULL CHECK (julianday('2000-01-01T' \|\| start_time) IS NOT NULL),

duration_seconds INTEGER NOT NULL CHECK (typeof(duration_seconds) = 'integer' AND duration_seconds BETWEEN 1 AND 2147483647),

days_of_week TEXT NOT NULL CHECK (

CASE WHEN json_valid(days_of_week) THEN

json_type(days_of_week) = 'array'

AND json_array_length(days_of_week) BETWEEN 1 AND 7

ELSE 0 END

),

is_active INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0,1)),

FOREIGN KEY (plant_id) REFERENCES plants(plant_id) ON DELETE CASCADE

),

SQLite CHECK не допускает подзапрос с json_each, элементы массива проверяют триггеры.

CREATE TRIGGER IF NOT EXISTS check_schedule_days_insert

BEFORE INSERT ON watering_schedules

WHEN CASE WHEN json_valid(NEW.days_of_week) THEN EXISTS (

SELECT 1 FROM json_each(NEW.days_of_week)

WHERE type <> 'integer' OR value NOT BETWEEN 1 AND 7

) ELSE 0 END

BEGIN

SELECT RAISE(ABORT, 'days_of_week must contain integers 1..7'),

END,

CREATE TRIGGER IF NOT EXISTS check_schedule_days_update

BEFORE UPDATE OF days_of_week ON watering_schedules

WHEN CASE WHEN json_valid(NEW.days_of_week) THEN EXISTS (

SELECT 1 FROM json_each(NEW.days_of_week)

WHERE type <> 'integer' OR value NOT BETWEEN 1 AND 7

) ELSE 0 END

BEGIN

SELECT RAISE(ABORT, 'days_of_week must contain integers 1..7'),

END,

CREATE TABLE IF NOT EXISTS soil_readings (

reading_id INTEGER PRIMARY KEY AUTOINCREMENT,

plant_id INTEGER NOT NULL,

moisture NUMERIC(5,2) NOT NULL CHECK (typeof(moisture) IN ('integer','real') AND moisture BETWEEN 0 AND 100),

measured_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f+03:00','now','+3 hours')),

FOREIGN KEY (plant_id) REFERENCES plants(plant_id) ON DELETE CASCADE

),

CREATE TABLE IF NOT EXISTS environment_readings (

env_id INTEGER PRIMARY KEY AUTOINCREMENT,

device_id TEXT NOT NULL,

temperature NUMERIC(5,2) CHECK (temperature IS NULL OR (typeof(temperature) IN ('integer','real') AND temperature BETWEEN -999.99 AND 999.99)),

humidity NUMERIC(5,2),

measured_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%f+03:00','now','+3 hours')),

FOREIGN KEY (device_id) REFERENCES devices(device_id) ON DELETE CASCADE,

CHECK (humidity IS NULL OR (typeof(humidity) IN ('integer','real') AND humidity BETWEEN 0 AND 100))

),

CREATE TABLE IF NOT EXISTS device_commands (

command_id INTEGER PRIMARY KEY AUTOINCREMENT,

device_id TEXT NOT NULL,

plant_id INTEGER,

command_type TEXT NOT NULL CHECK (length(command_type) <= 50),

parameters TEXT NOT NULL DEFAULT '{}' CHECK (

CASE WHEN json_valid(parameters) THEN json_type(parameters) = 'object' ELSE 0 END

),

status TEXT NOT NULL DEFAULT 'created'

CHECK (status IN ('created','sent','confirmed','failed','unknown')),

sent_at TEXT,

executed_at TEXT,

error_message TEXT,

FOREIGN KEY (device_id) REFERENCES devices(device_id) ON DELETE RESTRICT,

FOREIGN KEY (plant_id, device_id) REFERENCES plants(plant_id, device_id) ON DELETE RESTRICT,

CHECK (executed_at IS NULL OR (

sent_at IS NOT NULL AND julianday(executed_at) IS NOT NULL

AND julianday(sent_at) IS NOT NULL AND julianday(executed_at) >= julianday(sent_at)

))

),

CREATE TABLE IF NOT EXISTS watering_events (

event_id INTEGER PRIMARY KEY AUTOINCREMENT,

plant_id INTEGER NOT NULL,

command_id INTEGER,

schedule_id INTEGER,

triggered_by TEXT NOT NULL CHECK (triggered_by IN ('manual','schedule','moisture')),

start_time TEXT,

end_time TEXT,

volume NUMERIC(10,2),

status TEXT NOT NULL DEFAULT 'unknown'

CHECK (status IN ('requested','confirmed','failed','unknown')),

reason TEXT,

FOREIGN KEY (plant_id) REFERENCES plants(plant_id) ON DELETE RESTRICT,

FOREIGN KEY (command_id) REFERENCES device_commands(command_id) ON DELETE SET NULL,

FOREIGN KEY (schedule_id) REFERENCES watering_schedules(schedule_id) ON DELETE SET NULL,

CHECK (volume IS NULL OR (typeof(volume) IN ('integer','real') AND volume BETWEEN 0 AND 99999999.99)),

CHECK (end_time IS NULL OR (

start_time IS NOT NULL AND julianday(end_time) IS NOT NULL

AND julianday(start_time) IS NOT NULL AND julianday(end_time) >= julianday(start_time)

))

),

CREATE TABLE IF NOT EXISTS notification_logs (

notification_id INTEGER PRIMARY KEY AUTOINCREMENT,

user_id INTEGER NOT NULL,

plant_id INTEGER,

type TEXT NOT NULL CHECK (length(type) <= 50),

message TEXT NOT NULL,

sent_at TEXT,

is_read INTEGER NOT NULL DEFAULT 0 CHECK (is_read IN (0,1)),

FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,

FOREIGN KEY (plant_id) REFERENCES plants(plant_id) ON DELETE SET NULL

),

CREATE INDEX IF NOT EXISTS idx_devices_user ON devices(user_id),

CREATE INDEX IF NOT EXISTS idx_plants_device ON plants(device_id),

CREATE INDEX IF NOT EXISTS idx_schedules_plant ON watering_schedules(plant_id),

CREATE INDEX IF NOT EXISTS idx_soil_plant_time ON soil_readings(plant_id, measured_at DESC),

CREATE INDEX IF NOT EXISTS idx_environment_device_time ON environment_readings(device_id, measured_at DESC),

CREATE INDEX IF NOT EXISTS idx_commands_device_time ON device_commands(device_id, sent_at DESC),

CREATE INDEX IF NOT EXISTS idx_commands_plant_device ON device_commands(plant_id, device_id),

CREATE INDEX IF NOT EXISTS idx_events_plant_time ON watering_events(plant_id, start_time DESC),

CREATE INDEX IF NOT EXISTS idx_events_command ON watering_events(command_id),

CREATE INDEX IF NOT EXISTS idx_events_schedule ON watering_events(schedule_id),

CREATE INDEX IF NOT EXISTS idx_notifications_user ON notification_logs(user_id),

CREATE INDEX IF NOT EXISTS idx_notifications_plant ON notification_logs(plant_id),
```

Восстановленный журнал входящих сообщений, дополнение к десяти исходным таблицам.

```sql
CREATE TABLE IF NOT EXISTS device_messages (

message_id INTEGER PRIMARY KEY AUTOINCREMENT,

device_id TEXT NOT NULL,

command TEXT NOT NULL CHECK (length(command) > 0),

data TEXT NOT NULL,

received_at TEXT NOT NULL,

FOREIGN KEY (device_id) REFERENCES devices(device_id) ON DELETE RESTRICT

),

CREATE INDEX IF NOT EXISTS idx_device_messages_device_id

ON device_messages(device_id, message_id),
```
