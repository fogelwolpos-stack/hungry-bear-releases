# Голодный Медведь — релизы

Последняя версия: **v0.3.0** — [скачать](https://github.com/fogelwolpos-stack/hungry-bear-releases/releases/tag/v0.3.0)

Здесь лежат готовые сборки игры, архив исходников и `manifest.json` для лаунчера.

## Как играть
1. Скачай `HungryBearLauncher.zip`, распакуй в любую папку.
2. Запусти `HungryBearLauncher.exe`. Он сам скачает последнюю версию игры, проверит SHA-256 и установит её в папку `game` рядом с собой.
3. Жми **«ИГРАТЬ»**.
4. Кнопка **«Скачать исходники»** скачивает проект Unity в папку **«исходники»** рядом с лаунчером (нужен Unity 6000.3.29f1).

## Android (тестовый)
В релизе v0.3.0 есть `HungryBear-android-arm64-v0.3.0.apk` — тестовая debug-сборка, на устройстве пока не проверялась. Установка вручную, нужно разрешить установку из неизвестных источников.

## Для лаунчера
- Манифест: `https://raw.githubusercontent.com/fogelwolpos-stack/hungry-bear-releases/main/manifest.json`
- Сборки лежат в [Releases](https://github.com/fogelwolpos-stack/hungry-bear-releases/releases).

Чтобы выпустить обновление: создай новый релиз с zip-архивом игры и архивом исходников, затем поменяй в `manifest.json` поля `version`, `url`, `sha256`, `notes`, `source_url` и `source_sha256`. Лаунчер у игроков сам скачает новую версию игры; кнопка исходников берёт `source_url`. Старые лаунчеры игнорируют неизвестные поля.
