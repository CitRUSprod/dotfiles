---
description: Удаляет локальные и удалённые ветки, влитые в базовую ветку (main/master или ветку по умолчанию из origin/HEAD), включая squash merge и rebase merge
agent: build
---

Определи базовую ветку и remote:
- Если remote `origin` существует, выполни `git fetch origin --prune`, затем попробуй `origin_head=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null)`. Если `origin_head` не пуст и `git show-ref --verify --quiet "refs/remotes/$origin_head"` успешен (цель не висячий симлинк после переименования дефолтной ветки), возьми имя ветки без префикса `origin/` как `<base>`.
- Если база не определена, проверь по порядку `refs/heads/main`, `refs/heads/master`, `refs/remotes/origin/main`, `refs/remotes/origin/master` (`git show-ref --verify --quiet <ref>`). Первый найденный ref задаёт `<base>`.
- Если ни один ref не найден — сообщи пользователю, что базовую ветку определить не удалось, и прекрати выполнение.
- `<remote>` для удалённых операций: `origin`, если он существует; иначе remote, на который указывает upstream базовой ветки (`git config branch.<base>.remote`). Если remote-ов нет вовсе — работай только с локальными ветками и пропускай удалённые операции.

Если в рабочем дереве есть незакоммиченные изменения (`git status --porcelain --untracked-files=no` не пуст) — сообщи пользователю и прекрати выполнение: переключаться на базовую ветку или обновлять её с незакоммиченными изменениями небезопасно. Неотслеживаемые файлы (untracked) не считаются грязью и не блокируют команду, но checkout может упасть из-за них (см. ниже).

Определи, выписана ли базовая ветка в другом worktree: `base_worktree=$(git for-each-ref --format='%(worktreepath)' "refs/heads/<base>")`. Непустой путь, отличный от текущего рабочего каталога, означает, что переключиться на неё нельзя.

Если текущая ветка (`git branch --show-current`) НЕ является базовой и базовая ветка не занята другим worktree:
- Если локальной ветки `<base>` ещё нет (она определена только как `<remote>/<base>`), создай её: `git checkout -b <base> --track <remote>/<base>`.
- Иначе выполни `git checkout <base>`.
- Если checkout завершился ошибкой (например, untracked-файлы будут перезаписаны) — сообщи текст ошибки и прекрати.

Обнови базовую ветку, только если ты находишься на ней: если `<remote>` определён и `<remote>/<base>` существует (`git show-ref --verify --quiet refs/remotes/<remote>/<base>`), выполни `git merge --ff-only <remote>/<base>`. Если fast-forward невозможен — сообщи и прекрати. Если базовая ветка занята другим worktree — не обновляй её и сообщи об этом.

Определи `<compare-base>` для поиска влитых веток: `<remote>/<base>`, если `<remote>` определён и ref `refs/remotes/<remote>/<base>` существует, иначе `<base>`. Используй его во всех сравнениях ниже.

Собери список веток на удаление в два этапа. Из обоих списков исключи `main`, `master`, `HEAD`, базовую ветку, а также ветки, выписанные в текущем или другом worktree: в выводе `git branch` они помечены `*`/`+`, а в `git for-each-ref` у них непустой `%(worktreepath)`.

**Этап 1: Ветки, влитые через merge commit или fast-forward.**
Выполни `git branch --merged <compare-base>`. Добавь оставшиеся ветки в список на удаление и пометь их как «влитые через --merged».

**Этап 2: Ветки, влитые через squash merge или rebase merge.**
Для каждой локальной ветки (`git for-each-ref --format='%(refname:short) %(worktreepath)' refs/heads/`), которая не попала в Этап 1 и у которой `worktreepath` пуст (не выписана в другом worktree):
1. Сравни результат пробного мерджа с деревом базовой ветки:

   ```
   merged_tree=$(git merge-tree --write-tree --no-messages <compare-base> <branch> 2>/dev/null)
   [ -n "$merged_tree" ] && [ "$merged_tree" = "$(git rev-parse <compare-base>^{tree})" ]
   ```

   Если условие выполнилось — все изменения ветки уже в базовой ветке (squash/rebase merge). Добавь ветку в список с пометкой «влита через merge-tree».
2. Если merge-tree недоступен (старый git) или вернул конфликт/непустой результат — пропусти ветку.

Если список на удаление пуст — сообщи пользователю, что влитых веток нет, и заверши выполнение.

Для каждой ветки из списка:
1. Удали локально: для веток из Этапа 1 — `git branch -d <branch>`, для веток из Этапа 2 — `git branch -D <branch>` (изменения уже проверены выше). Если удаление не удалось — сообщи и переходи к следующей ветке, не трогая remote.
2. Если remote существует и ветка есть на нём (`git ls-remote --exit-code --heads <remote> "refs/heads/<branch>"`: код 0 — есть, 2 — нет, другой код — ошибка сети/доступа, сообщи и пропусти ветку), удали её: `git push <remote> --delete <branch>`. Если ветки на remote уже нет (код 2) — просто пропусти.

В конце выполни `git fetch <remote> --prune` (если remote есть).

Сообщи пользователю результат: сколько веток удалено и какие именно. Отдельно укажи, какие ветки найдены через `--merged`, а какие — через проверку merge-tree.
