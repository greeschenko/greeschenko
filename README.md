# Oleksii (Aleks) Hryshchenko

### Senior Software Engineer | Agentic Development & End-to-End Delivery

Software engineer with around 15 years of experience building and operating production software across backend systems, full-stack applications, distributed architectures and cloud infrastructure.

In 2026, I adopted agentic development as my primary workflow; by the second half of the year, OpenCode AI agents had become my default for most day-to-day implementation tasks. Before then, my work was conventional manual coding and operations.

I define tasks, constraints and acceptance criteria, then use agents to investigate and implement changes across repositories. I retain ownership of architecture, requirements, data and security decisions, and final acceptance; deterministic tests, CI and live-environment checks gate delivery.

## How I work with agents

- **Tooling:** OpenCode • subagents • skills • custom commands • MCP servers • hooks and plugins
- **Delivery:** cross-repository implementation • Go integration tests • Playwright E2E/acceptance tests • CI/CD • Docker builds • health and version checks • live-stack verification
- **Boundary:** agents accelerate implementation and investigation; engineering judgement and release acceptance remain mine

## Selected Agentic Delivery

### Cross-repository product delivery — Polonex

Used OpenCode agents to implement and release a full-stack change across four repositories: Go backend, React SPA, Next.js frontend and PHP users service. Agents traced cross-service code paths, implemented changes, ran Go unit/integration tests and Playwright acceptance/E2E suites, built frontends and Docker images, and checked the local/dev stack. The release flow versions and commits all four repos, then runs through GitHub Actions, GHCR images and deployment pins.

**Release gate:** green CI, passing tests/builds, healthy services, expected `/api/platform/version` and verified UI behaviour. Systems include Docker Compose, MongoDB, PostgreSQL and Redis.

### Monitoring and backup automation

Built a Python/cron monitor that checks the public homepage and platform-version endpoint every two minutes and sends Telegram alerts on state changes. Built a Bash/rsync backup job that pulls PostgreSQL dumps over SSH into dated snapshots, deduplicates unchanged files with hard links and enforces 14-day retention.

**Validation:** tested Telegram alert delivery, checked backup snapshot contents and size, and ran an SSH smoke test before scheduling daily backups. Also used agent-assisted profiling to investigate auction-search performance, validating changes with benchmarks and tests.

## Experience

| Role | Company | Period |
| --- | --- | --- |
| Senior Backend Engineer & Software Architect | Polonex LLC | Jan 2019 – Present |
| Full-Stack Software Engineer | ULAND | Jun 2016 – Dec 2018 |
| PHP Developer | INGSOT | Mar 2015 – May 2016 |
| Web Developer | Polonex LLC | Sep 2013 – Feb 2015 |
| Freelance Full-Stack Developer | Independent | 2011 – 2013 |

At **Polonex**, I work on a large-scale marketplace integrated with Ukraine's state electronic auction system Prozorro.Sale. Agentic development entered my work in 2026 and became the default for most day-to-day implementation tasks in the second half of 2026 — cross-repository features and refactoring, bug fixes, tests, profiling and release/operations automation.

## Core stack

- **Languages & frameworks:** Go • Python • TypeScript • JavaScript • PHP • React • Next.js • Laravel • Yii2
- **Data & messaging:** PostgreSQL • MySQL • MongoDB • Redis • Kafka
- **Infrastructure & DevOps:** Linux • Docker • Kubernetes • AWS • Git • CI/CD
- **Practices:** distributed systems • microservices • Clean Architecture • DDD • SOLID • automated testing • code review • documentation • troubleshooting

## Education

**Master's Degree in Engineering Mechanics**
National Technical University of Ukraine "Igor Sikorsky Kyiv Polytechnic Institute" (KPI), Kyiv, Ukraine

## Outside of work

🎾 Tennis • 🏃 Running • 📚 Philosophy • 🤖 Robotics and engineering projects

## Connect

[LinkedIn](https://www.linkedin.com/in/aleks-hryshchenko-77226015a/) • [greeschenko@gmail.com](mailto:greeschenko@gmail.com)

> There is nothing more permanent than a temporary solution that works.
