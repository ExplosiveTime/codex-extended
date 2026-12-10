# Codex Extended для Windows

Локальный плагин для Codex Desktop. Показывает токены, лимиты и работу модов текущего чата. В Session Backup можно выбрать папку для контрольных точек проекта.

## Установка через Codex

На Windows x64 откройте PowerShell, где команды `codex` и `git` доступны через `PATH`. Для новой установки выполните:

```powershell
codex plugin marketplace add 'https://github.com/ExplosiveTime/codex-extended.git' --ref main
codex plugin add 'codex-extended-panel@codex-extended-local'
```

Перезапустите Codex Desktop. В локальном чате отправьте **«Открой панель Codex Extended»**. Codex запустит сервер плагина и откроет панель внутри чата.

Если Git не установлен, скачайте ZIP этого репозитория через **Code → Download ZIP** и распакуйте его. В команде `codex plugin marketplace add` укажите путь к распакованной папке вместо GitHub URL и опустите `--ref main`. Затем выполните ту же команду `codex plugin add`.

Если плагин уже установлен из локальной папки, сначала удалите запись о прежнем каталоге командой `codex plugin marketplace remove codex-extended-local`. Для обновления уже подключённого каталога GitHub выполните:

```powershell
codex plugin marketplace upgrade codex-extended-local
codex plugin add 'codex-extended-panel@codex-extended-local'
```

## Снимки проекта

Откройте **Инструменты → Снимки** и нажмите **Выбрать папку…**. Можно также ввести абсолютный путь и нажать **Сохранить путь**. Нажмите **Создать точку** и проверьте папку в подтверждении. Снимки сохраняются в подпапке `Backups` выбранного каталога.

Чтобы увидеть снимки из прежнего каталога, снова выберите его. Кнопка **По умолчанию** возвращает хранилище приложения. Выборочное восстановление доступно в отдельном окне `CodexExtended.exe`.

## Установка Skills

В подтверждении установки по умолчанию указана папка проекта текущего чата. Нажмите **Выбрать папку…** или введите путь к другому проекту. Список **Skills** и дальнейшие действия относятся к выбранной папке.

Пакет содержит самостоятельную сборку Windows x64. Уведомления и лицензии компонентов .NET приведены в `plugins/codex-extended-panel/licenses`.
