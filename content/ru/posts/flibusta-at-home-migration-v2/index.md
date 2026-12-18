---
title: "Переход с версии 1.x на 2.x: чеклист"
date: 2026-12-06T10:30:00+02:00
draft: false
topics: ["Flibusta-at-home"]
series: ["Flibusta-at-home: руководство"]
series_order: 12
tags: ["flibusta", "docker", "upgrade", "migration"]
summary: "Версия 2.x меняет раскладку томов: /flibusta становится /libraries/flibusta, постоянные данные переезжают из /cache в /libraries/local и /workspace, а размер /cache можно ограничить. Чеклист перехода: что сделать до обновления, что поправить в docker-compose, fail2ban, logrotate и cron, как проверить результат и как откатиться"
---

В версии 2.x Flibusta-at-home меняет раскладку томов. Раньше всё, кроме
архивов Флибусты, лежало в одном томе `/cache`: и настоящий кэш (обложки,
распакованные книги), и постоянные данные (книги, добавленные вручную,
ежедневные архивы), и рабочие файлы (журналы, блокировки, статус операций).
Из-за этого `/cache` нельзя было чистить автоматически, и он только рос.

Теперь томов пять, у каждого одно назначение, а `/cache` стал настоящим
кэшем, размер которого можно ограничить. Перенос данных контейнер делает
сам при первом старте; от Вас нужно добавить тома в docker-compose и
поправить несколько путей вне контейнера. Эта статья — чеклист этих шагов.

{{< series-nav >}}

## Что изменилось

| Версия 1.x | Версия 2.x | Что там лежит |
|---|---|---|
| — | `/libraries` | новый том для книг; `local/` — его подкаталог |
| `/flibusta` | `/libraries/flibusta` (только чтение, внутри `/libraries`) | архивы Флибусты |
| `/cache/local/f.fb2.<id>-<id>.zip`, `f.usr-…` | `/libraries/local/` | книги из раздела «Добавить» |
| `/cache/local/<архивы с диапазоном>.zip` | `/libraries/local/daily/` | ежедневные обновления и архивы из торрентов |
| `/cache/lib.a.attached.zip`, `lib.b.attached.zip` | `/libraries/local/attached/` | архивы обложек и фотографий авторов |
| `/cache/local/<id>.<формат>`, `/cache/local/comic/` | `/cache/books/` | распакованные, скачанные на лету и сконвертированные книги |
| `/cache/log/`, `login_attempts/`, `status`, `etag/`, `timestamps/`, `clearlists/` | `/workspace/…` | журналы, лог попыток входа, статус операций, служебные файлы |
| `/cache/zip_index.php` | `/workspace/zip_index.php` | индекс архивов (строится заново) |
| `/cache/covers/`, `/cache/authors/`, `/cache/pdf/` | без изменений | кэш обложек, фотографий, PDF |
| `/sql` | без изменений | дампы БД |

Новые переменные окружения — `FLIBUSTA_CACHE_MAX_SIZE`,
`FLIBUSTA_CACHE_MIN_AGE_DAYS` и `FLIBUSTA_CACHE_SWEEP_INTERVAL` (см.
[статью о кэше]({{< relref "/posts/flibusta-at-home-performance/index.md" >}})).
`FLIBUSTA_PDF_CACHE_DAYS` устарела: она ещё читается, но лучше заменить её на
`FLIBUSTA_CACHE_MIN_AGE_DAYS`.

### Теги образа

С версии 2.x образ публикуется на Docker Hub и с тегом мажорной версии:
`blitvin/flibusta-at-home:2` — это всегда последняя версия 2.x. Мажорная
версия меняется только тогда, когда обновление требует Ваших действий, как
этот переход, поэтому `:2` можно обновлять автоматически, а `latest` — нет:
однажды он перескочит на следующую мажорную версию. Подробнее о тегах — в
[статье об обновлении и бэкапе]({{< relref "/posts/flibusta-at-home-backup/index.md" >}}).

### Если образ уже обновился сам

Если Вы используете `latest` и Watchtower (или просто сделали `pull`), а тома
не меняли, ничего не сломалось. Контейнер версии 2.x, увидев только старые
тома, работает в **режиме совместимости**: `/libraries/flibusta` указывает на
`/flibusta`, а `/workspace` и `/libraries/local` — на скрытые каталоги
`/cache/.workspace` и `/cache/.libraries_local`. В логе контейнера будет
предупреждение `running in COMPATIBILITY MODE` со списком томов, которые
нужно добавить, то же предупреждение — на странице «Сервис». Пройдите
чеклист ниже, когда будет удобно: при следующем старте с новыми томами
данные переедут в них из скрытых каталогов.

## До обновления

- [ ] **Снимите дамп пользовательских данных** — команда в
  [статье о бэкапе]({{< relref "/posts/flibusta-at-home-backup/index.md" >}}#снимаем-дамп-postgres).
  Перенос меняет пути архивов в таблице `book_zip`; дамп — дешёвая страховка.
- [ ] **Сохраните книги, добавленные вручную:**
  ```bash
  cd /opt/flibusta/cache/local
  ls | grep -E '^f\.(fb2\.|usr-)[0-9]{8,}-[0-9]+\.zip$' \
     | tar czf /backup/flibusta-local-$(date +%F).tgz -T -
  ```
  Это одно-книжные zip с id от 10 000 000 — их больше нигде нет.
- [ ] **Решите, где будут новые каталоги, и проверьте место.** Если
  `/libraries` и `/workspace` окажутся на той же файловой системе, что и
  `/cache`, файлы переносятся мгновенно. Если на другой — копируются: архивы
  обложек весят несколько гигабайт, ежедневных архивов может быть ещё
  больше, и первый старт займёт минуты. Места на новом месте должно хватать
  на `du -sh /opt/flibusta/cache/local /opt/flibusta/cache/lib.*.attached.zip`.
  Учтите, что два bind-монтирования одного диска для Docker — тоже «разные»
  файловые системы, если монтируются разные каталоги: перенос будет
  копированием, а не переименованием.

## docker-compose

- [ ] Остановите контейнер: `docker compose stop flibusta-fpm`.
- [ ] Создайте каталоги на хосте и дайте права uid 82:
  ```bash
  sudo mkdir -p /opt/flibusta/{libraries/local,workspace}
  sudo chown 82:82 /opt/flibusta/{libraries/local,workspace}
  ```
- [ ] Поменяйте тег образа на `:2`:
  ```yaml
  image: blitvin/flibusta-at-home:2
  ```
- [ ] Поменяйте тома (было → стало):
  ```yaml
  volumes:
    - /opt/flibusta/libraries:/libraries            # новый
    # было: - /opt/flibusta/books:/flibusta:ro
    - /opt/flibusta/books:/libraries/flibusta:ro    # внутри /libraries
    - /opt/flibusta/workspace:/workspace            # новый
    - /opt/flibusta/cache:/cache                    # тот же каталог, что и раньше
    - /opt/flibusta/sql:/sql
    - flibusta_public_files:/public_mountpoint
  ```
  `/cache` должен остаться **тем же каталогом**, что и раньше: именно из
  него контейнер забирает данные при переносе. Архивы монтируются внутрь
  тома `/libraries` — Docker это умеет, порядок строк в `volumes:` не важен.
- [ ] *(необязательно)* Ограничьте размер кэша и замените устаревшую
  переменную:
  ```yaml
  environment:
    - FLIBUSTA_CACHE_MAX_SIZE=20G
    # было: - FLIBUSTA_PDF_CACHE_DAYS=30
    - FLIBUSTA_CACHE_MIN_AGE_DAYS=30
  ```
- [ ] **Конфигурация all-in-one:** если Вы запускаете
  `docs_and_configs/all_in_one_config/docker-compose.yml` из репозитория,
  после `git pull` в нём уже новые тома (`./libraries`, `./workspace`).
  Если Вы правили этот файл, перенесите изменения в `volumes:` вручную.

## Всё, что вне контейнера

Тома видят не только контейнер библиотеки. Проверьте всё, что обращается к
ним с хоста или из других контейнеров:

- [ ] **fail2ban.** Лог попыток входа теперь
  `/opt/flibusta/workspace/login_attempts/flibusta_login_attempts.log`
  (был `/opt/flibusta/cache/login_attempts/…`). Поправьте то, через что
  fail2ban его видит: `logpath` в jail, символическую ссылку
  `/var/log/flibusta` или том контейнера fail2ban. Подробнее — в
  [статье о fail2ban]({{< relref "/posts/flibusta-at-home-fail2ban/index.md" >}}).
- [ ] **logrotate.** Тот же новый путь в `/etc/logrotate.d/flibusta`;
  заодно можно добавить ротацию журналов операций
  `/opt/flibusta/workspace/log/*.log` (шаблон — `logrotate.conf` в
  репозитории).
- [ ] **cron.** Задания, которые пишут вывод в `/cache/status`, должны писать
  в `/workspace/status`, иначе «Сервис» не покажет их ход:
  ```bash
  docker exec -u www-data flibusta-fpm sh -c '/tools/update_daily.sh > /workspace/status 2>&1'
  ```
  То же для скриптов, которые читают `/cache/log/…` (теперь `/workspace/log/…`)
  или создают временный каталог для `add_torrent_books.sh` в `/cache/tmp`
  (теперь `/workspace/tmp`). Примеры — в
  [статье о скриптах и cron]({{< relref "/posts/flibusta-at-home-scripts/index.md" >}}).
- [ ] **Бэкап.** Книги, добавленные вручную, теперь в
  `/opt/flibusta/libraries/local` (корень, без `daily/` и `attached/`), а не в
  `/opt/flibusta/cache/local`. `/cache` из бэкапа можно исключить целиком.
- [ ] **Мониторинг места.** Если Вы следили за ростом `/cache`, теперь
  растут `libraries/local/daily` (до ближайшего «Сканирования ZIP», которое удаляет
  перекрытые архивы) и, если не задан предел, `cache/books`.

## Первый старт

- [ ] Запустите и смотрите лог:
  ```bash
  docker compose pull
  docker compose up -d
  docker compose logs -f flibusta-fpm
  ```
  Строки `migrate_layout: moving …` — это перенос. Дождитесь `Migration
  proceeded` и запуска php-fpm.
- [ ] В логе **нет** `COMPATIBILITY MODE`. Если есть — какой-то том не
  смонтирован; список нужных томов напечатан в самом предупреждении.
- [ ] В логе нет `already exists, … left in place`. Если есть — файл с тем же
  именем уже был в новом томе, и старый оставлен на месте. Сравните оба и
  удалите лишний руками. Полный журнал переноса —
  `/opt/flibusta/workspace/log/migrate_layout.log`.

## Проверка

- [ ] Страница «Сервис»: нет предупреждения о режиме совместимости,
  «Размер кэша» показывает размер (и предел, если он задан).
- [ ] Открывается книга из архива, книга, добавленная вручную (если есть),
  обложка и фотография автора.
- [ ] В `/cache` остались только кэш-каталоги:
  ```bash
  ls -A /opt/flibusta/cache
  # authors  books  covers  pdf  .tmp
  ```
- [ ] Все пути в таблице архивов новые (запрос должен вернуть 0 строк):
  ```bash
  docker exec -u www-data flibusta-fpm sh -c '. /tools/dbinit.sh; \
    $SQL_CMD -c "SELECT filename FROM book_zip WHERE filename NOT LIKE '"'"'/libraries/%'"'"'"'
  ```
- [ ] После следующей неудачной попытки входа строка появляется в новом
  логе, и `fail2ban-client status flibusta` её видит.
- [ ] *(необязательно)* «Сканирование ZIP». Индекс архивов строится при
  старте из обновлённой таблицы, так что это не обязательно, но и не
  повредит.

## Если Вы уже на 2.0.x

В версии 2.0 отдельным томом монтировался `/libraries/local`, например
`/opt/flibusta/local:/libraries/local`. Такая установка продолжает работать
без изменений, но теперь рекомендуется монтировать томом весь `/libraries`.
Перейти можно в любой момент:

- [ ] Остановите контейнер: `docker compose stop flibusta-fpm`.
- [ ] Перенесите каталог локальной библиотеки внутрь нового каталога
  библиотек:
  ```bash
  sudo mkdir -p /opt/flibusta/libraries
  sudo mv /opt/flibusta/local /opt/flibusta/libraries/local
  ```
- [ ] Поправьте тома:
  ```yaml
  volumes:
    # было: - /opt/flibusta/local:/libraries/local
    - /opt/flibusta/libraries:/libraries
    - /opt/flibusta/books:/libraries/flibusta:ro    # без изменений
  ```
- [ ] Поправьте пути в бэкапе и мониторинге места, запустите контейнер и
  проверьте, что открывается книга, добавленная вручную.

Если `mv` забыть, контейнер стартует с пустым `local/`: книги из раздела
«Добавить» останутся без файлов, а обложки и ежедневные обновления придётся
скачивать заново. Ничего не удаляется — достаточно остановить контейнер и
перенести каталог.

**Конфигурация all-in-one:** там то же самое — после `git pull` вместо
`./local_books` монтируется `./libraries`, поэтому перед перезапуском
выполните в корне репозитория
`mkdir -p libraries && mv local_books libraries/local`.

## Откат на 1.x

Обратного переноса контейнер не делает. Если нужно вернуться:

1. Остановите контейнер и верните в docker-compose тег `:1` (или
   конкретный, например `:v1.4.3`) и старые тома: архивы — в `/flibusta:ro`,
   `/cache` — тот же каталог; новые тома уберите.
2. Перенесите файлы обратно: содержимое `/opt/flibusta/libraries/local`
   (корень и `daily/`) и `/opt/flibusta/cache/books` — в
   `/opt/flibusta/cache/local`,
   `/opt/flibusta/libraries/local/attached/lib.*.attached.zip` — в
   `/opt/flibusta/cache`.
3. Запустите контейнер и выполните «Сканирование ZIP» — оно перепишет пути в
   `book_zip` под старую раскладку.
4. Верните пути в fail2ban, logrotate и cron.

{{< series-nav compact=true >}}
