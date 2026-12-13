
<details>
<summary><b>Задание</b></summary>
# Домашнее задание к занятию 15 «Система сбора логов Elastic Stack»

## Дополнительные ссылки

При выполнении задания используйте дополнительные ресурсы:

- [поднимаем elk в docker](https://www.elastic.co/guide/en/elastic-stack-get-started/current/get-started-docker.html);
- [поднимаем elk в docker с filebeat и docker-логами](https://www.sarulabs.com/post/5/2019-08-12/sending-docker-logs-to-elasticsearch-and-kibana-with-filebeat.html);
- [конфигурируем logstash](https://www.elastic.co/guide/en/logstash/current/configuration.html);
- [плагины filter для logstash](https://www.elastic.co/guide/en/logstash/current/filter-plugins.html);
- [конфигурируем filebeat](https://www.elastic.co/guide/en/beats/libbeat/5.3/config-file-format.html);
- [привязываем индексы из elastic в kibana](https://www.elastic.co/guide/en/kibana/current/index-patterns.html);
- [как просматривать логи в kibana](https://www.elastic.co/guide/en/kibana/current/discover.html);
- [решение ошибки increase vm.max_map_count elasticsearch](https://stackoverflow.com/questions/42889241/how-to-increase-vm-max-map-count).

В процессе выполнения в зависимости от системы могут также возникнуть не указанные здесь проблемы.

Используйте output stdout filebeat/kibana и api elasticsearch для изучения корня проблемы и её устранения.

## Задание повышенной сложности

Не используйте директорию [help](./help) при выполнении домашнего задания.

## Задание 1

Вам необходимо поднять в докере и связать между собой:

- elasticsearch (hot и warm ноды);
- logstash;
- kibana;
- filebeat.

Logstash следует сконфигурировать для приёма по tcp json-сообщений.

Filebeat следует сконфигурировать для отправки логов docker вашей системы в logstash.

В директории [help](./help) находится манифест docker-compose и конфигурации filebeat/logstash для быстрого 
выполнения этого задания.

Результатом выполнения задания должны быть:

- скриншот `docker ps` через 5 минут после старта всех контейнеров (их должно быть 5);
- скриншот интерфейса kibana;
- docker-compose манифест (если вы не использовали директорию help);
- ваши yml-конфигурации для стека (если вы не использовали директорию help).

## Задание 2

Перейдите в меню [создания index-patterns  в kibana](http://localhost:5601/app/management/kibana/indexPatterns/create) и создайте несколько index-patterns из имеющихся.

Перейдите в меню просмотра логов в kibana (Discover) и самостоятельно изучите, как отображаются логи и как производить поиск по логам.

В манифесте директории help также приведенно dummy-приложение, которое генерирует рандомные события в stdout-контейнера.
Эти логи должны порождать индекс logstash-* в elasticsearch. Если этого индекса нет — воспользуйтесь советами и источниками из раздела «Дополнительные ссылки» этого задания.
 
---

### Как оформить решение задания

Выполненное домашнее задание пришлите в виде ссылки на .md-файл в вашем репозитории.

---


</details>

-------
-------

<details>
<summary><b>Ответ к занятию 15 «Система сбора логов Elastic Stack» </b></summary>

# Домашнее задание к занятию 15 «Система сбора логов Elastic Stack»

## Задание 1

В рамках задания без использования директории `help` (задание повышенной сложности) развёрнут стек **Elastic Stack 7.17.18** в Docker Compose, состоящий из 5 контейнеров:

- **es-hot** — Elasticsearch (hot-нода);
- **es-warm** — Elasticsearch (warm-нода);
- **logstash** — приём логов (по TCP в формате JSON на порту `5000` и от Beats на порту `5044`) и отправка в Elasticsearch;
- **kibana** — веб-интерфейс визуализации и поиска по логам (порт `5601`);
- **filebeat** — сбор логов Docker-контейнеров и системных логов хоста с отправкой в Logstash.

### Конфигурация стека

Манифест и конфигурационные файлы находятся в текущем репозитории:
- [`docker-compose.yml`](./docker-compose.yml) — описание сервисов `es-hot`, `es-warm`, `logstash`, `kibana`, `filebeat`;
- конфигурации Logstash и Filebeat (`.yml` / `.conf`) — в соответствующих директориях репозитория.

### Проверка работы контейнеров

Вывод `docker ps` более чем через 5 минут после запуска всех контейнеров (все 5 контейнеров в статусе `Up 6–7 minutes`):

![Вывод docker ps — 5 запущенных контейнеров](./img/docker-ps-5-containers.png)

### Интерфейс Kibana

Веб-интерфейс Kibana доступен по адресу `http://192.168.80.130:5601`:

![Главный экран интерфейса Kibana](./img/02-kibana-ui.png)

---

## Задание 2

### Создание index-patterns и просмотр логов в Discover

1. В разделе **Stack Management → Index Patterns** созданы шаблоны индексов **`logstash-*`** и **`logstash-2026.12.13`** с полем времени `@timestamp` (доступно 127 полей).
2. В процессе настройки и диагностики через API Elasticsearch (`/_cluster/health`, `/_cat/shards`, `/_cat/indices`) были выявлены и устранены проблемы с нераспределёнными шардами (`UNASSIGNED`) в условиях ограниченной памяти ВМ: удалены зависшие служебные и устаревшие индексы, настроены параметры реплик и размещения шардов, после чего кластер и поиск в Kibana стабилизировались.
3. В разделе **Analytics → Discover** подтверждено поступление и индексация логов в `logstash-2026.12.13` (195 454 события за последние 24 часа, доступны поля `host.name`, `log.file.path`, `message`, `agent.type`, `container.*` и др.) и проверена работа поиска по логам.

#### Созданный index-pattern `logstash-2026.12.13`

![Созданный index-pattern logstash-2026.12.13](./img/02-1-kibana-index-pattern-date.png)

#### Просмотр логов `logstash-*` в Kibana Discover

![Просмотр логов logstash-* в Kibana Discover](./img/03-kibana-discover-logstash.png)


</details>