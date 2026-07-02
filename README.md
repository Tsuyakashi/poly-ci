# Автоматизированная система интеграции и развертывания веб-приложения (Flask)

Данный репозиторий содержит лабораторный проект (Контрольная работа) по дисциплине, моделирующий полный цикл CI/CD в соответствии с методологией DevOps.

## [Актуальное состояние проекта (обновление)](#update)

## Стек технологий и исходные данные
* **Вариант:** №6
* **Платформа VCS:** GitLab
* **Язык приложения:** Python (Flask)
* **Стратегия ветвления:** GitHub Flow
* **Инфраструктура:** IaC (Vagrant + Libvirt / KVM)
* **Целевая ОС виртуалки:** Ubuntu 24.04 LTS

---

## Архитектура стенда (Infrastructure as Code)

Развертывание тестовой среды полностью автоматизировано с помощью Vagrantfile мульти-нодовой конфигурации. Инфраструктура разделена на два изолированных узла, связанных приватной сетью (192.168.56.0/24):

1. **runner-builder (IP: 192.168.56.10)** Выделенный агент сборки. На борту развернут демон gitlab-runner и docker-engine. Сборка контейнеров изолирована и происходит по схеме проброса докер-сокета (/var/run/docker.sock) внутрь контейнера-сборщика.
2. **production-node (IP: 192.168.56.11)** Целевой сервер приложений (Продакшн). Содержит запущенное веб-приложение на порту 80 и легковесный агент Watchtower HTTP API, ожидающий хуков на обновление образов без прямого SSH-доступа со стороны CI/CD.

---

## Реализованный CI/CD Пайплайн (.gitlab-ci.yml)

Жизненный цикл изменений описывается двумя стадиями согласно стратегии бранчинга GitHub Flow:

### 1. Стадия build (Сборка и доставка)
* Срабатывает при любых пушах в репозиторий и при создании Merge Request.
* Использует изолированное окружение на базе образа docker:26.1.4.
* Выполняет авторизацию во встроенном GitLab Container Registry.
* Собирает обновленный Docker-образ Flask-приложения из директории ./python/ и пушит его в приватный реестр с тегом :latest.

### 2. Стадия deploy (Непрерывное развертывание)
* Запускается автоматически только при слиянии изменений в ветку main.
* Использует микроконтейнер curlimages/curl:latest.
* Отправляет авторизованный POST-запрос на вебхук агента автоматического обновления:  
  POST http://192.168.56.11:8080/v1/update
* Watchtower на продакшн-ноде перехватывает запрос, скачивает свежий образ из GitLab Registry, бесшовно гасит старый контейнер bsuir-app и запускает обновленную версию.

---

## Реализованная фича (Новый функционал)

В рамках GitHub Flow в ветке feature/cpu-metrics базовое демонстрационное приложение было доработано. Добавлен динамический DevOps-интерфейс, выводящий:
1. Текущий серверный таймстамп выполнения запроса контейнером (datetime).
2. Актуальную системную метрику загрузки процессора за последнюю минуту (System Load 1 min), считываемую напрямую из системного интерфейса ядра Linux /proc/loadavg.

---

## Инструкция по развертыванию и запуску локально

### Шаг 1: Подготовка окружения
Создайте локальный файл переменных окружения .env в корне проекта на хосте:
```
GITLAB_TOKEN=your_gitlab_runner_registration_token
WATCHTOWER_TOKEN=secure_secret_token_for_webhooks
REGISTRY_USER=your_gitlab_username
REGISTRY_PASSWORD=your_gitlab_personal_access_token
BASE_REGISTRY=registry.gitlab.com/your_username/your_repo
```

### Шаг 2: Поднятие инфраструктуры
Запустите создание и конфигурацию виртуальных машин через Vagrant:
```
vagrant up --provider=libvirt
```
Скрипты provision-секции автоматически установят Docker, скачают и зарегистрируют GitLab-runner на хосте сборщика, настроят права доступа и поднимут Watchtower на прод-сервере.

### Шаг 3: Проверка работы
* Проверить статус раннера в интерфейсе GitLab (Settings -> CI/CD -> Runners).
* Веб-интерфейс развернутого приложения доступен по адресу: http://192.168.56.11:80.

## UML-диаграммы и структурные схемы для пояснительной записки

### 1. UML Диаграмма развертывания (Deployment Diagram)

```mermaid
flowchart TB
    subgraph host["Host Machine (ASUS/G750JX)"]
        subgraph hv["Hypervisor (Libvirt / KVM)"]
            subgraph runner_node["runner-builder VM<br/>IP: 192.168.56.10"]
                runner_svc["gitlab-runner<br/>(Daemon)"]
                docker_build["docker-engine<br/>(Docker Daemon)"]
                socket_runner[("UNIX Socket<br/>/var/run/docker.sock")]
                runner_svc -.uses.-> socket_runner
                docker_build -.listens.-> socket_runner
            end

            subgraph prod_node["production-node VM<br/>IP: 192.168.56.11"]
                docker_prod["docker-engine<br/>(Docker Daemon)"]
                subgraph bridge["Docker Bridge Network"]
                    container_app["bsuir-app<br/>(Flask Container)"]
                    container_wt["watchtower<br/>(Updater Container)"]
                end
                docker_prod --> container_app
                docker_prod --> container_wt
            end
        end
    end

    subgraph cloud["GitLab Cloud"]
        registry[("GitLab Container<br/>Registry")]
        gitlab_engine["GitLab CI/CD<br/>Engine"]
    end

    runner_svc -->|"Long Polling (HTTPS)"| gitlab_engine
    docker_build -->|"docker push"| registry
    container_wt -->|"docker pull"| registry
    runner_svc -->|"HTTP POST /v1/update (8080)"| container_wt
```

### 2. UML Диаграмма взаимодействия (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor dev as Разработчик
    participant gitlab as GitLab Репозиторий
    participant runner as runner-builder<br/>(192.168.56.10)
    participant registry as GitLab Registry
    participant prod as production-node<br/>(192.168.56.11)

    Note over dev,prod: Этап разработки и сборки (Ветка feature)
    dev->>gitlab: git push (feature/cpu-metrics)
    gitlab->>runner: Триггер джобы build_job (модель Pull)
    activate runner
    runner->>runner: docker build -t bsuir-app:latest ./python/
    runner->>registry: docker login & docker push
    deactivate runner

    Note over dev,prod: Этап деплоя (Слияние в ветку main)
    dev->>gitlab: Создание & Апрув Merge Request в main
    gitlab->>runner: Триггер джобы deploy_job
    activate runner
    runner->>prod: curl -X POST http://192.168.56.11:8080/v1/update
    activate prod
    Note over prod: Агент Watchtower принимает вебхук
    prod-->>runner: HTTP 200 OK
    deactivate runner

    prod->>registry: docker pull bsuir-app:latest
    prod->>prod: Перезапуск контейнера bsuir-app (Порт 80)
    deactivate prod
```

### 3. Структурная схема сетевых потоков данных

```mermaid
flowchart LR
    subgraph ext["Внешняя сеть (Интернет)"]
        gl_core["GitLab.com Core Engine"]
        gl_reg[("registry.gitlab.com")]
    end

    subgraph local["Локальный контур виртуализации (192.168.56.0/24)"]
        subgraph runner_box["Node: runner-builder (192.168.56.10)"]
            build_agent["gitlab-runner agent"]
            build_cli["docker build client"]
        end
        subgraph prod_box["Node: production-node (192.168.56.11)"]
            wt_agent["watchtower container"]
            flask_app["bsuir-app web container"]
        end
    end

    build_agent -->|"HTTPS 443<br/>Опрос задач / Long Polling"| gl_core
    build_cli -->|"HTTPS 443<br/>Доставка образа"| gl_reg
    build_agent -->|"HTTP 8080<br/>Вебхук /v1/update"| wt_agent
    wt_agent -->|"HTTPS 443<br/>Скачивание образа"| gl_reg
    wt_agent -->|"Docker API<br/>Перезапуск контейнера"| flask_app
```

---

<a id="update"></a>

## Актуальное состояние проекта (обновление)

> Раздел ниже описывает проект **в текущем виде**, как он есть в репозитории сейчас. Первоначальное описание выше отражало учебное задание по варианту №6 (GitLab + Flask), однако по ходу работы стенд разросся: добавились второй и третий сервисы, ещё три CI-системы и отдельный узел мониторинга. Секция сохранена как есть до сдачи предмета, актуальная информация — далее.

### Что это теперь такое

Учебный стенд, моделирующий CI/CD сразу для **четырёх независимых CI-систем** (GitLab CI, GitHub Actions, Bitbucket Pipelines, Jenkins), которые параллельно собирают и деплоят **три микросервиса на разных языках** (Python/Flask, Go, Node.js/Express) в общую продакшн-инфраструктуру, плюс отдельный стек мониторинга/логирования на базе ELK.

### Инфраструктура (Vagrant, 3 узла)

Вместо двух узлов из первоначального плана стенд поднимает три виртуальные машины на Ubuntu 24.04 (`bento/ubuntu-24.04`), через libvirt (Linux-хост) или VirtualBox (Windows-хост):

| Узел | IP | Ресурсы | Назначение |
|---|---|---|---|
| `runner-node` | 192.168.56.10 | 2 vCPU / 2 GB | Единая сборочная машина: раннеры всех 4 CI-систем + локальный Docker Registry |
| `production-node` | 192.168.56.11 | 1 vCPU / 1 GB | Прод: nginx + 3 приложения + Watchtower + Filebeat |
| `monitoring-node` | 192.168.56.12 | 2 vCPU / 2 GB | ELK-стек (Elasticsearch, Logstash, Kibana) |

Секреты подтягиваются в Vagrant из `.env` (см. `.env.example`) и пробрасываются в provision-скрипты через `s.env`.

### runner-node: одна машина — четыре CI-системы

`scripts/runner.sh` разворачивает на одном раннере сразу всё необходимое для четырёх параллельных пайплайнов из задания:

- **GitLab Runner** — регистрируется non-interactive на `gitlab.com` с executor `docker`, использует `docker:24.0.9` и проброс `/var/run/docker.sock`.
- **GitHub Actions self-hosted runner** — токен регистрации получается через GitHub API (`GITHUB_PAT` + `GITHUB_REPO`), раннер ставится как systemd-сервис (`svc.sh install/start`).
- **Bitbucket Pipelines runner** — поднимается как Docker-контейнер (`bitbucket-pipelines-runner`) с параметрами workspace/repository/runner UUID и OAuth-креденшлами.
- **Jenkins** — устанавливается как systemd-сервис (голый `jenkins.war`, без Docker), полностью настраивается без ручного мастера через:
  - `init.groovy.d` — создание админа с CSRF-защитой отключённой на старте;
  - Script Console (`/scriptText`) — установка плагинов (`workflow-aggregator`, `git`, `credentials-binding`, `docker-workflow`, `github`), создание credential `watchtower-token` и pipeline-джобы `poly-ci`, читающей `Jenkinsfile` прямо из GitHub-репозитория.

Также на этом узле поднимается **собственный Docker Registry** (`registry:2`, порт 5000) с `insecure-registries` в `daemon.json` — это отдельный, четвёртый по счёту реестр в добавление к GitLab Registry / ghcr.io / Docker Hub (см. ниже), используется Jenkins-пайплайном.

### Три сервиса вместо одного

Изначальный Flask-сервис остался, но добавились ещё два — все три собираются и деплоятся полностью независимо, с детектом изменений по путям (`python/**`, `go/**`, `nodejs/**`):

| Сервис | Стек | Особенность |
|---|---|---|
| `python/` | Flask + gunicorn | Отдаёт timestamp и `System Load 1 min` из `/proc/loadavg` (исходная фича задания) |
| `go/` | Go 1.22, multi-stage build в `scratch` | Минимальный статический бинарь, structured-логирование через `slog`, `/health` |
| `nodejs/` | Express + morgan | Отдаёт случайные шутки про git на `/quote`, `/health` без логирования |

У каждого сервиса свой `Dockerfile` и собственный health-check эндпоинт.

### Четыре параллельных CI-конфига

Каждая из систем задаёт свой пайплайн, все реализуют одну и ту же логику «собери только изменённое → задеплой только изменённое», но пушат в разные реестры:

| CI | Файл | Реестр назначения | Способ детекта изменений |
|---|---|---|---|
| GitLab CI | `.gitlab-ci.yml` | GitLab Container Registry (`$CI_REGISTRY_IMAGE`) | `rules: changes:` по каждому сервису отдельным job'ом |
| GitHub Actions | `.github/workflows/ci.yml` | `ghcr.io` | `dorny/paths-filter` + матрица `strategy.matrix.service` |
| Bitbucket Pipelines | `bitbucket-pipelines.yml` | Docker Hub | `condition.changesets.includePaths` в параллельных степах |
| Jenkins | `Jenkinsfile` | Локальный Registry на `runner-node:5000` | `git diff --name-only` в scripted-пайплайне, флаги `BUILD_*` |

Все, кроме Jenkins, после сборки дёргают деплой отдельным этапом; Jenkins делает build и deploy в одном пайплайне (`parallel` стадии внутри `stages`).

### Деплой: Watchtower per-container

Общий для всех CI паттерн деплоя не изменился концептуально, но стал точечным — вместо одного вебхука на всё приложение каждый пайплайн бьёт по конкретному контейнеру:

```
POST http://<production-node>:8080/v1/update?container=<service>-app
Authorization: Bearer $WATCHTOWER_TOKEN
```

Watchtower на `production-node` слушает HTTP API (`WATCHTOWER_HTTP_API_UPDATE=true`), обновляет только указанный контейнер, а не весь стек, что и позволяет независимо катить python/go/nodejs.

### production-node: полный docker-compose стек

`docker-compose.yml` теперь описывает не «одно приложение», а полноценный стек из 6 сервисов:

- **nginx** (reverse proxy, порт 80) — маршрутизирует `/python/`, `/go/`, `/nodejs/` на соответствующие контейнеры; `/v1/update` проксируется на Watchtower, но доступ ограничен `allow 192.168.56.10; deny all;` — обновлять образы может только раннер;
- **python-app / go-app / nodejs-app** — по одному контейнеру на сервис, образы тянутся из `${BASE_REGISTRY}` (GitLab Registry);
- **watchtower** — поднимает HTTP API для точечных обновлений, авторизация по токену, автоочистка старых образов (`WATCHTOWER_CLEANUP=true`);
- **filebeat** — собирает логи всех Docker-контейнеров (`/var/lib/docker/containers`), фильтрует только сервис `nginx` (метка в `fields.service`) и отправляет в Logstash на `monitoring-node:5044`.

### monitoring-node: отдельный ELK-стек

Добавлен третий узел целиком под наблюдаемость (`docker-compose.monitoring.yml`):

- **Elasticsearch 8.11.1** — `xpack.security.enabled: true`, поднимается через `scripts/es-setup.sh`, который запускает штатный entrypoint в фоне и, дождавшись готовности кластера, программно выставляет пароль системному пользователю `kibana_system` (чтобы Kibana могла подключиться);
- **Logstash 8.11.1** — принимает Beats-события на 5044, пайплайн `service_stamped_json_logs.conf` фильтрует события только с `fields.service == nginx`, парсит nginx JSON-лог (`log_format json_combined` в `nginx.conf`), приводит `time` к `@timestamp` и пишет в индекс `logs_nginx-YYYY.MM.dd`;
- **Kibana 8.11.1** — при провижининге (`scripts/monitoring.sh`) дожидается готовности API и **автоматически импортирует** готовый дашборд из `configs/kibana/dashboards.ndjson` через `/api/saved_objects/_import` — на дашборде столбчатый график запросов по времени в разрезе URI и donut-диаграмма распределения по статус-кодам.

Таким образом логи с прод-ноды долетают до Kibana полностью автоматически при `vagrant up`, без ручной настройки индекс-паттернов и дашбордов.

### Секреты

`.env.example` расширился под все добавленные системы — помимо GitLab/Watchtower-переменных из исходного задания там теперь ещё: `GITHUB_PAT`/`GITHUB_REPO` (GitHub Actions runner), `BB_*` (Bitbucket runner), `JENKINS_ADMIN_PASSWORD`, `ELASTIC_PASSWORD`/`KIBANA_SYSTEM_PASSWORD`. Файл `.env` в `.gitignore`, в репозиторий не попадает.

### Итоговая карта портов

| Порт | Узел | Сервис |
|---|---|---|
| 80 | production-node | nginx (входная точка приложений) |
| 8080 | production-node | Watchtower HTTP API (доступ ограничен по IP) |
| 5000 | runner-node | локальный Docker Registry |
| 8080 | runner-node | Jenkins |
| 9200/9300 | monitoring-node | Elasticsearch |
| 5044/5000/9600 | monitoring-node | Logstash |
| 5601 | monitoring-node | Kibana |
| 5066 | production-node | Filebeat HTTP (healthcheck) |
