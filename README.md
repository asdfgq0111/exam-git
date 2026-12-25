Теоретический вопрос
Ответ:

Вход Sign in with GitHub нужен, чтобы VS Code был связан с моим аккаунтом GitHub: редактор узнаёт, кто я, и получает право работать с моими репозиториями. Без этого входа всё, что связано с GitHub, работать не будет

Расширения для Git устанавливать не нужно, потому что поддержка Git уже встроена в VS Code по умолчанию


 Практическое задание

Задача из issue: «Реализовать функцию calc(a, b, op) в файле calc.py. Поддержка операций +, -, *, /; защита от деления на ноль».

Ссылка на merged PR: https://github.com/asdfgq0111/exam-git/pull/2

ек-лист выполнения

| # | Шаг цикла | Где выполнять | Отметка | Ссылка / данные |
|---|-----------|---------------|:------:|-----------------|
| 1 | Создать issue с заголовком задачи, назначить Assignee = себя, метка `enhancement` | GitHub → Issues → New issue | ☑ | issue № 1 — https://github.com/asdfgq0111/exam-git/issues/1 |
| 2 | Перенести карточку issue в колонку **In Progress** на доске Projects | GitHub → Projects (Board) | ☑ | проект Exam Git — https://github.com/users/asdfgq0111/projects/3 |
| 3 | Создать ветку `feature/calc` из `main` (клик по имени ветки внизу VS Code → Create new branch) | VS Code | ☑ | имя ветки: **feature/calc** |
| 4 | Написать `calc.py` с функцией `calc(a, b, op)` и проверить вызовом `print(calc(10, 0, "/"))` | VS Code (редактор + Run ▶) | ☑ | имя файла: calc.py |
| 5 | Stage (`+`), Commit (`✓` с сообщением «feat: add calc»), Publish Branch | VS Code → Source Control | ☑ | сообщение коммита: feat: add calc |
| 6 | На GitHub открыть Pull Request, в описании указать `Closes #1` | GitHub → Compare & pull request | ☑ | PR № 2 — https://github.com/asdfgq0111/exam-git/pull/2 |
| 7 | Ревью: оставить комментарий, **Review changes → Approve**, затем **Merge pull request** | GitHub → PR | ☑ | кем approved: _______________ |
| 8 | Перенести карточку в **Done**; в VS Code переключиться на `main`, **Sync Changes** | GitHub Projects + VS Code | ☑ | карточка в колонке Done; Sync Changes выполнен в VS Code |

