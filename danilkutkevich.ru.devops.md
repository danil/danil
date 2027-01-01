<sup><sub>[Curriculum vitae in *english*: danil.kutkevich.ru][]</sub></sup>

# Данил Куткевич — DevOps Engineer / Backend-разработчик

Привет!

Я Данил,
пишу бэкенд в основном на [Go][sqltee] с 2016-го
(до 2016-го — [руби][rubycda]).
Писал <span title="файловое хранилище">[высоконагруженную инфраструктуру][wbtech.wildberries.ru]</span>,
[финтех][Rocketbank1.0], [геймдев][Armor5Games] и [медтех][Medapp].
Целевая роль — DevOps: автоматизация сборки и доставки кода,
Kubernetes, CI/CD, Linux и наблюдаемость сервисов.

## Контакты

Локация: Москва и Петербург; формат: офис (готов с первого дня); живу на два города  
Telegram&nbsp; [t.me/danilkutkevich](https://telegram.me/danilkutkevich)  
Эл.почта <danil@kutkevich.org>  
Телефон +7 921 338 0130  
VK/[danilkutkevich](https://vk.com/danilkutkevich)  
GitHub/[danil](https://github.com/danil)

## Навыки

<sup><sub>CI/CD и автоматизация:</sub></sup> CI/CD, Ansible, Bash  
<sup><sub>Оркестрация:</sub></sup> Kubernetes  
<sup><sub>Наблюдаемость:</sub></sup> Prometheus, Grafana, OpenTelemetry, Jaeger  
<sup><sub>Инфраструктура:</sub></sup> Linux, Kafka, etcd, BGP anycast  
<sup><sub>Базы данных:</sub></sup> PostgreSQL, MySQL, ClickHouse, Redis  
<sup><sub>Backend:</sub></sup> Go 9+ лет, Highload 1M+ RPS (на чтение суммарно в кластере)  
<sup><sub>Практики:</sub></sup> <span title="High Availability">HA</span>, Микросервисы, transactional outbox/inbox  
<sup><sub>Прочее:</sub></sup> <span title="gRPC/Protobuf">gRPC</span>, ISO 8583, <span title="Clinical Document Architecture">HL7 FHIR/CDA</span>  
<sup><sub>Английский язык:</sub></sup> технический, читаю документацию

## Опыт

1. <span title="2023.11.27—2026.07.01">2023—07.2026</span>
   [ВБ Тех][wbtech.wildberries.ru],
   старший бэкенд-разработчик

   Высоконагруженное файловое хранилище
   (5+ ЦОД, 100+ bare-metal Linux-серверов,
   Go, Prometheus, Grafana,
   ClickHouse, etcd)
   — обслуживает почти все файлы production,
   иллюстрации карточек товаров,
   статику мобильного и интернет-приложений
   (работал в рамках HA-архитектуры:
   сегменты по артикулу,
   зеркалирование между ЦОД,
   BGP anycast,
   запись через Kafka,
   eventual consistency,
   1M+ RPS на чтение суммарно в production-кластере),  
   в том числе:

   * Реализовал высокопроизводительный клиент
     → выявил максимальную нагрузку перед высоким сезоном
     (10k+ RPS на каждом сервере)

   * Спроектировал и реализовал механизм удаления папки
     в географически распределённом кластере
     → операция над множеством файлов отсутствовала вовсе
     → удаление папки практически мгновенно в восприятии пользователя

   * Реализовал mTLS-изоляцию клиентских <span title="volume">томов</span>
     → гарантировал защиту от посторонних записей
     со стороны других клиентов

   * Спроектировал и реализовал систему
     эффективного распределения <span title="volume">томов</span>
     → <span title="uniform distribution, устранил перекос распределения нагрузки data skew">выровнял чтение между накопителями</span>

   * Вынес <span title="metadata">метаданные</span> в <span title="атрибуты файлов Extended file attributes">XATTR</span>
     → исключил из горячего пути базу данных

2. <span title="03.2021—08.2023">2021—2023</span>
   [Озон банк][bank.ozon.ru],
   ведущий бэкенд-разработчик

   Банковское приложение
   (Go, PostgreSQL, Kafka, Kubernetes,
   Prometheus, Grafana,
   OpenTelemetry, Jaeger),
   в том числе спроектировал и реализовал:

   * Сервис налоговой отчётности (отправка в ФНС XML по [311-П][]
     на каждый счёт, ответ на
     запросы [440-П][]<sup><sub>[1][440-п цб]</sub></sup>).
     Отказоустойчивость: БД и Kubernetes в 3+ ЦОД,
     transactional outbox (at-least-once) + inbox (идемпотентный потребитель)
     = effectively-once.
     Нагрузка умеренная (~100 RPS), цена ошибки высокая
     (штраф 20k-40k рублей за нарушение).
     Результат: за 2+ года — отчётность по 1M+ счетов,
                суммарный штраф < 100k рублей (единицы ошибок).

   * Инструментировал сервис (prometheus/client_golang) метрикой
     отставания outbox
     → обеспечил наблюдаемость
     передачи внутрибанковских данных между микросервисами

   * Система формирования однотипного кода
     для outbox и inbox на основе go generate,
     с использованием шаблонизатора и Protobuf-контракта
     → многие команды воспользовались моей системой в своих микросервисах
     и получили гарантию целостности передачи внутрибанковских данных

3. <span title="08.2018—01.2021">2018—2021</span>
   [Рокетбанк][rocketbank.ru],
   старший бэкенд-разработчик

   * Банковский процессинг на Go, PostgreSQL, RabbitMQ, Kubernetes
     → SLA-гарантия ответа Mastercard/TSYS до 500 миллисекунд.
     Из интересного — кодек [ISO 8583][go8583], антифрод

   * Сервисы на Ruby on Rails: API с Mastercard MDES<sup><sub>[2][mdes]</sub></sup>,
     платёжный шлюз с Точкой<sup><sub>[3][tochka]</sub></sup>

4. <span title="10.2016—05.2018">2016—2018</span>
   [Armor5Games][],
   старший бэкенд-разработчик

   * Сервер мобильной игры [Rise of Pirates][] на Go, MySQL, MongoDB и Ansible
     → 50k новых пользователей в неделю.
     В том числе приём платежей через App Store.

   * Сервер мобильной игры Bing Han Garden на Go, PostgreSQL и MongoDB.
     В том числе RESTful API, приём платежей через App Store и Google Play.

5. <span title="06.2003—08.2016">2003—2016</span>
   Fullstack Developer в стартапах и веб-студиях (Ruby on Rails, MySQL, Redis)  
   5+ завершённых проектов, в том числе система нагрузочного тестирования,
   запускаемая из CI на AWS

## Образование

Неполное высшее в
<span title="Санкт-Петербургский государственный университет телекоммуникаций им. проф. М. А. Бонч-Бруевича">[СПбГУТ][bonch]</span>,
1997—2001,
факультет многоканальных телекоммуникационных систем,
специальность "Банковские сети"

<sup><sub>[Curriculum vitae in *english*: danil.kutkevich.ru][]</sub></sup>

[311-п]: https://nalog.gov.ru/rn77/about_fts/docs/8926082/
[440-п цб]: https://cbr.ru/development/feddc/fns
[440-п]: https://nalog.gov.ru/rn77/about_fts/interaction_other/bank_rf/
[armor5games]: https://armor5games.github.io
[bank.ozon.ru]: https://bank.ozon.ru
[bgp]: https://en.wikipedia.org/wiki/Border_Gateway_Protocol
[bird]: https://github.com/cz-nic/bird
[bonch]: https://sut.ru
[curriculum vitae in *english*: danil.kutkevich.ru]: ./danilkutkevich.en.md#readme
[darout]: http://darout.ru
[fhirbase]: https://github.com/fhirbase/fhirbase-plv8/graphs/contributors?all=1
[go8583]: https://github.com/danil/iso8583
[hl7 cda]: https://en.wikipedia.org/wiki/Clinical_Document_Architecture "CDA Clinical Document Architecture."
[john.ru]: https://john.ru
[lmsic]: https://lmsic.com
[mdes]: https://developer.mastercard.com/mdes-customer-service/documentation
[medapp]: https://health-samurai.io
[molinos.ru]: https://molinos.ru
[nevareaktiv.ru]: https://nevareaktiv.ru
[omorfia.ru]: https://omorfia.ru
[rise of pirates]: https://armor5games.github.io/ru/games/rise-of-pirates
[rocketbank.ru]: https://rocketbank.ru
[rocketbank1.0]: https://rocketbank.ru
[rubycda]: https://github.com/hospital-systems/ruby-cda
[sqltee]: https://github.com/danil/sqltee
[tochka]: https://tochka.com
[waveaccess.ru]: https://waveaccess.ru
[wbtech.wildberries.ru]: https://wbtech.wildberries.ru
