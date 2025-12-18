# Домашнее задание: Репликация MySQL

## Задание 1
Опишите различия между режимами репликации:

- **Master-Slave:** Один мастер, один или несколько слейвов. Слейвы только читают, все записи идут на мастер.
- **Master-Master:** Два мастера, каждый может принимать записи. Нужно учитывать конфликты при одновременных обновлениях.
- **Особенности:** Master-Slave проще в настройке и использовании, Master-Master требует более сложного управления.

## Задание 2
Настройка master-slave репликации MySQL с Docker.

### Скриншоты
- Запущенные Docker-контейнеры MySQL (master и slave)
![Активные контейнеры](screenshots/dockerps.png)
- Конфигурация master-сервера (server_id, log_bin)
![Конфигурация мастера](screenshots/masterconf.png)
- Конфигурация slave-сервера (server_id) 
![Конфигурация слэйва](screenshots/slaveconf.png)
- Состояние репликации на slave (`SHOW REPLICA STATUS\G`)
![Состояние репликации](screenshots/replica_status.png)
- Добавление записи на master
![Добавление записи на мастере](screenshots/insert_on_master1.png)
![Добавление записи на мастере](screenshots/insert_on_master2.png)
- Проверка репликации на slave
![Результат проверки](screenshots/select_on_slave.png)
