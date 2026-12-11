# SEC-INFR 1 — проверка IDS Suricata (Issue #58)

## Стенд

- Ubuntu 24.04 с Suricata 8.0.8 в режиме IDS: `192.168.64.4`, интерфейс `enp0s1`.
- MacBook — источник тестового трафика: `192.168.64.1`.
- OWASP Juice Shop доступен по HTTP на порту `8080`.
- Подключены правила ET Open и передача `eve.json` в Wazuh.

## Выполненные проверки

| Сценарий | Результат |
|---|---|
| Сканирование портов Nmap | Обнаружено собственным правилом SID `1000003`; событие передано в Wazuh. |
| SQL Injection | Сработали ET Open SID `2010963` и `2017808`; события переданы в Wazuh. |
| XSS | Сработала ET Open SID `2009714`; событие передано в Wazuh. |

Офлайн-тесты на PCAP также выполнены: Nmap — 108 алертов, XSS — 366 алертов, SQL Injection — 6 алертов.

## Результат

Проверена цепочка `тестовый трафик → Suricata → eve.json → Wazuh`. Обнаружение сканирования, SQL Injection и XSS на изолированном стенде подтверждено.

## Подтверждения

![Nmap в Wazuh](screenshots/01-nmap-wazuh.jpg)

![SQL Injection, SID 2010963](screenshots/02-sqli-2010963.jpg)

![SQL Injection, SID 2017808](screenshots/03-sqli-2017808.jpg)

![XSS, SID 2009714](screenshots/04-xss-2009714.jpg)
