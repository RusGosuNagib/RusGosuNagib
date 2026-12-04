<p align="right"><sub><a href="README.md">RU</a> · <b>EN</b></sub></p>

<div align="center">

<img src="assets/banner-cyber-en.svg" alt="Roman Vorobiev — full-stack developer, 10+ years in web development" width="100%">

![Experience](https://img.shields.io/badge/experience-10%2B%20years-2ea043?style=flat-square)
![Focus](https://img.shields.io/badge/focus-full--stack-8957e5?style=flat-square)
![Status](https://img.shields.io/badge/status-open%20to%20projects-0a66c2?style=flat-square)

[![Website](https://img.shields.io/badge/website-resume-ffb42e?style=flat-square&logo=googlechrome&logoColor=black)](https://rusgosunagib.github.io/)
[![Email](https://img.shields.io/badge/email-gtWorobei%40yandex.ru-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gtWorobei@yandex.ru)
[![Habr Career](https://img.shields.io/badge/Habr%20Career-resume-2d9cdb?style=flat-square)](https://career.habr.com/roman-vorobiev)
[![GitHub](https://img.shields.io/badge/GitHub-RusGosuNagib-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/RusGosuNagib)

</div>

---

## About me

Hi! I'm Roman. I've been designing and building web applications for over 10 years — from the backend and databases to the interfaces people use every day.

I currently work at **PowerBee** on **PowBee CRM**, a cloud CRM/BI ecosystem for pharma companies. I work across the platform: business logic, integrations and interfaces.

Before that, I worked on the **Siemens XHQ** frontend, an industrial BI platform, and contributed to a crypto trading platform, a crypto exchange, CPA networks and a mobile portfolio analytics app.

I like complex domains, high-load systems and code you don't want to rewrite a year later.

## Agentic development

Lately I've been working with AI agents as executors, not just as autocomplete:

- designing roles, permissions and boundaries for subagents — who writes code, who reviews, who owns documentation;
- writing `AGENTS.md` and runbooks so agents follow the project's rules instead of improvising;
- orchestrating parallel tasks in **Orca**: isolated worktrees, separate branches, PRs and result verification;
- collecting specs and acceptance criteria so results can be checked rather than taken on faith.

### model-depot

Currently in active development: **[model-depot](https://github.com/RusGosuNagib/model-depot)**, a self-hosted model depot on a single machine for running LLMs locally and for agentic scenarios. One OpenAI-compatible endpoint for OpenCode and any other client.

The idea is to make local models as easy for an agent to use as a cloud API, without manual config assembly or unnecessary memory usage:

- starts the requested model on demand and keeps only one loaded;
- unloads idle models by TTL and frees memory;
- discovers new GGUF models in the directory automatically — no hand-written list;
- picks GPU/CPU based on actual VRAM/RAM and model metadata;
- exposes metrics and a dashboard: Prometheus, Grafana, Loki, Alloy;
- runs on Windows 11 + NVIDIA, Linux + NVIDIA/AMD; macOS Apple Silicon is experimental.

<details>
<summary><b>View the model-depot interface</b></summary>

<p><img src="assets/model-depot/models.jpg" alt="model-depot: model list and statuses" width="100%"></p>
<p><sub>Model list: statuses, quantization and switching.</sub></p>

<p><img src="assets/model-depot/performance.jpg" alt="model-depot: GPU and CPU performance" width="100%"></p>
<p><sub>Performance: GPU, CPU, memory and network.</sub></p>

<p><img src="assets/model-depot/grafana.jpg" alt="model-depot: Grafana dashboard" width="100%"></p>
<p><sub>Grafana: model load, tokens and latency.</sub></p>

</details>

The repository is currently private.

## Technologies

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

**Mobile & integrations**  
![React Native](https://img.shields.io/badge/React%20Native-61dafb?style=flat-square&logo=react&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599c?style=flat-square&logo=cplusplus&logoColor=white)
![Telegram Bot API](https://img.shields.io/badge/Telegram%20Bot%20API-26a5e4?style=flat-square&logo=telegram&logoColor=white)
![MetaTrader 5](https://img.shields.io/badge/MetaTrader%205-1f2937?style=flat-square)

**Databases & tools**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169e1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-fcc624?style=flat-square&logo=linux&logoColor=black)

## Selected projects

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://powbee.ru/">
    <img src="assets/projects/powbee.png" alt="PowBee CRM" width="100%">
  </a>
  <h3>PowBee CRM</h3>
  <p>A single cloud ecosystem for pharma companies: CRM, BI and ad hoc analytics, omnichannel marketing, CLM presentations, events, remote visits, consent collection and territory management. Modules are tailored to each company's processes.</p>
  <p><code>PHP</code> <code>Laravel</code> <code>Vue</code></p>
</td>
<td width="50%" valign="top">
  <a href="https://www.siemens.com/en-us/products/xhq/">
    <img src="assets/projects/xhq.png" alt="Siemens XHQ" width="100%">
  </a>
  <h3>Siemens XHQ</h3>
  <p>The client side of Siemens' industrial BI platform: real-time visualization, drill-down to sensor level, shift reports and batch analytics.</p>
  <p><code>Frontend</code> <code>BI</code> <code>Real-time</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/RusGosuNagib/ssh-tunnel">
    <img src="assets/projects/ssh-tunnel.png" alt="SSH Tunnel" width="100%">
  </a>
  <h3>SSH Tunnel</h3>
  <p>A native macOS app for managing SSH tunnels: lives in the menu bar, multiple configurations, one-click connection.</p>
  <p><code>Swift</code> <code>AppKit</code> <code>Keychain</code></p>
</td>
<td width="50%" valign="top">
  <img src="assets/projects/crypto-platform.png" alt="Crypto trading platform" width="100%">
  <h3>Crypto trading platform</h3>
  <p>Personal dashboard, portfolio sync with 40+ exchanges, social trading, news feed and analytics.</p>
  <p><code>Yii2</code> <code>Node.js</code></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <img src="assets/projects/mt5-gateway.png" alt="Crypto gateway for MetaTrader 5" width="100%">
  <h3>Crypto gateway for MetaTrader 5</h3>
  <p>Crypto trading through MT5: Binance, Kraken, KuCoin via API, MQL robot and copy-trading support.</p>
  <p><code>C++</code> <code>MT5 Gateway API</code></p>
</td>
<td width="50%" valign="top">
  <a href="https://www.edanakolesah.com/enk-8">
    <img src="assets/projects/foodtruck-configurator.png" alt="Food truck configurator" width="100%">
  </a>
  <h3>Food truck configurator</h3>
  <p>A full-stack online food truck configurator: equipment selection, price calculation and order assembly.</p>
  <p><code>Svelte</code> <code>AdonisJS</code></p>
</td>
</tr>
</table>

> Some projects are commercial, so their source code is closed. Links point to public product pages.

## Experience

| Period | Company | Role and project |
| :--- | :--- | :--- |
| 2024 — present | **PowerBee** | Full-stack · PowBee CRM — CRM/BI ecosystem for pharma companies |
| 2023 · contract | **Paciolan** | Frontend · ticketing and analytics solutions for the sports industry (USA) |
| 2020 — 2024 | **Severotek** | Frontend · Siemens XHQ — industrial BI platform |
| 2016 — 2020 | **RedFlag** | Full-stack · crypto trading, crypto exchange, CPA networks, mobile apps |
| 2015 — 2016 | **Freelance** | Websites and landing pages on WordPress, OpenCart, 1C-Bitrix |

## On GitHub

Most commercial code is closed, so this is where I keep tools and experiments I build for myself.

## Contact

Open to interesting projects and collaboration. Resume and portfolio — at [rusgosunagib.github.io](https://rusgosunagib.github.io/).

[![Website](https://img.shields.io/badge/website-resume-ffb42e?style=flat-square&logo=googlechrome&logoColor=black)](https://rusgosunagib.github.io/)
[![Email](https://img.shields.io/badge/email-gtWorobei%40yandex.ru-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gtWorobei@yandex.ru)
[![Habr Career](https://img.shields.io/badge/Habr%20Career-resume-2d9cdb?style=flat-square)](https://career.habr.com/roman-vorobiev)
[![GitHub](https://img.shields.io/badge/GitHub-RusGosuNagib-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/RusGosuNagib)
