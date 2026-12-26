<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/brand/symbol-inverse.svg" />
    <source media="(prefers-color-scheme: light)" srcset="public/brand/symbol-primary.svg" />
    <img src="public/brand/symbol-primary.svg" alt="Логотип TaskFocus" width="76" height="76" />
  </picture>
  <h1>TaskFocus</h1>
  <p><strong>Спокойный способ спланировать то, что важно сейчас.</strong></p>
  <p>Персональный планировщик: небольшой фокус на день, гибкие даты и пространство для размышлений.</p>
  <p>
    <a href="README.md">Read in English</a> ·
    <a href="#возможности">Возможности</a> ·
    <a href="#начало-работы">Начало работы</a> ·
    <a href="docs/ARCHITECTURE.md">Архитектура</a>
  </p>
  <p>
    <a href="https://github.com/Simifar/taskfocus/actions/workflows/ci.yml"><img src="https://github.com/Simifar/taskfocus/actions/workflows/ci.yml/badge.svg?branch=main" alt="Статус CI для main" /></a>
    <img src="https://img.shields.io/badge/Node.js-%E2%89%A520.9-43853D?logo=node.js&logoColor=white" alt="Node.js 20.9 или новее" />
    <img src="https://img.shields.io/badge/license-MIT-2f855a.svg" alt="Лицензия MIT" />
    <img src="https://img.shields.io/badge/interface-Russian-6b7280.svg" alt="Интерфейс на русском языке" />
  </p>
</div>

---

## Поменьше давления. Побольше ясности в следующем шаге.

TaskFocus — полнофункциональный планировщик задач для тех, кому проще составить посильный план, чем смотреть на бесконечный список. Сначала запишите то, что нельзя забыть, выберите реалистичный фокус на сегодня и оставьте мягкие сроки мягкими.

Сейчас интерфейс приложения доступен на русском языке. [Откройте веб-приложение](https://taskfocus-eight.vercel.app/) (требуется вход) или запустите локальный экземпляр. Упрощённое интерактивное демо доступно в [кейсе портфолио](https://simifar.github.io/porfolio.site/ru/work/taskfocus/).

## Как это выглядит

В галерее показаны основные рабочие экраны: «Сегодня», быстрый сбор задач во «Входящих», недельное планирование и календарь. Нажмите на изображение, чтобы открыть его в полном размере.

<table>
  <tr>
    <td align="center"><a href="docs/images/dashboard-today.png"><img src="docs/images/dashboard-today.png" alt="Экран TaskFocus «Сегодня» с рекомендованной задачей и планом дня" width="100%" /></a><br /><sub>Сегодня · небольшой план на день</sub></td>
    <td align="center"><a href="docs/images/dashboard-inbox.png"><img src="docs/images/dashboard-inbox.png" alt="Входящие в TaskFocus: быстрое добавление и задачи без срока" width="100%" /></a><br /><sub>Входящие · быстрый сбор задач</sub></td>
  </tr>
  <tr>
    <td align="center"><a href="docs/images/plan-week.png"><img src="docs/images/plan-week.png" alt="Недельный план TaskFocus с задачами, распределёнными по дням" width="100%" /></a><br /><sub>Неделя · планирование по дням</sub></td>
    <td align="center"><a href="docs/images/plan-calendar.png"><img src="docs/images/plan-calendar.png" alt="Календарь TaskFocus с задачами, назначенными на разные дни месяца" width="100%" /></a><br /><sub>Календарь · задачи по датам</sub></td>
  </tr>
</table>

<details>
  <summary>Экраны входа и регистрации</summary>
  <p align="center"><img src="docs/images/sign-in.png" alt="Страница входа в TaskFocus на компьютере" width="100%" /></p>
  <p align="center"><sub>Вход · компьютер</sub></p>
  <p align="center"><img src="docs/images/sign-up-mobile.png" alt="Страница регистрации TaskFocus на мобильном экране" width="340" /></p>
  <p align="center"><sub>Создание аккаунта · мобильный экран</sub></p>
</details>

## Возможности

- **Входящие задачи** — записывайте дела, не принимая сразу решение о сроках и приоритете.
- **Небольшой план на день** — TaskFocus предлагает следующую задачу и ограничивает план пятью активными задачами, назначенными на этот день.
- **Гибкие даты** — задавайте дату или мягкий диапазон начала и окончания вместо того, чтобы считать любой срок жёстким обещанием.
- **Несколько способов планировать** — переключайтесь между разделами «Сегодня», «Входящие», неделей, календарём, отдельным днём, матрицей Эйзенхауэра и архивом.
- **Контекст у задач** — добавляйте подзадачи одного уровня, важность, срочность и оценку энергозатрат от 1 до 5.
- **Продуманное завершение** — отмечайте выполнение, архивируйте, восстанавливайте и удаляйте задачи; просматривайте активность в профиле и статистике.
- **Локальный фокус-таймер** — запускайте 25-минутную сессию без отдельного сервиса таймера.

TaskFocus — инструмент планирования, а не медицинский продукт или гарантия роста продуктивности.

## Технологии

| Область | Инструменты |
| --- | --- |
| Приложение | Next.js App Router, React, TypeScript |
| Интерфейс | Tailwind CSS, Radix UI, shadcn/ui, lucide-react |
| Состояние на клиенте | TanStack Query, Zustand |
| Сервер и данные | Next.js Route Handlers, Prisma, PostgreSQL / Neon |
| Авторизация | NextAuth Credentials; необязательный Google OAuth |

## Как устроено приложение

```mermaid
flowchart LR
    U[Интерфейс в браузере] --> A[Next.js App Router]
    A --> R[Route Handlers]
    R --> S[Проверка сессии и владельца данных]
    S --> P[Prisma]
    P --> D[(PostgreSQL / Neon)]
```

Интерактивный dashboard получает и изменяет серверные данные через API-маршруты с авторизацией. Перед обращением Prisma к PostgreSQL сервер ограничивает операции задачами вошедшего пользователя. Подробности модулей и потоков данных — в [документе об архитектуре](docs/ARCHITECTURE.md).

## Начало работы

### Требования

- Node.js версии `20.9` или новее и npm.
- PostgreSQL для локальной разработки; рекомендуется отдельная временная база.
- Учётные данные Google OAuth — только если хотите включить вход через Google.

### Установка и запуск

```bash
npm ci
```

Скопируйте `.env.example` в `.env` (в PowerShell: `Copy-Item .env.example .env`) и задайте `DATABASE_URL`, `NEXTAUTH_SECRET` и `NEXTAUTH_URL`. Не публикуйте `.env`: Git настроен его игнорировать.

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/taskfocus?schema=public"
NEXTAUTH_SECRET="replace-with-a-long-random-secret"
NEXTAUTH_URL="http://localhost:3000"
```

Подготовьте локальную базу и запустите приложение:

```bash
npm run db:generate
npm run db:push
npm run db:seed
npm run dev
```

Откройте [http://localhost:3000](http://localhost:3000). Подробные инструкции, настройка Google OAuth и решение частых проблем описаны в [`docs/SETUP.md`](docs/SETUP.md).

> **Только локальная база:** `db:push` синхронизирует схему, а `db:seed` создаёт демо-аккаунт и заменяет задачи этого аккаунта. Не направляйте эти команды на production или базу с нужными вам данными.

Данные для локального входа после запуска seed: `demo@taskfocus.app` / `demo1234`. Используйте их только во временной локальной базе и никогда не повторяйте этот пароль в других сервисах.

## Полезные команды

| Команда | Назначение |
| --- | --- |
| `npm run dev` | Запуск dev-сервера |
| `npm run check` | ESLint, проверки TypeScript и существующие unit/domain-тесты |
| `npm run build` | Генерация Prisma Client и production-сборка |
| `npm run start` | Локальный запуск production-сборки |
| `npm run db:generate` | Генерация Prisma Client |
| `npm run db:push` | Синхронизация схемы с настроенной БД — только для локальной разработки |
| `npm run db:seed` | Локальные демо-данные — удаляет задачи демо-пользователя перед заполнением |

Автоматизированного браузерного/E2E-набора с авторизацией пока нет. Текущие unit/domain-проверки перечислены в [документе об архитектуре](docs/ARCHITECTURE.md).

## Безопасность, данные и границы проекта

Задачи хранятся в PostgreSQL, настроенной оператором; приложение не работает полностью офлайн. Не публикуйте секреты и данные настоящих пользователей. Seed-аккаунт предназначен только для временной локальной разработки.

Доступен вход по email и паролю. Вход через Google появляется только при наличии OAuth-настроек. Страницы восстановления пароля содержат только пояснение: смена пароля и отправка писем не реализованы. Интерфейс пока только на русском языке; совместные пространства и командная работа не входят в текущую версию.

Актуальный порядок сообщения об уязвимостях описан в [`SECURITY.md`](SECURITY.md), способы задать вопрос или сообщить об ошибке — в [`SUPPORT.md`](SUPPORT.md).

## Документация

- [Локальная настройка и переменные окружения](docs/SETUP.md)
- [Архитектура и актуальные ограничения](docs/ARCHITECTURE.md)
- [Зависимости и базовые меры безопасности](docs/DEPENDENCIES.md)
- [Проект миграции базы данных (предложение, не применено)](docs/PHASE4-MIGRATION-DESIGN.md)
- [Черновики заметок о версиях и статус публикации](docs/RELEASES.md)
- [Контекст дипломной работы](docs/THESIS.md)
- [Руководство для участников проекта](CONTRIBUTING.md)

## Участие в проекте

Небольшие целевые улучшения приветствуются. Перед началом работы прочитайте [`CONTRIBUTING.md`](CONTRIBUTING.md), проверьте открытые задачи, а для pull request используйте шаблон. Не добавляйте секреты или личные данные пользователей в issues и pull requests.

## Лицензия

TaskFocus распространяется по [лицензии MIT](LICENSE).
