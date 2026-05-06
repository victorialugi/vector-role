# Домашнее задание к занятию "`Тестирование roles`" - `Лугинина Виктория`
   
### Задание 1 
![1.png](https://github.com/victorialugi/vector-role/blob/main/1.png)
![1.1.png](https://github.com/victorialugi/vector-role/blob/main/1.1.png)
![1.2.png](https://github.com/victorialugi/vector-role/blob/main/1.2.png)

# Vector Role

Роль для установки и настройки Vector — высокопроизводительного инструмента для сбора, обработки и отправки логов.

## Requirements

- Ansible >= 2.10
- Поддерживаемые ОС: CentOS / RHEL / Rocky Linux / AlmaLinux 7, 8, 9

## Role Variables

Доступные переменные (defaults/main.yml):

| Переменная              | Значение по умолчанию     | Описание |
|------------------------|---------------------------|----------|
| `vector_version`       | `0.45.0`                  | Версия Vector |
| `vector_config_dir`    | `/etc/vector`             | Директория конфигурации |
| `vector_data_dir`      | `/var/lib/vector`         | Директория для буфера данных |

## Dependencies

- Роль `clickhouse` (для отправки логов)

## Example Playbook

```yaml
- name: Deploy Vector
  hosts: clickhouse
  roles:
    - vector-role
```

## License

MIT

## Author Information

Victoria Luginina
