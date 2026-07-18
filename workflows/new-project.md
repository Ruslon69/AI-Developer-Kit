# Workflow: новый проект

Используй этот workflow, когда начинаешь новый учебный проект GoIT.

Полезные шаблоны:

- `../templates/project/AGENTS.md`
- `../templates/project/PROJECT_RULES.md`
- `../templates/project/README-template.md`
- `../templates/project/gitignore-template.md`
- `../prompts/codex/analyze-project.md`
- `../checklists/git-before-commit.md`

## Шаги

- [ ] Создать папку проекта.
- [ ] Добавить базовые файлы проекта: `index.html`, папки для CSS, JS и изображений.
- [ ] Скопировать и заполнить `AGENTS.md` из `../templates/project/AGENTS.md`.
- [ ] Скопировать и заполнить `PROJECT_RULES.md` из `../templates/project/PROJECT_RULES.md`.
- [ ] Создать `README.md` на основе `../templates/project/README-template.md`.
- [ ] Создать `.gitignore` на основе `../templates/project/gitignore-template.md`.
- [ ] Выполнить `git init`, если репозиторий еще не создан.
- [ ] Проверить `git status`.
- [ ] Попросить Codex выполнить первый анализ через `../prompts/codex/analyze-project.md`.
- [ ] Убедиться, что Codex ничего не изменил во время анализа.
- [ ] Исправить только явно нужные базовые проблемы, если они есть.
- [ ] Проверить проект вручную в браузере.
- [ ] Выполнить `git status`.
- [ ] Добавить в commit только нужные файлы.
- [ ] Сделать первый commit с понятным сообщением.

## Самопроверка

- [ ] Я понимаю назначение каждого базового файла.
- [ ] В проекте есть правила для Codex.
- [ ] В проекте есть README.
- [ ] В `.gitignore` нет лишних исключений.
- [ ] Первый commit содержит только стартовую структуру проекта.
