## Управление пакетами

![управление пакетом](images/install.png)

![script](images/scriptinstall.png)

## Работа с системными сервисами

![auto start](images/apache_ssh.png)

![systemctl](images/test.png)

![cron](images/cron.png)

## Конфигурация сети

![статический ip](images/static_ip.png)

![Network configuration](images/netconfig.png)

![Network check](images/netcheck.png)

## Диагностика сетевых проблем

![Diagnostic network](images/chekUpnet.png)

- traceroute 8.8.8.8 — маршрут пакетов и задержки по хопам.

- netstat -tulpn — прослушиваемые TCP/UDP порты и процессы.

- netstat -rn — таблица маршрутизации.

- ss -tulpn — современная замена netstat, сокеты и порты.

- ss -tulpn | grep :80 — проверка, слушает ли Apache порт 80.