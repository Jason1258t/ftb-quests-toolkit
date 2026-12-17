# ftb-quests-toolkit

Чтение и программная правка книг FTB Quests с сохранением неизвестных полей.

Имя npm-пакета: `@jason1258t/ftb-quests-toolkit`.

## Подготовка первого выпуска

Репозиторий содержит исходные метаданные пакета и реализацию. Пакет пока не опубликован в npm. Флаг `private: true` предотвращает случайную публикацию незавершённого пакета.

- [Подготовка реализации #878](https://tfc-plans-fd2c.web.app/dev?task=878).
- [Первая публикация #879](https://tfc-plans-fd2c.web.app/dev?task=879).
- [Интеграция потребителей #880](https://tfc-plans-fd2c.web.app/dev?task=880).

Перед первым выпуском нужны автономная сборка, корректные `exports`/`files`, проверки поведения, проверка содержимого `npm pack` и снятие флага `private`. Интеграция потребителей выполняется после публикации проверенной версии.

## Установка

После публикации (задача #879):

```bash
npm install @jason1258t/ftb-quests-toolkit
```

Пока пакет приватный, установить можно из локального tarball (см. задачу #878):

```bash
npm pack @jason1258t/ftb-quests-toolkit  # или из папки репо: npm pack
npm install ./ftb-quests-toolkit-0.1.0.tgz
```

## API

Пакет чистый: нет доступа к файловой системе, нет зависимостей от TFC, нет привязки к среде выполнения (только ES-модули).

### `src/ftbQuests.ts` — чтение книги

```ts
import {
  buildQuestBook,
  questTexts,
  isQuestIdReadable,
  newQuestId,
  langKey,
  plainQuestText,
  questDescriptionParts,
  filterRefs,
  stackRefs,
  type QuestBook,
  type QuestFiles,
  type Quest,
  type QuestChapter,
  type QuestTask,
  type QuestReward,
  type QuestImage,
  type QuestDescPart,
  type QuestRef,
} from '@jason1258t/ftb-quests-toolkit/ftbQuests';
```

**`buildQuestBook(files, locale = 'ru_ru')`** — собирает книгу из файлов: `chapter_groups.snbt` (группы), главы `chapters/*.snbt` и языковые файлы `lang/<язык>.snbt`. Тексты берутся из выбранного языка, недостающие — из `en_us` (как в игре). Главы сортируются по `order_index`, затем по заголовку.

**`questTexts(lang, locale)`** — доступ к текстам книги на языке с fallback на `en_us`. Возвращает `{ text, lines, richLines }`:
- `text(key)` — чистый текст (без кодов форматирования `&a`/`&l`/`&r`, без тегов `{image:…}`).
- `lines(key)` — строки текста.
- `richLines(key)` — строки с разобранными вставками картинок (`{image:…}` → `QuestImage`).

**`isQuestIdReadable(s)`** — проверяет, что id объекта квестов читается FTB Quests: 1–16 шестнадцатеричных цифр, первая 0–7, не `0`/`1`. Иначе игра выдаст случайный id при каждой загрузке.

**`newQuestId(taken = new Set())`** — генерирует новый 16-значный hex id (первая цифра 0–7), не конфликтующий с `taken`.

**`langKey(kind, id, field)`** — ключ текста: `chapter.<id>.title`, `quest.<id>.title`, `quest.<id>.quest_desc`, `task.<id>.title`, `chapter_group.<id>.title` и т.п.

**`plainQuestText(s)`** — убирает коды форматирования Minecraft (`&a`, `&l`, `&r`), экранированный амперсанд `\&`, теги `{@pagebreak}` и `{image:…}`.

**`questDescriptionParts(s)`** — разбирает описание на части `{ kind: 'text', text }` и `{ kind: 'image', image: QuestImage }` по тегам `{image:resource width:… height:… align:… fit:…}`.

**`filterRefs(filter)`** — разбирает фильтр FTB Filter System (`item(mod:id)`, `item_tag(#c:…)`, `or(…)`) в перечень `QuestRef[]`, либо `null` если фильтр сложнее перечня.

**`stackRefs(v)`** — стек предмета из задачи/награды: строка `mod:id`, объект `{id, count, components}` или умный фильтр `ftbfiltersystem:smart_filter`.

### `src/ftbQuestsEdit.ts` — правка главы по спецификации

```ts
import {
  applyChapterSpec,
  itemStack,
  type ChapterSpec,
  type SpecQuest,
  type SpecTask,
  type SpecReward,
  type SpecText,
  type SpecLines,
  type EditContext,
  type EditResult,
} from '@jason1258t/ftb-quests-toolkit/ftbQuestsEdit';
```

**`applyChapterSpec(base, langIn, spec, ctx)`** — чистая функция. Принимает узел главы SNBT (или `null` для новой), языковые таблицы, спецификацию и контекст. Возвращает узел главы, изменённые языковые таблицы (`ru_ru`, `en_us` и любые другие из `ctx.locales`), карту `ref → id`, списки `added`/`updated`/`removed` и предупреждения.

Режимы главы:
- `merge` (по умолчанию) — перечисленные квесты добавляются/обновляются, остальные остаются.
- `replace` — глава ровно такая, какая указана (лишние квесты удаляются).

Языки настраиваемые: `ctx.locales` задаёт список языков книги (по умолчанию `['ru_ru', 'en_us']`). Тексты в спецификации — строка (язык по умолчанию — первый из `locales`) или `Record<язык, строка|строки>` для произвольных языков. Порядок строк в языковых файлах не пересортировывается, неизвестные поля не удаляются.

`EditContext.takenIds` — все id книги, новые не совпадут. `EditContext.questIds` — id квестов всей книги для проверки зависимостей между главами. `EditContext.knownItem` — проверка существования предмета/тега. `EditContext.groups` — группы глав.

### `src/snbt.ts` — разбор и запись SNBT

```ts
import {
  parseSnbt,
  stringifySnbt,
  SnbtNumber,
  SnbtTypedArray,
  snbtDouble,
  snbtLong,
  snbtNum,
  snbtInline,
  type SnbtValue,
  type SnbtCompound,
} from '@jason1258t/ftb-quests-toolkit/snbt';
```

**`parseSnbt(text)`** — разбирает SNBT в формате FTB Library (книги FTB Quests: `config/ftbquests/quests/**.snbt`): ключи без кавычек, числа с суффиксами (`0.0d`, `16L`), комментарии `//`, типизированные массивы `[I; 1, 2]`.

**`stringifySnbt(value)`** — записывает SNBT в стиле FTB Library: табы, без запятых, список объектов — `[{ … }]`. Числа с суффиксом записываются обратно тем же типом, поэтому правка не меняет остальной файл.

`SnbtNumber` — число с явным типом (`d` double, `f` float, `L` long, `b/B` byte, `s` short). `SnbtTypedArray` — `[B|I|L; …]`. `snbtDouble(v)`, `snbtLong(v)`, `snbtNum(v, def)`, `snbtInline(node)`.

## Версии FTB Quests

Тексты FTB Quests 2101.x хранятся отдельно от глав, по одному файлу на язык, ключи `quest.<id>.title`. ID объектов: 16 шестнадцатеричных цифр; id с первой цифрой 8–F игра не читает (выдаёт случайный при каждой загрузке, тексты и зависимости по старому id теряются).

## Лицензия и происхождение кода

Наш код распространяется по [MIT](LICENSE). Исходный код перенесён из репозитория `tfc-core` (автор: Jason <ivandomogatskij@gmail.com>), файлы `src/ftbQuests.ts`, `src/ftbQuestsEdit.ts`, `src/snbt.ts` — см. [NOTICE](NOTICE). Сторонние лицензии сохраняются; их совместимость проверяется до публикации. Ресурсы Minecraft и модов в пакет не включаются.

## Этапы

- Подготовка реализации #878 (эта задача).
- Первая публикация #879 — npm/GitHub release, снятие `private: true`.
- Интеграция потребителей #880 — подключение опубликованного пакета, удаление старой реализации.

## Генератор построек

Не входит в этот пакет: владелец поручил исключить генератор построек из плана.
