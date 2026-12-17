# Инструкция публикации @jason1258t/ftb-quests-toolkit (задача #879)

Этот файл описывает точную инструкцию выпуска пакета. Выполняется отдельной задачей #879 после приёмки подготовки #878.

## Предварительные проверки (перед публикацией)

1. **Происхождение кода** — код перенесён из `tfc-core` (автор: Jason <ivandomogatskij@gmail.com>), файлы `src/ftbQuests.ts`, `src/ftbQuestsEdit.ts`, `src/snbt.ts`; см. `NOTICE`. Наш код — MIT (`LICENSE`). Сторонних runtime-зависимостей нет.
2. **Tarball-кандидат** — `npm pack` должен дать `jason1258t-ftb-quests-toolkit-0.1.0.tgz` с содержимым: `dist/`, `README.md`, `LICENSE`, `NOTICE`, `package.json`.
3. **exports/files** — `package.json` содержит `exports` для `/ftbQuests`, `/ftbQuestsEdit`, `/snbt`; `files` включает `dist`, `README.md`, `LICENSE`, `NOTICE`.
4. **Аутентификация** — verified npm access к scope `@jason1258t` (öffentlich, `publishConfig.access: public`).

## Шаги публикации

1. Снять флаг `private: true` в `package.json`.
2. Проверить версию в `package.json` (сейчас `0.1.0`).
3. `npm run build` — собрать `dist/`.
4. `npm pack --dry-run` — проверить содержимое tarball.
5. `npm publish` — опубликовать в npm (öffentlich).
6. Создать git-тег `v0.1.0` и пуш в `https://github.com/Jason1258t/ftb-quests-toolkit.git`.
7. Создать GitHub Release `v0.1.0` с прикреплённым tarball.

После публикации интеграция потребителей выполняется задачей #880 (подключить опубликованный пакет, удалить старую реализацию из tfc-core).

## Откат

Если публикация не удалась — не создавать GitHub Release, не пушить тег. Пакет с `private: true` не公開тся случайно.
