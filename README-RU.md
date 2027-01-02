<p align="center">
  <a href="#установка">Установка</a> •
  <a href="#первый-запуск">Первый запуск</a> •
  <a href="#настройка">Настройка</a> •
  <a href="#клиенты">Клиенты</a> •
  <a href="#сборка-из-исходного-кода">Сборка</a> •
  <a href="#поддержать-sctgdesk">Спонсорство</a> •
  <a href="https://sctg-development.github.io/sctgdesk-server/">Руководство</a><br>
  [<a href="README.md">English</a>] | [<a href="README-FR.md">Français</a>] | [<a href="README-DE.md">Deutsch</a>] | [<a href="README-NL.md">Nederlands</a>] | [<a href="README-TW.md">繁體中文</a>] | [<a href="README-ZH.md">简体中文</a>] | [<a href="README-RU.md">Русский</a>]<br>
</p>

# SCTGDesk

[![Docker Pulls](https://img.shields.io/docker/pulls/sctg/sctgdesk-server)](https://hub.docker.com/r/sctg/sctgdesk-server)
[![GitHub stars](https://img.shields.io/github/stars/sctg-development/sctgdesk-server?style=flat)](https://github.com/sctg-development/sctgdesk-server/stargazers)
[![CI](https://github.com/sctg-development/sctgdesk-server/actions/workflows/ci.yml/badge.svg)](https://github.com/sctg-development/sctgdesk-server/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/sponsor-sctg--development-ea4aaa?logo=githubsponsors)](https://github.com/sponsors/sctg-development)

**Полноценный self-hosted сервер удалённого рабочего стола: сервер RustDesk, а также REST API, веб-консоль, веб-клиент и
пакеты для Linux, OpenWrt, Windows и macOS, которые отсутствуют в открытом upstream-проекте.**

SCTGDesk — это self-hosted сервер удалённого рабочего стола с собственными клиентами, основанный на
[RustDesk](https://github.com/rustdesk/rustdesk). Это свободное программное обеспечение под лицензией **AGPL-3.0**.

> **SCTGDesk — независимый проект. Он не связан с проектом RustDesk или компанией Purslane Ltd., не одобрен и не
> спонсируется ими.** «RustDesk» — название исходного проекта; оно используется здесь исключительно для указания
> происхождения и совместимости данного ПО.

Этот репозиторий содержит весь проект целиком: сервер, API-сервер, веб-консоль и overlay для клиента. Он заменяет
прежние репозитории `sctgdesk-api-server` и `sctgdesk`, которые перенесены в архив.

> **Используете SCTGDesk? Расскажите нам.** Образ уже скачали более 100 000 раз, но обратную связь оставляют немногие.
> Звезда репозиторию, сообщение в [Discussions](https://github.com/sctg-development/sctgdesk-server/discussions) или запись в
> [ADOPTERS.md](ADOPTERS.md) займут минуту и покажут, что эта работа действительно полезна.
> Если ваша команда полагается на проект, пожалуйста, прочитайте раздел [Поддержать SCTGDesk](#поддержать-sctgdesk).

## Возможности

* Сервер RustDesk: `hbbs` (ID- и rendezvous-сервер) и `hbbr` (relay-сервер), а также утилита `rustdesk-utils`
  (генерация ключевых пар, проверка доступности). Полная совместимость с официальными клиентами RustDesk.
* Серверная реализация **зашифрованных подключений по TCP и WebSocket** (обмен ключами версий 0 и 1), которой нет в
  открытом upstream-сервере. Именно она обеспечивает работу **веб-клиента**.
* Встроенный в `hbbs` **REST API**, совместимый с клиентами: вход (по паролю, OpenID Connect / OAuth2: GitHub, Dex
  или любой стандартный OAuth2-провайдер), сессии, сохраняющиеся после перезапуска, личные и общие адресные книги (для
  пользователей и групп с правами «только чтение» / «чтение и запись» / «администратор»), управление пользователями и
  группами, а также эндпоинты обновления ПО.
* **Веб-консоль** для управления всем перечисленным и интерактивная документация API.
* **История подключений** с заметками к каждой сессии (что было выполнено), поиском и экспортом в CSV, автоматически
  заполняемая клиентами RustDesk.
* Режим запрета неавторизованного управления устройствами (`--logged-in-only`).
* **Клиент** (`client/`): upstream RustDesk с небольшим overlay-слоем, брендируемым при сборке вашим названием,
  адресами серверов и ключом; а также **веб-клиент**.

## Один сервер — любая платформа

Один и тот же сервер запускается на сервере в дата-центре, Windows Server, Mac, Raspberry Pi или роутере — из одного
релиза и в привычном для каждой платформы формате:

| Платформа | Архитектуры | Как установить |
|---|---|---|
| **Linux** | amd64, arm64, armv7 (armhf) | пакеты `deb` и `rpm`, **подписанные репозитории apt и dnf**, статические бинарники, Docker-образ (amd64, arm64) |
| **OpenWrt** 25.12+ | x86_64, aarch64, armv7, **MIPS big endian** (ath79) и **MIPS little endian** (ramips) | **подписанный репозиторий `apk`**, сервис `procd` и конфигурация UCI |
| **Windows** | amd64, arm64 | zip-архив, **winget** и **нативные службы Windows** (`sc.exe`) |
| **macOS** | Intel, Apple Silicon | zip-архив |

Все бинарные файлы для Linux и OpenWrt собраны **статически** (musl): никаких внешних библиотек устанавливать не нужно,
один и тот же файл работает в любом дистрибутиве.

Совместимость — главный приоритет: сервер должен без проблем работать с официальными клиентами RustDesk, а изменения в
upstream-файлах сведены к минимуму, чтобы без труда подтягивать новые релизы.

## Установка

Выберите подходящий способ. При любом варианте вам понадобятся **пара ключей** и открытые порты из таблицы ниже.

### Пакеты Linux (deb, rpm) и репозитории пакетов

В каждом релизе доступны пакеты `sctgdesk-server-hbbs`, `sctgdesk-server-hbbr` и `sctgdesk-server-utils` для **amd64**,
**arm64** и **armv7** (32-битный ARM, `armhf`) в форматах `.deb` и `.rpm`, собранные из статических musl-бинарников
(без зависимостей от системных библиотек). Они заменяют прежние пакеты `rustdesk-server-*`.

**Из подписанных репозиториев** (обновляются вместе с системой):

```bash
# Debian, Ubuntu
sudo mkdir -p /etc/apt/keyrings
sudo curl -fsSL https://sctg-development.github.io/sctgdesk-server/apt/sctgdesk.gpg -o /etc/apt/keyrings/sctgdesk.gpg
echo "deb [signed-by=/etc/apt/keyrings/sctgdesk.gpg] https://sctg-development.github.io/sctgdesk-server/apt stable main" |
  sudo tee /etc/apt/sources.list.d/sctgdesk.list
sudo apt update && sudo apt install sctgdesk-server-hbbs sctgdesk-server-hbbr

# Fedora, RHEL и производные: файл .repo см. в docs/repositories.md, затем
sudo dnf install sctgdesk-server-hbbs sctgdesk-server-hbbr
```

**Или из файлов релиза:**

```bash
sudo apt install ./sctgdesk-server-hbbs_*_amd64.deb ./sctgdesk-server-hbbr_*_amd64.deb ./sctgdesk-server-utils_*_amd64.deb
# или: sudo dnf install ./sctgdesk-server-*.rpm
```

При первой установке в пустой каталог данных обе службы запускаются со случайно сгенерированной парой ключей; параметры
задаются в `/etc/default/sctgdesk-hbbs` и `-hbbr` (см. [руководство по развёртыванию](docs/deployment.md), где также
описана миграция со старых пакетов `rustdesk-server-*`: **не удаляйте их с флагом `purge`**). При обновлении запущенные
службы перезапускаются автоматически. Данные хранятся в `/var/lib/rustdesk-server`, журналы — в
`/var/log/rustdesk-server`; юниты запускаются от имени `root`.

Подробности о репозиториях и ключах подписи — в [Package repositories](docs/repositories.md).

### OpenWrt

Для OpenWrt 25.12 и новее (`apk`), на роутерах с архитектурами x86_64, ARM (aarch64, armv7) и MIPS (`mips_24kc` для
ath79, `mipsel_24kc` для ramips):

```sh
wget -O /etc/apk/keys/sctgdesk.rsa.pub https://sctg-development.github.io/sctgdesk-server/apk/sctgdesk.rsa.pub
. /etc/openwrt_release        # DISTRIB_ARCH: архитектура пакетов вашего роутера, например mips_24kc
echo "https://sctg-development.github.io/sctgdesk-server/apk/$DISTRIB_ARCH/APKINDEX.tar.gz" > /etc/apk/repositories.d/sctgdesk.list
apk update && apk add sctgdesk-server-hbbs sctgdesk-server-hbbr
```

Каждый компонент оформлен как сервис `procd` с настройкой через UCI (`/etc/config/sctgdesk-hbbs`). Размер `hbbs`
составляет около 13 МБ для MIPS (оптимизировано по размеру) и 33 МБ для остальных архитектур: если во встроенной
флеш-памяти недостаточно места, разместите его и каталог данных на USB-накопителе или extroot; `hbbr` занимает 3 МБ.
Сборка `mips_24kc` протестирована на двух реальных роутерах ath79 (QCA9558 и QCA956X); остальные архитектуры проверялись
в QEMU или на другом оборудовании. Для более старых версий OpenWrt и других архитектур можно использовать статические
бинарники из релиза. Подробности: [Package repositories](docs/repositories.md).

### Бинарные файлы (Linux, Windows, macOS)

На странице [релизов](https://github.com/sctg-development/sctgdesk-server/releases) также доступны zip-архивы с `hbbs`,
`hbbr` и `rustdesk-utils` для Windows (amd64, arm64) и macOS (Intel, Apple Silicon) вместе с файлами контрольных сумм
`SHA256SUMS-*`. Распакуйте архив и запустите программы из каталога, в котором должны храниться данные (см.
[Первый запуск](#первый-запуск)).

В **Windows** их можно установить через `winget install SCTG.SCTGDeskServer --scope machine` и запускать как системные
службы (`hbbs.exe --windows-service`, создаются через `sc.exe`): см. [On Windows](docs/windows.md).

Исполняемые файлы для Windows бесплатно подписываются цифровой подписью через [SignPath.io](https://signpath.io)
сертификатом [SignPath Foundation](https://signpath.org). См. раздел [Подпись кода](#подпись-кода).

### Docker

Образы публикуются на [Docker Hub](https://hub.docker.com/r/sctg/sctgdesk-server/) под именем `sctg/sctgdesk-server`.
Сохраните файл ниже как `docker-compose.yml`, заменив `sctgdesk.example.com` на адрес вашего сервера:

```yaml
networks:
  sctgdesk-net:
    external: false

services:
  hbbs:
    container_name: hbbs
    ports:
      - 21114:21114
      - 21115:21115
      - 21116:21116
      - 21116:21116/udp
      - 21118:21118
    image: sctg/sctgdesk-server:latest
    command: hbbs -r sctgdesk.example.com:21117
    volumes:
      - ./data:/usr/local/share/sctgdesk
    networks:
      - sctgdesk-net
    depends_on:
      - hbbr
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    ports:
      - 21117:21117
      - 21119:21119
    image: sctg/sctgdesk-server:latest
    command: hbbr
    volumes:
      - ./data:/usr/local/share/sctgdesk
    networks:
      - sctgdesk-net
    restart: unless-stopped
```

```bash
mkdir -p data && docker compose up -d
```

При использовании SELinux добавьте суффикс `:z` к монтируемому тому или передайте `--security-opt label=disable`. Без
`--net=host` прямые P2P-подключения не работают (весь трафик идёт через relay-сервер). В каталоге `deploy/helm` есть
Helm-чарт (требует рефакторинга), а в `kubernetes/` — пример манифеста.

### Порты

| Порт | Протокол | Сервис | Назначение |
|---|---|---|---|
| 21114 | TCP | `hbbs` | REST API, веб-консоль, документация API (`--api-port`) |
| 21115 | TCP | `hbbs` | Определение типа NAT |
| 21116 | TCP + **UDP** | `hbbs` | ID / rendezvous |
| 21117 | TCP | `hbbr` | Relay (ретрансляция) |
| 21118 | TCP | `hbbs` | WebSocket (веб-клиент) |
| 21119 | TCP | `hbbr` | WebSocket (веб-клиент) |

Откройте эти порты в брандмауэре. При публикации в интернете порты API и WebSocket следует разместить за обратным прокси
с TLS — см. [руководство по развёртыванию](docs/deployment.md).

## Первый запуск

`hbbs` и `hbbr` хранят свои данные (пару ключей, базу данных SQLite) в **текущем рабочем каталоге**.

```bash
mkdir -p /var/lib/sctgdesk && cd /var/lib/sctgdesk
hbbr &
hbbs -r relay.example.com &
```

При первом запуске `hbbs` создаёт файлы `id_ed25519` (закрытый ключ) и `id_ed25519.pub` (**открытый ключ**, который
нужно передать клиентам). Чтобы сгенерировать или проверить пару ключей вручную:

```bash
rustdesk-utils genkeypair
rustdesk-utils validatekeypair <public key> <secret key>
```

Чтобы отклонять клиентов без ключа, запускайте оба сервера с параметром `-k <ключ>` (или переменной `KEY=<ключ>`).
Проверить, что сервер отвечает на всех портах, можно командой `rustdesk-utils doctor <сервер>`.

**Администратор по умолчанию.** Веб-консоль доступна по адресу `http://<сервер>:21114/`, документация API — по адресу
`http://<сервер>:21114/api/doc/`. В новой базе данных создаётся пользователь `admin` с общеизвестным паролем
`Hello,world!`: **обязательно смените его при первом входе**.

## Настройка

`hbbs` и `hbbr` принимают настройки через аргументы командной строки (`hbbs --help`), переменные окружения или файл
`.env`.

| Переменная | Бинарник | Описание |
| --- | --- | --- |
| ALWAYS_USE_RELAY | hbbs | при значении **"Y"** запрещает прямые P2P-подключения |
| DB_URL | hbbs | путь к базе данных SQLite (по умолчанию `./db_v2.sqlite3`) |
| LOGGED_IN_ONLY | hbbs | при значении **"Y"** управлять устройствами могут только вошедшие пользователи (аналог `--logged-in-only`) |
| ONLINE_LOGGED_IN_ONLY | hbbs | при значении **"Y"** сведения о том, какие устройства в сети, отправляются только адресам авторизованных пользователей (аналог `--online-logged-in-only`); по умолчанию выключено, см. [руководство по развёртыванию](docs/deployment.md#only-logged-in-users-see-who-is-online) |
| ALLOW_REMOTE_BACKUP | hbbs | при значении **"Y"** администратор может скачать резервную копию (БД, пара ключей, конфигурация) через `GET /api/backup` или из веб-консоли (аналог `--allow-remote-backup`); по умолчанию выключено, см. [руководство по развёртыванию](docs/deployment.md#download-a-backup) |
| RELAY_APPROVAL | hbbs, hbbr | при значении **"Y"** на обоих сервисах `hbbr` ретранслирует только те сессии, которые перенаправил `hbbs` (аналог `--relay-approval`); по умолчанию выключено, см. [руководство по развёртыванию](docs/deployment.md#relay-only-the-sessions-of-hbbs) |
| REQUIRE_KX_V1 | hbbs | при значении **"Y"** отклоняет клиентов, использующих устаревший (версии 0) обмен ключами по TCP (аналог `--require-kx-v1`) |
| DOWNGRADE_START_CHECK | hbbr | задержка (в секундах) перед проверкой снижения скорости |
| DOWNGRADE_THRESHOLD | hbbr | порог срабатывания проверки снижения скорости (бит/мс) |
| KEY | hbbs/hbbr | если задано — требует указанный ключ; если задано **"_"** — требует наличие любого ключа |
| LIMIT_SPEED | hbbr | ограничение скорости (в Мбит/с) |
| OAUTH2_CONFIG_FILE | hbbs | путь к файлу провайдеров OAuth2 / OpenID Connect (`oauth2.toml`) |
| OAUTH2_CREATE_USER | hbbs | при значении **"1"** автоматически создаёт пользователя при первом входе через провайдера |
| PORT | hbbs/hbbr | порт прослушивания (21116 для `hbbs`, 21117 для `hbbr`) |
| HEALTH_PORT | hbbr | если задано, `hbbr` отвечает на HTTP-запросы `GET /livez` и `GET /readyz` на этом порту; по умолчанию выключено |
| RELAY | hbbs | IP-адреса или DNS-имена серверов с запущенным `hbbr` (через запятую) |
| LOG_FORMAT | hbbs, hbbr | **"json"**: по одному JSON-объекту на строку лога (`time`, `level`, `target`, `file`, `line`, `msg`); по умолчанию — текст |
| RUST_LOG | все | уровень логирования (`error`\|`warn`\|`info`\|`debug`\|`trace`) |
| ROCKET_SECRET_KEY | hbbs | ключ для подписи cookie API-сервера (base64, 64 байта). По умолчанию генерируется при первом запуске в `secret_key.txt` рядом с БД |
| TRUSTED_PROXIES | hbbs, hbbr | адреса или подсети (через запятую) обратных прокси, чьим заголовкам `X-Real-IP` и `X-Forwarded-For` доверять на портах WebSocket; по умолчанию не заданы, см. [руководство по развёртыванию](docs/deployment.md#the-address-of-the-clients-behind-a-proxy) |
| S3CONFIG_FILE | hbbs | путь к файлу конфигурации обновлений ПО (`s3config.toml`) |
| SINGLE_BANDWIDTH | hbbr | максимальная пропускная способность одного подключения (в Мбит/с) |
| TOTAL_BANDWIDTH | hbbr | максимальная суммарная пропускная способность (в Мбит/с) |

### Управление только для авторизованных пользователей

Флаг `--logged-in-only` (или `LOGGED_IN_ONLY=Y`) заставляет `hbbs` перед соединением двух узлов проверять через
API-сервер, активна ли сессия клиента. Зарегистрировать устройство по-прежнему может любой, но управлять другим
устройством без входа в аккаунт не получится. Неавторизованный клиент увидит сообщение «The connection is not allowed.
You have not logged in.», а клиент с истёкшей сессией — «Your session expired.»

### Вход через GitHub, Dex или другой OAuth2-провайдер

Скопируйте `oauth2.toml` и укажите нужных провайдеров (у каждого провайдера нужно зарегистрировать приложение, указав
ваш API-сервер в качестве callback-адреса). Поддерживаются типы `Github`, `Dex` и универсальный `Oauth2` (любой
стандартный провайдер OAuth2 / OpenID Connect с указанием его URL). Веб-консоль умеет проверять конфигурацию напрямую
через провайдера перед сохранением. Затем задайте `OAUTH2_CONFIG_FILE=oauth2.toml` и при необходимости
`OAUTH2_CREATE_USER=1` для создания пользователя при первом входе. Подробнее — в
[руководстве по развёртыванию](docs/deployment.md#login-with-openid-connect-and-oauth2).

> **Критическое изменение после 1.1.16-sctg.14:** аккаунты провайдеров теперь привязываются к учётным записям консоли по
> подтверждённому адресу электронной почты, а не по имени.
> [Проверьте учётные записи перед обновлением](docs/deployment.md#upgrading-from-1116-sctg14-or-earlier-breaking-change).

### Обновления клиента

Клиенты могут проверять наличие новых версий на вашем API-сервере вместо GitHub: он отвечает на
`POST /api/software/version/latest` (проверка актуальных клиентов RustDesk) и `GET /api/software/releases/latest`.
Номер последней версии и ссылки для загрузки берутся из `s3config.toml` (S3-совместимое хранилище) — см.
[документацию REST API](docs/api.md#software-update-endpoints).

## Клиенты

* **Официальные клиенты RustDesk** работают с этим сервером: достаточно указать адрес сервера и открытый ключ.
* **Клиент SCTGDesk** — это upstream RustDesk с нашим overlay-слоем (название, иконки, серверы и ключ по умолчанию). Вы
  собираете его под собственные серверы — см. [пользовательские сборки](docs/custom-builds.md#the-client).
  **Веб-клиент** собирается из того же overlay.

## Поддержать SCTGDesk

SCTGDesk является и останется бесплатным проектом. При этом его поддерживает совсем небольшая команда в свободное время,
и за очередным `docker pull` легко забыть, что за проектом стоят живые люди.

**Из чего на самом деле состоит работа.** Отслеживание каждого релиза upstream RustDesk и поддержание совместимости с
официальными клиентами; реализация зашифрованного обмена ключами по TCP/WebSocket и веб-клиента, которых нет в upstream;
сборка, подпись и тестирование пакетов под пять платформ (включая MIPS-роутеры на реальном железе); публикация
репозиториев apt, dnf и apk; ответы на issues и исправление уязвимостей.

**Если SCTGDesk экономит вам время или обеспечивает работу вашего бизнеса, пожалуйста, подумайте о поддержке проекта:**

* **Компании и команды**: если вы используете SCTGDesk для сотрудников, клиентов или в своих продуктах, спонсорство —
  самый прямой способ гарантировать, что проект будет активно поддерживаться и через два года. Оно также позволяет нам
  приоритизировать нужные вам функции и исправления.
* **Частные пользователи и домашние лаборатории**: даже небольшая ежемесячная сумма показывает, что работу стоит
  продолжать.

<!-- Adjust to match the tiers configured on https://github.com/sponsors/sctg-development -->

| | Что вы получаете |
|---|---|
| **Любая сумма** | Наша благодарность и ваше имя (по желанию) в [SPONSORS.md](SPONSORS.md) |
| **Supporter** | Ваше имя или логотип в этом README |
| **Business** | Логотип и ссылка в этом README и на сайте документации, а также приоритетное внимание к вашим задачам |

**[Стать спонсором на GitHub](https://github.com/sponsors/sctg-development)**

**Нет возможности поддержать финансово? Вы всё равно можете помочь:**

* Поставьте звезду репозиторию — так о проекте узнают другие люди.
* Расскажите, как вы его используете, в [Discussions](https://github.com/sctg-development/sctgdesk-server/discussions)
  или в [ADOPTERS.md](ADOPTERS.md) (указывать название компании необязательно).
* Сообщайте об ошибках с приложением логов, тестируйте предварительные релизы, улучшайте документацию или переводы.
* Соберите пакет SCTGDesk для дистрибутива, который мы пока не поддерживаем.

### Спонсоры

<!-- Add sponsors here, with their agreement. -->

Спасибо всем, кто поддерживает проект, и в особенности
[@KardelSniper](https://github.com/KardelSniper) — нашему первому спонсору.

## Сборка из исходного кода

Вам понадобятся инструментарий Rust и, для сборки веб-консоли, Node.js 20.

```bash
git clone --recurse-submodules https://github.com/sctg-development/sctgdesk-server
cd sctgdesk-server
export DATABASE_URL=sqlite://$(pwd)/db_v2.sqlite3     # макросы sqlx проверяют SQL-запросы на этапе компиляции
cargo build --release --locked                         # hbbs, hbbr, rustdesk-utils появятся в target/release
```

Задайте `SCTGDESK_SKIP_WEB_BUILD=1`, чтобы собрать сервер без Node.js (веб-консоль в этом случае будет заменена
заглушкой). В [руководстве разработчика](https://sctg-development.github.io/sctgdesk-server/) описаны сборка,
тестирование, кастомные сборки сервера и клиента, упаковка, релизы и синхронизация с upstream.

## Скриншоты

### Веб-консоль

<img width="1085" alt="login" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/fe72a374-8a98-4606-8632-3d919f9317c9">

<img width="1285" alt="dashboard" src="https://github.com/sctg-development/sctgdesk-api-server/assets/165936401/0bb148d6-8723-491f-88c5-b98331d64f61">

<img width="1085" alt="devices" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/6ae55861-f65c-4950-a068-f22eef3ad81a">

<img width="1084" alt="users" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/8d225841-43f5-44f4-8d41-5b6ca3324096">

<img width="1087" alt="groups" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/d84ce3d3-1d19-4765-883f-001f313a4a1e">

<img width="1089" alt="address books" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/db13010b-077a-4e14-943b-9d8de3266f82">

<img width="730" alt="rules" src="https://github.com/sctg-development/sctgdesk-api-server/assets/165936401/3a990deb-d8bb-4725-a47d-435ec3667fee">

<img width="621" alt="add rules" src="https://github.com/sctg-development/sctgdesk-api-server/assets/165936401/355f3903-2b54-4b08-abd0-e33c84a260ed">

<img width="2880" height="3120" alt="image" src="https://github.com/user-attachments/assets/664c8872-f007-467d-ae23-149f7e566091" />


### Документация API

<img width="1502" alt="apidoc" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/88fe7910-fe62-43e5-a16c-70dc1201e040">

### В клиенте

<img width="913" alt="client 1" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/1b253577-dce2-4163-9a49-ba4b3da37812">

<img width="923" alt="client 2" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/c49b3aba-b13f-4b15-a69c-d492a90e774a">

<img width="927" alt="client 3" src="https://github.com/sctg-development/sctgdesk-server/assets/165936401/f447f5fa-bc77-4bc6-858a-c6cadf9b7f6c">

## Безопасность

* Встроенный API-сервер не защищён от злоупотреблений: разместите перед ним и перед портами WebSocket обратный прокси с
  TLS (HAProxy, NGINX, Caddy и т. п.). Пример конфигурации HAProxy приведён в
  [руководстве по развёртыванию](docs/deployment.md#tls-reverse-proxy).
* Смените пароль администратора по умолчанию, держите `id_ed25519` в секрете и делайте его резервные копии: смена ключа
  приведёт к тому, что все клиенты перестанут доверять вашему серверу.
* Сообщайте об уязвимостях в порядке, описанном в [SECURITY.md](SECURITY.md).

## Подпись кода

Бесплатную подпись кода для исполняемых файлов Windows в релизах предоставляет [SignPath.io](https://signpath.io) с
сертификатом [SignPath Foundation](https://signpath.org). Благодарим SignPath за поддержку open-source проектов:
подписанная программа отображает издателя и позволяет Windows (SmartScreen) и антивирусам убедиться, что файл не был
изменён после сборки.

* Файлы собираются из исходного кода этого репозитория с помощью GitHub Actions (`.github/workflows/`), а затем в том же
  запуске отправляются в SignPath: SignPath проверяет, что сборка выполнена именно из этого репозитория.
* Программы для macOS подписаны и нотаризованы с помощью Apple Developer ID мейнтейнеров.
* Перед запуском скачанного бинарного файла проверяйте контрольные суммы SHA-256, публикуемые с каждым релизом.

## Лицензия и исходный код

SCTGDesk распространяется под лицензией [GNU Affero General Public License v3](LICENSE). Исходный код каждого релиза
находится в этом репозитории под соответствующим тегом. Если вы модифицируете это ПО и предоставляете другим
пользователям доступ к нему по сети, раздел 13 лицензии обязывает вас предоставить им соответствующий исходный код вашей
изменённой версии.

## Участие в разработке

[Руководство разработчика](https://sctg-development.github.io/sctgdesk-server/) · [CONTRIBUTING.md](CONTRIBUTING.md) ·
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) · [SECURITY.md](SECURITY.md). По общим вопросам самостоятельного развёртывания
также актуальна [документация RustDesk](https://rustdesk.com/docs/en/self-host/).

Если вам нравится наша работа, поставьте репозиторию звезду или
[поддержите проект](https://github.com/sponsors/sctg-development).
