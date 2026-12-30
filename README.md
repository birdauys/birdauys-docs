<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/logo-white.svg">
  <img src="brand/logo.svg" alt="Birdauys" height="56">
</picture>

**Бір дауыс: один голос, одно решение.** Депутаты публикуют законопроекты, граждане читают их и голосуют «за» или «против».

> Учебный проект. Не связан с Курултаем и государственными органами, результаты не имеют юридической силы. Все люди и ИИН в системе вымышлены. **Не вводите настоящий ИИН.**

## С чего начать

| Документ | На какой вопрос отвечает |
|---|---|
| [1. Цели](docs/1-goals.md) | Что делаем, для кого и когда считаем, что получилось |
| [2. Архитектура](docs/2-architecture.md) | Из чего состоит система, схемы, черновик API |
| [3. План](docs/3-roadmap.md) | Эпики, спринты, задачи |
| [4. Команда](docs/4-team.md) | Кто за что отвечает, встречи, когда задача готова |
| [5. Git flow](docs/5-git-flow.md) | Ветки, коммиты, PR, релизы |
| [6. Инциденты](docs/6-incidents.md) | Что делать, если всё сломалось |
| [7. Решения](docs/7-decisions.md) | Что решили и почему, что ещё не решено |
| [8. Настройка](docs/8-setup.md) | Чек-листы: компьютер, GitHub, Jira, Slack |
| [AGENTS.md](AGENTS.md) | Общие правила для ИИ-агентов: Claude, Codex и других |

## Репозитории

| Репозиторий | Что внутри | Владелец |
|---|---|---|
| [birdauys-frontend](https://github.com/birdauys/birdauys-frontend) | Сайт | Фронтенд |
| [birdauys-backend](https://github.com/birdauys/birdauys-backend) | API и база данных | Бэкенд |
| [birdauys-deploy](https://github.com/birdauys/birdauys-deploy) | Запуск и инфраструктура: Helm, среды, Argo CD | Вместе |
| [birdauys-docs](https://github.com/birdauys/birdauys-docs) | Документы, общие правила, логотип. Вы здесь | Вместе |
| `birdauys-registry` (появится в спринте 3) | Имитация госреестра: данные по ИИН | Вместе |

## Лицензия

[MIT](LICENSE)
