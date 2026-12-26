# LimitNotifier

Приложение в строке меню: лимиты Claude Code, статистика, саундборд. Репозиторий публичный.

Перед задачей начни с оглавления: [docs/knowledge/INDEX.md](docs/knowledge/INDEX.md).

- тесты: `swift test`
- сборка без установки: `./make-app.sh release`
- установка: `./make-app.sh release install`, гасит запущенное приложение и заменяет его в /Applications

## Процессы

| Процесс | Запуск | Пользователь | Данные | Доступ |
|---|---|---|---|---|
| LimitNotifier | автозапуск при входе | свой | `~/.claude/projects`, `~/.claude/stats-cache.json` | чтение |
| LimitNotifier | то же | свой | `~/.limitnotifier/scan.json` | чтение и запись |
| remote-usage.py | запускает само приложение раз в сутки, если есть `~/.claude/remote-usage/hosts` | свой | `~/.claude/remote-usage/*.json` | запись |
