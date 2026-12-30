# 8. Настройка

## Компьютер

| Нужно | Mac | Linux |
|---|---|---|
| Docker | OrbStack | Docker Engine и плагин Compose |
| Git, Node 24 | `brew` | пакетный менеджер, Node через `nvm` |
| Java 25 | `brew`, нужна фронтенду только для запуска бэкенда | пакетный менеджер или SDKMAN |
| С S3: Go | `brew` | пакетный менеджер или архив с go.dev |
| С S4: kubectl, helm, kind | `brew` | пакетный менеджер |

- [ ] Все репозитории лежат рядом в одной папке
- [ ] `docker run --rm hello-world` работает
- [ ] В GitHub включён двухфакторный вход
- [ ] Личный email скрыт: GitHub → Settings → Emails → *Keep my email addresses private* и *Block command line pushes that expose my email*
- [ ] В git указан адрес `…@users.noreply.github.com`

## ИИ-агенты

Общие правила лежат в [AGENTS.md](../AGENTS.md). Codex читает его сам, Claude Code через `CLAUDE.md`, где одна строка `@AGENTS.md`. **Правила меняем только в `AGENTS.md`**, через PR.

- [ ] Агент открыт в папке репозитория. Проверка: спросить «какой формат коммита в этом проекте?», ответ `BIR-12: add bill list`
- [ ] Если ChatGPT открыт просто в браузере, файлы он сам не видит: `AGENTS.md` и нужный документ прикладываем вручную
- [ ] Личные пожелания, например «отвечай коротко», лежат в своих настройках, а не в общем файле

В каждом репозитории с кодом владелец добавляет свой короткий `AGENTS.md` вместе с каркасом и такой же `CLAUDE.md`:

```markdown
# birdauys-frontend

Сначала прочитай общие правила: `../birdauys-docs/AGENTS.md`.
Нет такой папки: https://github.com/birdauys/birdauys-docs/blob/main/AGENTS.md

## Команды
Запуск, тесты, линтер, сборка.

## Особенности
Где что лежит и чего здесь не делать.
```

## Защита веток

Делает владелец организации один раз.

**Организация** → Settings
- [ ] Authentication security → *Require two-factor authentication*. Сначала убедиться, что оба уже включили его у себя
- [ ] People → оба с ролью **Owner**, чтобы никто не потерял доступ
- [ ] Actions → General → *Workflow permissions* → **Read repository contents**

**Каждый репозиторий** → Settings → General
- [ ] Оставить только *Allow squash merging*, текст по умолчанию: *Pull request title*
- [ ] Включить *Automatically delete head branches*
- [ ] Выключить *Issues*: задачи живут в Jira

**Каждый репозиторий** → Settings → Rules → Rulesets → *New branch ruleset*
- [ ] Имя `protect-main`, статус **Active**, цель *Include default branch*
- [ ] Bypass list в `docs` и `deploy`: *Organization admin*, режим **For pull requests only**
- [ ] Во `frontend` и `backend` два набора правил. `protect-main` без исключений: удаление, force push, прямая история. `review-main`: PR и одобрение, с исключением **Always allow** для *Organization admin* во `frontend` и для *Repository admin* в `backend`. В S7 вернуть **For pull requests only**
- [ ] @Jkuiplo: *Write* во `frontend`, `docs`, `deploy`, иначе его одобрение не засчитается
- [ ] *Restrict deletions*
- [ ] *Block force pushes*
- [ ] *Require linear history*
- [ ] *Require a pull request before merging*: **1 approval**
- [ ] там же *Dismiss stale approvals when new commits are pushed*
- [ ] там же *Require conversation resolution before merging*
- [ ] там же *Require review from Code Owners* **не включать**, нас двое
- [ ] *Require status checks to pass*: добавить проверку CI в S7

**Каждый репозиторий** → Settings → раздел безопасности
- [ ] *Secret scanning* и *Push protection*: не даст отправить ключ в публичный репозиторий
- [ ] *Dependabot alerts* и *security updates*

**Проверить, что работает**
- [ ] `git push` прямо в `main` в `docs` и `deploy` отклонён
- [ ] PR без одобрения не сливается обычной кнопкой
- [ ] После нового коммита одобрение сбросилось

## Jira
- [ ] Бесплатный план, проект *Scrum*, ключ **`BIR`**
- [ ] Колонки: Backlog, Sprint, In progress, Review, Done
- [ ] Установить приложение **GitHub for Jira** и дать ему организацию `birdauys`
- [ ] Проверить: ветка `feat/BIR-1-test` появилась в задаче `BIR-1`
- [ ] Завести эпики E1–E10 и задачи S0 и S1. Остальные спринты заводим позже: они ещё поменяются

## Slack
- [ ] Каналы: `#общий`, `#development`, `#deploys`, `#alerts`
- [ ] Приложение GitHub: в `#development` выполнить `/github subscribe birdauys/birdauys-frontend pulls reviews` и так для каждого репозитория
- [ ] `#deploys` и `#alerts` подключим в S4 и S6
