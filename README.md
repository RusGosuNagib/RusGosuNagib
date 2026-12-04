<p align="right"><sub><b>RU</b> · <a href="README.en.md">EN</a></sub></p>

<div align="center">

<img src="assets/banner-cyber.svg" alt="Роман Воробьев — фулстек-разработчик, 10+ лет в веб-разработке" width="100%">

![Опыт](https://img.shields.io/badge/experience-10%2B%20years-2ea043?style=flat-square)
![Фокус](https://img.shields.io/badge/focus-full--stack-8957e5?style=flat-square)
![Статус](https://img.shields.io/badge/status-open%20to%20projects-0a66c2?style=flat-square)

[![Сайт](https://img.shields.io/badge/сайт-резюме-ffb42e?style=flat-square&logo=googlechrome&logoColor=black)](https://rusgosunagib.github.io/)
[![Email](https://img.shields.io/badge/email-gtWorobei%40yandex.ru-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gtWorobei@yandex.ru)
[![Habr Career](https://img.shields.io/badge/Habr%20Career-резюме-2d9cdb?style=flat-square)](https://career.habr.com/roman-vorobiev)
[![GitHub](https://img.shields.io/badge/GitHub-RusGosuNagib-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/RusGosuNagib)

</div>

---

## Обо мне

Привет! Меня зовут Роман. Больше 10 лет проектирую и разрабатываю веб-приложения — от серверной части и баз данных до интерфейсов, которыми пользуются каждый день.

Сейчас работаю в **ООО «ПАУЭРБИ»** над **PowBee CRM** — облачной CRM/BI-экосистемой для фармкомпаний. Участвую в разработке платформы: бизнес-логика, интеграции и интерфейсы.

До этого разрабатывал клиентскую часть **Siemens XHQ** — промышленной BI-платформы для предприятий, участвовал в создании платформы для криптотрейдинга, криптобиржи, CPA-сетей и мобильного приложения для аналитики портфелей.

Люблю сложные предметные области, высоконагруженные системы и код, который через год не хочется переписывать.

## Агентская разработка

В последнее время много работаю с AI-агентами как с исполнителями, а не просто инструментом автодополнения:

- проектирую роли, права и границы для субагентов — кто пишет код, кто делает ревью, кто отвечает за документацию;
- пишу `AGENTS.md` и runbook'и, чтобы агенты работали по правилам проекта, а не импровизировали;
- оркестрирую параллельные задачи в **Orca**: изолированные worktree, отдельные ветки, PR и проверка результата;
- собираю спеки и критерии приёмки, чтобы результат можно было проверить, а не принимать на веру.

### model-depot

Сейчас в активной разработке — **[model-depot](https://github.com/RusGosuNagib/model-depot)**: самохостинговое депо моделей на одной машине для локального запуска LLM и агентских сценариев. Один OpenAI-совместимый эндпоинт для OpenCode и любых других клиентов.

Идея — чтобы локальные модели были доступны агенту так же просто, как облачный API, но без ручной сборки конфигов и лишнего расхода памяти:

- запускает нужную модель по запросу и держит загруженной только одну;
- выгружает простаивающие модели по TTL и освобождает память;
- сам находит новые GGUF-модели в каталоге — без ручного списка;
- подбирает GPU/CPU по фактическим VRAM/RAM и метаданным модели;
- отдаёт метрики и дашборд: Prometheus, Grafana, Loki, Alloy;
- разворачивается на Windows 11 + NVIDIA, Linux + NVIDIA/AMD; macOS Apple Silicon — экспериментально.

<details>
<summary><b>Посмотреть интерфейс model-depot</b></summary>

<p><img src="assets/model-depot/models.jpg" alt="model-depot: список моделей и статусы" width="100%"></p>
<p><sub>Список моделей: статусы, квантование и переключение.</sub></p>

<p><img src="assets/model-depot/performance.jpg" alt="model-depot: производительность GPU и CPU" width="100%"></p>
<p><sub>Производительность: GPU, CPU, память и сеть.</sub></p>

<p><img src="assets/model-depot/grafana.jpg" alt="model-depot: дашборд Grafana" width="100%"></p>
<p><sub>Grafana: загрузка моделей, токены и задержки.</sub></p>

</details>

Репозиторий пока закрыт.

## Технологии

**Frontend**  
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Vue](https://img.shields.io/badge/Vue.js-4fc08d?style=flat-square&logo=vuedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61dafb?style=flat-square&logo=react&logoColor=black)
![Angular](https://img.shields.io/badge/Angular-dd0031?style=flat-square&logo=angular&logoColor=white)
![Svelte](https://img.shields.io/badge/Svelte-ff3e00?style=flat-square&logo=svelte&logoColor=white)

**Backend**  
![PHP](https://img.shields.io/badge/PHP-777bb4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-ff2d20?style=flat-square&logo=laravel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5fa04e?style=flat-square&logo=nodedotjs&logoColor=white)
![Yii](https://img.shields.io/badge/Yii-024588?style=flat-square&logo=yii&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512bd4?style=flat-square&logo=csharp&logoColor=white)

**Мобильная разработка и интеграции**  
![React Native](https://img.shields.io/badge/React%20Native-61dafb?style=flat-square&logo=react&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599c?style=flat-square&logo=cplusplus&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram%20Bot%20API-26a5e4?style=flat-square&logo=telegram&logoColor=white)
![MetaTrader 5](https://img.shields.io/badge/MetaTrader%205-1f2937?style=flat-square)

**Базы данных и инструменты**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-fcc624?style=flat-square&logo=linux&logoColor=black)

## Избранные проекты

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://powbee.ru/">
    <img src="assets/projects/powbee.png" alt="PowBee CRM" width="100%">
  </a>
  <h3>PowBee CRM</h3>
  <p>Единая облачная экосистема для фармкомпаний: CRM, BI- и ad hoc аналитика, омниканальный маркетинг, CLM-презентации, мероприятия, удалённые визиты, сбор согласий и управление территорией. Модули настраиваются под процессы компании.</p>
  <p><code>PHP</code> <code>Laravel</code> <code>Vue</code></p>
</td>
<td width="50%" valign="top">
  <a href="https://www.siemens.com/en-us/products/xhq/">
    <img src="assets/projects/xhq.png" alt="Siemens XHQ" width="100%">
  </a>
  <h3>Siemens XHQ</h3>
  <p>Клиентская часть промышленной BI-платформы Siemens: real-time визуализация, drill-down до уровня датчиков, сменные отчёты и batch-аналитика.</p>
  <p><code>Frontend</code> <code>BI</code> <code>Real-time</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/RusGosuNagib/ssh-tunnel">
    <img src="assets/projects/ssh-tunnel.png" alt="SSH Tunnel" width="100%">
  </a>
  <h3>SSH Tunnel</h3>
  <p>Нативное macOS-приложение для управления SSH-туннелями: живёт в menu bar, несколько конфигураций, подключение в один клик.</p>
  <p><code>Swift</code> <code>AppKit</code> <code>Keychain</code></p>
</td>
<td width="50%" valign="top">
  <img src="assets/projects/crypto-platform.png" alt="Платформа для криптотрейдинга" width="100%">
  <h3>Платформа для криптотрейдинга</h3>
  <p>Личный кабинет, синхронизация портфелей с 40+ биржами, социальный трейдинг, новостная лента и аналитика.</p>
  <p><code>Yii2</code> <code>Node.js</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="assets/projects/mt5-gateway.png" alt="Крипто-шлюз для MetaTrader 5" width="100%">
  <h3>Крипто-шлюз для MetaTrader 5</h3>
  <p>Торговля криптовалютами через MT5: Binance, Kraken, KuCoin по API, поддержка MQL-роботов и копи-трейдинга.</p>
  <p><code>C++</code> <code>MT5 Gateway API</code></p>
</td>
<td width="50%" valign="top">
  <a href="https://www.edanakolesah.com/enk-8">
    <img src="assets/projects/foodtruck-configurator.png" alt="Онлайн-конфигуратор фудтраков" width="100%">
  </a>
  <h3>Конфигуратор фудтраков</h3>
  <p>Full-stack онлайн-конфигуратор фудтраков: выбор комплектации, расчёт стоимости и сборка заказа.</p>
  <p><code>Svelte</code> <code>AdonisJS</code></p>
</td>
</tr>
</table>

> Часть проектов — коммерческие, поэтому исходный код закрыт. Ссылки ведут на публичные страницы продуктов.

## Опыт работы

| Период | Компания | Роль и проект |
| :--- | :--- | :--- |
| 2024 — сейчас | **ПАУЭРБИ** | Full-stack · PowBee CRM — CRM/BI-экосистема для фармкомпаний |
| 2023 · контракт | **Paciolan** | Frontend · билетные и аналитические решения для спортивной индустрии (США) |
| 2020 — 2024 | **Северотек** | Frontend · Siemens XHQ — промышленная BI-платформа |
| 2016 — 2020 | **RedFlag** | Full-stack · криптотрейдинг, криптобиржа, CPA-сети, мобильные приложения |
| 2015 — 2016 | **Фриланс** | Сайты и лендинги на WordPress, OpenCart, 1С-Битрикс |

## На GitHub

Большая часть коммерческого кода закрыта, поэтому здесь — инструменты и эксперименты, которые я делаю для себя.

## Связаться

Открыт к интересным проектам и предложениям о сотрудничестве.

Резюме и портфолио — на [rusgosunagib.github.io](https://rusgosunagib.github.io/).

[![Email](https://img.shields.io/badge/email-gtWorobei%40yandex.ru-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gtWorobei@yandex.ru)
[![Habr Career](https://img.shields.io/badge/Habr%20Career-резюме-2d9cdb?style=flat-square)](https://career.habr.com/roman-vorobiev)
[![GitHub](https://img.shields.io/badge/GitHub-RusGosuNagib-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/RusGosuNagib)
