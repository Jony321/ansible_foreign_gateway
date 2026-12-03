# ansible_foreign_gateway

Ansible-роль для настройки внешнего (external) шлюза на гипервизорах: внешний
аплинк через Netplan, bridge для виртуальных машин, транзитный DHCP (dnsmasq) и
включение IPv4-форвардинга.

> **SNAT не входит в эту роль.** Правила SNAT для ВМ управляются ролью
> `sorrowless.iptables` (плагин netfilter-persistent `20-external-snat`).
> Роль шлюза отвечает только за Netplan, bridge, dnsmasq и `ip_forward`.
>
> **Почему SNAT вынесен отдельно:** роль iptables при прогоне очищает таблицу
> nat (`flush_all`), и inline-SNAT, который раньше держала роль шлюза, молча
> сносился — ВМ теряли интернет до повторного прогона и после ребута. Поэтому
> SNAT переехал в плагин netfilter-persistent, который идемпотентно
> переприменяется и переживает `flush_all` и ребут.

## Требования

* ОС гипервизора: Ubuntu 24.04 LTS (Noble Numbat)
* Сетевой стек: Netplan + systemd-networkd
* Для SNAT — роль управления фаерволом (`sorrowless.iptables`)

## Переменные роли (defaults)

| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| `external_vm_private_subnet` | `198.51.100.0/24` | Серая транзитная подсеть ВМ (CIDR, только `/24`) |
| `external_vm_private_gateway` | `198.51.100.1` | IP-шлюз ВМ на bridge |
| `external_vm_bridge` | `vSwitch_DE` | Имя bridge для ВМ (не переименовывать на существующих хостах) |
| `external_vm_dhcp_start` | `198.51.100.10` | Начало DHCP-диапазона для ВМ |
| `external_vm_dhcp_end` | `198.51.100.250` | Конец DHCP-диапазона для ВМ |
| `external_vm_dns_servers` | `[8.8.8.8, 1.1.1.1]` | DNS-серверы, выдаваемые ВМ по DHCP |

Уникальные для каждого хоста переменные задаются в `host_vars`:

| Переменная | Описание |
|---|---|
| `external_interface` | Физический внешний интерфейс (uplink) |
| `external_ip` | Список публичных IP (список или строка через запятую) |
| `external_subnet_mask` | Префикс публичной подсети (например `28`) |
| `external_gateway` | Шлюз аплинка (next-hop для table 200) |

## Пример использования

```yaml
- name: Configure external gateway on hypervisors
  hosts: hypervisors
  become: true
  roles:
    - role: jony321.foreign_gateway
```

## Плейбук с SNAT

SNAT подключается отдельной ролью **после** применения Netplan (handlers
выполняются между play'ами):

```yaml
- name: external gateway (Netplan, bridge, dnsmasq, ip_forward)
  hosts: hypervisors
  become: true
  roles:
    - role: jony321.foreign_gateway

- name: iptables (filter + external SNAT)
  hosts: hypervisors
  become: true
  roles:
    - role: sorrowless.iptables
      when:
        - external_interface is defined
        - external_ip is defined
```

## Лицензия

MIT
