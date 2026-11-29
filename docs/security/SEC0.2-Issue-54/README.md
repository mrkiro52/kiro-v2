# SEC0.2 — пилот Wazuh (Issue #54)

Дата проверок: 27.11.2026. Цель — проверить сбор журналов, обнаружение SQLi и контроль целостности файлов стандартными средствами Wazuh.

## 1. Стенд

- Сервер: Ubuntu Server в VirtualBox на ПК с Windows, Wazuh и Dashboard.
- Учебная машина: Ubuntu на Mac, агент `juice-shop` (ID `001`, IP на момент проверки `192.168.64.4`). Агент подключён, статус Active.
- Приложение: OWASP Juice Shop за Apache; приложение отвечает HTTP 200.

Apache принимает запросы на порту 8080 и перенаправляет их на Juice Shop (порт 3000).

## 2. Сбор журналов

К агенту подключён журнал `/var/log/apache2/access.log`. Проверена работа агента и запись `Analyzing file` в его журнале. HTTP-запрос зарегистрирован Apache; поступление событий подтверждено алертами с этим источником.

Доказательства: [агент читает журнал Apache](screenshots/13-agent-apache-log.png), [ответ HTTP 200 и запись журнала](screenshots/12-apache-http-200.png).

## 3. SQLi

Сначала проверила обычный HTTP-запрос `HEAD /`: сервер вернул HTTP 200, а запись появилась в журнале Apache. В Ruleset Test сработало правило **31108, level 0**; в Dashboard алерт не найден.

Затем проверила три сценария:

| Проверка | Результат | Доказательство |
|---|---|---|
| Синтетическая запись с SQLi-маркером в журнале Apache | 31103, level 7 — SQL injection attempt | [Алерт](screenshots/06-sqli-synthetic-31103.png), [Ruleset Test](screenshots/09-sqli-ruleset-31103.png) |
| HTTP-запрос `/wazuh_http_test/select+` | 31106, level 6; HTTP 200 | [Алерт раннего теста](screenshots/01-http-marker-31106.png), [CSV](evidence/http-marker-31106.csv) |
| SQLi-запрос по примеру официальной документации: `/users/?id=SELECT+*+FROM+users` | 31106, level 6; HTTP 200 | [Полный JSON последнего алерта](evidence/sqli-last-alert.json) |

Правило 31106 является дочерним по отношению к 31103 и учитывает HTTP-ответ с кодом 200.

Контроль обычного запроса: [Ruleset Test 31108](screenshots/10-http-ruleset-31108.png), [поиск в Dashboard](screenshots/11-http-dashboard-search.png).

Параметры последнего алерта:

| Параметр | Значение |
|---|---|
| Агент | juice-shop (001) |
| Rule ID / Level | 31106 / 6 |
| Время UTC | 27.11.2026 16:02:12.429 |
| Время МСК (UTC+3) | 27.11.2026 19:02:12.429 |
| HTTP-код | 200 |
| Декодер | web-accesslog |
| Источник | /var/log/apache2/access.log |

Запрос зарегистрирован Apache и обработан Wazuh. Полученный алерт подтверждает обнаружение подозрительного запроса; HTTP 200 сам по себе не доказывает успешное выполнение SQL-инъекции в базе данных.

**Скриншот последнего алерта отсутствует.** Его исходный JSON сохранён полностью. Скриншот 31106 и CSV относятся к более раннему HTTP-тесту в 15:27:35.605 МСК и не подменяют доказательство последней проверки.

## 4. FIM

Для проверки настроила мониторинг каталога `/opt/wazuh-fim-lab` в режиме реального времени. При чтении `check.txt` без изменения содержимого алерт об изменении не появился. После добавления строки Wazuh сформировал алерт **550, level 7 — Integrity checksum changed**.

| Параметр | Значение |
|---|---|
| Агент | juice-shop (001) |
| Файл | /opt/wazuh-fim-lab/check.txt |
| Время UTC | 27.11.2026 12:24:44.466 |
| Режим | realtime |
| Размер до / после | 26 / 58 байт |
| Изменённые атрибуты | size, mtime, md5, sha1, sha256 |

Доказательства: [чтение файла](screenshots/02-fim-read.png), [запуск наблюдения](screenshots/03-fim-monitoring.png), [детали алерта](screenshots/07-fim-550-details.png), [размер и контрольные суммы](screenshots/08-fim-550-hashes.png), [предоставленная текстовая выдержка события](evidence/fim-550-original.txt).

## 5. SSH Ruleset Test

Дополнительно проверила стандартные SSH-правила на синтетических записях в Ruleset Test:

- Одна запись о неудачном входе несуществующего пользователя — **5710, level 5** ([результат](screenshots/05-ssh-single-5710.png)).
- Серия из восьми записей с одного IP — **5712, level 10** ([результат](screenshots/04-ssh-series-5712.png)).

Это проверка обработки тестовых записей правилами, а не подтверждение реального перебора паролей через SSH.

## 6. Результаты

Сбор журнала Apache подтверждён. В проведённых SQLi-проверках сработали правила 31103 и 31106; обычный HTTP-запрос не дал найденного алерта. FIM зафиксировал изменение файла правилом 550. В SSH Ruleset Test получены ожидаемые срабатывания 5710 и 5712. Для этих проверок стандартных декодеров и правил Wazuh оказалось достаточно; собственные правила не потребовались.

Комплект содержит `README.md`, 13 скриншотов в `screenshots/` и исходные материалы в `evidence/`. [Перечень источников](evidence/sources.txt) описывает их происхождение. [Первоначальный отчёт](evidence/original-report.txt) сохранён как исходник: его замечание о замене SQLi-запроса относится к этапу до последней проверки, описанной выше.

## 7. Документация

- [Wazuh: Detecting an SQL injection attack](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-web-attack-sql-injection.html).
- [Wazuh: File integrity monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/).
- [Wazuh: Testing decoders and rules](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html).
