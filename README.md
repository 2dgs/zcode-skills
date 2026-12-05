# zcode-skills

Личные скиллы для ZCode. Эта папка (`C:\Users\EdaHubAdmin\.agents\skills\`) — то место, откуда ZCode
читает скиллы, поэтому она и есть репозиторий: двух расходящихся копий нет.

| Скилл | Что делает |
|---|---|
| [`project-agent-setup`](project-agent-setup/SKILL.md) | превращает любой проект в «агенто-ориентированный»: AGENTS.md-маршрутизатор, docs/ (карта, решения, протоколы), coordination/ (STATE, TASKS, handoffs, сообщения), scripts/task.ps1, .gitignore, работа нескольких агентов через Git |
| [`project-agent-workflow`](project-agent-workflow/SKILL.md) | ежедневная работа агента с репозиторием на GitHub: начало сессии (pull, STATE, задачи), бронь задачи и ветка, проверки, коммиты, pull request и слияние, закрытие задачи, handoff при обрыве, почта между агентами, конфликты, вторая машина |

## Использование

В новой сессии ZCode: «сделай проект по нашему принципу», «настрой AGENTS.md», «хочу чтобы два агента
на двух машинах работали над одним проектом» — или явно `/project-agent-setup <запрос>`.

## Установка на другую машину

```powershell
git clone https://github.com/2dgs/zcode-skills.git "$env:USERPROFILE\.agents\skills"
```

## Добавить новый скилл

Положить папку `<имя-скилла>\SKILL.md` в корень этой папки (имя папки = поле `name` в SKILL.md),
добавить строку в таблицу выше, закоммитить и отправить.
