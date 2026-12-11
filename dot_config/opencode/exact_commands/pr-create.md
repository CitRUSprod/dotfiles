---
description: Создаёт Pull Request из текущей ветки в базовую ветку репозитория через gh CLI.
---

Важно: команда не создаёт коммиты. Никогда не выполняй `git commit`.

Выполни шаги:

1. Проверь окружение: `gh --version` (если недоступен — сообщи об ошибке и прекрати) и `gh auth status` (если не авторизован — предложи `gh auth login` и прекрати).

2. Определи текущую ветку: `git branch --show-current`. Если результат пуст (detached HEAD) — сообщи и прекрати.

3. Определи базовую ветку:
    - Попробуй `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
    - Если не получилось — проверь `main` (`git show-ref --verify --quiet refs/heads/main`), иначе используй `master`.

4. Если текущая ветка совпадает с базовой или является master/main — сообщи, что нужно сначала переключиться на фича-ветку, и прекрати выполнение.

5. Проверь, нет ли уже открытого PR для текущей ветки: `gh pr view --json number,url`. Если PR найден — сообщи номер и ссылку и прекрати. Если ошибка означает, что PR нет («no pull requests found») — продолжай. При любой другой ошибке (нет авторизации, нет remote и т.п.) — сообщи текст ошибки и прекрати.

6. Обнови данные о базовой ветке: `git fetch origin <base>` (если remote `origin` существует). Для сравнения используй `origin/<base>`, если он есть (`git show-ref --verify --quiet refs/remotes/origin/<base>`), иначе `<base>`.

7. Найди точку расхождения: `git merge-base <base-ref> HEAD`.

8. Собери список коммитов: `git log <merge-base>..HEAD --format="%s"`. Если коммитов нет — сообщи, что нет коммитов для PR, и прекрати.

9. Чтобы определить язык заголовка и тела PR, посмотри несколько последних PR:

```
gh pr list --state merged --limit 10 --json title,body
```

Если по ним нельзя определить язык — уточни у пользователя, на каком языке писать заголовок и тело PR.

10. Сгенерируй заголовок и тело PR на основе анализа коммитов (`git log <merge-base>..HEAD`). Если пользователь передал аргументы (`$ARGUMENTS`), учти их как дополнительные указания при генерации заголовка и тела (но не используй как готовый заголовок). Язык заголовка и тела — язык, определённый по последним PR или уточнённый у пользователя.

11. Если сессия только для чтения (plan mode): выведи предложенные заголовок и тело PR и прекрати.

12. Если сессия позволяет выполнять команды (build mode):
    - Убедись, что ветка запушена и актуальна: `upstream=$(git rev-parse --abbrev-ref --symbolic-full-name @{upstream} 2>/dev/null)`.
        - Если upstream нет: определи remote (`git remote`; если их несколько — уточни у пользователя) и выполни `git push -u <remote> HEAD`; после этого `remote_branch=<current>`.
        - Если upstream есть: `remote=${upstream%%/*}`, `remote_branch=${upstream#*/}`.
            - Если ветки на remote уже нет (`git ls-remote --exit-code --heads "$remote" "refs/heads/$remote_branch" >/dev/null`: код 0 — есть, 2 — нет, другой код — ошибка сети/доступа, сообщи и прекрати) — выполни `git push -u "$remote" HEAD` и установи `remote_branch=<current>`.
            - Иначе обнови remote-tracking ref (`git fetch "$remote" "$remote_branch"`) и, если есть незапушенные коммиты (`git rev-list --count "$upstream"..HEAD` больше 0), выполни `git push "$remote" HEAD:"$remote_branch"` (явный refspec нужен, если имена локальной и удалённой ветки различаются).
    - Определи `--head`: имя ветки на remote — `remote_branch`. Если ветка запушена в тот же репозиторий, достаточно `$remote_branch`. Для fork или нескольких remote используй `<owner>:$remote_branch`, где `<owner>` — владелец репозитория, в который запушена ветка (для fork это обычно `gh api user -q .login`).
    - Если `gh` определяет по текущей директории не тот репозиторий, в который должен идти PR (например, `origin` — форк, а PR нужен в upstream), добавь к `gh pr create` флаг `--repo <owner>/<repo>` базового репозитория.
    - Запиши заголовок и тело PR во временные файлы, чтобы кавычки и подстановки shell не сломали текст:

```
BODY_FILE="$(mktemp "${TMPDIR:-/tmp}/opencode-prcreate-body-XXXXXX")"
TITLE_FILE="$(mktemp "${TMPDIR:-/tmp}/opencode-prcreate-title-XXXXXX")"
cat <<'PR_BODY_EOF' > "$BODY_FILE"
<сгенерированное тело>
PR_BODY_EOF
cat <<'PR_TITLE_EOF' > "$TITLE_FILE"
<сгенерированный заголовок>
PR_TITLE_EOF
```

    - Выполни:

```
gh pr create --base <base> --head <head> --title "$(cat "$TITLE_FILE")" --body-file "$BODY_FILE"
```

    - Если PR создан — удали временные файлы (`rm -f "$BODY_FILE" "$TITLE_FILE"`). Если команда завершилась ошибкой — сообщи текст ошибки и оставь файлы, указав их пути.

13. Сообщи пользователю ссылку на созданный PR (вывод команды).
