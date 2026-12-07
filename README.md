# Roblox Place Criteria

Скилл для Codex, Claude Code, Qwen Code и DeepSeek Harness, который помогает собрать Roblox-плейс по ТЗ, доработать существующий плейс или проверить его готовность. Он переводит требования в проверяемые сценарии и возвращает отчёт с результатами плейтеста, логами или другими подтверждениями.

## Установка в проект

Перенесите папку скилла целиком, включая `references/`, в Roblox-проект по пути из таблицы. Если вы открываете сам репозиторий скилла, папки уже на месте. Запускайте агент из корня проекта.

| Клиент | Папка скилла относительно корня проекта | Как вызвать |
| --- | --- | --- |
| Codex | [`.agents/skills/roblox-place-criteria`](.agents/skills/roblox-place-criteria) | `$roblox-place-criteria` [Документация Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) |
| Claude Code | [`.claude/skills/roblox-place-criteria`](.claude/skills/roblox-place-criteria) | `/roblox-place-criteria` [Документация Claude Code](https://code.claude.com/docs/en/skills) |
| Qwen Code | [`.agents/skills/roblox-place-criteria`](.agents/skills/roblox-place-criteria) | `/roblox-place-criteria` [Документация Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/) |
| DeepSeek Harness | [`.agents/skills/roblox-place-criteria`](.agents/skills/roblox-place-criteria) | «Примени скилл `roblox-place-criteria`» [Документация DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/skill/skill-filesystem/README.md#roots-and-priority) |

Для редактирования через Studio нужен доступ к нужному плейсу и подключение Studio MCP. Если проект ведётся в Rojo, скилл работает с исходниками в репозитории. Для подтверждения поведения игрока нужен доступ к плейтесту в Roblox Studio или Roblox. [Режимы тестирования Roblox Studio](https://create.roblox.com/docs/studio/testing-modes)

### DeepSeek Chat и API

В DeepSeek Chat вставьте содержимое [готового промпта](prompts/deepseek.md) и добавьте ТЗ или материалы для аудита. В Chat Completions API передайте промпт в сообщении с ролью `system`, а задачу в сообщении с ролью `user`. Без подключённых инструментов чат подготовит сценарии и оценит предоставленные материалы. [Документация DeepSeek API](https://api-docs.deepseek.com/api/create-chat-completion/)

## Примеры запросов

> $roblox-place-criteria Создай obby на шесть секций. Игрок появляется у старта, после падения возвращается на последний чекпоинт, а при пересечении финиша получает одну победу за забег. Поддержи клавиатуру и сенсорный экран. Проверь всё в Studio.

> $roblox-place-criteria Проверь существующий плейс перед релизом. Покажи критерии, которые прошли проверку, и условия, которые мешают подтвердить готовность.

Базовые сценарии и пример отчёта находятся в [матрице приёмки](.agents/skills/roblox-place-criteria/references/acceptance.md).

## Публикация репозитория на GitHub

Создайте пустой репозиторий на GitHub без начального README, лицензии и `.gitignore`. Войдите в GitHub для Git и выполните команды ниже в папке `roblox-place-criteria`, где лежит этот README. Когда PowerShell попросит URL, вставьте адрес нового репозитория. [Инструкция GitHub](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github?platform=windows)

```powershell
git init -b main
git add -- README.md .agents/skills/roblox-place-criteria .claude/skills/roblox-place-criteria prompts/deepseek.md
git commit -m "Add Roblox Place Criteria skill"
$repoUrl = Read-Host 'URL репозитория GitHub'
git remote add origin $repoUrl
git push -u origin main
```
