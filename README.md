# Русский язык для reMarkable Paper Pro

[English](README.en.md)

Два независимых мода для [XOVI](https://github.com/asivery/xovi) — клавиатура ЙЦУКЕН и распознавание русского почерка.

| Скачать | Пункт меню | Возможности |
| --- | --- | --- |
| [ru_RU.rcc](https://raw.githubusercontent.com/lonsdaleite/remarkable-ru/main/ru_RU.rcc) | **On-screen keyboard** | Работает без сети. Удерживайте **е** для ввода **ё**. |
| [ru-handwriting.qmd](https://raw.githubusercontent.com/lonsdaleite/remarkable-ru/main/ru-handwriting.qmd) | **Handwriting conversion** | Преобразует выделенный текст и целые страницы через [облако reMarkable](https://support.remarkable.com/articles/Knowledge/Convert-handwritten-notes-into-text). Требуются Wi-Fi и аккаунт reMarkable. |

Клавиатура проверена на прошивке **3.29.1.0**. Мод распознавания требует именно эту версию.

## Установка через reManager

> Сохраните документы перед включением [Developer Mode](https://developer.remarkable.com/documentation/developer-mode). При переходе в этот режим планшет сбрасывается до заводских настроек.

1. Включите Developer Mode, подключите планшет по USB и откройте [reManager](https://remanager.io/).
2. Установите Vellum, XOVI и [qt-resource-rebuilder](https://github.com/asivery/rm-xovi-extensions/tree/master/qt-resource-rebuilder). Если таблица хешей отсутствует или устарела, нажмите **System → Hashtable → Rebuild**.
3. Скачайте нужные файлы и через **System → File Browser** скопируйте их в `/home/root/xovi/exthome/qt-resource-rebuilder/`.
4. Закройте документ на планшете. В **System → Mods** нажмите **Start** или **Restart**, чтобы перезапустить интерфейс.

## Настройка

Откройте **Settings → General → Language and keyboard**. Выберите **Russian** в разделе нужного мода. Язык поиска по рукописным записям не меняется.

Чтобы сохранить рукописный оригинал, используйте **Convert to text** в меню документа. При преобразовании через лассо печатный текст заменяет выделенные записи.

После перезагрузки запустите XOVI через reManager или трижды нажмите кнопку питания, если установлен [TripleTap](https://github.com/rmitchellscott/xovi-tripletap).

## Удаление

Переключитесь на штатный язык, удалите файл мода через **File Browser** и нажмите **System → Mods → Restart**. Чтобы сбросить настройку распознавания, удалите также `ru-handwriting.ini`.

Если после обновления прошивки меню не открывается, сначала отключите моды через **System → Mods → Stop**.

## Сборка клавиатуры

После изменения [раскладки](ru_RU.keyboard_layout.json) пересоберите ресурс с помощью Qt 6.

```sh
rcc --binary --format-version 3 --no-compress ru_RU.qrc -o ru_RU.rcc
```
