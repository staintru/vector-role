# Ansible role: vector - Шевляков Алексей Егорович

Роль устанавливает и настраивает [Vector](https://vector.dev/) — агент сбора,
преобразования и доставки логов. В этой роли Vector собирает демонстрационные
JSON-логи и отправляет их в ClickHouse.

Роль поддерживает Debian/Ubuntu и EL 8/9. Это самостоятельная роль: она
отвечает только за Vector и не устанавливает ClickHouse.

## Требования

- Ansible 2.14 или новее.
- Целевой хост: Debian 11/12, Ubuntu 22/24, RHEL 8/9.
- Доступ к `packages.timber.io` для загрузки пакета Vector.
- Наличие `systemd`.
- ClickHouse должен быть доступен по HTTP (порт 8123) и содержать базу и
  таблицу, в которые будет писать Vector.

## Переменные роли

### defaults/main.yml

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| `vector_version` | `0.43.1` | Версия пакета Vector. |
| `vector_config_dir` | `/etc/vector` | Каталог конфигурации. |
| `vector_config_file` | `vector.yaml` | Имя основного конфигурационного файла. |
| `vector_service_name` | `vector` | Имя systemd-юнита. |
| `vector_user` | `vector` | Пользователь, от которого работает сервис. |
| `vector_group` | `vector` | Группа сервиса. |
| `vector_data_dir` | `/var/lib/vector` | Каталог данных Vector. |
| `vector_env_file` | `/etc/default/vector` | Environment-файл systemd-юнита. |
| `vector_log_level` | `info` | Уровень логирования самого Vector. |
| `vector_clickhouse_endpoint` | `http://127.0.0.1:8123` | Адрес ClickHouse HTTP-интерфейса. |
| `vector_clickhouse_database` | `logs` | База данных ClickHouse. |
| `vector_clickhouse_table` | `logs` | Таблица ClickHouse. |
| `vector_demo_interval` | `1` | Интервал генерации демо-событий, сек. |

### vars/main.yml

Эти переменные вычисляются ролью и обычно не переопределяются:

| Переменная | Описание |
|---|---|
| `vector_config_path` | Полный путь к конфигурационному файлу. |
| `vector_binary` | Путь к исполняемому файлу Vector. |
| `vector_deb_url` | URL `.deb`-пакета для выбранной версии. |
| `vector_rpm_url` | URL `.rpm`-пакета для выбранной версии. |
| `vector_package_tmp` | Временный путь для скачанного пакета. |

## Зависимости

Роль не зависит от других Ansible-ролей. Для работы конвейера нужен
ClickHouse, но он устанавливается отдельной ролью (например,
`alexeysetevoi.clickhouse`). Порядок play в playbook важен: сначала ClickHouse,
затем Vector.

## Пример использования

```yaml
---
- name: Install Vector
  hosts: vector
  become: true
  vars:
    vector_clickhouse_endpoint: "http://10.10.10.10:8123"
  roles:
    - role: vector
```

Если роль установлена из `requirements.yml` с `name: vector-role`, используйте
`role: vector-role`. В примере выше предполагается имя `vector`.

## Что делает роль

1. Загружает официальный пакет Vector выбранной версии.
2. Устанавливает его через `apt` или `dnf`.
3. Создаёт каталоги конфигурации и данных.
4. Разворачивает `vector.yaml` из шаблона.
5. Настраивает `/etc/default/vector` (уровень логирования).
6. Проверяет конфигурацию командой `vector validate`.
7. Включает и запускает сервис `vector`.

Шаблон конфигурации находится в `templates/vector.yaml.j2`. Он содержит
источник `demo_logs` и sink `clickhouse`. Таблица ClickHouse должна иметь
колонки `timestamp` и `message`:

```sql
CREATE TABLE IF NOT EXISTS logs.logs
(
    timestamp DateTime64(9),
    message String
)
ENGINE = MergeTree
ORDER BY timestamp;
```

