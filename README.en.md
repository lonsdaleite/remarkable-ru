# Russian input for reMarkable Paper Pro

[Русский](README.md)

Two independent [XOVI](https://github.com/asivery/xovi) mods add a Russian ЙЦУКЕН keyboard and Russian handwriting conversion.

| Download | Menu item | Features |
| --- | --- | --- |
| [ru_RU.rcc](https://raw.githubusercontent.com/lonsdaleite/remarkable-ru/main/ru_RU.rcc) | **On-screen keyboard** | Works offline. Hold **е** to type **ё**. |
| [ru-handwriting.qmd](https://raw.githubusercontent.com/lonsdaleite/remarkable-ru/main/ru-handwriting.qmd) | **Handwriting conversion** | Converts selections and full pages through the [reMarkable cloud](https://support.remarkable.com/articles/Knowledge/Convert-handwritten-notes-into-text). Requires Wi-Fi and a reMarkable account. |

The keyboard was tested on firmware **3.29.1.0**. The handwriting mod requires this exact version.

## Install with reManager

> Enabling [Developer Mode](https://developer.remarkable.com/documentation/developer-mode) erases all data on the tablet. Save your documents first.

1. With Developer Mode enabled, connect the tablet to [reManager](https://remanager.io/) over USB.
2. Install Vellum, XOVI and [qt-resource-rebuilder](https://github.com/asivery/rm-xovi-extensions/tree/master/qt-resource-rebuilder). If **System → Hashtable** shows a missing or outdated table, click **Rebuild**.
3. Download the files you need and use **System → File Browser** to copy them to `/home/root/xovi/exthome/qt-resource-rebuilder/`.
4. Close any open document on the tablet. Under **System → Mods**, click **Start** or **Restart** to restart the interface.

## Settings

In **Settings → General → Language and keyboard**, select **Russian** for the keyboard, handwriting conversion or both. Handwriting search stays unchanged.

To keep the original handwriting, use **Convert to text** from the document menu. Converting a lasso selection replaces the selected strokes with typed text.

After a reboot, start XOVI through reManager or press the power button three times if you have [TripleTap](https://github.com/rmitchellscott/xovi-tripletap) installed.

## Removal

Switch to a built-in language, delete the mod file in **File Browser**, then click **System → Mods → Restart**. To clear the saved Russian handwriting preference, also delete `ru-handwriting.ini`.

If the menu fails to open after a firmware update, stop the mods first via **System → Mods → Stop**.

## Build the keyboard

After editing the [layout](ru_RU.keyboard_layout.json), rebuild the resource with Qt 6.

```sh
rcc --binary --format-version 3 --no-compress ru_RU.qrc -o ru_RU.rcc
```
