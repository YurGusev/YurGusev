<!-- GitHub profile README for YurGusev -->

<h1 align="center">Юрий Гусев</h1>

<p align="center">
  <b>Backend / Platform Engineer</b><br/>
  .NET · TypeScript / Node.js · Python
</p>

<p align="center">
  Корпоративные интеграции · сервисные платформы · data/ML-инструменты
</p>

<p align="center">
  <a href="https://github.com/YurGusev">
    <img src="https://img.shields.io/badge/GitHub-YurGusev-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://www.kaggle.com/yuragusev">
    <img src="https://img.shields.io/badge/Kaggle-yuragusev-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle" />
  </a>
  <a href="https://ods.ai/users/j776897155228">
    <img src="https://img.shields.io/badge/ODS.ai-Profile-0F766E?style=flat-square" alt="ODS.ai" />
  </a>
</p>

---

## Профиль

Проектирую и разрабатываю backend-системы, в которых бизнес-правила, данные и внешние сервисы сходятся в проверяемый процесс. Работаю на задачах, где недостаточно реализовать endpoint: нужно определить границы ответственности, зафиксировать контракты, выдерживать повторную доставку и доказать результат проверками.

Практический опыт охватывает три технологических контура:

- **.NET / C#** — корпоративные ECM-решения и интеграции: Directum RX, ASP.NET Core, EF Core, Blazor, SQL Server и PostgreSQL.
- **TypeScript / Node.js** — сервисные платформы: Fastify, PostgreSQL, Kafka, HTTP- и событийные контракты, Outbox/Inbox, OpenTelemetry, React-интерфейсы.
- **Python** — data/ML-пайплайны и прикладная автоматизация: FastAPI, SQLAlchemy, PyTorch, pandas/Polars, MCP-серверы.

## Направления

- **Enterprise / ECM.** Прикладные решения на Directum RX: модули, бизнес-процессы, маршруты согласования, права доступа и обмен данными.
- **Сервисные платформы.** Микросервисы с явными bounded contexts: OpenAPI/JSON Schema, Kafka-события, идемпотентность, Outbox/Inbox, миграции, наблюдаемость, edge-прокси. Отдельно — отказные сценарии: повторная доставка, неизвестный результат внешней операции, блокировки, восстановление.
- **Data / ML engineering.** Воспроизводимые пайплайны: нормализация данных, feature snapshots, dataset artifacts, offline-обучение, валидация, отчётность. Явные preflight-проверки вместо подхода «всё в notebook».
- **Full-stack delivery.** Операторские и клиентские интерфейсы на React, Next.js и Blazor: формы, состояния загрузки и ошибок, оплата, доступность. Бизнес-правила остаются на backend, UI работает с серверным состоянием через контракты.

## Стек

| Слой | Технологии |
|---|---|
| **Языки** | C#, TypeScript, JavaScript, Python, SQL |
| **Backend** | .NET 10, ASP.NET Core, EF Core, Fastify, Node.js, FastAPI, SQLAlchemy, Prisma |
| **Данные и обмен** | PostgreSQL, MS SQL Server, Redis, Kafka, RabbitMQ, Qdrant |
| **Frontend** | React 19, Next.js, Blazor WebAssembly, TanStack Query, Tailwind CSS, Vite |
| **ML / data** | PyTorch, scikit-learn, CatBoost, LightGBM, pandas, Polars, PyArrow, DuckDB, MLflow, Optuna |
| **Инфраструктура** | Docker, Compose, nginx, GitHub Actions, OpenTelemetry, SOPS |
| **Качество** | Playwright, Vitest, pytest, Hypothesis, Ruff, mypy, oxlint, architecture tests |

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
