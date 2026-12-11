---
description: Обновляет заголовок и описание открытого PR, если они расходятся с фактическими изменениями (коммитами и diff).
---

Команда не создаёт коммиты. Никогда не выполняй `git commit` и `git add`.

1. **Проверь окружение:**
    - Проверь, доступен ли `gh` CLI (`gh --version`). Если недоступен — сообщи об ошибке и прекрати выполнение.
    - Проверь авторизацию `gh` (`gh auth status`). Если не авторизован — сообщи об ошибке и предложи выполнить `gh auth login`, затем прекрати выполнение.

2. **Определи PR:**
    - Проанализируй `$ARGUMENTS` (если передан и не пуст):
        - Если это число (только цифры) — используй как номер PR (`pr_number`).
        - Если это URL вида `https://github.com/{owner}/{repo}/pull/N` — извлеки `pr_owner`, `pr_repo` и `pr_number`.
        - Если в тексте упоминается номер PR или URL — извлеки их.
    - Получи метаданные PR (всегда, даже если номер уже известен):
        - Если известны `pr_owner` и `pr_repo`: `gh pr view <pr_number> --repo <owner>/<repo> --json number,url,headRefName,baseRefName,title,body,state`
        - Иначе, если известен `pr_number`: `gh pr view <pr_number> --json number,url,headRefName,baseRefName,title,body,state`
        - Иначе для текущей ветки: `gh pr view --json number,url,headRefName,baseRefName,title,body,state`
    - Из результата извлеки: `pr_number`, `pr_url`, `head_ref` (ветка PR), `base_ref` (базовая ветка), текущие `current_title`, `current_body`, `state`.
    - Из `pr_url` (вида `https://github.com/{owner}/{repo}/pull/{number}`) извлеки `pr_owner` и `pr_repo` — владельца и репозиторий.
    - Если PR не найден или команда завершилась ошибкой — сообщи пользователю и прекрати выполнение.
    - Если `state` не `OPEN` (закрыт или смерджен) — сообщи и прекрати: обновлять закрытый PR не нужно.

3. **Собери данные для анализа** (во всех gh-командах ниже передавай `--repo "$pr_owner/$pr_repo"`):
    - Получи коммиты PR:
        ```
        gh pr view <pr_number> --repo "$pr_owner/$pr_repo" --json commits --jq '.commits[].messageHeadline'
        ```
    - Если коммитов нет или команда завершилась ошибкой — сообщи пользователю и прекрати выполнение.
    - Получи diff PR:
        ```
        gh pr diff <pr_number> --repo "$pr_owner/$pr_repo"
        ```
        Если команда завершилась ошибкой — сообщи пользователю текст ошибки и прекрати выполнение.
    - Очисти diff от бинарных файлов: разбей diff на блоки по строкам, начинающимся с `diff --git`. Для каждого блока (от `diff --git` до следующего `diff --git` или конца файла) проверь, содержит ли он строку, целиком совпадающую с шаблоном `Binary files ... differ` (регулярное выражение `^Binary files .* differ$`) или строку `GIT binary patch` (регулярное выражение `^GIT binary patch$`). Если содержит — удали весь блок целиком.

4. **Определи язык заголовка и тела:**
    - В первую очередь посмотри текущие `current_title` и `current_body` PR — сохрани их язык.
    - Если по ним язык определить нельзя — посмотри несколько последних PR:
        ```
        gh pr list --repo "$pr_owner/$pr_repo" --state merged --limit 10 --json title,body
        ```
    - Если по ним тоже нельзя определить язык — уточни у пользователя, на каком языке писать заголовок и тело PR.

5. **Сгенерируй новый заголовок и тело PR:**
    - Проанализируй коммиты PR (полученные на шаге 3) и содержимое очищенного diff.
    - Сгенерируй заголовок и тело заново целиком, отражая все текущие изменения PR.
    - Если пользователь передал аргументы (`$ARGUMENTS`), учти их как дополнительные указания при генерации (но не используй как готовый заголовок).
    - Язык заголовка и тела — язык, определённый на шаге 4.

6. **Сравни с текущими значениями:**
    - Сравни сгенерированный заголовок с `current_title` и сгенерированное тело с `current_body`.
    - Если заголовок и тело совпадают с текущими — сообщи: "Заголовок и описание PR уже актуальны, обновление не требуется" и прекрати выполнение.

7. **Если сессия только для чтения (plan mode):** просто выведи текущий и предложенный заголовок и тело PR без внесения изменений.

8. **Если сессия позволяет выполнять команды (build mode):** примени обновление:
    - Запиши сгенерированные заголовок и тело во временные файлы:
        ```
        BODY_FILE="$(mktemp "${TMPDIR:-/tmp}/opencode-prupdate-body-XXXXXX")"
        TITLE_FILE="$(mktemp "${TMPDIR:-/tmp}/opencode-prupdate-title-XXXXXX")"
        cat <<'PR_BODY_EOF' > "$BODY_FILE"
        <сгенерированное тело — без shell-экранирования>
        PR_BODY_EOF
        cat <<'PR_TITLE_EOF' > "$TITLE_FILE"
        <сгенерированный заголовок>
        PR_TITLE_EOF
        ```
    - Получи node ID PR:
        ```
        pr_node_id=$(gh pr view <pr_number> --repo "$pr_owner/$pr_repo" --json id --jq '.id')
        ```
        Если команда завершилась ошибкой или `pr_node_id` пуст (например, старая версия `gh`), получи ID через GraphQL напрямую:
        ```
        pr_node_id=$(gh api graphql -f query='query { repository(owner: "'"$pr_owner"'", name: "'"$pr_repo"'") { pullRequest(number: <pr_number>) { id } } }' --jq '.data.repository.pullRequest.id')
        ```
        Если `pr_node_id` всё равно пуст — сообщи пользователю и прекрати выполнение (файлы с заголовком и телом оставь).
    - Обнови заголовок и тело одной мутацией (без `gh pr edit` и его предупреждения про `projectCards`):
        ```
        gh api graphql -f query='mutation($p: ID!, $t: String!, $b: String!) { updatePullRequest(input: {pullRequestId: $p, title: $t, body: $b}) { pullRequest { title url } } }' -F p="$pr_node_id" -F t=@"$TITLE_FILE" -F b=@"$BODY_FILE"
        ```
    - Проверь результат: `gh pr view <pr_number> --repo "$pr_owner/$pr_repo" --json title,body`.
        - Если заголовок и тело совпадают с ожидаемыми — удали временные файлы (`rm -f "$BODY_FILE" "$TITLE_FILE"`).
        - Если нет — сообщи пользователю, какие поля не совпали, и пути к файлам с новым заголовком и телом.
    - Сообщи пользователю ссылку на обновлённый PR (`pr_url`) и кратко перечисли, что изменилось в заголовке и теле.
