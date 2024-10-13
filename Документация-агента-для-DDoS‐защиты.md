## Оглавление

    [Введение](https://github.com/it59com/ddos-protection/wiki/_new#%D0%B2%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5)
    [Установка и компиляция](https://github.com/it59com/ddos-protection/wiki/_new#%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BA%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F)
    [Настройка](https://github.com/it59com/ddos-protection/wiki/_new#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0)
        3.1 [Конфигурационный файл](https://github.com/it59com/ddos-protection/wiki/_new#%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B9-%D1%84%D0%B0%D0%B9%D0%BB)
        3.2 [Параметры конфигурации](https://github.com/it59com/ddos-protection/wiki/_new#%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D0%B8)
    [Запуск](https://github.com/it59com/ddos-protection/wiki/_new#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA)
        4.1 [Запуск как приложение](https://github.com/it59com/ddos-protection/wiki/_new#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D0%BA%D0%B0%D0%BA-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5)
        4.2 [Запуск как системная служба](https://github.com/it59com/ddos-protection/wiki/_new#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D0%BA%D0%B0%D0%BA-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%BD%D0%B0%D1%8F-%D1%81%D0%BB%D1%83%D0%B6%D0%B1%D0%B0)
    [Работа агента](https://github.com/it59com/ddos-protection/wiki/_new#%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D0%B0%D0%B3%D0%B5%D0%BD%D1%82%D0%B0)
        5.1 [Отслеживание сетевых пакетов](https://github.com/it59com/ddos-protection/wiki/_new#%D0%BE%D1%82%D1%81%D0%BB%D0%B5%D0%B6%D0%B8%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D0%B5%D1%82%D0%B5%D0%B2%D1%8B%D1%85-%D0%BF%D0%B0%D0%BA%D0%B5%D1%82%D0%BE%D0%B2)
        5.2 [Управление лимитами соединений](https://github.com/it59com/ddos-protection/wiki/_new#%D1%83%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BB%D0%B8%D0%BC%D0%B8%D1%82%D0%B0%D0%BC%D0%B8-%D1%81%D0%BE%D0%B5%D0%B4%D0%B8%D0%BD%D0%B5%D0%BD%D0%B8%D0%B9)
        5.3 [Связь с сервером WebSocket](https://github.com/it59com/ddos-protection/wiki/_new#%D1%81%D0%B2%D1%8F%D0%B7%D1%8C-%D1%81-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%BE%D0%BC-websocket)
    [Мониторинг и логирование](https://github.com/it59com/ddos-protection/wiki/_new#%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-%D0%B8-%D0%BB%D0%BE%D0%B3%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)
    [Техническая поддержка и устранение неполадок](https://github.com/it59com/ddos-protection/wiki/_new#%D1%82%D0%B5%D1%85%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F-%D0%BF%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%BA%D0%B0-%D0%B8-%D1%83%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BD%D0%B5%D0%BF%D0%BE%D0%BB%D0%B0%D0%B4%D0%BE%D0%BA)
    [Часто задаваемые вопросы](https://github.com/it59com/ddos-protection/wiki/_new#%D1%87%D0%B0%D1%81%D1%82%D0%BE-%D0%B7%D0%B0%D0%B4%D0%B0%D0%B2%D0%B0%D0%B5%D0%BC%D1%8B%D0%B5-%D0%B2%D0%BE%D0%BF%D1%80%D0%BE%D1%81%D1%8B)

1. Введение

Агент DDoS-защиты предназначен для мониторинга сетевых пакетов и предотвращения атак типа DDoS на сервер. Агент анализирует трафик, обнаруживает подозрительные IP-адреса, превышающие установленные лимиты запросов, и инициирует блокировку этих адресов с целью минимизации рисков для серверов компании.
2. Установка и компиляция
Требования

    Операционная система: Linux или Windows
    Golang версии 1.16 или выше
    Доступ к сети и возможность установки на сервер

Компиляция

    Склонируйте репозиторий агента:

    bash

git clone https://github.com/yourrepository/ddos-protection-agent.git
cd ddos-protection-agent

Скомпилируйте агент:

bash

    go build -o agent agent.go

    После компиляции появится исполняемый файл agent, который можно запускать непосредственно из командной строки.

3. Настройка
Конфигурационный файл

Конфигурационный файл агента обычно называется agent.conf и должен находиться в той же директории, что и исполняемый файл. Этот файл содержит настройки, необходимые для работы агента.
Пример конфигурационного файла agent.conf

json

{
    "server_url": "ws://192.168.1.100:8080/ws",
    "token": "ваш_токен",
    "interface": "eth0",
    "agent_name": "DDOS-AGENT-01",
    "protocols": ["tcp", "udp"],
    "ports": [80, 443],
    "request_limit": 100,
    "time_window_ms": 60000,
    "local_ip": "192.168.1.101"
}

Параметры конфигурации

    server_url: URL сервера WebSocket, к которому подключается агент.
    token: Токен для аутентификации на сервере.
    interface: Сетевой интерфейс для мониторинга пакетов (например, eth0).
    agent_name: Имя агента для идентификации на сервере.
    protocols: Протоколы, которые агент должен мониторить (tcp, udp и т. д.).
    ports: Список портов для мониторинга. Если не указаны, агент будет отслеживать все порты.
    request_limit: Лимит запросов от одного IP-адреса за указанный период времени.
    time_window_ms: Время в миллисекундах, в течение которого отслеживаются запросы.
    local_ip: Локальный IP-адрес агента. Пакеты с исходящим адресом, совпадающим с этим IP, игнорируются.

4. Запуск
Запуск как приложение

Чтобы запустить агент в виде простого приложения, выполните команду:

bash

./agent

Запуск как системная служба

    Создайте системный файл службы ddos-agent.service:

    ini

[Unit]
Description=DDOS Protection Agent
After=network.target

[Service]
ExecStart=/path/to/agent
Restart=always

[Install]
WantedBy=multi-user.target

Скопируйте файл службы в /etc/systemd/system/ и активируйте её:

bash

    sudo systemctl daemon-reload
    sudo systemctl enable ddos-agent.service
    sudo systemctl start ddos-agent.service

5. Работа агента
Отслеживание сетевых пакетов

Агент использует библиотеку gopacket для мониторинга входящих пакетов на указанных портах. Он анализирует каждый пакет и проверяет, превышает ли IP-адрес лимит запросов за указанный временной интервал.
Управление лимитами соединений

Агент поддерживает отслеживание запросов для каждого IP-адреса, чтобы обеспечить своевременную блокировку подозрительных IP-адресов, если они превышают заданный лимит.
Связь с сервером WebSocket

Агент подключается к серверу WebSocket, используя указанный server_url и token. Если количество запросов превышает допустимое, агент отправляет запрос на сервер для блокировки IP-адреса.
6. Мониторинг и логирование

Для просмотра логов агента можно использовать команду:

bash

tail -f /var/log/ddos-agent.log

Если агент настроен для работы в фоновом режиме, все логи записываются в файл /var/log/ddos-agent.log.
7. Техническая поддержка и устранение неполадок

    Агент не подключается к WebSocket серверу: Проверьте, что сервер работает и URL сервера указан правильно в agent.conf.
    Отсутствуют логи: Убедитесь, что агент настроен на запись логов, и проверьте права доступа к файлу лога.
    Ошибка аутентификации: Проверьте правильность токена в файле конфигурации.

8. Часто задаваемые вопросы

    Может ли агент мониторить несколько интерфейсов? Нет, на данный момент агент может отслеживать только один интерфейс, указанный в конфигурации.
    Как часто обновляются лимиты запросов? Период обновления запросов контролируется параметром time_window_ms, который определяет время в миллисекундах для отслеживания запросов.