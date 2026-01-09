# Домашнее задание «Система мониторинга Zabbix»
## Выполнил: Станкевич Дмитрий Алексеевич

# Задание1

# Обновление системы
sudo apt update && sudo apt upgrade -y

# Установка PostgreSQL
sudo apt install postgresql postgresql-contrib -y

# Добавление репозитория Zabbix для Ubuntu 24.04
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-1+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_7.0-1+ubuntu24.04_all.deb
sudo apt update

# Установка компонентов Zabbix
sudo apt install zabbix-server-pgsql zabbix-frontend-php php-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent -y

# Создание БД PostgreSQL
sudo -u postgres psql -c "create user zabbix with password 'zabbix123';"
sudo -u postgres psql -c "create database zabbix owner zabbix;"

# Импорт схемы
zcat /usr/share/zabbix-sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix

# Настройка пароля в конфиге Zabbix Server
sudo nano /etc/zabbix/zabbix_server.conf  # DBPassword=zabbix123

# Настройка PHP
sudo nano /etc/php/8.3/apache2/php.ini  # date.timezone = Europe/Moscow

# Запуск служб
sudo systemctl restart apache2
sudo systemctl start zabbix-server
sudo systemctl enable zabbix-server zabbix-agent apache2

---------------------------------------------------------------------------------

# Задание2

# 1. Настройка конфигурации агента
sudo nano /etc/zabbix/zabbix_agentd.conf

# Server=127.0.0.1
# ServerActive=127.0.0.1
# Hostname=Zabbix Server

# 2. Перезапуск агента
sudo systemctl restart zabbix-agent

# 3. Проверка статуса
sudo systemctl status zabbix-agent

# Установка агента на втором хосте

# 1. Обновление системы
sudo apt update
sudo apt upgrade -y

# 2. Добавление репозитория Zabbix для Ubuntu 24.04
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_7.0-1+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_7.0-1+ubuntu24.04_all.deb
sudo apt update

# 3. Установка Zabbix Agent
sudo apt install zabbix-agent -y

# 4. Настройка конфигурации
sudo nano /etc/zabbix/zabbix_agentd.conf

# Server=192.168.200.128
# ServerActive=192.168.200.128
# Hostname=Second Host

# 5. Запуск агента
sudo systemctl restart zabbix-agent
sudo systemctl enable zabbix-agent

# 6. Проверка логов
sudo tail -f /var/log/zabbix/zabbix_agentd.log


### Скриншот авторизации в админке:
![Авторизация](screan/1.jpeg)

### Скриншот раздела Configuration > Hosts:
![Hosts](screan/2.jpeg)

### Скриншот лога Zabbix Agent:
![Лог агента](screan/3.jpeg)

### Скриншот раздела Monitoring > Latest data для Zabbix Server:
![Latest Data Zabbix Server](screan/4.jpeg)

### Скриншот раздела Monitoring > Latest data для Second Host:
![Latest Data Second Host](screan/5.jpeg)
