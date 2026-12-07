<!-- GitHub profile README for YurGusev -->

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1E3A8A,50:0EA5E9,100:22D3EE&amp;height=180&amp;section=header&amp;text=Юрий%20Гусев&amp;fontSize=44&amp;fontColor=ffffff&amp;animation=fadeIn&amp;fontAlignY=40&amp;desc=Backend%20%2F%20Platform%20Engineer&amp;descAlignY=62&amp;descSize=18" alt="Юрий Гусев — Backend / Platform Engineer" />
</p>

<p align="center">
  <a href="https://github.com/YurGusev"><img src="https://img.shields.io/badge/GitHub-YurGusev-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub" /></a>
  <a href="https://www.kaggle.com/yuragusev"><img src="https://img.shields.io/badge/Kaggle-yuragusev-20BEFF?style=for-the-badge&amp;logo=kaggle&amp;logoColor=white" alt="Kaggle" /></a>
  <a href="https://ods.ai/users/j776897155228"><img src="https://img.shields.io/badge/ODS.ai-Profile-0F766E?style=for-the-badge" alt="ODS.ai" /></a>
</p>

## Профиль

> Проектирую backend-системы, в которых бизнес-правила, данные и внешние сервисы сходятся в проверяемый процесс.

Работаю на задачах, где недостаточно реализовать endpoint: нужно определить границы ответственности, зафиксировать контракты, выдержать повторную доставку и доказать результат проверками.

- **.NET / C#** — корпоративные ECM-решения и интеграции: Directum RX, ASP.NET Core, EF Core, Blazor, MS SQL Server и PostgreSQL.
- **TypeScript / Node.js** — сервисные платформы: Fastify, PostgreSQL, Kafka, HTTP- и событийные контракты, Outbox/Inbox, OpenTelemetry, React.
- **Python** — data/ML-пайплайны и прикладная автоматизация: FastAPI, SQLAlchemy, PyTorch, pandas/Polars, MCP-серверы.

## Стек

<p align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,ts,nodejs,python,fastapi,postgres,redis,kafka,rabbitmq,docker,nginx,react,nextjs,tailwind,pytorch,scikitlearn,githubactions&amp;theme=dark&amp;perline=9" alt="C#, .NET, TypeScript, Node.js, Python, FastAPI, PostgreSQL, Redis, Kafka, RabbitMQ, Docker, nginx, React, Next.js, Tailwind CSS, PyTorch, scikit-learn, GitHub Actions" />
</p>

| Слой | Технологии |
|---|---|
| **Языки и backend** | C#, TypeScript, JavaScript, Python, SQL · .NET 10, ASP.NET Core, EF Core, Fastify, Node.js, FastAPI, SQLAlchemy, Prisma |
| **Данные и обмен** | PostgreSQL, MS SQL Server, Redis, Kafka, RabbitMQ, Qdrant · OpenAPI/JSON Schema, Outbox/Inbox, идемпотентность |
| **Frontend** | React 19, Next.js, Blazor WebAssembly, TanStack Query, Tailwind CSS, Vite |
| **ML / data** | PyTorch, scikit-learn, CatBoost, LightGBM, pandas, Polars, PyArrow, DuckDB, MLflow, Optuna |
| **Инфраструктура и качество** | Docker, Compose, nginx, GitHub Actions, OpenTelemetry, SOPS · Playwright, Vitest, pytest, Hypothesis, Ruff, mypy, oxlint, architecture tests |

## Направления

| Направление | Что делаю |
|---|---|
| **Enterprise / ECM** | Прикладные решения на Directum RX: модули, бизнес-процессы, маршруты согласования, права доступа, обмен данными. |
| **Сервисные платформы** | Микросервисы с явными bounded contexts: контракты, Kafka-события, идемпотентность, Outbox/Inbox, миграции, наблюдаемость, edge-прокси. |
| **Data / ML engineering** | Воспроизводимые пайплайны: нормализация данных, feature snapshots, dataset artifacts, offline-обучение, валидация, отчётность. |
| **Full-stack delivery** | Операторские и клиентские интерфейсы на React, Next.js и Blazor: формы, состояния загрузки и ошибок, оплата, работа с серверным состоянием. |

## Инженерные принципы

- **Контракт раньше реализации.** Сначала границы, владельцы данных и схема взаимодействия; затем код, который эти границы соблюдает.
- **Повторная доставка — штатный режим.** Идемпотентные операции, Outbox/Inbox, leases и fencing вместо «попробуем ещё раз».
- **Неизвестный результат — это результат.** Внешняя операция без подтверждения не повторяется вслепую: сначала свежее чтение состояния, затем решение.
- **Проверка входит в поставку.** Unit/integration/e2e, architecture tests, живые прогоны против PostgreSQL и Kafka, негативные сценарии, backup/restore и release-гейты.
- **Документация — часть кода.** ADR, схемы, runbooks и критерии приёмки меняются в том же PR, что и поведение.
- **Безопасность по умолчанию.** mTLS внутри периметра, ограниченные роли, секреты вне репозитория, запрет записи во внешние системы из UI и агентов.

## AI в инженерном процессе

Использую агентов как инструмент с ограниченными правами и обязательной проверкой результата:

- MCP-серверы для анализа кода и документации — read-only, с явными ограничениями и запретом на запись.
- Переиспользуемые skills и AGENTS.md как воспроизводимые инструкции: маршрутизация задач, границы файлов, обязательные проверки.
- Локальный поиск и ранжирование по кодовой базе; вывод агента подтверждается тестами и фактическим состоянием репозитория.

## GitHub

<p align="center">
  <img height="160" src="https://github-stats-extended.vercel.app/api?username=YurGusev&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true&amp;include_all_commits=true&amp;locale=ru&amp;hide=stars,contribs&amp;rank_icon=github" alt="Статистика GitHub: коммиты, pull requests, issues" />
</p>

<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1E3A8A,50:0EA5E9,100:22D3EE&amp;height=120&amp;section=footer" alt="" />
</p>
