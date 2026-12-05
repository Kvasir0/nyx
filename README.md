# Nyx — Mad Island Expansion

[Русский](#русский) · [English](#english) · [Releases / Релизы](https://github.com/Kvasir0/nyx/releases)

## Русский

Nyx расширяет крафт, металлургию и развитие поселения в **Mad Island**, добавляет дома и интерьер, Атлас предметов, Каталог и инструменты управления работниками. Установить можно весь комплект или отдельные компоненты. Мастер подбирает обязательные зависимости. Интерфейс Nyx доступен на русском, английском, китайском и японском.

### Скачать и установить

1. В Steam выбери ветку **`beta_open`** в свойствах Mad Island. Nyx рассчитан на актуальную сборку этой ветки.
2. Скачай `Nyx_3.0_RC4_Windows-Linux.zip` в разделе **Assets** релиза. Распакуй весь ZIP в отдельную папку вне папки игры и закрой игру.
3. **Windows** — запусти `Nyx_Setup_Windows.exe`. Укажи папку с `Mad Island.exe` вручную или нажми «Найти установленную игру».
4. **Linux / Steam Deck** — в терминале из распакованной папки выполни `bash Nyx_Setup_Linux.sh` (нужен Python 3). На Steam Deck используй режим рабочего стола. Для Mad Island включи Proton и добавь к параметрам запуска Steam `WINEDLLOVERRIDES="winhttp.dll=n,b" %command%`. Сохрани имеющиеся параметры и оставь одно вхождение `%command%`.

Перед обновлением сделай копию сейва. Чтобы продолжить текущий мир, выбери сохранение состава модулей. При отключении контентного модуля его предметы или постройки могут исчезнуть из мира. Повторный запуск мастера позволяет обновить или удалить Nyx.

### Island UI и обновления

[Island UI 0.9.9 от Maliekee](https://github.com/Maliekee/Island-UI/releases/tag/v0.9.9) необязателен. С ним Nyx передаёт крафт и контейнеры в Island UI. Самостоятельный Nyx использует свои окна для функций мода и отдельные слоты инструментов. Установщик может скачать оригинальный Island UI по запросу с проверкой SHA-256.

Первую сборку установи вручную. В игре открой **F3 → Настройки → Обновления Nyx**. Проверка при запуске включается отдельно. При наличии подходящего пакета для твоей версии скачивание запускается по кнопке, а файлы заменяются при следующем запуске. Для смены состава модулей или зависимостей используй полный установщик. Первой RC 4 нужна более новая версия в Releases, чтобы проверить весь переход.

О проблемах можно сообщить в [Issues](https://github.com/Kvasir0/nyx/issues). Укажи версию Nyx, ветку игры, ОС, версию Island UI при наличии и шаги для воспроизведения. Журнал находится в `BepInEx/LogOutput.log`. Лицензии сторонних компонентов приложены к установщику.

## English

Nyx expands crafting, metallurgy and settlement progression in **Mad Island**. It adds houses, interiors, the Item Atlas, a Catalogue and worker management. Install the full package or choose individual modules. Setup resolves their required dependencies. Nyx supports Russian, English, Chinese and Japanese.

### Download and install

1. In Steam, select **`beta_open`** in Mad Island's properties. Nyx targets the current build on that branch.
2. Download `Nyx_3.0_RC4_Windows-Linux.zip` from the release **Assets**. Extract the entire ZIP to a folder outside the game directory and close the game.
3. **Windows** — run `Nyx_Setup_Windows.exe`. Select the folder containing `Mad Island.exe` or use **Find installed game**.
4. **Linux / Steam Deck** — open a terminal in the extracted folder and run `bash Nyx_Setup_Linux.sh` (requires Python 3). Use Desktop Mode on Steam Deck. Enable Proton for Mad Island and add `WINEDLLOVERRIDES="winhttp.dll=n,b" %command%` to the Steam launch options. Keep your existing options and a single `%command%` token.

Back up your save before upgrading. Keep the existing module selection when continuing a world. Removing a content module may remove its items or buildings from that world. Run the same setup to update or uninstall Nyx.

### Island UI and updates

[Island UI 0.9.9 by Maliekee](https://github.com/Maliekee/Island-UI/releases/tag/v0.9.9) is optional. When it is present, Nyx uses Island UI for crafting and containers. Standalone Nyx uses its own mod panels and tool slots. Setup can fetch the original Island UI release on request and verify its SHA-256.

Install the first compatible build manually. In game, open **F3 → Settings → Nyx updates**. Startup checks are opt-in. When an update package is available for your installed version, select the download button to prepare it for the next launch. Use the full installer when changing modules or dependencies. Testing the whole update from RC 4 requires a newer release.

Report problems in [Issues](https://github.com/Kvasir0/nyx/issues). Include your Nyx version, game branch, OS, Island UI version if installed, and steps to reproduce the issue. The log is at `BepInEx/LogOutput.log`. Third-party licenses are included with the installer.
