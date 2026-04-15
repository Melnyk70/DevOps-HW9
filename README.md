# DZ 9. Linux Networking
## Склад
- `Vagrantfile`
- `netplan/vmA-01-netcfg.yaml`
- `netplan/vmB-01-netcfg.yaml`
- `netplan/vmC-01-netcfg.yaml`
- `nginx/vmA-wordpress-proxy.conf`
- `mysql/vmB-mysqld.cnf`
- `apache/vmC-mysite.conf`
- `checks/verification_commands.txt`

## Логіка схеми
- **VM A**
  - `172.16.0.10/24`
  - `192.168.100.10/24`
  - має Internet
  - працює як Nginx reverse proxy для WordPress
- **VM B**
  - `192.168.101.10/24`
  - `192.168.100.11/24`
  - без Internet
  - MySQL у мережі `192.168.101.0/24`
- **VM C**
  - `192.168.100.12/24`
  - `192.168.102.10/24`
  - має Internet
  - WordPress/Apache у мережі `192.168.102.0/24`

## Уточнення
Для виконання вимоги про увімкнення маршрутизації на всіх ВМ потрібно встановити:
`net.ipv4.ip_forward=1`

У тексті завдання рядок: `sysctl -w net.ipv4.ip_forward=0` виглядає як помилка, бо значення `0` вимикає forwarding.

## Перевірка з Workstation 
У файл `/etc/hosts` локального ПК додаєм:
`172.16.0.10 mysite.local`

Потім виконуєм:
`curl http://mysite.local`

