# ansible_foreign_gateway

Ansible-роль для настройки внешнего (external) шлюза на гипервизорах:
* Настройка внешнего сетевого интерфейса (uplink) и Policy-Based Routing (таблица `200`) через Netplan.
* Создание сетевого моста (Linux bridge) для виртуальных машин.
* Запуск локального DHCP/DNS-сервера (`dnsmasq`) для ВМ на мосту.
* Включение IPv4-маршрутизации (`net.ipv4.ip_forward = 1`).
* **Генерация правил iptables:** вывод готовых правил в консоль для переноса в роль управления фаерволом.

> **Важно по фаерволу (iptables):**  
> Роль **не применяет** правила фильтрации напрямую. Управление фаерволом 
> выполняется отдельной централизованной ролью (например, `sorrowless.iptables`).  
> Для корректной работы ВМ требуются правила трех типов: `NAT` (SNAT), `FORWARD` 
> и `INPUT` (DHCP/DNS). Роль выводит готовые команды и YAML-структуру в консоль
> при каждом запуске.

## Требования

* ОС гипервизора: Ubuntu 24.04 LTS (Noble Numbat)
* Сетевой стек: Netplan + systemd-networkd
* Внешняя роль для деплоя сгенерированных правил iptables

## Переменные роли (defaults)

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| `external_vm_private_subnet` | `198.51.100.0/24` | Серая транзитная подсеть ВМ (CIDR, только `/24`) |
| `external_vm_private_gateway` | `198.51.100.1` | IP-шлюз ВМ на bridge |
| `external_vm_bridge` | `vSwitch_DE` | Имя bridge для ВМ (не менять на работающих хостах) |
| `external_vm_dhcp_start` | `198.51.100.10` | Начало DHCP-диапазона для ВМ |
| `external_vm_dhcp_end` | `198.51.100.250` | Конец DHCP-диапазона для ВМ |
| `external_vm_dns_servers` | `[8.8.8.8, 1.1.1.1]` | DNS-серверы, выдаваемые ВМ по DHCP |

Обязательные переменные хоста (`host_vars`):

| Переменная | Тип | Пример | Описание |
|---|---|---|---|
| `external_interface` | string | `"eno2"` | Физический внешний интерфейс (uplink) |
| `external_ip` | list | `["192.0.2.2", "192.0.2.3"]` | **Строго список** публичных IP хоста |
| `external_subnet_mask` | int / string | `28` | Префикс публичной подсети |
| `external_gateway` | string | `"192.0.2.1"` | Шлюз провайдера для таблицы 200 |

## Пример использования

```yaml
- name: Configure external gateway on hypervisors
  hosts: hypervisors
  become: true
  roles:
    - role: jony321.foreign_gateway
